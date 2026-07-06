# Repository Architecture

How future specialized repositories relate to the Knowledge Kingdom.

## Repository Pattern

Each future repository follows a common pattern:

```
┌──────────────────────────────────┐
│     Domain Repository            │
│                                  │
│  ┌────────────┐  ┌────────────┐  │
│  │  Domain    │  │  Domain    │  │
│  │  Schema    │  │  Logic     │  │
│  └─────┬──────┘  └─────┬──────┘  │
│        │               │         │
│  ┌─────▼───────────────▼──────┐  │
│  │   Foundation Adapters      │  │
│  └─────────────┬──────────────┘  │
└────────────────┼────────────────┘
                 │
    ┌────────────▼────────────┐
    │  Ecosystem Foundations  │
    └─────────────────────────┘
```

| Component | Responsibility |
|---|---|
| Domain Schema | Maps kingdom entities to concrete data structures |
| Domain Logic | Implements domain-specific operations and workflows |
| Foundation Adapters | Connects domain logic to ecosystem foundations |

## Repository Registration

Each repository registers with the **registry** foundation:

- Repository name and domain scope
- Supported entity types and operations
- Contract endpoints for cross-repository interaction
- Lifecycle event subscriptions and publications

## Cross-Repository Interaction

Repositories interact through **contracts**, not direct dependencies:

| Interaction | Example | Contract Type |
|---|---|---|
| Citation resolution | research → citations | `citations.resolve` |
| Classification lookup | library → taxonomy | `taxonomy.classify` |
| Term definition | any → glossary | `glossary.define` |
| Index update | any → indexing | `indexing.upsert` |
| Graph enrichment | any → knowledge-graph | `knowledge-graph.ingest` |

Contract specifications will be defined when repositories are created. Knowledge defines the semantic intent; contracts define the mechanical interface.

## Repository Independence

Each repository:

- Owns its domain implementation
- Consumes foundations directly for mechanical concerns
- References Knowledge for semantic definitions
- Interacts with sibling repositories only through contracts
- Does not modify Knowledge definitions (proposes changes through governance)
