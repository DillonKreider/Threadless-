# Threadless OS — Prototype Architecture Notes

## Product boundary

Threadless is the runtime and operating environment. Model providers, tools, plugins, agents, and cognitive systems are replaceable components behind explicit interfaces.

## Default composition

```text
Operator / Workspaces
        |
Threadless Command Center
        |
Threadless Runtime
  |-- Organization (default multi-domain swarm)
  |     |-- Executive Head
  |     |-- Strategy Head -> specialists
  |     |-- Build Head -> specialists
  |     |-- Research Head -> specialists
  |     `-- Operations Head -> specialists
  |
  |-- I AM Engine (default cognition)
  |     |-- Mind Manager
  |     |-- Shadow Self
  |     |-- Belief Revision
  |     `-- Behavior Governance
  |
  |-- Continuity & Archive
  |-- Plugin Runtime
  |     |-- Life Cycle Trajectory Framework
  |     |-- IoSi / Institute
  |     `-- SiWare Marketplace
  |
  `-- Display Adapters
        |-- Web Command Center
        `-- Spatial / Headset View
```

## Key interfaces to formalize next

### CognitiveSystem
- `beforeTask(task, context) -> CognitiveAssessment`
- `reviewPlan(plan, constraints) -> ReviewResult`
- `reviewResult(result, evidence) -> ReviewResult`
- `proposeStateDelta(delta) -> ApprovalRequest`

I AM Engine is the default implementation, not a hard-coded requirement of the runtime.

### Organization
- `domains[]`, `heads[]`, `specialists[]`
- Each agent has a manifest, role, capabilities, permissions, model policy, and status.
- Heads may delegate only within inherited scope.
- Executive coordination does not bypass operator approval.

### Plugin manifest
- `id`, `name`, `version`, `publisher`
- `kind`: plugin | agent | skill | tool
- `capabilities[]`, `permissions[]`, `dependencies[]`
- `entrypoint`, `configurationSchema`, `dataAccessScopes`
- signature / integrity metadata and compatibility range

### Life Cycle Trajectory Framework
- Stage definitions and acceptance criteria
- Objective and milestone records
- Evidence references and review history
- Human approval for progression
- No progression based solely on runtime age, message count, or activity volume

### IoSi / Institute
- Consultation request: title, domain, urgency, question, context, evidence references, requested response.
- Explicit disclosure preview and operator authorization before sending.
- No automatic forwarding of raw conversation or unrelated memory.
- Human response is attributable and recorded with access controls.

### SiWare Marketplace
- Discovery, publisher verification, manifest validation, permission review, version pinning.
- Sandboxed installation and execution.
- Dependency checks, audit trail, rollback, uninstall, and revocation.
- No extension gains permissions merely by being installed.

### Continuity
- Distilled state packets rather than transcript replay.
- Separate active context, semantic records, event history, and belief state.
- Retrieval and retention policy must be explicit and configurable.
- Automated indexing/backup does not count as meaningful user retrieval.
- Pinned records may be exempt; expiry must support authorized deletion and a minimal non-content audit record.

### Head reports
- Findings, supporting evidence, uncertainty, recommendation, dependencies, risks, and required operator decision.
- Clearly distinguish observed facts, inferences, and proposals.
- Decision receipts expose structured evidence and outcome—not hidden chain-of-thought.

## Prototype implementation status

The supplied build is a static browser prototype. Its local interactions demonstrate product flow only. It does not implement the runtime interfaces above, persistent server storage, live agent execution, model APIs, external Institute delivery, marketplace package installation, or WebXR.
