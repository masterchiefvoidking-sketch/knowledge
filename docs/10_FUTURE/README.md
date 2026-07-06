# 10 — Future Repositories

Plans for specialized repositories that will implement knowledge domains. These are **plans only** — no implementations exist.

## Repository Index

| Repository | Domain | Plan |
|---|---|---|
| [library](library.md) | Libraries | Curated works and access |
| [encyclopedia](encyclopedia.md) | Encyclopedias | Authoritative reference works |
| [research](research.md) | Research | Inquiry and findings |
| [references](references.md) | References | Bibliographic sources |
| [citations](citations.md) | Citations | Formal attribution |
| [taxonomy](taxonomy.md) | Taxonomies | Classification schemes |
| [glossary](glossary.md) | Glossaries | Term definitions |
| [indexing](indexing.md) | Indexes | Systematic locators |
| [collections](collections.md) | Collections | Purposeful groupings |
| [archives](archives.md) | Archives | Long-term preservation |
| [publishing](publishing.md) | Publishing | Audience release |
| [curriculum](curriculum.md) | Curriculum | Learning paths |
| [discovery](discovery.md) | Discovery | Surfacing and recommendation |
| [knowledge-graph](knowledge-graph.md) | Knowledge Graphs | Entity-relationship networks |

## Common Repository Structure

Each future repository will follow this documentation-first pattern:

```
<repository>/
├── README.md           # Domain scope and mission
├── docs/
│   ├── MODEL.md        # Domain-specific entity schemas
│   ├── LIFECYCLE.md    # Domain-specific lifecycle rules
│   ├── CONTRACTS.md    # Inter-repository interfaces
│   └── ARCHITECTURE.md # Implementation architecture
└── repair/
    └── BASELINE_RESULT.md
```

Runtime code, when added, lives outside `docs/` and follows the repository's own conventions.

## Creation Process

1. Domain definition exists in Knowledge (done for all 14)
2. Repository plan reviewed (this section)
3. Governance approves creation
4. Repository scaffolded with documentation
5. Foundation adapters implemented
6. Domain logic implemented
7. Contracts published to registry

See [09_ROADMAP/SEQUENCE.md](../09_ROADMAP/SEQUENCE.md) for recommended creation order.
