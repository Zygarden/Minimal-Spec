---
name: code-review
description: >
  Use to check finished code for bugs and broken project rules: "review this", "review my branch",
  "is this correct?", or when change-apply reaches its review step. Reports findings and changes
  nothing. For code that works but is more than it needs to be, use simplify.
license: Apache-2.0, see LICENSE. Adapted from Anthropic's code-review plugin (github.com/anthropics/claude-plugins-official); rewritten for one reader, any language and work without a pull request.
---

# Reviewing code

Answer one question: is it wrong? Report only, change nothing.

If you wrote the code, hand this skill to a sub-agent with fresh context, if your agent supports them. Give it the diff, as a file if it cannot run git, and where the agreed behavior is. The reviewer starts no agents of its own.

1. **Scope**: the diff you were given. Otherwise everything the branch changes since it left the default branch, with uncommitted and new files.
2. **Read** the agreed behavior (`behavior.md`, the spec, or the task), the project's agent instructions for the changed files, and the code around the diff that you need to prove a finding.

## What counts as a finding

One of these, caused by the change:

- It does not build, or breaks code that uses it.
- It gives a wrong result. Bugs that need certain input or state count only with a concrete example: this input, this wrong result.
- It does not do what the agreed behavior says.
- It breaks a project rule that you can quote.

Trace each one through the code before you report it. If you are not certain, leave it out.

Never report:

- Problems that were there before the change.
- Style, naming, nitpicks, or anything a linter or formatter catches.
- General advice, such as more tests or more checks, unless a project rule asks for it.
- A rule the code silences on purpose, such as with a lint ignore comment.

No findings is a good result. Never search for something to fill the list.

## The report

Each finding: file and line (in the file, not in the diff), what goes wrong with the example or the quoted rule, and the fix. Mark it **changes behavior** when the fix would change the agreed behavior, or settle something it leaves open. A fix that makes the code do what was agreed does not.

Then list the critical and risky parts of the diff by name, judged as "What to look at" in `../pr/SKILL.md` says. The rest is routine: say so in one line.
