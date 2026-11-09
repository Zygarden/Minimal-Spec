# Writing `behavior.md`

The goal: a reviewer reads it in a minute and finds no ambiguity. Fewest words that keep the meaning.

## Format

```markdown
Merges into: shortlinks
Removes: shortlinks: Old Requirement Name

## shortlinks

### Terms
- **allowed host**: `example.com` or a subdomain of it.

### Requirement: Create request validation
The system must reject an invalid create request with a 400 and create no short link.

#### Scenario: Field values
- **WHEN** a client creates a short link with <field> = <value>
- **THEN** the response is <result>

| field | value | result |
|---|---|---|
| url | missing or empty | 400 validation error |
| url | not absolute http/https | 400 validation error |
| url | http/https on a host that is not allowed | 400 `HostNotAllowed` |
| url | http/https on an allowed host | 201 |
| title | 300 characters | 201 |
| title | 301 characters | 400 validation error |
```

- **Requirement**: `### Requirement: <name>`, then one rule sentence with "must" or "never". The rule states the intent; scenarios illustrate it. The rule never lists cases, status codes or values that its scenarios or table already state: say it once, in the place a test reads it.
- **Scenario**: `#### Scenario: <name>` with **WHEN** and **THEN** lines, and **GIVEN** only for a precondition the reader would not assume. Every requirement has at least one. Each scenario, and each table row, can become one test.
- **Example table**: when scenarios differ only in values, write one scenario with `<placeholder>`s and a table directly under it, one row per case. When the steps differ, write a separate scenario. A row never hides a different flow in its result column.
- **Terms**: a `### Terms` list at the top of a feature section defines every term a scenario relies on that a reader could read two ways. Define once, then use only that term.
- Name people by role or as "user A", never real names.

## Wording

Inspired by ASD-STE100 Simplified Technical English:

- Short active sentences, present tense. One idea per sentence.
- One term per concept. Never vary words for style: "rejects", "fails" and "returns 400" are three terms for one outcome. Pick one.
- No filler: drop "the system SHALL", "in order to", "is able to", restated endpoints and repeated preconditions.
- Cut every word that does not change the meaning, then stop: never cut a word that removes a case or a condition.

## Coverage

Cover every boundary the rule has: at the limit, one past it, empty, missing, null, duplicate, not found, not allowed. If the code or the user does not settle a boundary, ask; do not invent it. Anything the user did not say is marked "(proposed)" until approved.

## What belongs in `behavior.md`

Delete the sentence and ask who would notice. A person using the system, or a caller relying on a module's guarantee, would: it is behavior. Only the people who build it would: it is not, and it goes to its home.

| The sentence says | Home |
|---|---|
| What someone sees, does or is told | `behavior.md` |
| What a module, an API or the data guarantees to callers | `behavior.md` |
| How to build, run or test the project itself (commands, flags, environment variables) | the project's agent instructions |
| Why one option was chosen over another | `decisions.md` |
| How code is structured or built, or which type or file holds what | the project's skill for that area, or nowhere: the code says it |

Write the outcome, never the mechanism. A mechanism ("the button is disabled", "stored in a database", "read from `data.json`") can change without anyone noticing; the outcome ("the user is told a URL is needed", "links survive a restart") is what a test can hold.

For an API or a CLI, the contract is behavior because callers see it: paths, field names, status codes and error codes, or commands, flags, output and exit codes. Class names, enum names, database tables, queues and middleware are not.

| Draft sentence | Verdict | Why |
|---|---|---|
| "A short link's code never changes once it is created." | Behavior | A rule the user hits. |
| "The response has error code `HostNotAllowed`." | Behavior | Callers branch on it. |
| "No two short links share a code." | Behavior | A rule the data must satisfy, enforced by a check. |
| "The create button is disabled while the URL is empty." | Rewrite | A mechanism. Say what happens when the user confirms. |
| "Hosts are checked by `HostAllowlistValidator`." | Rewrite | A class name. Say which hosts are allowed. |
| "Short links are kept in a Postgres table." | Not behavior | Structure. Only a decision if the choice was contested. |
| "We generate codes at random because sequential codes let anyone list every link." | Not behavior | Rationale: `decisions.md`. |
| "Set `CI=true` before running tests." | Not behavior | How to invoke: the project's agent instructions. |

When a sentence mixes an outcome with a mechanism, keep the outcome and move the rest to its home.
