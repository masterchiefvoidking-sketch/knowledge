# Future Repository: knowledge-graph

**Domain:** Knowledge Graphs  
**Phase:** 4  
**Status:** Planned

## Mission

Implement networked representations of entities and their relationships across all knowledge domains.

## Scope

| In Scope | Out of Scope |
|---|---|
| Node and edge management | Graph database infrastructure |
| Subgraph extraction | Graph neural network training |
| Relationship inference rules | Visualization rendering |
| Graph query interfaces | Entity resolution AI |

## Primary Entities

Node, Edge, Subgraph (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, search, events, reasoning, all content repositories

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `knowledge-graph.ingest` | inbound | Add entities and relations |
| `knowledge-graph.traverse` | inbound | Query graph neighborhoods |
| `knowledge-graph.extract` | inbound | Extract subgraph by criteria |
| `reasoning.infer` | outbound | Apply inference rules to graph |

## Lifecycle

Ingest (from repositories) → Relate → Validate → Publish (make queryable)

The knowledge graph is primarily populated by other repositories through the `knowledge-graph.ingest` contract rather than through direct authoring.
