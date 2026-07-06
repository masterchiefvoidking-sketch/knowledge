# Future Repository: library

**Domain:** Libraries  
**Phase:** 2  
**Status:** Planned

## Mission

Implement curated collections of works organized for access and use.

## Scope

| In Scope | Out of Scope |
|---|---|
| Work cataloging and metadata | Full-text document editing |
| Edition and copy tracking | Digital rights management |
| Holdings and location | Inter-library loan protocols |
| Access policies | Search engine implementation |

## Primary Entities

Work, Edition, Copy, Holding (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, search, events, resources, taxonomy, references, collections

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `taxonomy.classify` | outbound | Classify works by subject |
| `references.resolve` | outbound | Link to bibliographic sources |
| `collections.membership` | bidirectional | Group works into collections |
| `indexing.upsert` | outbound | Register works in indexes |
| `knowledge-graph.ingest` | outbound | Add works to knowledge graph |

## Lifecycle

Import (Describe) → Catalog (Relate) → Validate → Publish to catalog → Preserve
