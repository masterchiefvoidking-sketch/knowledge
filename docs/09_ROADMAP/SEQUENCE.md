# Repository Creation Sequence

Recommended order for creating future repositories, respecting dependencies.

## Sequence

| Order | Repository | Phase | Primary Dependencies |
|---|---|---|---|
| 1 | `glossary` | 1 | Knowledge, identity, storage |
| 2 | `taxonomy` | 1 | Knowledge, glossary |
| 3 | `references` | 1 | Knowledge, identity, storage, standards |
| 4 | `collections` | 2 | Knowledge, taxonomy |
| 5 | `library` | 2 | Knowledge, taxonomy, references, collections |
| 6 | `research` | 2 | Knowledge, references, taxonomy, collections |
| 7 | `citations` | 3 | Knowledge, references |
| 8 | `publishing` | 3 | Knowledge, qualification, communication |
| 9 | `encyclopedia` | 3 | Knowledge, glossary, taxonomy, publishing |
| 10 | `indexing` | 4 | Knowledge, search, taxonomy |
| 11 | `knowledge-graph` | 4 | Knowledge, all content repositories |
| 12 | `discovery` | 4 | Knowledge, search, indexing, knowledge-graph |
| 13 | `archives` | 5 | Knowledge, storage, governance |
| 14 | `curriculum` | 5 | Knowledge, glossary, taxonomy, publishing |

## Next Recommended Repository

**`glossary`** — See rationale in [PHASES.md](PHASES.md#phase-1--core-organization).

Glossary is first because:

- Every other domain uses defined terms
- Lowest dependency surface (identity, storage, standards)
- Smallest viable repository scope
- Immediate value for vocabulary consistency

## Dependency Graph

```
glossary ──────┬──────► taxonomy ──────┬──────► collections
               │                       │
               │                       ├──────► library
               │                       │
               │                       └──────► research
               │
references ────┼──────► citations
               │
               │                       ┌──────► publishing ──► encyclopedia
               │                       │
               └───────────────────────┤
                                       │
taxonomy + search ──► indexing ──► discovery
                                       │
all content repos ──► knowledge-graph ─┘

archives (depends on storage, governance)
curriculum (depends on glossary, taxonomy, publishing)
```

## Decision Criteria for Starting a Repository

Before creating a repository, confirm:

1. Its domain is fully defined in Knowledge
2. Its dependencies are available (prior repos or foundations)
3. There is a concrete use case requiring implementation
4. Governance has approved the repository creation
5. The repository scope is bounded to a single primary domain
