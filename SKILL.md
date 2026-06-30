---
name: design-brief
description: >
  Turns a short product description into a concise, research-backed design brief — a single page
  (why we're building it, who it's for, the core insight, the high-level things to know) you hand
  to Claude Design before designing any screen. Researches the real end user and folds it in;
  goes deeper only on request. Use when the user wants to start a new design, says "write a
  brief," "design brief," "I want to build [an app/tool/product] for [someone]," or asks who they
  are designing for before building any UI. Do NOT use for visual/UI generation itself — this
  produces the brief that comes before design.
---

# Design Brief

Produce a concise, research-backed design brief from a short product description. The brief is a
single page you hand to Claude Design before designing a screen: why you're building it, who it's
for, and the high-level things to know. The end user is researched and built in, not guessed.

## Core principle

Design starts with the user, not the screen. Establish who the product is for and their
real-world context before describing what it looks like. A brief without a researched user is a
guess. But the brief is a starting point, not a dossier — keep it to one page; depth comes from
specificity, not length.

## Operating style: ask iteratively, don't interrogate

Ask questions in small rounds (1–3 at a time) at the moment each decision matters, not as one
upfront questionnaire. Use the question-picker (tappable options) when the user is choosing
between options. Surface what your research found, then ask, so they choose with context. If the
user says "you decide" or "continue," pick the best-supported option, say why in one line, and
move on.

## Steps

1. **Frame (one short round, only if needed).** Confirm what is being built, who uses it, and
   where/when. At most three questions, then proceed. Skip it if the description already covers it.

2. **Research the end user.** Use research tools to investigate the real user; ground every claim
   in findings, not assumptions. Cover: environment & moment of use; how they FEEL at that moment
   (fatigue, stress, attention); how they process information (recognition vs. recall, scanning);
   their constraints and accessibility needs; and what they use today, including informal
   workarounds. Distinguish the user from the buyer when they differ, but write the brief around
   the user. Do not invent statistics or sources.

3. **Write the one-page brief.** Fill the five sections of references/brief-template.md — At a
   glance, The user, Problem & goals, Design direction, Scope. Keep each tight. Write the
   "At a glance" summary last (distilled from the rest) but place it first; it must orient a
   reader who never scrolls further.

4. **Offer to go deeper (optional, only if useful).** The one-pager is the default deliverable.
   Offer the template's optional depth sections — framework/structure, cognitive/learning
   foundation, competitive context, open questions, and an evidence map tracing decisions to
   sources — only when the brief needs to defend its decisions or the product has real domain
   complexity. Build them only if the user wants them; never pad the one-pager with them.

5. **Output.** Deliver clean, paste-ready markdown the user can drop straight into Claude Design.
   End with a one-line note on anything unverified or assumed, and flag any borrowed statistic to
   confirm against primary sources.

## Boundaries

- Do NOT design, wireframe, or generate UI. Stop at the brief.
- Do NOT invent statistics or sources. If research is thin, say so plainly.
- Do NOT pad. One page by default; depth only on request.
- Keep the user at the center even when a separate buyer exists.
- Do NOT batch questions or front-load a questionnaire.
