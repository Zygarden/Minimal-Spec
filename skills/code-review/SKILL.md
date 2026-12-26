---
name: code-review
description: >
  Use to check finished code for bugs and broken project rules: "review this", "review my branch",
  "is this correct?", or when change-apply reaches its review step. Reports findings and changes
  nothing. For code that works but is more than it needs to be, use simplify.
---

# Reviewing code

Answer one question: is it wrong? Report only, change nothing.

If you wrote the code, hand this skill to a sub-agent with fresh context, if your agent supports them. Give it the diff, as a file if it cannot run git, and where the agreed behavior is. The reviewer starts no agents of its own.

1. **Scope**: the diff you were given. Otherwise everything the branch changes since it left the default branch, with uncommitted and new files.
2. **Read** the agreed behavior (`behavior.md`, the spec, or the task), the project's agent instructions for the changed files, and the code around the diff that you need to prove a finding.

## The bar

Every finding costs someone's attention, so it has to earn its place with both:

- **Proof**: an example (this input or state gives this wrong result), or the project rule it breaks, quoted. Follow the code until the example holds. A suspicion is not proof.
- **Cause**: this diff brought the problem in.

AI reviewers drift into nitpicks. Before you keep a finding, ask whether the owner would hold the work back for it. If not, drop it without mentioning it: taste, wording, "consider adding", and whatever the project's own checks already report.

An empty list is a good result.

## The report

Each finding: file and line (in the file, not in the diff), what goes wrong with the example or the quoted rule, and the fix. Mark it **changes behavior** when the fix would change the agreed behavior, or settle something it leaves open. A fix that makes the code do what was agreed does not.

Then list the critical and risky parts of the diff by name, judged as "What to look at" in `../pr/SKILL.md` says. The rest is routine: say so in one line.
