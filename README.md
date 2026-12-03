# muse-api-bridge

An OpenAI-compatible HTTP bridge that exposes your personal Muse agent
to your own programs and agents — for example
[WorkBuddy](https://workbuddy.ai) — over your private network.
The server itself is dependency-free, standard-library-only Python 3.

There is no Muse account sharing, no credential handling, and no
client modification involved: from the outside, a request looks
exactly like you chatting with Muse yourself. The bridge only moves
requests and answers between your programs and an agent turn that
you already run.

## Start here

New to the bridge? [EXAMPLE.md](EXAMPLE.md) is a complete end-to-end setup: Tailscale, the server, the agent side, and calling it from WorkBuddy.
## How it works

```
client ──POST /v1/chat/completions──▶ server ──writes──▶ ~/bridge/inbox/<job-id>.json
                                          │                      │
                                          │  waker (hook/poll)   │ agent side chat
                                          │  wakes the agent ◀───┘ answers with
                                          │                      │ bridge-respond /
                                          └◀── outbox file ──────┘ bridge-reply
```

1. A client sends a `POST /v1/chat/completions` request.
   The server writes it as a job file and waits.
2. A waker (a hook or poller on the agent's machine) notices the
   pending job and wakes the agent's side chat with the job id.
3. The agent reads the job file and answers:
   - **One-shot:** pipe the answer into `bridge-respond <job-id>`,
     which writes `~/bridge/outbox/<job-id>.txt`.
   - **Tool calls / multi-step:** answer through the session
     commands `bridge-reply` / `bridge-next` / `bridge-close`
     (see below).
4. The server renders the answer as an OpenAI chat completion,
   JSON or SSE stream, and cleans up the job files.

## Endpoints

| Method & path | Auth | Description |
|---|---|---|
| `GET /health` | none | `{"status": "ok"}` liveness check |
| `GET /v1/models` | Bearer key | Lists the single model `muse` |
| `POST /v1/chat/completions` | Bearer key | Chat completion, `stream: true` supported (SSE, `[DONE]` terminated). `usage` is always zero — the bridge does no token accounting. |
| `POST /session/<sid>/reply` | per-session secret | Agent-side: deliver an answer (plain text or tool-calls envelope) |
| `GET /session/<sid>/next?secret=…` | per-session secret | Agent-side: long-poll (up to `BRIDGE_NEXT_WAIT`) for the client's next request in this session |
| `POST /session/<sid>/close` | per-session secret | Agent-side: end the session now |

The session endpoints are meant for the agent on the same machine
only. Each session has its own secret in
`~/bridge/sessions/<sid>.session` (mode 600); it never leaves the
machine.

## Tool calls and sessions

When a request carries a `tools` list, the server pre-creates a
session for that agent turn. The agent answers with a JSON envelope:

```json
{"tool_calls": [{"name": "get_weather", "arguments": {"city": "Paris"}}],
 "reasoning": "short plan statement for this step (optional)"}
```

The server translates the envelope into a real OpenAI `tool_calls`
response (`reasoning` surfaces as `reasoning_content`). A plain-text
answer ends the session. While the session is live, a client request
that strictly continues the session history — same messages, plus the
assistant `tool_calls` message the server emitted, plus only `tool`
messages — is routed straight to the still-running agent turn through
`bridge-next`, instead of starting a new job. Anything else takes the
job-file path, so a dead session degrades to one-shot behavior rather
than failing.

Continuation matching is semantic, not byte-wise: messages are
compared on roles, contents, tool-call ids, names, and tool-call
arguments parsed as JSON. Display metadata (reasoning fields) and
client decorations (for example WorkBuddy's `messageId`, `traceId`,
`stepSeq`, `requestModelId`) are ignored. At most one session is live
at a time; idle sessions are reaped after `BRIDGE_SESSION_IDLE`.

Agent-side session commands (one script, dispatched on the name it
is invoked by):

```
bridge-reply <job-id>   # answer from stdin: plain text (final) or a
                        # {"tool_calls": [...]} envelope (session stays live)
bridge-next  <job-id>   # wait for the client's next request, print it as JSON
                        # (exit 3: none yet, exit 4: session over)
bridge-close <job-id>   # end the session now
```

`bridge-warm-wait` is an optional helper for the worker side: after
finishing a job, the worker stays warm for follow-ups within an idle
window (`BRIDGE_WARM_IDLE`, default 180s) and a total cap
(`BRIDGE_WARM_CAP`, default 1500s), claiming new jobs itself with the
same claim files the hook uses, so the hook does not wake a second
worker. It prints `NEW_JOB {…}`, `IDLE_TIMEOUT`, or `TOTAL_CAP`.

## Authentication

Requests authenticate with a Bearer key. Keys are stored only as
SHA-256 hashes in `~/bridge/keys.json`, managed by `bridge-key`:

```
bridge-key add <name>           # prints the raw key once, then never again
bridge-key list                 # names, creation dates, hash prefixes
bridge-key revoke <name>        # takes effect without a restart
bridge-key import-legacy [name] # import the legacy ~/bridge/token file
```

The server reloads the keyring whenever `keys.json` changes. When
`keys.json` does not exist, it falls back to the single legacy token
in `~/bridge/token` (mode 600). The key name is logged with each job —
on a tailnet every client otherwise looks like `127.0.0.1`, so the
key name is the only client attribution available.

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `BRIDGE_PORT` | `8080` | Port the server binds (`0.0.0.0` — see Security) |
| `BRIDGE_TIMEOUT` | `600` | Seconds a client request waits for an answer |
| `BRIDGE_NEXT_WAIT` | `55` | Seconds `bridge-next` long-polls for a follow-up |
| `BRIDGE_SESSION_IDLE` | `300` | Seconds of inactivity before a session is reaped |
| `BRIDGE_HOME` | `~/bridge` | Runtime state: inbox, outbox, sessions, keys |
| `BRIDGE_STATE_DIR` | `~/.local/state/api-bridge` (bootstrap) / `~/hooks/state/api-bridge` (hook) | Starter/hook state (pid file, claim files) |
| `BRIDGE_LOG_DIR` | `~/hooks/logs` | Hook runtime log location |
| `BRIDGE_BIN` | `~/.nix-profile/bin/muse-api-bridge-server` | Server binary used by the bootstrap starter |

## Running it

### Plain Python (no dependencies)

```sh
python3 server.py
```

The server creates `~/bridge/inbox`, `~/bridge/outbox`, and
`~/bridge/sessions` on start. Put the agent-side tools somewhere on
the agent's `PATH` (the bootstrap script links them into
`~/bridge/bin`) and make them executable — a snapshot-style checkout
does not preserve file modes, so run `chmod +x` on `bridge-key`,
`bridge-respond`, `bridge-session`, and `bridge-warm-wait` after
cloning. Then provide the two operator-side pieces: a waker that
notices pending jobs, and an agent instructed to answer them.

### Nix

```sh
nix-env -f api-bridge.nix -i
```

`scripts/bootstrap-api-bridge.sh` is an idempotent starter: it
generates the bearer token on first run, seeds the named keyring,
links the agent tools, and (re)starts the server with
`BRIDGE_TIMEOUT=1800` / `BRIDGE_SESSION_IDLE=1800`. It is safe to
run on every boot.

### Waker example

`hooks/api-bridge.sh` is the poll script used with the Muse hook
runtime: it claims the oldest unanswered job (claims go stale after
15 minutes, so a job whose agent died is offered again) and wakes the
API Bridge side chat. It is runtime-specific — treat it as a
reference for the claim/wake contract, not as portable code.

## Job file contract

Job file `~/bridge/inbox/<job-id>.json`:

```json
{"id": "<job-id>", "created": 1732700000,
 "request": {"model": "muse",
             "messages": [{"role": "user", "content": "…"}],
             "tools": [{"type": "function", "function": {"name": "…"}}],
             "tool_choice": "auto",
             "session_available": true}}
```

`tools`, `tool_choice`, and `session_available` appear only when
applicable. The answer is the raw text of
`~/bridge/outbox/<job-id>.txt` (plain text or a tool-calls envelope).
Job and outbox files are deleted once answered or timed out.

## Files

| File | Description |
|---|---|
| `server.py` | The bridge server (stdlib-only Python 3) |
| `bridge-key` | Named API key management (hashed keyring) |
| `bridge-respond` | One-shot answer delivery (writes the outbox file) |
| `bridge-session` | `bridge-reply` / `bridge-next` / `bridge-close` session tools |
| `bridge-warm-wait` | Optional warm-standby helper for the worker side |
| `api-bridge.nix` | Nix derivation packaging the server and tools |
| `scripts/bootstrap-api-bridge.sh` | Idempotent starter for the Nix-installed server |
| `hooks/api-bridge.sh` | Example poll/wake script for the Muse hook runtime |

## Security and scope

This is a **personal-use** bridge. Keep it on localhost or inside
your own private network (e.g. Tailscale) — the server binds
`0.0.0.0`, so do not expose the port to the internet. Use a
per-client Bearer key, rotate with `bridge-key`, and never commit
`~/bridge/` runtime state: tokens, the keyring, session files, and
job files are deliberately not part of this repository (and are
ignored here by `.gitignore`). The Nix derivation comments say the
same: the token must never enter the Nix store, which is
world-readable.

No usage accounting, rate limiting, or multi-tenancy is provided.
If you serve other people or run it at volume, that is your
deployment decision — and your account's risk. Unofficial bridges
sit in a grey area with any provider's terms; this one keeps the
risk surface small by design (no credential handling, no login
bypass, no client modification, private-network-only), but no one
can promise zero risk.

## Origin

This bridge was developed as the API Bridge module of the
[muse-vm-hacks](https://github.com/dahjah/muse-vm-hacks) Muse VM
setup and is published here as a standalone project for the
WorkBuddy → Muse use case. MIT licensed; see `LICENSE`.
