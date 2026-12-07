# Architecture

## Conceptual layers
1. **Request intake** — validates the task and required inputs.
2. **Coordinator** — selects a workflow and delegates bounded work.
3. **Worker roles** — perform specialized tasks.
4. **Knowledge layer** — supplies approved, versioned reference material.
5. **Tool adapters** — expose narrowly scoped external capabilities.
6. **Human control plane** — reviews consequential decisions and authorizes actions.
7. **Observability** — captures run identifiers, status, timing, errors, and approval records.

## Typical lifecycle
`received → validated → planned → executed → reviewed → approved → completed`

Alternative terminal or waiting states may include `rejected`, `needs_input`, and `failed`. Implementations must define allowed transitions and enforce them in code; a diagram or prompt alone is not enforcement.

## Separation of concerns
- Role files describe responsibilities and boundaries.
- Workflow files describe sequence, branching, and handoffs.
- Provider configuration contains non-secret settings.
- Secrets belong in a dedicated secret manager or protected runtime environment.
- Business data belongs in an access-controlled store, not this public repository.

## Runtime independence
No specific orchestration engine, database, model provider, or deployment platform is mandated. Adapters should isolate vendor-specific APIs from reusable role and workflow definitions.

This is a target architecture, not evidence that integrations or controls are implemented and tested.
