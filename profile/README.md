# Akkord

**Local-first agent control plane on top of your terminal.**

Akkord treats orchestrators and workers as first-class objects, giving developers the tooling to run and manage multiple coding agents in parallel across Claude Code, Codex, Antigravity, Cursor, Grok, Hermes, and OMP.

Your source code, git history, terminals, and vault secrets stay 100% local on `127.0.0.1`. Bring your own CLI subscriptions and API keys with zero token markups.

[Website](https://akkord.run) · [Quickstart](https://akkord.run/docs/quickstart) · [Docs](https://akkord.run/docs) · [Blog](https://akkord.run/blog) · [Pricing](https://akkord.run/pricing) · [Discord](https://discord.gg/XGk4XzAgud) · [X (@akkordrun)](https://x.com/akkordrun)

## What Akkord Does

- **Isolated git worktrees per worker:** Every spawned worker gets its own branch and index so parallel agents never hit `.git/index.lock` or touch `main` before you approve.
- **Sits above your terminal:** Works with `tmux`, Herdr, Rex, Ghostty, WezTerm, Kitty, Zellij, iTerm2, and Terminal.app.
- **Durable local runtime + 29 MCP tools:** Closed-loop check-ins, structured commit SHA handoffs, CI/PR watches, cross-model reviews, and mid-run model swaps with zero lost state.
- **Needs You inbox (Desktop, Web, E2EE Mobile):** Routine progress stays quiet while genuine blockers, merge approvals, and temporary vault secret leases surface cleanly.

## Plans

- **Free Local (`$0` forever):** Unlimited parallel agents and Agent Profiles, up to 2 enrolled repos and 2 active local schedules, local vaults, and 1 connected device on `app.akkord.run`.
- **Pro (`$9/mo` or `$84/yr`):** Unlimited repos, schedules, and pairs, Hosted E2EE Mobile Web PWA + Blind Relay, up to 5 connected devices, and Cloud Conductor + Semantic Needs You Judge (BYOK, zero token markups).

Full details at [akkord.run/pricing](https://akkord.run/pricing).
