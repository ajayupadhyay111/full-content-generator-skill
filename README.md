# Full Content Generator

AI coding agent skill that generates **complete Instagram Reel + Post content blueprints** — scene-by-scene scripts, Gemini prompts, voiceover, captions, hashtags, CTA strategy, and static post versions — all from a single command.

Stop guessing what to post. Stop making reels that don't perform. This skill handles the entire workflow: **topic selection → script writing → visual planning → posting strategy** with every content best practice baked in.

## The Problem

You want to make Instagram Reels. You spend hours planning. You shoot something random. **It gets 200 views.**

Why? Because:
- You picked a topic that doesn't resonate with your audience
- Your hook doesn't stop the scroll (no pattern interrupt)
- There's no visual plan — you're winging it on camera
- No CTA strategy — viewers watch but never DM or follow
- No posting strategy — you post at random times and hope for the best

Making great reels is not luck. **Reels that perform are engineered to perform.**

## What You Get

| Without This Skill | With This Skill |
|-------------------|----------------|
| Think of random topics daily | Day-based content calendar auto-picks categories |
| Write scripts in your head | Scene-by-scene storyboard with exact timestamps |
| No visual planning | Gemini AI prompts ready for every visual |
| Inconsistent voiceover | Full Hinglish script with pauses, emphasis, tone marks |
| Generic "follow karo" CTA | Multi-channel CTA strategy (reel + caption + story + DM trigger) |
| Reel only, no repurposing | Static post carousel version included |
| Post and pray | Posting time, story sequence, engagement plan included |
| Hours of planning per reel | One command generates everything in minutes |

### Who Is This For?

- **Web developers** building personal brand on Instagram
- **Freelancers & agencies** who create content for lead generation
- **Tech creators** who want educational + professional content
- **Indian creators** who create Hinglish content for business audiences
- **Anyone** who makes reels and wants a systematic, high-quality workflow

## Installation

```bash
# Install the skill
npx skills add https://github.com/ajayupadhyay111/full-content-generator-skill

# Install only the reel generator
npx skills add https://github.com/ajayupadhyay111/full-content-generator-skill --skill reel
```

Works with **Claude Code**, **Cursor**, **Gemini CLI**, and other AI coding agents.

## Skills Included

| Skill | Command | Purpose |
|-------|---------|---------|
| `reel` | `/reel [topic] [duration]` | Generate a complete Instagram Reel + Post blueprint |

## Usage

### Auto-generate based on today's category

```bash
> /reel
# Monday = Client Pain Point, Tuesday = Before/After, etc.
# Claude picks the best trending topic for today's category
```

### Specific topic + duration

```bash
> /reel slow website problem 30s
> /reel ecommerce myth 60s
> /reel SaaS landing page 2min
```

### Quick short reel

```bash
> /reel website loading speed 12s
```

## What `/reel` Generates

1. **Content Idea** — title, category, core message, virality factor
2. **3 Hook Options** — spoken words, text overlay, visual, psychology breakdown
3. **Scene-by-Scene Script** — exact timestamps, camera angles, expressions, transitions
4. **Gemini AI Prompts** — image + video prompts for every visual scene
5. **Voiceover Script** — full Hinglish script with pauses, emphasis, tone marks
6. **Caption + 30 Hashtags** — 3-tier hashtag strategy (high/medium/niche volume)
7. **CTA Strategy** — in-reel, caption, story, comment trigger, bio link
8. **Static Post Version** — carousel slides with Gemini prompts for each
9. **Posting Strategy** — best time (IST), story sequence, engagement plan, cross-platform

## Content Category System

| Day | Category | Angle |
|-----|----------|-------|
| Monday | Client Pain Point | Real frustrations businesses face |
| Tuesday | Before/After Transformation | Dramatic website redesign |
| Wednesday | Myth Buster | Common web development myths |
| Thursday | Behind The Scenes | Development process & tools |
| Friday | Quick Tips (3-5 tips) | Actionable tips for businesses |
| Saturday | Mini Case Study | Results-driven story |
| Sunday | Trending Hook + Education | Trending format + educational value |

## Duration Frameworks

| Duration | Best For | Structure |
|----------|----------|-----------|
| **12-15s** | Quick punch, trending hooks | Hook → Problem → Solution → CTA |
| **30s** | Standard educational content | Hook → Problem → Agitate → Solution → CTA |
| **60s** | Detailed walkthroughs | Hook → Story → Problem → Solution → Proof → CTA |
| **2min** | Deep dive authority content | Hook → Context → Deep-dive → Walkthrough → Demo → Recap + CTA |

## Output Format

Every blueprint is saved as a **self-contained HTML file** at `./output/reel-{topic-slug}-{date}.html` with:
- Dark theme with color-coded sections
- Phone frame mockups for each scene (9:16)
- Copy buttons for Gemini prompts
- Visual scene timeline
- Collapsible/expandable panels
- Responsive + print-friendly
- Zero external dependencies

## File Structure

```
full-content-generator-skill/
├── README.md
├── skills/
│   └── reel/
│       └── SKILL.md          ← /reel command
└── examples/
    └── sample-output.md      ← Example of generated output
```

## Creator Profile

This skill is configured for:
- **Niche**: Web Development (e-commerce, local business, SaaS)
- **Language**: Hinglish (Hindi conversational + English tech terms)
- **Audience**: Indian business owners, startup founders, entrepreneurs
- **Goal**: Build authority + generate leads/clients

## Contributing

Found a way to improve the prompts? PRs welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT
