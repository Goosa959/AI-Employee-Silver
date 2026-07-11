# OpenClaw Recovery Notes (for Claude, if Windows crashes again)

Last updated: 2026-07-11. Read this file FIRST before redoing any OpenClaw setup — it tells you exactly what already exists and what's still broken.

## What the user wants (read AGENTS.md in this folder for full ops rules, this file is the "what happened" log)

- **Manual start/stop ONLY. Never install with `--install-daemon`.** A prior daemon install caused a crash-restart loop that pegged RAM at 100% and crashed Windows entirely — this is why we're rebuilding.
- **Ask before any environment/config change**, with pros/cons, before running it.
- User communicates in Roman Urdu/Hindi mixed with English — respond in kind.

## Current install state (as of last session)

- OpenClaw CLI installed via official installer (`openclaw --version` to check current version).
- Onboarded with `--flow quickstart --non-interactive --auth-choice gemini-api-key --secret-input-mode ref` (no `--install-daemon`).
- Default model overridden to free tier: `agents.defaults.model.primary = google/gemini-3.1-flash-lite`.
- Discord plugin installed (`openclaw plugins install @openclaw/discord` — this is a SEPARATE step from `channels.discord.enabled`/`token` config; both are required).
- `channels.discord.enabled = true`, token stored as a SecretRef (`--ref-provider default --ref-source env --ref-id DISCORD_BOT_TOKEN`), NOT plaintext in config.

## Credentials — where they live (do not ask the user to re-paste these blindly; check first)

- `GEMINI_API_KEY` and `DISCORD_BOT_TOKEN` are set as **persistent Windows user environment variables** (via `setx`), so they survive reboots and are available to any new process — including the Desktop start button.
- Gotcha: `setx` only affects *new* process trees. A shell/session that predates the `setx` call won't see the var — if a command reports the var missing, that's why; a fresh terminal or the `.bat` files below will have it.
- The original Discord token backup (`discord.patch.json5` in this folder) has the token in **plaintext** — pre-existing from before the crash, user chose to keep reusing it rather than rotate. Don't add new plaintext copies of secrets anywhere else.

## How to start/stop OpenClaw

- `C:\Users\walee\Desktop\OpenClaw Start.bat` — runs `openclaw gateway run` in a visible window (foreground, not a service).
- `C:\Users\walee\Desktop\OpenClaw Stop.bat` — force-stops the gateway node process.
- These are NOT services/daemons — nothing auto-starts. If they're missing after a crash, recreate them (content is trivial, see git-style diff logic: Start.bat just runs `openclaw gateway run`; Stop.bat finds the node.exe process whose CommandLine matches `gateway run` and kills it).

## Discord connectivity — RESOLVED (was flaky, now working)

- Earlier in setup, the Discord Gateway WebSocket failed repeatedly (`code 1006`, REST timeouts ~15-25s) across several restart attempts, despite basic TCP reachability to `discord.com`/`gateway.discord.gg`. Looked like ISP/network-level filtering of the WebSocket protocol.
- On a later `gateway run` restart (same config, no changes made), it connected successfully — bot went online, user DMed it on Discord, got a pairing one-time code, and `openclaw pairing approve discord <code>` succeeded (sender id `1518152400123330712` approved).
- **Conclusion**: was transient (possibly ISP throttling that cleared, or a slow first-handshake race). If it recurs, the earlier troubleshooting ideas still apply: VPN, check Windows Firewall/antivirus exceptions for `node.exe`, try a different network, or fall back to Telegram/WhatsApp per AGENTS.md. Don't assume it's broken from one failed attempt — retry a `gateway run` first.
- The Discord DM policy is `pairing` (default) — any new sender must DM the bot, get a one-time code, and have the user run `openclaw pairing approve discord <code>` before the bot will talk to them.

## Quick verification sequence for a new session

1. `openclaw --version` — confirm CLI survived.
2. `openclaw config get gateway.mode` — should be `local`.
3. Start via the Desktop `.bat` (or `openclaw gateway run` in foreground, background it with credentials inlined in the SAME command since PowerShell tool calls don't persist env vars across separate invocations).
4. `openclaw channels list` — check Discord shows `installed, configured, enabled`.
5. Tail `C:\Users\walee\AppData\Local\Temp\openclaw\openclaw-<date>.log` for `discord:` lines to see current connection state.
