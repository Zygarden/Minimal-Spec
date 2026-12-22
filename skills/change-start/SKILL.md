---
name: change-start
description: >
  Use whenever the user wants to plan, spec, shape or stub a feature or behavior change, even without
  saying "change": "let's spec this", "I want an app that...", "make a stub for X", "we need Y later",
  "what should happen when..." (for new behavior), "let's brainstorm X". Also to pick up a stub in changes/ or continue a change
  that is missing its behavior or tasks. Use before any code for new behavior.
---

# Starting or continuing a change

A change lives in `changes/<name>/` (kebab-case). Templates are in `templates/` next to this skill.

| File | Holds |
|---|---|
| `brief.md` | What and why: summary, source material, dependencies, open questions. A stub is only this file. |
| `behavior.md` | What the system does once the change is done. The only file the reviewer must read. |
| `flow.md` | Flowcharts of that behavior, only when there is a real flow. |
| `decisions.md` | Dated decisions with the rejected alternatives. |
| `tasks.md` | The code work, as a checklist. |

Order: brief, then behavior and decisions together, then tasks. A change with no observable behavior has no `behavior.md`: archive skips the merge.

Specs live in `specs/<feature>/`, one folder per feature: `spec.md` holds the current behavior, `decisions.md` the decisions behind it, and `flow.md` its flowcharts, if any. `specs/map.md` shows which features rely on terms from each other. If the project has no `specs/` yet, the first archive creates it.

## 1. Brief

Short summary, source material (links, facts read from them, the user's own words), dependencies, open questions. Name the ticket if there is one.

A stub holds facts and what the user said, nothing invented: no behavior, no decisions, no guessed questions. The brief describes now. Never add "was X, now Y" or other history notes to a brief, decision or spec; the `Supersedes:` and `Superseded by:` lines of a decision are the only exception.

## 2. Behavior and decisions

Write no behavior, decisions or tasks file until step 2.5.

1. **Explore**: read `references/behavior.md` first, then the brief. Work out which `specs/` features it touches, confirm the list with the user and wait for the answer. Read their `spec.md`, `decisions.md`, `flow.md` (if there is one) and the code. Say so if a feature is new. Read the terms their specs link to. If the change alters a term, find the specs that link to it and tell the user which features it affects. If a feature holds flows that can change without reading each other, propose splitting it first with `spec-split`, and wait for the answer: a split lands on its own, before this change.
2. **Brainstorm** when the user asks for it, doesn't have the change clear yet, or needs more sources: think along, find sources (hand broad searches to a sub-agent if your agent supports them), offer ideas and options, and follow where the user steers. No question rounds. Add the sources and the user's own words to the brief's source material. Once the picture is clear, check in one message that the user agrees the brainstorm is done, and give round 1 of Ask in that same message.
3. **Ask** in rounds of at most 3 questions. If more than one overall approach is plausible, round 1 proposes 2-3 approaches with trade-offs and a recommendation; detail questions hang off the chosen one. Number the questions, give concrete options with your recommendation first, worded so "yes" accepts it. Each question stands on its own: at most one line on why it matters, no unexplained terms, and a short example with real values only if the choice is unclear without it. Never ask about a default the project's conventions already settle. Wait for answers before the next round. The user may answer only some: carry the rest over, adjusted to those answers. Raise anything that would break a current spec or reverse a current decision. A decision marked `Superseded by:` is history, not current. Ask about any edit to agent instructions, rules, skills, CI or code outside the change's feature. Look up facts yourself (hand broad searches to a sub-agent if your agent supports them); ask only for decisions. "Maybe", "I think" or a bare question is an opinion: say back what you understood and ask before treating it as agreed. Done when no branch is unasked and nothing is assumed. Then confirm shared understanding, each point stated as what a user or caller observes, and wait for the answer; a point with no observable outcome goes to `decisions.md` or `tasks.md`.
4. **Present the behavior in sections**, approval per section. Mark each requirement new or changed; for a changed one show the current and proposed wording. Name any requirement the change removes. Mark anything beyond what the user said "(proposed)". Show a section's flowchart with it, if it has one.
5. **Write** `behavior.md`, `flow.md` if there is a flow, `decisions.md`, and real open questions in `brief.md`.

`decisions.md`: one entry per decision, newest first: date and decision as the heading, two or three sentences at most on the situation and the reason, the accepted downside if there is a real one, then a list of rejected alternatives with the reason each lost. If it reverses a decision in `specs/`, name that one on a `Supersedes:` line. Only choices a later reader would question, worded as the choice itself. No behavior, code or file names.

## 3. Tasks

Once the behavior is approved, create `tasks.md` from the template: the code changes that make `behavior.md` true. Read `references/tasks.md` first.

Ask where `change-apply` works: the current tree and branch, a new branch, or a worktree. Record the answer under `Workspace` in `brief.md`.
