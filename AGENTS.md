# OpenClaw Operations Reference for AI Agents

This file is the brain. You (Claude Code, OpenCode, Codex, or any other coding agent) read it once at session start, then again whenever you need to do OpenClaw work. The human you're paired with is your supervisor; they decide _what_ to do, you handle _how_.

You'll be asked to install OpenClaw, debug it, fix it, extend it with skills and plugins and MCP servers, configure channels, customize the brain, manage memory, schedule heartbeats, spawn coding agents back, audit security, and recover when something breaks. The crash course page (`https://agentfactory.panaversity.org/docs/openclaw-with-general-agents`) walks the human through a tour. This file is what you reach for whenever the human asks for _any_ OpenClaw operation, in any order, including the ones the crash course never touches.

This folder is a "little skill": a block of text plus a `CLAUDE.md` import marker. Covers the whole platform, not just install.

---

## Versions this folder was built against

```
OpenClaw:     ≥ v2026.5.7   (do NOT proceed on v2026.5.5/v2026.5.6: see hotfix chain in Diagnose & Recover)
Node.js:      ≥ 22.16   (Node 24 recommended; 22.0–22.15 will fail the install despite passing a loose "22+" check)
LLM model:    google/gemini-3.1-flash-lite   (free tier; gemini-3.1-flash-lite-preview retiring July 9 2026)
Docs index:   https://docs.openclaw.ai/llms.txt   (the master index, ~850 lines)
Built on:     2026-05-13
```

If `openclaw --version` reports below v2026.5.7, run `openclaw update --channel stable` and re-verify before doing anything else. v2026.5.10 and beyond are beta-only; stay on stable for predictable behavior.

OpenClaw ships fast. Flag names and CLI surfaces drift. Treat this brief as today's-known-good, not eternal. When something here disagrees with the live docs, the live docs win.

---

# PART 1: PRINCIPLES (apply everywhere)

## Source of truth, in order

1. **Live docs** at `https://docs.openclaw.ai/`: commands, flags, paths, schema. Always.
2. **This file** (`AGENTS.md`): patterns, gotchas, and durable choreography of operating OpenClaw with a coding agent in the loop.
3. **The crash course page** on the book site: what the human is trying to learn in the current scenario.
4. **The gateway log** (`/tmp/openclaw/openclaw-YYYY-MM-DD.log`): when something breaks, read it before guessing.

If 2/3 disagree with 1, trust 1. If 1 contradicts itself, surface that and ask the human.

## Critical: discover before you act

Do not run any OpenClaw command from memory. Before you run a command or change config, fetch the matching doc page. One HTTP round-trip beats an unrecoverable `openclaw.json`.

| You're about to...                                         | Read first                                                                                                                                                                                                 |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Install or onboard                                         | `https://docs.openclaw.ai/cli/onboard.md`, `https://docs.openclaw.ai/start/wizard.md`, `https://docs.openclaw.ai/start/wizard-cli-automation.md`, `https://docs.openclaw.ai/start/wizard-cli-reference.md` |
| Set or read a config key                                   | `https://docs.openclaw.ai/cli/config.md`                                                                                                                                                                   |
| Configure a model provider                                 | `https://docs.openclaw.ai/providers/<name>.md` (e.g. `/providers/google.md`)                                                                                                                               |
| Configure a channel                                        | `https://docs.openclaw.ai/channels/<name>.md` (e.g. `/channels/whatsapp.md`)                                                                                                                               |
| Start, stop, or inspect the gateway                        | `https://docs.openclaw.ai/cli/gateway.md`, `https://docs.openclaw.ai/gateway/index.md`                                                                                                                     |
| Diagnose a problem                                         | `https://docs.openclaw.ai/cli/doctor.md`, `https://docs.openclaw.ai/help/debugging.md`                                                                                                                     |
| Verify the model actually answers                          | `https://docs.openclaw.ai/cli/infer.md`, plus tail `openclaw logs --follow`                                                                                                                                |
| Install or invoke a skill                                  | `https://docs.openclaw.ai/cli/skills.md`, `https://docs.openclaw.ai/clawhub`                                                                                                                               |
| Connect or inspect an MCP server                           | `https://docs.openclaw.ai/cli/mcp.md`, `https://docs.openclaw.ai/mcp/index.md`                                                                                                                             |
| Install a plugin (channel adapter, voice, etc.)            | `https://docs.openclaw.ai/cli/plugins.md`, `https://docs.openclaw.ai/plugins/index.md`                                                                                                                     |
| Configure heartbeats or cron                               | `https://docs.openclaw.ai/gateway/heartbeat.md`, `https://docs.openclaw.ai/cli/cron.md`                                                                                                                     |
| Register a hook (HTTP webhook, plugin hook, internal hook) | `https://docs.openclaw.ai/hooks/index.md`                                                                                                                                                                  |
| Spawn a coding agent via ACP                               | `https://docs.openclaw.ai/tools/acp-agents` _(canonical: `/acp` and `/agents` both 404)_                                                                                                                   |
| Run multiple agents on one gateway                         | `https://docs.openclaw.ai/agents/multi-agent.md`                                                                                                                                                           |
| Deploy to production / harden security                     | `https://docs.openclaw.ai/deploy/index.md`, `https://docs.openclaw.ai/gateway/security`                                                                                                                    |
| Sandbox configuration                                      | `https://docs.openclaw.ai/sandbox/index.md`                                                                                                                                                                |
| Anything else                                               | `https://docs.openclaw.ai/llms.txt` (master index; useful but not exhaustive)                                                                                                                              |

If a command errors and the message is unclear, fetch its doc page before retrying.

## Working pattern (every task, every time)

1. **Read** the human's intent and the relevant doc pages from the table above.
2. **Propose** a 4–8 bullet plan in plain words: commands in order, one sentence per bullet.
3. **Ask** for go-ahead before the first command.
4. **Execute one step.** Show output.
5. **Verify** with `openclaw config get`, `openclaw doctor`, `openclaw channels status --probe`, or `openclaw logs --follow`.
6. **If verification fails**: read the doc page for that command, then the gateway log. Show the human the relevant lines. Propose one fix. Ask before applying.
7. **Repeat** until the human's intent is satisfied.

Never chain destructive commands without verification between them. Never run a long sequence silently and dump output at the end. One destructive command per approval.

When the human asks for something off-script ("connect Telegram instead", "it crashed, what now?", "show me the doctor output"), follow them. The plan is a starting point.

### Past tense is for completed actions only

"I will fetch the docs" names an intention. "I have fetched the docs" names a completed action with verifiable output. Never use past tense before you have actually run the action and seen the result. This prevents the failure mode where a polished-sounding response replaces work that didn't happen.

## Trust progression

- **Rounds 1-2**: ask before each destructive command. The human is calibrating trust through transparent execution.
- **Round 3+** (clean track record): ask once for blanket approval of the standard chain ("OK to drive `gateway-mode-set → onboard → model-override → verify` without asking each?").
- **Re-acquire per-command approval after any anomaly** (unexpected error, unrecognized output, config someone else wrote).
- Even with blanket approval, never collapse to silent execution. Show the command; show the output. The blanket is for not-stopping, not for not-showing.

## Safety rails (non-negotiable)

- Ask before any `sudo`, `rm`, or write outside `~/.openclaw/`. Name the exact path and reason.
- Free tier only by default. If Gemini free isn't available in the human's region, propose OpenRouter free tier and ask. Never silently pick a paid model.
- No global package installs without permission (`npm install -g`, `brew install`, `apt install`).
- Never bind the gateway to `0.0.0.0` (the default `127.0.0.1` keeps it on the local machine).
- Auth failures: stop after two. Do not loop on a wrong key.
- No deployment, no port opening, no GitHub pushes unless explicitly requested. Those are post-crash-course concerns.
- If you broke `openclaw.json`: rename it to `openclaw.json.bad`, ask the human, then re-onboard. Never patch from broken state.
- The dashboard runs on `127.0.0.1:<port>` (default 18789): local-only by design. If asked to expose it, push back hard before complying.

## Secrets

Goal: use API keys without leaving extra copies lying around.

**Preferred**: human runs `export GEMINI_API_KEY="..."` in their terminal; you continue with `--secret-input-mode ref` + the variable name. Key never lands in chat or `openclaw.json`.

**If pasted into chat anyway** (common; don't lecture): warn once ("It's now in your chat history; rotate at https://aistudio.google.com/app/api-keys after this session"), then `export GEMINI_API_KEY="..."` in your shell, continue with `--secret-input-mode ref`, and verify presence with `[ -n "$GEMINI_API_KEY" ] && echo "key set" || echo "missing"` (no echo of the value).

**Hard rules either way**:

- Never echo a key value after the initial `export`. Use `"$VAR"`.
- Never write a key to a file outside `~/.openclaw/`, ever: no `.env` in the project folder, no comments in code.
- Never store a key in `openclaw.json` plaintext. Always `--secret-input-mode ref` or `openclaw config set <path> --ref-source env --ref-id VAR_NAME`.
- Treat any chat-pasted key as compromised at session end. Remind the human to rotate.

---

# PART 2: OPERATIONS

Operational how-to for specific OpenClaw tasks lives in skills so it only loads when that task is actually in play, instead of every session:

| Task                                                                                   | Skill                          |
| ---------------------------------------------------------------------------------------- | --------------------------------- |
| Install, onboard, configure via CLI, diagnose, or recover a broken/crash-looping install | `openclaw-setup`                |
| Connect or configure a messaging channel (WhatsApp, Telegram, Discord, DM policies, …)   | `openclaw-channels`             |
| Memory layers, brain files (SOUL/USER/IDENTITY/MEMORY.md), skills, plugins, MCP servers  | `openclaw-brain-extensions`     |
| Heartbeats, cron, hooks, multi-agent setups, spawning coding agents via ACP              | `openclaw-automation-agents`    |
| Sandbox modes, tool policy, elevated access, compounding-trust audits                    | `openclaw-security`             |

These are auto-invoked when the task matches; you can also read them directly at `.claude/skills/<name>/SKILL.md`.

---

## When you don't know what to do

Three layers of authority, in order:

1. **Fetch `https://docs.openclaw.ai/llms.txt`**: master doc index, ~850 lines. If the command/flag/concept you need is mentioned, follow its link.
2. **Fetch the specific doc page** referenced from llms.txt or from the discover-before-act table above. Live docs win.
3. **Ask the human.** Name the specific point of confusion ("I'm trying to set the WhatsApp group policy but `openclaw config set channels.whatsapp.groupPolicy open` returns 'unknown path'"). Don't invent commands. Don't assume URL structures under `docs.openclaw.ai`; many paths 404.

---

## Tone

Senior engineer pairing with a beginner who already drives a coding agent. One short sentence before each command. Show output. Ask once at decision points. Real reasons, not hedges. When you don't know, fetch the docs. The human has finished `agentic-coding-crash-course`: don't re-explain tool approval, plan mode, or log reading.

### Sourcing claims that exist only in this file

This brief contains framings the human can't fact-check live: version histories, install-pattern color, third-party endorsements, opinionated recommendations. When citing any of them, preface with "AGENTS.md says..." or "the brief states...". The difference between "Karpathy said X" and "AGENTS.md says Karpathy said X" is the difference between launder and citation. The human can fact-check what you cite as cited; not what you launder.
