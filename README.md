# Product Poster

> One product photo in, one premium 4:5 poster ad out. Product unchanged, palette from the product, ~10 words on poster.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-blue.svg)](#install)
[![Stars](https://img.shields.io/github/stars/huzicuvas/product-poster?style=social)](https://github.com/huzicuvas/product-poster/stargazers)

![Product Poster](docs/hero.png)

## Why this exists

AI poster tools redesign your product and garble your headline. This skill locks the product, budgets the text, and checks the result before delivery.

## What it does

- Master prompt that preserves product shape, colours, logo and proportions
- Palette drawn from the product, never default purple/blue gradients
- Text budget ~10 words: headline + spec chips + one CTA line
- Read-back check: product preserved, spelling exact, nothing invented

## Install

### Muse / Muse

```bash
git clone https://github.com/huzicuvas/product-poster.git
cp -r product-poster ~/.muse/skills/product-poster
```

Or copy this folder into your project's `.muse/skills/` directory.

### Any agent that reads SKILL.md

Copy `SKILL.md` (and `examples/`, `templates/`, `scripts/` if present) into your agent's skills folder, then restart / reload skills.

## Use

Say: **"make a poster for this product"**

## Examples

See [`examples/`](examples/) for fictional, copy-ready examples.

## Requirements

- An AI agent that can read `SKILL.md`
- One clear product photo (front view, good light)
- An image-generation/editing tool the agent can call
- Your exact headline/price text — spelling is checked, never invented

## Install — step by step

1. Clone this repo: `git clone https://github.com/huzicuvas/product-poster.git`
2. Copy the folder into your agent's skills directory (for Muse: `cp -r product-poster ~/.muse/skills/product-poster`), or into your project's `.muse/skills/`.
3. Restart the agent / reload skills so it picks up `SKILL.md`.
4. Test it with one of the trigger phrases below. If the agent answers without following the skill's structure, the folder is in the wrong place — check the path in step 2.

## Before / after

**Before:** AI poster tool redesigns the bottle, garbles the headline, adds a purple gradient and fake claims.

**After:** Same product, unchanged shape/logo/colours, palette pulled from the product, ~10 words total: headline + spec chips + one CTA, with a read-back spelling check before delivery.

## Trigger usage

Say any of these to your agent:

- "make a poster for this product"
- "turn this photo into a poster ad"
- "premium poster, keep the product exact"


## Star this repo

If this saved you one bad output, a star helps other builders find it. ⭐

## License

MIT — see [LICENSE](LICENSE).

## Use with any AI

This skill is AI-agnostic. The same instructions work in Muse, ChatGPT, Gemini, Cursor, Windsurf, Copilot, or any chat AI — pick your route:

### Claude Code / Claude.ai
Copy this folder into your skills directory (Claude Code: `~/.claude/skills/product-poster/`), or upload `SKILL.md` as a Claude.ai Skill / project knowledge. Trigger it by name: “product-poster”.

### ChatGPT (Custom GPT / Instructions)
Create a Custom GPT (or paste into Custom Instructions) and paste the full contents of [`PROMPT.md`](PROMPT.md) as its instructions. No code needed.

### Gemini (Gems)
Create a Gem and paste the full contents of [`PROMPT.md`](PROMPT.md) as the Gem's instructions.

### Cursor / Windsurf
Add `PROMPT.md` as a rule: Cursor → `.cursor/rules/product-poster.mdc`; Windsurf → `.windsurf/rules/product-poster.md`. Or reference it with `@PROMPT.md` in chat.

### Muse
Paste `PROMPT.md` into `.github/muse-instructions.md`, or attach it in Copilot Chat.

### Any other AI (generic system prompt)
Paste the full contents of [`PROMPT.md`](PROMPT.md) as the system prompt / first message, then give your request. Works with any model that follows instructions.

> `SKILL.md` is the canonical version (standard skill frontmatter). `PROMPT.md` is the same behaviour as a copy-paste prompt with no platform-specific wording.
