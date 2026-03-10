# Alloy Portfolio EOS

This repo contains Alloy Portfolio EOS, providing portfolio co-founders with a set of skills to serve as a foundational operating system to manage their business.

---

## What is Included

A curated collection of Claude Code skills designed specifically for portfolio company co-founders. Each skill is a ready-to-use, context-aware prompt that plugs directly into Claude Code, giving founders instant access to structured workflows for the most common operating challenges they face.

---

## Quick Start

1. **Clone this repo**
   ```bash
   git clone https://github.com/lokellum/portfolio-os.git
   cd portfolio-os
   ```

2. **Copy skills into your Claude settings directory**
   ```bash
   cp -r skills/ ~/.claude/skills/
   ```

3. **Open Claude Code in your project directory**
   ```bash
   claude
   ```

4. **Invoke any skill using its slash command**
   ```
   /skill-name
   ```

---

## Skills List

> Skills will be added here as they are developed.

| Skill | Command | Description |
|-------|---------|-------------|
| _(coming soon)_ | | |

---

## How It Works

Each skill is a markdown file stored in the `skills/` directory. When Claude Code is launched in a project, it loads all available skills and makes them accessible via slash commands. Skills are written to understand business context, ask the right clarifying questions, and produce structured, actionable outputs — so founders spend less time formatting and more time executing.

Skills can be used independently or chained together as part of a broader operating workflow.

---

## Security

- No sensitive data is stored in this repository. Skills are prompt templates only.
- Do not commit API keys, credentials, or proprietary business data to this repo.
- Skills run locally via Claude Code — no data is sent to external servers beyond standard Claude API calls.
- Review each skill before use to ensure it aligns with your company's data handling policies.

---

## Requirements

- **[Claude Code](https://claude.ai/code)** — Anthropic's official CLI for Claude. Required to run all skills.
- **[Git](https://git-scm.com/)** — Required to clone this repository and manage skill updates.
