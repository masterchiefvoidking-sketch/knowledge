# Future Repository: indexing

**Domain:** Indexes  
**Phase:** 4  
**Status:** Planned

## Mission

Implement systematic lists and locators for knowledge artifacts across domains.

## Scope

| In Scope | Out of Scope |
|---|---|
| Index entry management | Search engine implementation |
| Faceted index construction | Content analysis |
| Locator generation | Full-text indexing |
| Index versioning | Ranking algorithms |

## Primary Entities

IndexEntry, Locator, Facet (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, search, events, taxonomy

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `indexing.upsert` | inbound | Add or update index entries |
| `indexing.remove` | inbound | Remove index entries |
| `indexing.query` | inbound | Query index by facet or locator |
| `taxonomy.lookup` | outbound | Resolve classification facets |

## Lifecycle

Create (index) → Populate (from artifacts) → Validate → Publish → Maintain
