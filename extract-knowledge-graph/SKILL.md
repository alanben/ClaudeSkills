---
name: extract-knowledge-graph
description: Extract the business knowledge embedded in a code base into a language-neutral knowledge graph of markdown files (use cases, rules, entities, actors, events, external parties, terms), for a whole system or one area. Use before modernising a legacy system, or when asked to document what a code base knows.
---

# Extract Knowledge Graph

Builds or extends a knowledge graph of the **business knowledge** a code base expresses. The graph says what the business does, who does it, what starts it, what it deals with, and the rules it applies. It is a record of what the implementation contains, without the implementation.

The code base is only the source of evidence. Code is never a node.

## Inputs

Establish these before starting. Ask if they are not given.

| Input | Meaning | Default |
|---|---|---|
| Scope | The whole system, or a named business area (e.g. "transport booking") | Ask |
| Graph folder | Where the graph lives | `knowledge-graph/` in the repo root |
| Mode | `extract`: extract the scope and rewrite the READMEs. `readmes`: rewrite only the READMEs from the existing node files | `extract` |

If the graph folder already exists, an `extract` run **extends** it (see Extending an existing graph). A `readmes` run reads the node files and does only the READMEs step and the README checks. It needs no scope.

## Principles

1. **Record what the code expresses, nothing more.** The graph states what the system actually does, in business terms. Whether it was intended is not in the code and is not part of the graph. Do not add open questions, findings, defect lists, recommendations or judgements anywhere in the graph.
2. **Business language only, above Evidence.** Everything in a node file before its `## Evidence` section must make sense to a business person who has never seen the system. Class, method, table, column, file and setting names appear only in Evidence.
   - Write: "Transport cannot be booked for a Sunday."
   - Don't write: "`FldTransport.js` disables Sundays in the date picker."
3. **Where a rule is enforced is implementation.** A rule enforced only on a screen, only on the server, or in several places is still one rule. Record the rule once. The places go in Evidence.
4. **Where parts of the code state different values for the same rule**, describe the behaviour that actually decides the outcome, and list every place and value in Evidence.
5. **The ontology is the authority.** Use only the node types, links and required content in `references/ontology.md`. Do not invent types or links.

## Process

1. **Prepare.** If the graph folder doesn't exist, create it and copy `references/ontology.md` into it as `ontology.md`. If it exists, read its `ontology.md` and all existing node files first.
2. **Locate the scope in the code.** Find the screens, entry points and processes for the scope, then follow calls, scripts, SQL, data and configuration outward. For a whole-system run, first list the business areas, then work through them one at a time. Places business knowledge commonly hides:
   - markup and validator controls, calendar or date controls
   - code-behind, services, helpers, class libraries
   - JavaScript files and inline scripts
   - stored procedures, functions, triggers, constraints
   - lookup and calendar tables, seeded data
   - configuration settings and hard-coded constants
   - scheduled jobs, services, integrations
3. **Write node files** (format below), one per node, in the folder for its type.
4. **Write reverse links.** For every node, write a `## Linked from` section listing each node that links to it, using the reverse link names in the ontology.
5. **Write READMEs** (below).
6. **Check** (below) and report.

Follow the knowledge as far as it reaches within the scope. Include a related use case if it clearly touches the scope, and stop at ones that don't.

## Node file format

Path: `<graph folder>/<type folder>/<id>.md`. Ids are lower-case words joined by hyphens and describe the thing in business terms (`no-transport-on-sundays`, not `validate-date`).

Sections, in this order:

1. **Frontmatter:** `id`, `type`, and the links from this node, using the frontmatter keys in the ontology.
2. **`# Title`** in plain words.
3. **Content** the ontology requires for the type, under its own headings.
4. **`## Links`:** the frontmatter links as clickable relative markdown links, grouped by link name.
5. **`## Linked from`:** reverse links, as clickable relative markdown links, grouped by reverse link name.
6. **`## Evidence`:** file paths with line ranges, tables and columns, setting keys, each with a short note of what is found there.

A file that only points somewhere else isn't a valid node. Every file must contain the content its type requires.

See `references/examples.md` for a Rule, an Entity and a folder README.

## READMEs

The READMEs are the entry point to the graph for a person, usually not a technical one. That person needs to understand what is covered and how it fits together. The node files hold the detail; the READMEs give the understanding. Treat them as the most important output of a run.

**You write them, not a script.** Read the node files and write each README as prose. Rewrite them all on every run. Never create build scripts or any other tooling in the graph folder. Groupings and introductions are judgements about meaning, and a script can only list links.

### Rules for every README

1. **Orient, don't index.** A README answers "what is in here, and how does it fit together?" It is not a rendering of the links between nodes. Those live in the node files.
2. **Group by business meaning, in the order a reader needs it.** Never sort alphabetically, except for terms. Each group gets a heading and one or two sentences saying what it is about.
3. **One or two plain sentences per item**, with a link to that item's own file. Do not list the item's links to other nodes, and do not give counts ("Rules about it: 21").
4. **Mention another node only where the sentence needs it to make sense**, and then by name in the prose, e.g. "The customer books a truck…". Point to another folder's README for its subject instead of repeating it.
5. **Business language only.** No evidence, no code names, no system internals.
6. **Read it as the reader would.** Someone who reads only the READMEs, in the reading order of the root README, must come away understanding the scope: what happens, who does it, under what rules, and with what.

### What each README does

| README | Its job | How |
|---|---|---|
| `README.md` (graph root) | Explain what the graph covers and where to start | A short paragraph on the scope(s) covered. Then a reading order with one sentence per folder: use cases, rules, entities, actors, business events, external parties, terms. Then a link to `ontology.md`. |
| `use-cases/README.md` | Tell the process | Tell the use cases as a journey, in the order they happen. Say who performs each and what starts it, in the sentence. Put alternative paths (e.g. booking by phone instead of online) where they branch off. Don't list rules. Point to the rules README once. |
| `rules/README.md` | State every rule | Group rules by business subject (who qualifies, when it can happen, and so on), with a short introduction per group. One plain statement per rule, including its exceptions. This is the page to give a client who asks "what are the rules?" |
| `entities/README.md` | Explain the structure | Describe in prose how the entities relate, from the top down (what has what, what belongs to what), so a reader can picture the whole. Follow with a Mermaid diagram of the `has` links only. Then one or two sentences per entity, in the same top-down order. |
| `actors/README.md` | Say who is involved | One or two sentences per actor: who they are and what they do in this scope. |
| `business-events/README.md` | Say what sets things moving | Events in the order they occur in the process, each with what it starts, in the sentence. |
| `external-parties/README.md` | Say who else is involved | One or two sentences per party: who they are and what is exchanged with them. |
| `terms/README.md` | Glossary | Alphabetical. One definition per term. |

See `references/examples.md` for an example of a good README and of a bad one.

## Extending an existing graph

When the graph folder already exists:

- Reuse existing nodes. Before creating a node, check whether an existing one already represents it (same business meaning, perhaps under another name), and link to it instead.
- Add to an existing node's content, links and evidence when the new scope reveals more about it. Never remove what an earlier run recorded unless the code shows it to be wrong. Then correct it.
- Keep ids stable. Never rename an existing node.
- Regenerate every `Linked from` section and every README across the whole graph, not just the new nodes.

## Check before finishing

- Every node type and link used exists in the ontology.
- Every file has the content its type requires.
- Every frontmatter link points to an existing node file, and every clickable link resolves.
- Every link appears in reverse in its target's `Linked from`.
- No class, method, table, column, file or setting name appears outside Evidence sections.
- No open questions, findings, defects or recommendations appear anywhere.
- Every README follows the README rules: grouped by meaning, one or two sentences per item, no lists of links to other nodes, no counts. Read each one through as its reader would before finishing.
- The graph folder contains only `README.md`, `ontology.md` and the type folders with their node files and READMEs. There are no scripts or other files.
- Every Evidence reference exists in the source.
- No source code was modified. Files were written only inside the graph folder.

Report the scope covered and the number of nodes per type, new and changed. Do not list concerns or questions in the report.
