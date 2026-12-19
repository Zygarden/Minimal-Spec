---
name: pr
description: >
  Use when writing or updating a pull request description, or when asked to open a PR. The description
  tells the reviewer only what differs from the standing review route.
---

# Writing a PR description

The reviewer reads critical code deeply, risky code decently, and trusts the checks for the rest. That route is the same for every PR, so the description never repeats it. It states only what differs.

## The standing route

Always true, never written in a PR:

- Specs (`specs/`) are critical: read in full. They say what is built, so the description does not explain them.
- Trust the project's checks (format, lint, tests) for everything else.
- Skip generated files, and skip `changes/`: archive removes it.

## What to look at

Analyse the diff and judge each new or changed block (function, item, script step) as `critical`, `risky` or `routine`. Never judge by file or path.

- Only new or changed lines count. Moved code is routine.
- Plain constants, test allowlist entries, template markup and thin wrappers over a vetted library call start routine.
- A whole feature is never critical. Boilerplate is routine.
- Critical: the block handles auth or permissions, secrets or tokens, runs processes or shell commands, deletes data, migrates data, moves money, does crypto, or takes input from outside a trust boundary.
- Risky: the block handles concurrency, error handling or fallbacks, network or other external I/O, stored data formats, CI, build or release scripts, public API or config changes, or agent instructions and rules.
- Critical or risky only for the few blocks that truly need the reviewer.
- Judge by the diff, not the plan.
- A block can be right on its own and still fail where it meets something else. For each critical or risky block, ask:
  - Who runs it, as which user, on the real OS? Privileged ports, service managers, accounts and permissions behave differently there than in tests.
  - What does the version already installed do with it? An updater, a config format or a file list runs across two releases.
  - Which settings in other files does it depend on? Name the files that meet in **Look at**.

The PR's tier is the highest of its blocks.

## What a description may contain

Include a part only when it differs from the route. Omit the rest.

- **Tier**, when not routine.
- **Look at**: each critical or risky block by name, with the one question to answer there ("is this migration reversible?").
- **By hand**: what the checks cannot cover.
- **Not verified**: what was not run or checked.
- **Visual**: only when it shows something the spec text does not, such as a flow or structure that is hard to see in prose. The smallest one that works (pseudocode, call tree, file tree, diff sketch or Mermaid). Most PRs have none.

A routine PR that follows the route is one line saying what it does.

## Rules

- No preamble, no changelog, no task list, no fixed headings.
- Follow the project's rules for attribution in descriptions.
