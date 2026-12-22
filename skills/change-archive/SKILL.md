---
name: change-archive
description: >
  Use when a change is implemented and the user asks to archive, finish or merge its spec:
  "archive this", "we're done with this change". Merges behavior.md, flow.md and decisions.md into the feature
  specs, deletes the change folder, and commits. Only when asked.
---

# Archiving a change

Only when the user asks. Work where the brief's `Workspace` says.

1. **Check**: every task in `changes/<name>/tasks.md` is ticked, or `tasks.md` is corrected to what was actually built and tested, and the `Docs` group is done. Run the project's test command again if code changed since `change-apply`.
2. **Merge**: skip if the change has no `behavior.md`. For each feature on the `Merges into:` line, update `specs/<feature>/spec.md`: rewrite changed requirements in place, add new ones, delete those the `Removes:` line names for it, merge new terms into its `Terms`, keep no history, behavior only. Leave every requirement the change does not mention exactly as it is. Before merging, test each sentence with "What belongs in `behavior.md`" in `../change-start/references/behavior.md`: delete mechanism, move rationale to `decisions.md`, and show the user what you dropped. For a new feature, create the spec from `templates/spec.md`.
3. **Flow**: put each chart of `flow.md` in `specs/<feature>/flow.md`, replacing the chart with the same name, and link the file from the top of `spec.md`. Delete charts whose flow is gone, and the file and link with the last one. Then check every chart of the touched features against the merged spec, following "Flow" in `../change-start/references/behavior.md`.
   **Map**: if a term link was added, changed or removed, redraw `specs/map.md`, following `references/map.md`. Every term link must resolve to a definition.
4. **Decisions**: add each entry of `decisions.md` to `specs/<feature>/decisions.md` of the feature it concerns, directly under the `# <feature> Decisions` heading (newest first). If it has a `Supersedes:` line, add `Superseded by: <date and heading of the new decision>` directly under the heading of the old one and of its pointer entries, and leave the rest of the old entry as it is. If the change has no `behavior.md`, ask the user which feature that is. Create the file with that heading if missing. A decision that spans features goes in its main feature, with a pointer entry (same date and heading, body `See \`<feature>/decisions.md\`.`) in each other one.
5. **Ticket**: if the brief names one, propose its new status and update it once the user agrees, following the project's ticket workflow if it has one; otherwise tell the user to.
6. **Commit**: delete the change folder, then commit the change (its code, the spec updates and the deleted folder) per the project's commit conventions. Run `git status` first; anything not obviously part of the change stays out unless the user includes it.
