# 04 — Discovery

Discovery is the knowledge domain concerned with finding, surfacing, and recommending relevant information.

## Scope

Knowledge defines **what discovery means** in the ecosystem. The `discovery` repository (future) will implement discovery engines.

## Discovery vs. Search

| Aspect | Search (Foundation) | Discovery (Domain) |
|---|---|---|
| Owner | search foundation | discovery repository (future) |
| Focus | Query execution and ranking | Surfacing relevant knowledge in context |
| Scope | Mechanical retrieval | Semantic recommendation and browse |
| Examples | Full-text search, faceted filter | "Related works", "You might need", topic exploration |

Search is a foundation capability. Discovery is a knowledge domain that **uses** search among other techniques.

## Discovery Mechanisms

| Mechanism | Description | Depends On |
|---|---|---|
| Search | Query-based retrieval | search foundation |
| Browse | Navigational exploration via taxonomy and collections | taxonomy, collections |
| Recommend | Context-aware suggestions | knowledge-graph, memory |
| Alert | Notification when relevant knowledge appears or changes | events, communication |
| Explore | Guided traversal of knowledge graph neighborhoods | knowledge-graph |
| Surface | Proactive presentation based on current activity | orchestrator, memory |

## Discovery Context

Discovery is always contextual. Context sources:

| Source | Context Provided |
|---|---|
| memory | Current task, recent artifacts, working focus |
| identity | User preferences, role, history |
| orchestrator | Active workflow and its knowledge needs |
| events | Recent changes in the knowledge landscape |

## Lifecycle Integration

Only artifacts in **Published** or **Preserved** status are discoverable by default. Draft and retired artifacts require explicit authority to discover.

Discovery events (`knowledge.artifact.discovered`) are recorded for analytics and recommendation refinement in the future discovery repository.

## Future Repository

See [10_FUTURE/discovery.md](../10_FUTURE/discovery.md) for the planned `discovery` repository.
