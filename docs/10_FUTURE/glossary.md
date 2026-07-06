# Future Repository: glossary

**Domain:** Glossaries  
**Phase:** 1  
**Status:** Planned — **Next recommended repository**

## Mission

Implement authoritative term definitions and vocabulary control for the ecosystem.

## Scope

| In Scope | Out of Scope |
|---|---|
| Term and definition management | Natural language processing |
| Usage notes and examples | Machine translation |
| Term versioning and history | Spell checking |
| Cross-glossary references | Thesaurus generation |

## Primary Entities

Term, Definition, UsageNote (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, search, events, standards

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `glossary.define` | inbound | Look up or define a term |
| `glossary.search` | inbound | Search terms by label or definition |
| `glossary.validate` | inbound | Check term usage against definitions |

## Lifecycle

Create (term) → Describe (definition) → Validate → Publish → Maintain (evolve)

## Why First

Glossary is the recommended first implementation repository because every other knowledge domain depends on shared vocabulary. Creating glossary first establishes the terminological foundation for taxonomy, references, and all subsequent repositories.
