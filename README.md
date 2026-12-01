# Claude Remote Ops Skill

A Claude Code skill template that teaches an agent **which channel to use for remote operations** — MCP-based SSH commands, an SSH CLI, or a persistent terminal tab — and where each channel's hard limits are.

The skill was built from real-world usage: long-running remote jobs (builds, training, pytest) must not run through one-shot command calls, and the agent must watch output through the *same* channel it launched the command in.

## What's inside

- `skills/remote-ops/SKILL.md` — the skill file itself (decision table + per-channel red lines).
- Works with any MCP SSH server, any SSH CLI wrapper, or a desktop terminal that supports persistent tabs (the examples are tool-agnostic).

## Decision table (summary)

| Task shape | Channel |
|---|---|
| Quick read-only query on a remote host (a few seconds) | MCP one-shot command with explicit timeout |
| One-off command that may take 10–30 s | MCP one-shot command, larger timeout |
| File read/write/copy | SFTP-style transfer, not shell redirection |
| Anything > 30 s: training, evaluation, builds, installs, downloads | Persistent terminal tab |
| Multi-step session, container exec, interactive shell state | Persistent terminal tab, keep the session, send short commands |
| Long jobs that must survive disconnects | Persistent terminal + remote tmux (optional layer) |

**One-line rule:** over 30 seconds, or the user wants to watch it → persistent terminal; a few seconds → one-shot command; files → transfer channel.

## Why a skill and not hard rules

Channel selection depends on task shape, not on the project. Keeping it in a skill keeps the always-loaded rules file small, while the skill is loaded exactly when a remote task starts.

## Install

Copy `skills/remote-ops/` into your agent's skills directory (e.g. `~/.claude/skills/remote-ops/`) and invoke it before any remote operation.

## License

MIT
