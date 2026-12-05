<div align="center">

# Apixo Code

**The uncensored AI coding agent for your terminal.**

Uncensored & abliterated models, plus Claude, GPT, DeepSeek, GLM, Kimi and Gemini: 50+ models in one agent.
Install in one line, log in with your browser, pay only for the tokens you use.

[Website](https://apixoai.online/apixo-code?src=gh-code) · [Models & prices](https://apixoai.online/pricing?src=gh-code) · [Uncensored models](https://apixoai.online/uncensored-llm-api?src=gh-code) · [Telegram bot](https://t.me/Apixo_bot)

<img src="assets/models.png" alt="Apixo Code: pick an abliterated model" width="800">

</div>

---

## Install

**macOS & Linux**
```sh
curl -fsSL https://apixoai.online/cli/install.sh | sh
```

**Windows (PowerShell)**
```powershell
irm https://apixoai.online/cli/install.ps1 | iex
```

Then run `apixo-code` in your project folder. Your browser opens: click **Allow**, done. No JSON files, no keys to paste.
New accounts get trial credit.

> ⚠️ Official install only from **apixoai.online**. Every update is signed and checked before it installs. Don't run "Apixo Code" builds from any other site or repo.

---

## Uncensored & abliterated models, ready to code

No refusals, no lectures, no "I can't help with that" in the middle of your task. Good for security research, red-team labs, reverse engineering, CTFs, creative writing and anything a normal model stops on.

| Model | Type | Price per 1M tokens (in / out) |
|---|---|---|
| GLM-5.3 Flash Uncensored | uncensored | $0.10 / $0.10 |
| DeepSeek V4.1 Flash Abliterated | abliterated | $0.30 / $0.30 |
| GLM-5.3 Flash Abliterated | abliterated | $0.34 / $0.34 |
| GLM-5.3 Uncensored | uncensored | $0.35 / $0.35 |
| Kimi K3 Uncensored | uncensored | $0.45 / $0.45 |
| Kimi K3 Abliterated | abliterated | $0.45 / $0.45 |
| GLM-5.3 Abliterated | abliterated | $1.40 / $1.40 |

Plus Claude, GPT, Gemini, DeepSeek, GLM, Kimi, Grok and more. Live list and prices: [apixoai.online/pricing](https://apixoai.online/pricing?src=gh-code). Switch model any time with `/models`.

---

## Why Apixo Code

Coding agents break in the same ways: answers cut in the middle, context overflows, long tasks die when the terminal closes, the agent forgets your project every session, bills surprise you. Apixo Code fixes these out of the box.

| Problem | What Apixo Code does |
|---|---|
| Answer stops in the middle (output limit, empty reply, provider hiccup) | **Auto-continue**: picks up where it stopped, by itself. A broken stream is **not charged**. |
| Context gets too long, the model slows down or fails | **Smart compact**: summarizes the conversation before it overflows. **Free**, on a cheap fast model. |
| The agent forgets your project every new session | **Auto-memory**: keeps short notes per project on your computer and reuses them. Passwords and keys are removed first. **Free**. |
| You close the terminal or SSH drops, the task dies | **Keeps working in the background** and tells you next time: "Finished while you were away". |
| A model is down and you find out after 2 minutes | **Live model status**: 🟢 / 🟡 / 🔴 next to every model, updated in real time. |
| You don't know what a task cost | **Receipt** after every answer (requests, cost, cache savings) + **budget per task** (`apixo-code budget 0.50`). |
| Long task, you walk away | **Phone ping** on Telegram when the task is done or needs you (`apixo-code notify on`). |
| Balance runs out mid-task | **Live balance** in the status bar, **low-balance warning**, and nothing is sent when it's empty. |
| Setup problems | `apixo-code doctor` checks everything in seconds, `doctor --support` sends the report to our team. |
| Old version | **Auto-update** (signed). Turn off with `apixo-code autoupdate off`. |

Everything else you expect from a real coding agent: reads your project, edits files with clear diffs, runs commands and tests, plans before it builds.

---

## Commands

| Command | What it does |
|---|---|
| `apixo-code` | start in the current folder (logs in on first run) |
| `apixo-code login --key sk-apixo-…` | log in with a key (servers without a browser) |
| `apixo-code whoami` | account, balance and number of models |
| `apixo-code run "fix the failing test"` | one-shot task, no UI (scripts, CI) |
| `apixo-code doctor` | check install, login, balance and connection |
| `apixo-code budget 0.50` | max cost per task (`off` to remove) |
| `apixo-code notify on` | Telegram ping when a long task finishes |
| `apixo-code upgrade` | update now (`--rollback` to go back) |
| `apixo-code logout` | remove the saved key from this computer |

---

## Pricing

No subscription. Top up with crypto, pay per token. Smart compact and auto-memory are free.
Works on Windows, macOS (Apple Silicon & Intel) and Linux, including servers over SSH.

**Use the same key anywhere**: Claude Code, OpenCode, Cline, Cursor, Continue or your own code. OpenAI- and Anthropic-compatible API. Guides: [apixoai.online/docs](https://apixoai.online/docs?src=gh-code).

---

## Acceptable use

Uncensored doesn't mean anything goes. No attacks on systems you don't own or aren't authorized to test, no stealing accounts, credentials or crypto wallets, no malware for real victims. Accounts doing this are closed. Full terms: [apixoai.online/terms](https://apixoai.online/terms?src=gh-code).

## Support

[Telegram bot](https://t.me/Apixo_bot) · [Contact](https://apixoai.online/contact?src=gh-code) · or run `apixo-code doctor --support "your message"`.

Apixo Code is based on the open-source [OpenCode](https://github.com/anomalyco/opencode) project (MIT). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
