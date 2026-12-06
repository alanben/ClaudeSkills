# Knowledge Graph Ontology

The knowledge graph holds business knowledge only. It describes what the business does, under what rules, and with what. It doesn't describe how any software implements it.

The code base is a source of evidence. Every node records where in the existing system its knowledge was found, but code is never a node.

## 1. The questions the graph must answer

| # | Question |
|---|---|
| Q1 | What rules govern a use case, and what do they say? |
| Q2 | Who performs a use case, and what else can start it? |
| Q3 | What business things does a use case create, change or use? |
| Q4 | What do the business's own terms mean? |
| Q5 | Which rules and use cases involve a given business thing? |
| Q6 | Which business things always change together? |
| Q7 | Which use cases share the same business things? |
| Q8 | Which outside parties take part, and in what? |

## 2. Node types

| Type | Folder | What it is | Example | The file must contain | Needed by |
|---|---|---|---|---|---|
| Use Case | `use-cases/` | Something the business does | Book transport | Goal, steps, outcome | Q1, Q2, Q3, Q7 |
| Rule | `rules/` | A constraint the business applies | No transport on Sundays | Plain statement, conditions, exceptions | Q1, Q5 |
| Entity | `entities/` | A thing the business keeps track of | Booking, vehicle | What it is, its key facts | Q3, Q5, Q6, Q7 |
| Actor | `actors/` | A person or role that acts | Customer, admin staff | Who they are, what they are responsible for | Q2 |
| Business Event | `business-events/` | Something that happens and starts a use case | Unit reserved | When it happens | Q2 |
| External Party | `external-parties/` | An outside organisation or system the business deals with | Transport provider | What is exchanged with them | Q8 |
| Term | `terms/` | A word with a specific business meaning | Occupation date | Definition | Q4 |

## 3. Links

Each link is written once, on the "from" node. The reverse link is written on the other node in a "Linked from" section.

| From | Link | Frontmatter key | To | Reverse | Needed by |
|---|---|---|---|---|---|
| Actor | performs | `performs` | Use Case | is performed by | Q2 |
| Business Event | starts | `starts` | Use Case | is started by | Q2 |
| External Party | takes part in | `takesPartIn` | Use Case | involves | Q8 |
| Use Case | is governed by | `isGovernedBy` | Rule | governs | Q1 |
| Use Case | creates, changes, uses | `creates`, `changes`, `uses` | Entity | is created by, is changed by, is used by | Q3, Q6, Q7 |
| Rule | concerns | `concerns` | Entity | is subject to | Q5 |
| Rule, Entity | uses term | `usesTerm` | Term | is used in | Q4 |
| Entity | has | `has` | Entity | belongs to | Q6 |

## 4. Evidence

Each node file ends with an **Evidence** section listing where its knowledge was found in the current system: files and line ranges, tables and columns, setting keys. It is a footnote, not a node, so the graph stays independent of the code.

## 5. Folder layout

```
knowledge-graph/
  README.md              entry point: what the graph covers, links to each folder README
  ontology.md            this file
  use-cases/README.md    readable index of the folder
  rules/README.md
  entities/README.md
  actors/README.md
  business-events/README.md
  external-parties/README.md
  terms/README.md
```
