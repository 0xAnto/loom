# Loom: AI Skill Framework

Loom is an AI skill framework implementing **Adaptive Skill Activation** and **Subagent Delegation**. Compatible with any coding agent that supports specialized instruction sets (Gemini CLI, Claude Code, Codex, etc.).

## Features

- **Adaptive Activation:** Automatically detects user intent and activates relevant skills without bloating the initial context.
- **Subagent Delegation:** Isolates specialized work (like coding or architecture) into subagent sessions with focused instruction sets.
- **Skill Format:** Uses a `SKILL.md` format (Markdown + YAML frontmatter) compatible across platforms.

## Directory Structure

Each folder at the root is a skill containing a `SKILL.md` file.

## Installation

### Claude Code

```bash
git clone https://github.com/0xAnto/loom.git ~/.claude/skills/loom
```

Skills are available immediately as `/loom:orchestrator`, `/loom:brainstorming`, `/loom:coder`, etc.

To update:
```bash
cd ~/.claude/skills/loom && git pull
```

### Gemini CLI

Install individual skills:
```bash
gemini skills install https://github.com/0xAnto/loom/brainstorming
```

### Codex / Other Agents

Copy the contents of any skill's `SKILL.md` into your agent's custom instructions or system prompt.

## Creating Skills

To add a new skill, create a directory at the root with a `SKILL.md` file:

```markdown
---
name: my-skill
description: When to use this skill
triggers:
  patterns: ["regex pattern"]
  goals: ["semantic-goal"]
---
# Instructions
...
```
