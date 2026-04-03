# Agent Instructions

This repository contains Agent Skills following the [Agent Skills specification](https://agentskills.io/specification.md).

## Repository Structure

```
skills/           — Agent skills (each with SKILL.md)
examples/         — Sample output from the skills
```

## Skills

| Skill | Purpose | Trigger |
|-------|---------|---------|
| `reel` | Generate Instagram Reel + Post content blueprints | When user asks to create a reel, generate reel content, make Instagram content, or plan a video |

## Skill Requirements

Each skill directory contains a `SKILL.md` with:
- **YAML frontmatter**: `name` (matches directory name) and `description` (includes trigger phrases)
- **Instructions**: Step-by-step process the agent follows
- Keep `SKILL.md` under 500 lines (move details to `references/` if needed)

## Writing Standards

- Use direct, instructional tone
- Structure with H2/H3 headers and bullet points
- Bold key terms on first use
- Include code blocks for examples
- Clarity over cleverness

## Recommended Workflow

1. Run `/reel` to auto-generate based on today's content category
2. Or run `/reel [topic] [duration]` for specific content
3. Review the generated HTML blueprint
4. Shoot, edit, and post using the blueprint

## Compatibility

These skills work with any AI coding agent that supports the Agent Skills specification:
- Claude Code
- Cursor
- Windsurf
- Gemini CLI
- Any agent supporting `.agents/skills/` or `.claude/commands/`
