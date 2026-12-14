# AI Model Router Token Saver

Picks the right model and effort for every message and suggests the best skills and tools, to save tokens.

![license](https://img.shields.io/badge/license-MIT-green) ![language](https://img.shields.io/badge/language-AR-orange) ![format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-blue) ![secrets](https://img.shields.io/badge/secrets-gitleaks%20scanned-brightgreen)

> Model names in this skill are Claude's (Haiku / Sonnet / Opus). With another provider, map them to that provider's small / medium / large models.

## What this is

An **Agent Skill**: a `SKILL.md` file with instructions, plus helper files (`references/`, `scripts/`, `assets/`). It follows the open [Agent Skills](https://agentskills.io) format, so it works with any AI agent or LLM, not one vendor. The agent loads it only when your request matches. The skill's instructions are written in Arabic; the agent answers in your language.

## Features

- Adds one line at the top of each reply naming the model and effort level the current message really needs, so simple questions stop burning expensive tokens.
- For real tasks, adds a second line with the best skills, tools and connectors to use, and what is missing.
- Raw mode (`raw`, `بدون سكلز`) answers with no skills loaded, to test the bare model.
- Notes when a skill confuses the work, so you can fix or remove it.

## Example prompts

Just ask in plain language, in any language. For example:

> What's the capital of Canada?  → suggests the smallest, fastest model

> Refactor this 2,000-line module and add tests  → suggests a strong model, high effort, plus the testing tools to use

> raw: write me a haiku about autumn  → answers with no skills loaded

## What you get

A short routing line (and a tools line for tasks) before every answer.

## Install

**Any coding agent** (Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf and more), one command:

```bash
npx skills add ahmadabushaar/ai-model-router-token-saver-Skill
```

**Manually:** clone this repo into your agent's skills folder, for example:

```bash
git clone https://github.com/ahmadabushaar/ai-model-router-token-saver-Skill.git ~/.claude/skills/model-router   # Claude Code
git clone https://github.com/ahmadabushaar/ai-model-router-token-saver-Skill.git .agents/skills/model-router     # Codex and other agents (project folder)
```

**Claude.ai / Claude Desktop:** download this repo as ZIP and upload it under *Settings → Capabilities → Skills*.

**Any chat LLM** (ChatGPT, Gemini, Mistral, local models): paste `SKILL.md` into the system prompt or custom instructions, and attach the files from `references/` when the instructions point to them.

## Works well with

- [agent-skill-update-manager-Skill](https://github.com/ahmadabushaar/agent-skill-update-manager-Skill)

## License

MIT.

<div dir="rtl">

## بالعربي

بتختارلك الموديل ومستوى التفكير المناسب لكل رسالة لتوفّر توكنز، وبتقترح أحسن سكلز وأدوات لكل مهمة.

هاي سكل (Agent Skill) بتشتغل مع أي وكيل ذكاء اصطناعي أو أي LLM، مو بس Claude. ركّبها بأمر واحد: `npx skills add ahmadabushaar/ai-model-router-token-saver-Skill`، أو انسخ محتوى `SKILL.md` كتعليمات للموديل اللي بتستعملو.

</div>

---

Made by [@ahmadabushaar](https://github.com/ahmadabushaar). More skills: see my profile.
