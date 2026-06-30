# design-brief

A [Claude](https://claude.com/claude-code) skill that turns a short product description into a
**concise, research-backed design brief** — one page you hand to Claude Design *before* designing
a single screen.

> Design starts with the user, not the screen. A brief without a researched user is a guess.

## What it does

Give it a one-line product idea and it will:

1. **Clarify the frame** — what's being built, who uses it, and where/when (asks at most three questions, then moves on).
2. **Research the real end user** — grounding claims in findings, not assumptions: their environment and moment of use, how they *feel* then, how they process information, their constraints, and what they use today (including informal workarounds).
3. **Write a one-page brief** — five tight sections, led by an *At a glance* summary.
4. **Go deeper only if asked** — research grounding, competitive analysis, and an evidence map are available on request, not forced into the one-pager.
5. **Output** — clean markdown you can paste straight into Claude Design.

It stops at the brief. It does **not** design, wireframe, or generate UI.

## The one-page brief

| Section | What it covers |
| --- | --- |
| **At a glance** | Why we're building this · who it's for · the core insight · the high-level things to know. Written last, placed first. |
| **The user** | The researched user in one tight paragraph — context, state of mind, how they process information, constraints. |
| **Problem & goals** | The real problem and how you'll know the design worked. |
| **Design direction** | Tone & intent · must-have requirements · anti-patterns. |
| **Scope** | In for v1; out (later). |

Need to defend the decisions or handle real domain complexity? The template's **optional
"go deeper"** sections add a framework, a cognitive-science foundation, competitive context, open
questions, and an evidence map — on request, never forced into the page.

## What's in here

| File | Purpose |
| --- | --- |
| `SKILL.md` | The skill itself — instructions Claude follows to produce a brief. |
| `references/brief-template.md` | The one-page brief structure (plus optional depth). |
| `examples/budgeting-app-brief.md` | A sample one-page brief produced by the skill. |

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

## For students

This skill is a teaching example for designing *with* Claude. The lesson it encodes: good design
output depends on good design input. Before asking an AI to make something look good, you have to
tell it who it's for, what they're feeling when they use it, and how you'll know it worked. The
brief is where that thinking lives — and a good one fits on a page.
