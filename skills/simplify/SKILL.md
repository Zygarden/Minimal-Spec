---
name: simplify
description: >
  Use to find what finished code can do without: "simplify this", "clean this up", "is this
  overbuilt?". Looks for code that already exists
  elsewhere, needless complexity and wasted work, and keeps behavior the same. For bugs, use code-review.
---

# Simplifying code

Answer one question: is it more than it needs to be? Never look for bugs. Report only, change nothing.

If you wrote the code, hand this skill to a sub-agent with fresh context, if your agent supports them. Give it the diff with new files included, as a file if it cannot run git. The reader starts no agents of its own.

1. **Scope**: the diff you were given. Otherwise everything the branch changes since it left the default branch, or on the default branch itself what is not pushed yet, with uncommitted and new files. Leave other code alone.
2. **Read** the project's agent instructions and the code around the diff. Their style wins over yours.
3. **Look from four angles**, one at a time:
   - **Reuse**: new code that repeats something the project, its dependencies or the standard library already has. Search for it, and name what to use instead.
   - **Overbuilt**: layers with one caller, options nobody sets, cases that cannot happen, code nothing reaches.
   - **Waste**: work done twice, or done and thrown away; loading more than is used; calls in a loop that can be one.
   - **Depth**: a fix in the wrong place. A special case in shared code, or the same patch at several callers, where the code underneath should handle it for everyone.
4. **Report** each finding: file and line (in the file, not in the diff), what is too much, and the simpler version.

Keep a finding only if both are true:

- Every caller gets the same result as before.
- The next reader has less to understand. Fewer lines alone is no gain.

An empty list is a good result.
