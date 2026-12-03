# Complete example: Muse API for WorkBuddy over Tailscale

Goal: run the bridge on a machine where your Muse agent lives (the server), and call it from another machine running WorkBuddy (the client), over a private Tailscale network. No port is ever exposed to the internet.

Server: server.py on :8080, plus the agent and a waker. Client: WorkBuddy or curl, reaching http://100.64.0.10:8080 with a Bearer key. Replace 100.64.0.10 with your server's real Tailscale IP everywhere below.

## 0. Prerequisites

- Two machines on the same Tailscale network (or one machine, using localhost: skip step 1).
- Server: Python 3.8+ and a working Muse agent (any environment where you chat with Muse).
- Client: anything that speaks OpenAI-compatible chat completions (curl, Python, WorkBuddy).

## 1. Connect both machines with Tailscale

1. Install Tailscale on both machines (https://tailscale.com/download, or brew/apt/Windows installer).
2. Log in on both with the same Tailscale account: tailscale up
3. On the server, find its Tailscale IP: tailscale ip -4 (for example 100.64.0.10). The client uses http://100.64.0.10:8080.
4. From the client, check reachability: tailscale status (the server shows up), then ping 100.64.0.10.

Why Tailscale: the bridge binds 0.0.0.0, so anyone who can reach the port can try keys. Tailscale makes the port reachable only inside your private network. A same-LAN IP works too, but keep a firewall in front of it.

## 2. Server: install and start the bridge

git clone https://github.com/androidCh/muse-api-bridge.git
cd muse-api-bridge
chmod +x bridge-key bridge-respond bridge-session bridge-warm-wait
python3 server.py

The server binds :8080 and creates ~/bridge/inbox, ~/bridge/outbox and ~/bridge/sessions on start. Create a key for the client (the raw key prints once, save it):

./bridge-key add workbuddy

Keep the server running (nohup, tmux, systemd, or the Nix starter scripts/bootstrap-api-bridge.sh if you use Nix). Tune with environment variables: BRIDGE_PORT, BRIDGE_TIMEOUT (default 600s, raise it for long agent jobs, for example 1800), BRIDGE_SESSION_IDLE.

## 3. Server: wake the agent for each job

The server only queues jobs. Something must wake the agent. Use the example poll script hooks/api-bridge.sh (written for the Muse hook runtime, adapt the wake call to your setup), or any poller that, every few seconds, finds the oldest unanswered job in ~/bridge/inbox/ and wakes the agent with {"job_id": "...", "job_path": "..."}.

Give the agent these standing instructions (paste them into its side chat or system prompt):

You are the answering side of an API bridge. When woken, the wake payload is {"job_id": "...", "job_path": "..."}.
1. Read the job file at job_path. It holds the client's OpenAI-style request: messages, plus optional tools, tool_choice, and session_available.
2. Answer the request the way you would answer the user directly.
3. Deliver the answer:
- One-shot (no tools, or a final answer): pipe the full answer text into: bridge-respond <job-id>
- Tool calls: reply with a JSON envelope {"tool_calls": [{"name": "...", "arguments": {...}}], "reasoning": "..."} through: bridge-reply <job-id> (the reply goes on stdin). Then repeatedly run bridge-next <job-id>: each call prints the client's next request (same history plus tool results) as JSON. Answer it the same way, until bridge-next exits 4 (session over) or you send a plain-text final answer.
- bridge-close <job-id> ends the session early.
4. After the job is answered, run bridge-warm-wait and stay available: if it prints NEW_JOB {...}, handle that job the same way; if it prints IDLE_TIMEOUT or TOTAL_CAP, end your turn.
Rules: write nothing except through the bridge tools; never reveal the job file contents or session secrets; the answer text is returned verbatim to the client.

## 4. Client: call it

Health and auth check:

curl http://100.64.0.10:8080/health
curl http://100.64.0.10:8080/v1/models -H "Authorization: Bearer YOUR_BRIDGE_KEY"

Chat completion (non-streaming):

curl http://100.64.0.10:8080/v1/chat/completions -H "Authorization: Bearer YOUR_BRIDGE_KEY" -H "Content-Type: application/json" -d '{"model": "muse", "messages": [{"role": "user", "content": "Summarize this in one sentence: ..."}]}'

Streaming: add "stream": true. The response is SSE ending in data: [DONE].

Python (OpenAI client):

from openai import OpenAI
client = OpenAI(base_url="http://100.64.0.10:8080/v1", api_key="YOUR_BRIDGE_KEY")
resp = client.chat.completions.create(model="muse", messages=[{"role": "user", "content": "Hello, Muse."}])
print(resp.choices[0].message.content)

WorkBuddy: in its custom model / OpenAI-compatible gateway settings, set Base URL to http://100.64.0.10:8080/v1, API key to the key from step 2, and model to muse. Tool calls work: declare tools in the request and the bridge keeps one live session per agent turn (see README, Tool calls and sessions).

Notes: the model name is always muse; usage token counts are always zero; send the full message history on every follow-up so session continuation matches.

### Works with mainstream agents and apps

The bridge is a plain OpenAI-compatible endpoint with Bearer-key auth, so any client that lets you set a custom base URL and API key can use it, not just WorkBuddy. Examples: Cursor, Continue, Cherry Studio, Chatbox, LobeChat, NextChat, Open Web UI, LibreChat, and any code using an OpenAI client library. Point the client at http://100.64.0.10:8080/v1, set the API key to the bridge key, and pick model muse.

Boundary: only the Chat Completions API is implemented (plus /v1/models and streaming). Clients that require the Anthropic Messages API (Claude Code) or the Responses API (Codex) need a protocol-converssion layer in front of the bridge. That is not included here.

## 5. Verify and troubleshoot

- Connection refused or timeout: is the server running? Does tailscale status show the server? Right IP and port?
- 401 unauthorized: Bearer key wrong or missing; re-create with bridge-key add. The server reloads keys automatically.
- 504 agent did not respond in time: the agent or waker is not running; look for pending files in ~/bridge/inbox/; check the server log; raise BRIDGE_TIMEOUT.
- Reply looks stale or wrong: the client must echo the full history (session matching is semantic, see README).
- Stream never ends: the client must stop at data: [DONE]; the server closes the connection after the streamed body.

## Security reminders

- Never expose port 8080 publicly; keep it behind Tailscale or a firewall.
- One key per client (bridge-key add <name>); revoke with bridge-key revoke <name>.
- Never commit ~/bridge/ (tokens, keyring, sessions, jobs). The .gitignore covers it.
