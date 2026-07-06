# Future Repository: taxonomy

**Domain:** Taxonomies  
**Phase:** 1  
**Status:** Planned

## Mission

Implement hierarchical classification schemes and category management.

## Scope

| In Scope | Out of Scope |
|---|---|
| Scheme and category management | Term definition (glossary domain) |
| Hierarchical tree operations | Search ranking |
| Cross-scheme mapping | Content tagging UI |
| Facet definitions | Auto-classification AI |

## Primary Entities

Category, Scheme, Mapping (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, search, events, glossary

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `taxonomy.classify` | inbound | Assign categories to artifacts |
| `taxonomy.lookup` | inbound | Query category hierarchy |
| `taxonomy.map` | inbound | Map between schemes |
| `glossary.define` | outbound | Align category labels with terms |

## Lifecycle

Create (scheme) → Describe (categories) → Validate → Publish → Maintain (evolve)
