---
name: pr
description: >
  Use when writing or updating a pull request description, or when asked to open a PR. Writes a short
  description that tells the reviewer what to read, in what order, and what to trust to the checks.
---

# Writing a PR description

The reviewer reads critical code deeply, risky code decently, and trusts the checks for the rest. The description says which is which. Shorter is better: a routine PR is three lines.

```markdown
**Tier:** critical | risky | routine: <one-line reason>

**Read:** `changes/x/behavior.md`, `src/auth.rs` (why it matters)

**Evidence:** `<command>`: <result>

**Door:** one-way | two-way. **Blast radius:** <one word>

- [ ] <only what the checks cannot cover>
```

## Rules

- **Tier.** Critical: read in full. Risky: read the summary and the flagged files. Routine: trust the checks. When in doubt, the higher tier. If the repo maps paths to tiers (a CODEOWNERS-style file), take the tier from it; otherwise judge by the diff, not the plan.
- **Read** lists only what the reviewer must open, spec files first (`behavior.md`, `decisions.md`), then flagged code. Never list routine files. Everything not listed is trusted to the checks.
- **Intent before files.** The spec or the reason comes first; the diff says what changed, so do not restate it.
- **Summary.** Add one only when prose cannot carry the point: the smallest visual (pseudocode, call tree, file tree, diff sketch or Mermaid), next to the line it supports.
- **Evidence.** The exact command and its result. Before and after only when the change fixes something observable. Say what you did not verify.
- **Door.** One-way means hard to undo (migrations, published events, deleted data, deploys); two-way means a revert fixes it. Blast radius is who or what breaks if it is wrong.
- **Checklist.** Only manual checks the automated ones cannot do. No empty checklist.
- Drop any part that has nothing to say. No preamble, no changelog, no list of tasks.
- Follow the project's rules for attribution in descriptions.

Shape adapted from Matt Pocock's `pr` skill ([mattpocock/skills](https://github.com/mattpocock/skills)), itself from Dex Horthy's `show-me`.
