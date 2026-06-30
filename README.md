# design-brief

A [Claude](https://claude.com/claude-code) skill that turns a short product description into a **research-backed design brief** — the artifact you hand to Claude Design *before* designing a single screen.

> Design starts with the user, not the screen. A brief without a researched user is a guess.

## What it does

Give it a one-line product idea and it will:

1. **Clarify the frame** — what's being built, who uses it, and where/when (asks at most three questions, then moves on).
2. **Research the real end user** — grounding every claim in findings, not assumptions, across:
   - **Environment & moment of use** — device, setting, and the exact moment they reach for it
   - **Learning science** — how this user actually takes in information and forms habits
   - **State of mind** — how they *feel* at the moment of use (fatigue, stress, attention scarcity)
   - **Cognitive load & accessibility** — processing limits and accessibility needs
   - **Competitive landscape** — what already exists, including informal workarounds
3. **Write the brief** — filling out a tight, specific template.
4. **Build the persona in** — the user persona lives inside the brief, not as a separate doc.
5. **Output** — clean markdown you can paste straight into Claude Design.

It stops at the brief. It does **not** design, wireframe, or generate UI.

## What's in here

| File | Purpose |
| --- | --- |
| `SKILL.md` | The skill itself — instructions Claude follows to produce a brief. |
| `references/brief-template.md` | The 8-section brief structure the skill fills out. |

## Installing the skill

Drop this folder into your Claude Code skills directory so the skill is discoverable:

```bash
# Personal skills (available in every project)
mkdir -p ~/.claude/skills
cp -r design-brief ~/.claude/skills/design-brief

# — or — project-local skills (only this repo)
mkdir -p .claude/skills
cp -r design-brief .claude/skills/design-brief
```

Then in Claude Code, just describe what you want to build:

> "I want to build a shift-handoff app for nurses on hospital tablets — write me a design brief."

Claude will pick up the `design-brief` skill automatically.

## The brief structure

Every brief covers a baseline — brand overview, scope, goals, **researched** target user, and deliverables. The three sections that take a brief from fine to great:

- **Tone & intent** — how it should feel
- **Anti-patterns** — what to avoid, both generic and specific to *this* user
- **Success criteria** — concrete, observable, tied to the user's real task

See [`references/brief-template.md`](references/brief-template.md) for the full template.

## For students

This skill is a teaching example for designing *with* Claude. The lesson it encodes: good design output depends on good design input. Before asking an AI to make something look good, you have to tell it who it's for, what they're feeling when they use it, and how you'll know it worked. The brief is where that thinking lives.
