---
name: simplify
description: >
  Use to find what finished code can do without: "simplify this", "clean this up", "is this
  overbuilt?", or when change-apply reaches its simplify step. Looks for code that already exists
  elsewhere, needless complexity and wasted work, and keeps behavior the same. For bugs, use code-review.
license: Apache-2.0, see LICENSE. Adapted from Anthropic's code-simplifier plugin (github.com/anthropics/claude-plugins-official); language rules removed, reuse and wasted work added, reports instead of editing.
---

# Simplifying code

Answer one question: is it more than it needs to be? Never look for bugs.

If you wrote the code, hand this skill to a sub-agent with fresh context, if your agent supports them. Give it the diff, as a file if it cannot run git. The reader starts no agents of its own and only reports; the session that asked applies the findings.

1. **Scope**: the diff you were given. Otherwise everything the branch changes since it left the default branch, with uncommitted and new files. Leave other code alone.
2. **Read** the project's agent instructions and the code around the diff. Their style wins over yours.
3. **Look for**:
   - **Reuse**: new code that repeats something the project, its dependencies or the standard library already has. Search for it, and name what to use instead.
   - **Complexity**: needless nesting, layers, options or special cases, code nothing uses, copies that can be one, names that mislead, comments that repeat the code.
   - **Waste**: work done twice, or done and thrown away; loading more than is used; calls in a loop that can be one.
4. **Report** each finding: file and line (in the file, not in the diff), what is too much, and the simpler version.

Leave it out when:

- It would change what the code does.
- The result is shorter but harder to read, debug or extend. Clear beats short.
- It removes a boundary that keeps separate concerns apart.
- It is a matter of taste, or saves too little to be worth reading.

No findings is a good result. Never search for something to fill the list.
