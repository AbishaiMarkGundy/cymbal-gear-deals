# Cymbal gear deals for AI assistants

Ask your AI assistant where to find the best deal on a guitar, bass, amp, pedal, drum kit, snare, cymbal,
drumsticks, digital piano or DJ gear, and it answers with live new and used prices (shipping included) and
deals from [cymbal.com](https://cymbal.com).

Read-only. No sign-in, no account, nothing about you is sent beyond the search itself.

## Install

| Where | How |
| --- | --- |
| **Claude Code** | `/plugin marketplace add AbishaiMarkGundy/cymbal-gear-deals` then `/plugin install cymbal-gear-deals@cymbal` |
| **Claude (web, desktop, mobile)** | Settings → Connectors → Add custom connector → `https://cymbal.com/api/mcp/claude`. To add the skill too: Settings → Capabilities → Skills → upload [cymbal-gear-deals.zip](https://cymbal.com/skills/cymbal-gear-deals.zip) |
| **ChatGPT** | Settings → Apps → Developer mode → create an app with `https://cymbal.com/api/mcp/chatgpt` |
| **Gemini CLI** | `gemini extensions install https://github.com/AbishaiMarkGundy/cymbal-gear-deals` |
| **Codex and other Agent Plugins hosts** | install this repo as a plugin (`plugin.json` + `mcp.json` + `skills/`) |
| **Any MCP client** | Streamable HTTP at `https://cymbal.com/api/mcp` |

## What's inside

- `skills/cymbal-gear-deals/SKILL.md`: how to use Cymbal well (shared by every platform).
- `plugin.json` + `mcp.json`: portable Agent Plugins package (ChatGPT, Codex and other hosts).
- `.claude-plugin/` + `.mcp.json`: Claude Code plugin and marketplace.
- `gemini-extension.json` + `GEMINI.md`: Gemini CLI extension.

## Try it

- "Find me the best deal on a used Fender Stratocaster under $800."
- "Is $450 a good price for a Boss RC-505 loop station?"
- "Compare the Yamaha P-145 and Roland FP-30X."
- "What are the best drum deals right now?"

Cymbal earns a commission on purchases made through its links, at no extra cost to you.
[Disclosure](https://cymbal.com/disclosure) · [Privacy](https://cymbal.com/privacy) · [Terms](https://cymbal.com/terms)

This repository is generated from the Cymbal site's source; open an issue for problems or ideas.
