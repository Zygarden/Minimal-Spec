# Writing `tasks.md`

- Numbered groups of `- [ ] X.Y Task` checkboxes (apply tracks this format), in words, no code. Do not restate scenarios.
- Small enough for one session, ordered by dependency.
- Leave verification out of the tasks: no build, test run or manual check. `change-apply` runs the tests when the change is finished.
- End with a `Docs` group listing every doc the change makes stale.

Then tell the user the change is ready for `change-apply`.
