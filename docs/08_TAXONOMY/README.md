# 08 — Taxonomy

Taxonomy is the knowledge domain concerned with hierarchical classification schemes and controlled vocabularies for organizing knowledge.

## Scope

Knowledge defines the role of taxonomy in the ecosystem. The `taxonomy` repository (future) will implement classification schemes.

## Taxonomy Concepts

| Concept | Definition |
|---|---|
| Scheme | A named classification system (e.g., Dewey, custom subject tree) |
| Category | A node in a hierarchical scheme |
| Mapping | A correspondence between categories in different schemes |
| Facet | A dimension of classification independent of hierarchy |

## Taxonomy vs. Glossary

| Aspect | Taxonomy | Glossary |
|---|---|---|
| Structure | Hierarchical categories | Flat or lightly structured terms |
| Purpose | Classify artifacts | Define terms |
| Question answered | "What kind of thing is this?" | "What does this word mean?" |
| Future Repository | `taxonomy` | `glossary` |

Both are organizational tools. Taxonomy groups; glossary defines.

## Classification Rules

1. **Schemes are named and versioned** — Changes to a scheme are governed.
2. **Categories are hierarchical** — Parent-child relationships form trees (or directed acyclic graphs).
3. **Artifacts may have multiple classifications** — Across schemes and within a scheme.
4. **Mappings enable interoperability** — Categories in one scheme map to categories in another.
5. **Facets complement hierarchies** — Multi-dimensional classification (format, language, date) uses facets.

## Taxonomy in the Ecosystem

```
                    ┌─────────────┐
                    │   Scheme    │
                    └──────┬──────┘
                           │ contains
                    ┌──────▼──────┐
                    │  Category   │◄──── maps ────► Category (other scheme)
                    └──────┬──────┘
                           │ classifies
                    ┌──────▼──────┐
                    │  Artifact   │
                    └─────────────┘
```

## Integration Points

| Consumer | Usage |
|---|---|
| Libraries | Shelving and catalog organization |
| Research | Subject classification of findings |
| Discovery | Faceted browse and filtered search |
| Collections | Thematic grouping validation |
| Curriculum | Subject and level classification |

## Future Repository

See [10_FUTURE/taxonomy.md](../10_FUTURE/taxonomy.md) for the planned `taxonomy` repository.
