---
name: change-apply
description: >
  Use whenever the user says to build, implement, apply or "go ahead" on a change with a
  tasks.md under changes/, or to continue a partly done one, even if they only say "let's build this
  thing" about a spec they just approved. Works through tasks in the workspace the brief names, tests first, group
  by group without stopping in between.
---

# Applying a change

Read `changes/<name>/brief.md`, `behavior.md` and `flow.md` (if there are any) and `tasks.md` first. If the name is unclear, list `changes/` and ask. Stop and ask if the brief's open questions or dependencies are unresolved, or if it has no `Workspace`. Work where `Workspace` says.

1. **Implement** the task groups in order without stopping between them; stop only for what "While applying" below says. Write a failing test from a `behavior.md` scenario or table row, see it fail for the expected reason, then write the code. Each scenario and table row gets at least one test, at whatever level fits (unit, integration, end-to-end). Name tests in the words of the requirement and case, so they can be traced. Tick tasks off as they finish.
2. **Review** once, after the last group, unless the user said they review it themselves. If the project's agent instructions name other review tools, use those instead.
   - **Code review, then simplify**: run `../code-review/SKILL.md`, apply its findings, then run `../simplify/SKILL.md` on the result and apply those. Each always gets its own sub-agent; if your agent has none, do them yourself and say so.
   - **Applying**: apply findings without asking, except those marked **changes behavior** or that "While applying" below says to ask about: collect them and ask the user about all of them at once, with your recommendation. Skip a finding that is wrong, and say why.
   - **Second round**: AI reviewers always find another nitpick, so reviews can loop forever. Only if applying the findings changed the code substantially (new logic or a different approach, not many small fixes), only on what changed since the last review, and never a third.
3. **Finish**: check every scenario and table row has at least one test, list any that cannot be automated as not verified, run the project's test command, and report the result as it is, including what you could not verify. Then say it is ready for `change-archive`.

While applying:

- Stop and ask before changing the design, module layering, build configuration, agent instructions, rules, skills or CI, or contradicting `behavior.md`. Ask once for a whole set of structural changes, listing each module, dependency and configuration edit. If behavior changes, update `behavior.md`, `flow.md` and `decisions.md` with the user first, rewriting a changed decision rather than appending history.
- If agreed behavior turns out to need complexity out of proportion to its value, stop, explain the tradeoff and ask. Never work around it or quietly weaken it.
- If a test needs observable behavior that `behavior.md` does not state, the spec has a gap: stop and ask.
- Follow the project's agent instructions (`AGENTS.md`, `CLAUDE.md` or similar) for build, lint, format, test and commit conventions, and use the project's skills for what you touch.
- Run tests. Install, launch or drive the running app only when the project's agent instructions or the user say so; otherwise say what to check.
