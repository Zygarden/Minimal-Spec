---
name: spec-split
description: >
  Use when a feature in specs/ has grown too big or mixes unrelated flows and the user wants to split
  it: "split this feature", "this spec is too long", "break up orders", or when they accept a split
  that change-start proposed. Moves requirements, decisions and charts between features without
  changing behavior.
---

# Splitting a feature

A split only moves text. It has no `changes/` folder and never carries new behavior, so the reviewer only checks that nothing got lost.

Split when flows can change without reading each other. Flows that share states and rules stay together, however long the file is.

1. **Propose** the new features, and for each requirement, term, decision and chart of the old one where it goes. Name the owner of each term that more than one feature uses. If a requirement or chart belongs to both sides, do not cut it: ask, as the boundary may be wrong. Ask where to work: the current tree and branch, a new branch, or a worktree. Wait for approval.
2. **Move** everything word for word into `specs/<feature>/`, without rewording or format updates. The only new text is each title and `Purpose`, the `Flow` line, and the links below. Delete the old folder if nothing is left in it.
   - **Shared terms**: the owner keeps the definition, the others link to it, as "Terms" in `../change-start/references/behavior.md` describes.
   - **Decisions**: one that covers several features goes in the main one, with a pointer entry in each other one, as in step 4 of `../change-archive/SKILL.md`. Keep a superseded decision in the same feature as the one that replaced it.
3. **Repoint** what named the old feature: links and pointer entries in other specs, the `Merges into:` and `Removes:` lines and feature headings of open changes in `changes/`, and any other mention of its path in the repo. Ask before editing agent instructions, rules, skills or CI.
4. **Map**: update `specs/map.md`, following `../change-archive/references/map.md`.
5. **Check** against the old files in git that every requirement, term, decision and chart is still there with the same wording, and that every link resolves. Show the user where each one went.
6. **Commit** the split on its own, per the project's commit conventions. Run `git status` first; anything that is not part of the split stays out.
