---
name: change-apply
description: >
  Use whenever the user says to build, implement, apply or "go ahead" on a change with a
  tasks.md under changes/, or to continue a partly done one, even if they only say "let's build this
  thing" about a spec they just approved. Works through tasks in the workspace the brief names, tests first, group
  by group without stopping in between.
---

# Applying a change

Read `changes/<name>/brief.md`, `behavior.md` (if there is one) and `tasks.md` first. If the name is unclear, list `changes/` and ask. Stop and ask if the brief's open questions or dependencies are unresolved, or if it has no `Workspace`. Work where `Workspace` says.

1. **Implement** the task groups in order without stopping between them; stop only for what "While applying" below says. Write a failing test from a `behavior.md` scenario or table row, see it fail, then write the code. Tick tasks off as they finish.
2. **Review**: unless the user said they review it themselves, run a code review after the last group with whatever review tool or skill the project uses.
3. **Finish**: check every scenario and table row has a test, run the project's test command, and report the result as it is, including what you could not verify. Then say it is ready for `change-archive`.

While applying:

- Stop and ask before changing the design, module layering, build configuration, agent instructions, rules, skills or CI, or contradicting `behavior.md`. Ask once for a whole set of structural changes, listing each module, dependency and configuration edit. If behavior changes, update `behavior.md` and `decisions.md` with the user first, rewriting a changed decision rather than appending history.
- Follow the project's agent instructions (`AGENTS.md`, `CLAUDE.md` or similar) for build, lint, format, test and commit conventions, and use the project's skills for what you touch.
- Run tests. Install, launch or drive the running app only when the project's agent instructions or the user say so; otherwise say what to check.
