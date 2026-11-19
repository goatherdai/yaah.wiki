**[yaah](https://github.com/goatherdai/yaah/blob/main) wiki** — pages mirror [`docs/`](https://github.com/goatherdai/yaah/blob/main/docs)


**[[Home]]**


**Getting started**

- [[features|Features]]
- [[configuration|Configuration]]
- [[architecture|yaah Architecture]]

**Sub-agents & roles**

- [[sub-agents|Sub-agents]]
- [[agents|Agent personas]]
- [[agent-instructions|Agent Instructions — the supervision surface]]
- [[prompts|Prompt Injection Architecture]]

**Workflows**

- [[workflows|Workflows]]
- [[workflow-dsl-plan|yaah Workflow DSL — Detailed Plan]]

**Interfaces**

- [[web-ui|Web UI]]
- [[tui-components|TUI Component System]]
- [[acp|ACP (Agent Client Protocol)]]

**State & reliability**

- [[storage|Storage model: `state.db` and `trace.db]]
- [[compaction-as-sleep|Compaction and Consolidation — Expanded Design Note]]
- [[evidence-guard|Evidence guard: live recapture and threshold validation]]

**Design decisions**

- [[lazy-toolbelt-design|Lazy toolbelt design (yaah-6mi9.4)]]
- [[conflict-prevention-decision|Decision: preventive dispatch path claims]]
- [[wake-http-isolation-decision|Decision: HTTP predicates run from the yaah process]]
- [[wake-predicate-schema-decision|Decision: wait/watch predicate shape]]

**Internals & history**

- [[code-organization|Code Organization]]
- [[goatherd-parity|Shepherd parity: dispatch worlds and framework scope]]
- [[isolated-workspace-testing|Isolated workspace live test]]
- [[architecture-audit-2026-11|Architecture Audit — yaah · goatherd-runtime · goatherd-kernel · croft]]
- [[workflow-architecture-audit|Workflow DSL Architecture Audit — `internal/workflow]]
