# Entity Relationships

## Universal Relation Types

These relation types apply across all knowledge domains:

| Type | Source → Target | Meaning |
|---|---|---|
| `contains` | Collection → Artifact | Membership in a grouping |
| `references` | Artifact → Artifact | Points to another artifact for support |
| `cites` | Artifact → Artifact | Formal attribution to a source |
| `defines` | Glossary Term → Concept | Establishes meaning |
| `classifies` | Taxonomy Category → Artifact | Assigns categorical identity |
| `precedes` | Artifact → Artifact | Ordering (temporal or logical) |
| `derives_from` | Artifact → Artifact | Created from or based on |
| `supersedes` | Artifact → Artifact | Replaces a prior version |
| `relates_to` | Artifact ↔ Artifact | General association |
| `part_of` | Artifact → Collection | Inverse of contains |

## Cross-Domain Patterns

### Reference Chain

```
Research Finding ──cites──► Reference ──locates──► External Source
```

### Classification Chain

```
Artifact ──classifies──► Taxonomy Category ──defines──► Glossary Term
```

### Publication Chain

```
Artifact ──contains──► Collection ──publishes──► Publication ──distributes──► Audience
```

### Learning Chain

```
Curriculum Module ──contains──► Lesson ──references──► Encyclopedia Entry
```

### Graph Pattern

```
Any Artifact ──relates_to──► Any Artifact
         │                        │
         └──── part_of ────► Knowledge Graph Subgraph
```

## Relationship Rules

1. Relations are typed — untyped links are not permitted in the model.
2. Relations are directed unless explicitly symmetric (`relates_to` may be bidirectional).
3. Relations carry provenance — who asserted the relation and when.
4. Cycles are permitted where semantically valid (e.g., mutual `relates_to`).
5. Cross-domain relations use universal types; domain-specific types extend but do not override.

## Cardinality

| Pattern | Cardinality | Example |
|---|---|---|
| Collection membership | 1:N | One collection, many artifacts |
| Citation | N:1 | Many artifacts citing one source |
| Classification | N:M | Artifacts in multiple categories |
| Supersedes | 1:1 | One artifact replaces one prior |
| Graph edge | N:M | Arbitrary connectivity |
