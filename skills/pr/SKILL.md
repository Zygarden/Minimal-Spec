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

## Tier

The tier rules live in `specs/tiers`, one rule per line: a path glob and a tier (`critical`, `risky` or `routine`), with `* routine` as the default. The PR's tier is the highest tier of any changed file; judge by the diff, not the plan. Without that file, every file is routine.

You may raise the tier, with a one-line reason. You never lower it.

A change to the tier rules is always critical.

## What a description may contain

Include a part only when it differs from the route. Omit the rest.

- **Tier**, when not routine, with the rule or reason that set it.
- **Also read**: files or areas beyond the route, each with the one question to answer there ("is this migration reversible?").
- **By hand**: what the checks cannot cover.
- **Not verified**: what was not run or checked.
- **Visual**: only when it shows something the spec text does not, such as a flow or structure that is hard to see in prose. The smallest one that works (pseudocode, call tree, file tree, diff sketch or Mermaid). Most PRs have none.

A routine PR that follows the route is one line saying what it does.

## Rules

- No preamble, no changelog, no task list, no fixed headings.
- Follow the project's rules for attribution in descriptions.
