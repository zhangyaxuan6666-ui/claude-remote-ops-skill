---
name: remote-ops
description: MUST be invoked before any remote operation — remote commands, SSH, file transfer, long jobs, container exec, remote debugging. One skill covering three channels (MCP command calls, an SSH CLI, persistent terminal tabs) with a decision table and per-channel red lines. Default to a persistent terminal tab (pwsh 7 on Windows); MCP one-shot calls only for reads that clearly finish under 30 s with an explicit timeout; file transfer via SFTP. Never skip channel selection and call a one-shot command directly.
---

# Remote Ops: one skill, three channels

## 1. Channel selection (decide first, then act)

| Task shape | Channel | Notes |
|---|---|---|
| Remote read-only query finishing in seconds (ls, grep, docker inspect, nvidia-smi) | **MCP one-shot command** | Default timeout is fine; a short raw ssh command works too |
| One-off command taking 10–30 s (du -sh, docker ps, package queries) | **MCP one-shot command** with explicit timeout (ms) | Do not gamble on the default timeout |
| Reading/writing/copying files on the remote host | **SFTP-style transfer** | Bypasses the shell: no quoting/encoding issues |
| Over 30 s, or training/eval/build/compile/install/download/pytest/long scripts | **Persistent terminal tab** | Hard rule: never run these through one-shot command calls |
| The user wants to watch it run; step-by-step remote debugging | **Persistent terminal tab** | Output stays in the tab; read back only the tail you need |
| Multi-step work / container exec / keeping login state | **Persistent terminal session**: ssh -t once, exec -it once, then short commands | Saves quoting layers, reuses shell state |
| Long jobs that must survive disconnects (hours) | Persistent terminal + remote tmux layer | tmux is an optional layer, not mandatory |

**One-line rule: over 30 s or the user wants to watch → persistent terminal; a few seconds → one-shot; files → transfer channel.**

## 2. One-shot command calls (MCP)

- Host parameter is usually a connection name from the MCP server config; timeouts are in milliseconds and are command timeouts, not connection timeouts.
- Red lines: after editing the MCP server config, restart the session for it to take effect; such servers usually do NOT read `~/.ssh/config` or proxy environment variables — configure each host explicitly.
- Hard rule: never run a remote task that takes longer than 30 s through a one-shot call — the timeout kills the task and the output floods the model context while the user sees nothing.

## 3. SSH CLI (scripted / fallback)

- Wrap the remote command in single quotes so `$HOME`, `;` and `|` reach the remote verbatim.
- Machine names come from the tool's own config file — never hand-type host names.
- Wrapping the command in a timeout flag does not protect against SSH disconnects; use tmux for that.
- For complex logic, write a `.sh` locally, upload it, then execute — avoid quoting hell.

## 4. Persistent terminal tabs

- Create a tab, remember the returned handle (do not look tabs up by title — running programs rewrite titles).
- Session-state pattern: send `ssh -t <alias>` once, `docker exec -it <container> bash` once, then send only short commands.
- **Watch output only by reading the tab** (`terminal read`, or `terminal wait`): once a command runs in a tab, do not poll the remote host again over SSH for the same thing — dual-channel tracking causes out-of-order results and duplicate execution, and the user cannot see what you are checking.
- On Windows the default tab shell is pwsh 7: strings like `$var` / `$(...)` are expanded by the local shell layer — do not send compound commands containing them; enter session state first and send short commands.
- One tab per task line, named after the task; close tabs when done.
- tmux overlay (anti-disconnect): create a remote tmux session, attach it to the tab, inject commands with `tmux send-keys`; always append `; echo "[back on host]"` when entering a container under tmux, otherwise exiting the container kills the session.

## 5. Keep the three config sources in sync (adding a machine)

- `~/.ssh/config` (raw ssh and desktop apps read this) + the SSH CLI's machine list + the MCP server config must agree on alias/port/key.
- Effective conditions: config is read per call; the SSH CLI daemon may need a restart; the MCP config needs a session restart.

## 6. Universal red lines

- **No empty waiting**: within 30–60 s of launching a long job, check once that it started (process alive / no error / output present), then observe at 30–60 s intervals through the same channel; never sleep for minutes.
- Same problem failing twice → stop retrying, re-classify (missing package vs environment vs network vs architecture) and present evidence.
- Big downloads/uploads/installs → persistent terminal or a job runner, not the foreground.
- Blocked on a user decision (expired credentials, platform restriction) → report immediately, do not guess.
