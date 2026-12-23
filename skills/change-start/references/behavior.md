# Writing `behavior.md`

The goal: a reviewer reads it in a minute and finds no ambiguity. Fewest words that keep the meaning.

## What belongs in `behavior.md`

For each draft sentence, ask who would notice if it stopped being true. If a user would, or code outside this change that relies on it, it is behavior. If only the people who build it would, it is not, and it goes to its home.

| The sentence says | Home |
|---|---|
| What someone sees, does or is told | `behavior.md` |
| What a module, an API or the data guarantees to callers | `behavior.md` |
| How to build, run or test the project itself (commands, flags, environment variables) | the project's agent instructions |
| Why one option was chosen over another | `decisions.md` |
| How code is structured or built, or which type or file holds what | the project's skill for that area, or `brief.md`/`tasks.md` until it is built, then nowhere: the code says it |

Write the outcome, never the mechanism. A mechanism ("the button is disabled", "stored in a database", "read from `data.json`") can change without anyone noticing; the outcome ("the user is told a name is needed", "items survive a restart") is what a test can hold.

For an API or a CLI, the contract is behavior because callers see it: paths, field names, status codes and error codes, or commands, flags, output and exit codes. Class names, enum names, database tables, queues and middleware are not.

| Draft sentence | Verdict | Why |
|---|---|---|
| "Items are listed newest first." | Behavior | A rule the user hits. |
| "An invalid request gets an error code naming the invalid field." | Behavior | Callers branch on it. |
| "No two active items share a name." | Behavior | A rule the data must satisfy. |
| "The save button is disabled while the name is empty." | Rewrite | A mechanism. Say what happens when the user confirms. |
| "Names are checked by the name validator." | Rewrite | Code structure. Say which names are accepted. |
| "A failed sync is retried three times." | Rewrite | A mechanism. Say what the user sees: how stale data can get. |
| "Items are kept in a database table." | Not behavior | Structure. Only a decision if the choice was contested. |
| "We archive items instead of deleting them because deletes broke undo." | Not behavior | Rationale: `decisions.md`. |
| "Set an environment variable before running tests." | Not behavior | How to invoke: the project's agent instructions. |

When a sentence mixes an outcome with a mechanism, keep the outcome and move the rest to its home.

## Format

Include only new and changed requirements, each written in full. Never copy unchanged ones: archive keeps them.

```markdown
Merges into: items
Removes: items: Old Requirement Name

## items

### Terms
- **active item**: an item that is not archived.

### Requirement: Item validation
The system must never save an invalid item.

#### Scenario: Field values
- **WHEN** a user saves an item with <field> = <value>
- **THEN** <result>

| field | value | result |
|---|---|---|
| name | empty | the user is told a name is needed |
| name | the name of another active item | the user is told the name is taken |
| name | the name of an archived item | the item is saved |
| name | 100 characters | the item is saved |
| name | 101 characters | the user is told the name is too long |
```

- **Requirement**: `### Requirement: <name>`, then one rule sentence with "must" or "never". The rule states the intent; scenarios illustrate it. The rule never lists cases, status codes or values that its scenarios or table already state: say it once, in the place a test reads it.
- **Scenario**: `#### Scenario: <name>` with **WHEN** and **THEN** lines, and **GIVEN** only for a precondition the reader would not assume. Every requirement has at least one. Each scenario, and each table row, gets at least one test.
- **Example table**: when scenarios differ only in values, write one scenario with `<placeholder>`s and a table directly under it, one row per case. When the steps differ, write a separate scenario. A row never hides a different flow in its result column.
- **Terms**: a `### Terms` list at the top of a feature section defines every term a scenario relies on that a reader could read two ways. Define once, then use only that term.
- **Already in another feature**: before writing a requirement or term, check whether another feature's spec already has it. If so, ask the user: reuse it, or write a separate one? Never copy it without asking. To reuse it, keep the heading or term and link to the owner instead of repeating the text: `See [checkout](../checkout/spec.md).` A reused requirement needs no scenarios of its own.
- Name people by role or as "user A", never real names.

## Flow

Write `flow.md` from `templates/flow.md` when the behavior has three or more states or branching steps, and link it from `behavior.md`. It is a separate file so the reader chooses when to open it.

- Mermaid, one chart per flow, as large as the flow needs. Label states and steps in the words of the behavior.
- A chart may omit detail, but never contradicts or adds to the behavior: every state, step and arrow matches a requirement in `behavior.md` or the current spec.
- Check the charts whenever the behavior or a chart changes. Correct a chart that does not match; if the mismatch shows the behavior itself is unclear, ask.
- If a change alters a flow that has a chart in `specs/<feature>/flow.md`, include the whole updated chart under the same name.

## Wording

Inspired by ASD-STE100 Simplified Technical English:

- Short active sentences, present tense. One idea per sentence.
- One term per concept. Never vary words for style: "rejects", "fails" and "returns 400" are three terms for one outcome. Pick one.
- No filler: drop "the system SHALL", "in order to", "is able to", restated endpoints and repeated preconditions.
- Cut every word that does not change the meaning, then stop: never cut a word that removes a case or a condition.

## Coverage

Cover the boundaries of what someone observes, not their causes: "data is a day old", not "network error" or "timeout". At the limit, one past it, empty, missing, null, duplicate, not found, not allowed. Where two people or processes can change the same thing at once, cover what each of them sees. If the code or the user does not settle a boundary, ask; do not invent it. Anything the user did not say is marked "(proposed)" until approved.
