# Future Repository: encyclopedia

**Domain:** Encyclopedias  
**Phase:** 3  
**Status:** Planned

## Mission

Implement comprehensive, authoritative reference works on defined subjects.

## Scope

| In Scope | Out of Scope |
|---|---|
| Entry and article authoring | General-purpose document editing |
| Cross-reference networks | Web publishing infrastructure |
| Authority and editorial review | Content delivery networks |
| Versioned editions | Audience analytics |

## Primary Entities

Entry, Article, CrossReference (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, search, events, qualification, communication, glossary, taxonomy, publishing

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `glossary.define` | outbound | Use canonical term definitions |
| `taxonomy.classify` | outbound | Classify entries by subject |
| `publishing.release` | outbound | Publish entries to audiences |
| `citations.format` | outbound | Attribute sources in entries |
| `knowledge-graph.ingest` | outbound | Connect entries in graph |

## Lifecycle

Create → Describe → Relate (cross-references) → Validate (editorial) → Publish → Preserve
