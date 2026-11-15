# minimal-spec

Behavior-spec-driven changes for coding agents, with specs short enough to review in a minute.

Most spec workflows produce more text than anyone wants to review, and code leaks into the specs. minimal-spec keeps one reviewed file per change, `behavior.md`, and keeps it short:

- **A rule, then examples.** Each requirement is one sentence. Scenarios illustrate it.
- **Example tables.** Cases that differ only in values share one scenario with a table, one row per case.
- **Plain wording.** Short active sentences, one term per concept, no filler.
- **Behavior, never code.** What a user or caller can notice. For an API or CLI that includes paths, fields, status and error codes, or commands, flags and exit codes; it never includes class names, enums or database tables.

```markdown
### Requirement: Create request validation
The system must reject an invalid create request with a 400 and create no short link.

#### Scenario: Field values
- **WHEN** a client creates a short link with <field> = <value>
- **THEN** the response is <result>

| field | value | result |
|---|---|---|
| url | not absolute http/https | 400 validation error |
| url | http/https on a host that is not allowed | 400 `HostNotAllowed` |
| title | 300 characters | 201 |
| title | 301 characters | 400 validation error |
```

## Workflow

Three skills:

| Skill | Does |
|---|---|
| `change-start` | Shapes a change with you in `changes/<name>/`: brief, behavior, decisions, tasks. |
| `change-apply` | Implements the tasks test-first in the workspace the brief names: current branch, new branch or worktree. |
| `change-archive` | Merges `behavior.md` into `specs/<feature>/spec.md` and `decisions.md` into `specs/<feature>/decisions.md`, deletes the change, and commits. |

Each feature folder in `specs/` holds `spec.md`, the behavior as it is now, and `decisions.md`, the why behind it. `changes/` only holds work in progress.

Project specifics (test command, commit conventions, ticket tracker) come from your project's agent instructions, such as `AGENTS.md` or `CLAUDE.md`.

## Install

### Claude Code

```
/plugin marketplace add Zygarden/minimal-spec
/plugin install minimal-spec@minimal-spec
```

### Mistral Vibe

Clone the repo into a plugins folder, then start a new session or run `/reload-plugins`:

```
git clone https://github.com/Zygarden/minimal-spec ~/.vibe/plugins/minimal-spec
```

Use `./.vibe/plugins/minimal-spec` instead to install it for one project.

### Other agents

The skills follow the Agent Skills format: copy or link the folders in `skills/` to wherever your agent loads skills from.

## Acknowledgements

minimal-spec builds on ideas from:

- [OpenSpec](https://github.com/Fission-AI/OpenSpec): the requirement and scenario layout, and the cycle of changes merging into living specs.
- [Gherkin](https://cucumber.io/docs/gherkin/): example tables for scenarios that differ only in values.
- [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/): the wording rules are inspired by it. minimal-spec does not use its controlled dictionary and does not claim compliance.

## License

MIT
