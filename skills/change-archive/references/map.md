# Drawing `specs/map.md`

One chart of which features rely on terms from which others. It is drawn from the term links in the specs and never edited on its own: to change the map, change a link.

````markdown
# Feature map

An arrow means "relies on a term from".

```mermaid
flowchart LR
  refunds -->|paid order| checkout
  invoicing -->|paid order| checkout
```
````

- One arrow per pair of features, from the one that links to the one that owns the term, labeled with the terms. Draw nothing that has no link behind it: no code, modules or services.
- Redraw it from all specs whenever a term link is added, changed or removed. Without any links, there is no map: delete the file.
- Tell the user when an arrow is new, or when features rely on each other in a circle: the boundary between them may be wrong.
