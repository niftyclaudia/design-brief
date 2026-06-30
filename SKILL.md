---
name: design-brief
description: >
  Turns a short product description into a research-backed design brief for handoff to
  Claude Design. Researches the real end user (a user persona) and folds it into the brief.
  Use when the user wants to start a new design, says "write a brief," "design brief,"
  "I want to build [an app/tool/product] for [someone]," or asks who they are designing for
  before building any UI. Do NOT use for visual/UI generation itself — this produces the
  brief that comes before design.
---

# Design Brief

Produce a research-backed design brief from a short product description, with the end
user researched and built in. The brief is the artifact you hand to Claude Design before
designing a single screen.

## Core principle

Design starts with the user, not the screen. Before describing what a product looks like,
this skill establishes who it is for and what their real-world context is. A brief without
a researched user is a guess.

## Input

The user gives a short description of what they are building and, ideally, who it is for.
Examples:
- "Relay — a shift-handoff app for nurses on hospital tablets"
- "A reading tutor for second graders in low-connectivity classrooms"

If the description is missing the user, the setting, or the core job, ask up to THREE
short questions to fill the biggest gaps — then proceed. Do not interrogate.

## Steps

1. **Clarify the frame (only if needed).** Confirm three things: what is being built, who
   uses it, and where/when they use it. Ask at most three questions, then move on.

2. **Research the end user.** Use available research tools to investigate the real user.
   Ground every claim in findings, not assumptions. Cover, at minimum, these dimensions:
   - **Environment & moment of use** — where, when, and on what device they use it; the
     specific moment they reach for it.
   - **Learning science** — how this user actually takes in information and forms habits.
     How are they trained or wired to process things? Do they rely on recognition over
     recall, pattern-matching, scanning? What does the research on this population's
     learning say? (A nurse scans under time pressure; a second-grader learns differently
     from an adult — design accordingly.)
   - **State of mind** — the user's psychological and emotional condition at the moment of
     use. Fatigue, stress, attention scarcity, emotional load. This is distinct from
     cognitive load: it is how they FEEL, not just how much they can process. Design for
     the tired, distracted, end-of-shift version of the user, not the rested ideal.
   - **Cognitive load & accessibility** — processing demands and accessibility needs
     (contrast, hit targets, readability, error tolerance).
   - **Competitive landscape** — what already exists for this user. What do those tools or
     workarounds get right, what do they get wrong, and where is the gap this product fills?
     Include informal workarounds (e.g. paper, sticky notes), not just named products.

   Distinguish the **user** (who uses it) from the **buyer** (who pays for it) when they
   differ, but write the brief around the user, since the user is who the design serves.

3. **Write the brief.** Fill out every section in references/brief-template.md in order.
   Keep each section tight — this is a working document, not an essay.

4. **Build the persona in.** The user persona is not a separate deliverable; it lives in
   the Target User section of the brief, informed by the research from step 2.

5. **Output.** Return the completed brief as clean markdown the user can paste directly
   into Claude Design. End with a one-line note on anything still unverified or assumed.

## The brief must contain

Baseline (every brief): brand overview, project scope, goals, target user (with research),
deliverables. The three that take a brief from fine to great: tone & intent, anti-patterns
(what to avoid), success criteria. See references/brief-template.md for the full structure.

## Boundaries

- Do NOT design, wireframe, or generate UI. Stop at the brief.
- Do NOT invent statistics or sources. If research is thin, say so plainly.
- Do NOT pad. A great brief is short and specific.
- Keep the user at the center even when a separate buyer exists.
