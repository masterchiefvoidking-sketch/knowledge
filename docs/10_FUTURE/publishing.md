# Future Repository: publishing

**Domain:** Publishing  
**Phase:** 3  
**Status:** Planned

## Mission

Implement processes and standards for making knowledge available to audiences.

## Scope

| In Scope | Out of Scope |
|---|---|
| Publication workflow management | Content rendering engines |
| Edition and version tracking | Web server infrastructure |
| Audience and channel definition | Email delivery |
| Embargo and release scheduling | Social media distribution |

## Primary Entities

Publication, Edition, Audience, Channel (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, events, qualification, communication

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `publishing.release` | inbound | Publish artifact to audience |
| `publishing.retract` | inbound | Retire a publication |
| `publishing.status` | inbound | Query publication status |

## Lifecycle

Validate → Publish → Distribute → (Retire or new Edition)
