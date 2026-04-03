# Full Content Generator — Claude Code Instructions

This repository contains 1 skill for generating Instagram Reel + Post content blueprints.

## Skills

- `/reel [topic] [duration]` — Generate a complete Instagram Reel + Post content blueprint

## Usage

```
/reel                          → Auto-generate based on day's category
/reel slow website problem 30s → Specific topic + duration
/reel ecommerce myth 60s       → Category + duration
/reel SaaS landing page 2min   → Deep dive content
```

## Skill Locations

- `skills/reel/SKILL.md` — Reel content generator skill
- `examples/sample-output.md` — Example of generated output

## Validation

Run `bash validate-skills.sh` to verify all skills pass the Agent Skills specification checks.
