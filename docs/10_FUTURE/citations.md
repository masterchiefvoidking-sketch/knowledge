# Future Repository: citations

**Domain:** Citations  
**Phase:** 3  
**Status:** Planned

## Mission

Implement formal attribution linking knowledge artifacts to their sources.

## Scope

| In Scope | Out of Scope |
|---|---|
| Citation parsing and formatting | Bibliographic record management |
| Style management (APA, MLA, Chicago, etc.) | Plagiarism detection |
| Citation validation | Reference import |
| Inline and bibliography generation | Copyright enforcement |

## Primary Entities

Citation, Style, ParsedReference (from [ENTITIES.md](../01_KNOWLEDGE_MODEL/ENTITIES.md))

## Foundation Dependencies

identity, storage, events, standards, references

## Contracts

| Contract | Direction | Purpose |
|---|---|---|
| `references.resolve` | outbound | Resolve citation to source |
| `citations.parse` | inbound | Parse citation strings |
| `citations.format` | inbound | Format citations in a style |
| `citations.validate` | inbound | Validate citation completeness |

## Lifecycle

Parse → Resolve (against references) → Validate → Attach to artifact
