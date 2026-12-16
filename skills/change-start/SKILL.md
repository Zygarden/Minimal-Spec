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
| `decisions.md` | Dated decisions with the rejected alternatives. |
| `tasks.md` | The code work, as a checklist. |

Order: brief, then behavior and decisions together, then tasks. A change with no observable behavior has no `behavior.md`: archive skips the merge.

Specs live in `specs/<feature>/`, one folder per feature: `spec.md` holds the current behavior, `decisions.md` the decisions behind it. If the project has no `specs/` yet, the first archive creates it.

## 1. Brief

Short summary, source material (links, facts read from them, the user's own words), dependencies, open questions. Name the ticket if there is one.

A stub holds facts and what the user said, nothing invented: no behavior, no decisions, no guessed questions. The brief describes now. Never add "was X, now Y" or other history notes to a brief, decision or spec.

## 2. Behavior and decisions

Write no behavior, decisions or tasks file until step 2.5.

1. **Explore**: read `references/behavior.md` first, then the brief. Work out which `specs/` features it touches, confirm the list with the user and wait for the answer. Read their `spec.md`, `decisions.md` and the code. Say so if a feature is new.
2. **Brainstorm** when the user asks for it, doesn't have the change clear yet, or needs more sources: think along, find sources (hand broad searches to a sub-agent if your agent supports them), offer ideas and options, and follow where the user steers. No question rounds. Add the sources and the user's own words to the brief's source material. Once the picture is clear, check in one message that the user agrees the brainstorm is done, and give round 1 of Ask in that same message.
3. **Ask** in rounds of at most 3 questions. If more than one overall approach is plausible, round 1 proposes 2-3 approaches with trade-offs and a recommendation; detail questions hang off the chosen one. Number the questions, give concrete options with your recommendation first, worded so "yes" accepts it. Wait for answers before the next round. Raise anything that would break a current spec. Ask about any edit to agent instructions, rules, skills, CI or code outside the change's feature. If an area the change touches has no tier or the wrong one in `specs/tiers`, ask for its path glob and tier (`critical`, `risky` or `routine`), recommendation first. Look up facts yourself (hand broad searches to a sub-agent if your agent supports them); ask only for decisions. "Maybe", "I think" or a bare question is an opinion: say back what you understood and ask before treating it as agreed. Done when no branch is unasked and nothing is assumed. Then confirm shared understanding, each point stated as what a user or caller observes, and wait for the answer; a point with no observable outcome goes to `decisions.md` or `tasks.md`.
4. **Present the behavior in sections**, approval per section. Mark each requirement new or changed; for a changed one show the current and proposed wording. Name any requirement the change removes. Mark anything beyond what the user said "(proposed)".
5. **Write** `behavior.md`, `decisions.md`, and real open questions in `brief.md`.

`decisions.md`: one entry per decision, newest first: date, decision, why, rejected alternatives with the reason each lost. Only choices a later reader would question, worded as the choice itself. No behavior, code or file names.

## 3. Tasks

Once the behavior is approved, create `tasks.md` from the template: the code changes that make `behavior.md` true. Read `references/tasks.md` first. Add one task per agreed tier rule: add or change `<glob> <tier>` in `specs/tiers`, from `templates/tiers`.

Ask where `change-apply` works: the current tree and branch, a new branch, or a worktree. Record the answer under `Workspace` in `brief.md`.
