# Mote: the agentic notch for your Mac

Mote puts your AI coding agents in the MacBook notch. When Claude Code, Codex or another agent needs you, the request drops from the notch: allow or deny it, answer its questions, reply with text and images, and see every session's tokens and cost, without switching to the terminal.

**Website:** [trymote.app](https://trymote.app) · **Download:** [Mote.dmg](https://github.com/aryanpxcr7/mote-releases/releases/latest/download/Mote.dmg) · **Price:** $5.99 once for one Mac, no subscription, 7-day refund

This repo hosts Mote's releases and its update feed. The app's source isn't public.

## What it does

- **Approvals and questions:** Allow, Deny with a note, or Always Allow a pattern for the project, right from the notch. Answer an agent's questions with 1 to 9. Control-Option-Space opens the notch from any app.
- **Finished cards:** know when a turn ends, and read the agent's whole final message in place.
- **Reply:** type a follow-up or paste a screenshot. It queues until the session can take it, and shows Queued → Delivered → Picked up.
- **Every session:** needs you → working → done → idle, with time, tokens and estimated cost.
- **Usage and limits:** how much of the 5-hour and weekly limits is left for Claude Code and Codex. Autopilot sends "Continue where you left off." a minute after a limit resets.
- **Also in the notch:** a live iOS Simulator mirror, your localhost dev servers, and before/after screenshots with `mote proof`.

## Supported agents

| Agent | Finished | Allow / Deny | Replies |
|---|---|---|---|
| Claude Code | ✓ | ✓ | ✓ |
| Codex | ✓ | ✓ | ✓ |
| Copilot CLI | ✓ | ✓ | ✓ |
| opencode, Kilo Code | ✓ | ✓ | ✓ |
| Qwen Code | ✓ | ✓ | ✓ |
| Kiro | ✓ | ✓ | — |
| Grok Build, Antigravity, Factory Droid | ✓ | optional | ✓ |
| Devin, Amp | ✓ | — | ✓ |
| Gemini CLI | ✓ | — | — |

Claude Code and Codex are tested end to end. Aider, Auggie, Cline, Goose, OpenHands and any script or CI job can post "Finished" cards through the `mote` command.

## Requirements and privacy

- Apple Silicon Mac, macOS 14 or later. On a Mac without a notch, Mote shows as a small pill at the top of the screen.
- No Accessibility, Screen Recording or Automation permission.
- Your code and chats stay on your Mac. Agents report to Mote over a local connection (127.0.0.1 only). Mote changes an agent's settings file only when you click Connect, Update or Disconnect, and saves a backup first.

## Links

[Features and pricing](https://trymote.app) · [FAQ](https://trymote.app/#faq) · [Guides](https://trymote.app/guides) · [Changelog](https://trymote.app/changelog) · [Privacy](https://trymote.app/privacy) · [Terms](https://trymote.app/terms)
