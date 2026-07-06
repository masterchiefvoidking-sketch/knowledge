# Future Repository: discovery

**Domain:** Discovery  
**Phase:** 4  
**Status:** Planned

## Mission

Implement mechanisms for finding, surfacing, and recommending relevant knowledge.

## Scope

| In Scope | Out of Scope |
|---|---|
| Context-aware recommendation | Search engine implementation |
| Faceted browse experiences | Content analysis |
| Alert and notification rules | Push notification delivery |
| Exploration path generation | Machine learning model training |

## Primary Entities

Query, Result, Recommendation (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, search, events, memory, indexing, knowledge-graph

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `discovery.recommend` | inbound | Get recommendations for context |
| `discovery.alert` | inbound | Subscribe to knowledge alerts |
| `discovery.explore` | inbound | Explore knowledge neighborhoods |
| `indexing.query` | outbound | Query indexes for candidates |
| `knowledge-graph.traverse` | outbound | Traverse graph for related entities |

## Lifecycle

N/A — Discovery operates on published/preserved artifacts; it does not own artifact lifecycle.
