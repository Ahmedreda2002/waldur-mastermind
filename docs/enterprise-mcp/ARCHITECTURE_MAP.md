# Architecture Map (Waldur MasterMind)

## Scope
This map describes the current backend architecture as implemented in this repository, with emphasis on enterprise MCP/CMP evaluation.

## Facts
- The system is a Django monolith with a modular extension/plugin loading model.
- Extensions are discovered via Python entry points under `[project.entry-points.waldur_extensions]` in `pyproject.toml`.
- Core bootstrapping loads extensions into `INSTALLED_APPS` dynamically in `src/waldur_core/server/base_settings.py` via `WaldurExtension.get_extensions()`.
- URL registration is centralized in `src/waldur_core/server/urls.py`, where core routes are registered first, then extension routes are auto-registered when `WALDUR_CORE['EXTENSIONS_AUTOREGISTER']` is enabled.
- Background processing is Celery-based with three queues (`tasks-durable`, `heavy-durable`, `background-durable`) in `src/waldur_core/server/celery_settings.py`.
- Global periodic jobs are defined in `CELERY_BEAT_SCHEDULE` and extension jobs are merged dynamically from each extension’s `celery_tasks()`.
- The primary domain hierarchy is Organization/Customer -> Project -> Resources (plus marketplace abstractions), implemented mainly in:
`src/waldur_core/structure/models.py` and `src/waldur_mastermind/marketplace/models.py`.
- API is REST-first under `/api/`, routed via `SortedDefaultRouter` + `NestedSimpleRouter`.
- OpenAPI is generated through customized drf-spectacular pipeline (`openapi_generators.py`, `openapi_inspector.py`, `schema_hooks.py`).

## Layered View
1. Platform Core (`src/waldur_core`): auth, users, structure, permissions, quotas, logging, settings.
2. Business Core (`src/waldur_mastermind`): marketplace, billing, invoices, support, policy, proposal, analytics, chat.
3. Provider Integrations (`src/` packages prefixed with `waldur_` and marketplace provider modules): OpenStack, AWS, Azure, Rancher, SLURM, VMware, OpenPortal, Keycloak, FreeIPA, etc.
4. Runtime Infra: Django API process + Celery workers + broker (RabbitMQ/STOMP flows used by event subscriptions).

## Runtime Flow
1. Boot:
- Load base settings.
- Discover extensions from entry points.
- Extend installed apps/settings/URLs/beat tasks.

2. Request path:
- Auth middleware + DRF authentication (token/session/OIDC; plus extension auth modules such as SAML2).
- ViewSet action permissions.
- Business logic through models/services/executors.
- Event logging hooks and optional webhook/email notifications.

3. Async path:
- Executor/task dispatch for long-running provisioning/sync.
- Queue routing by task type.
- Periodic reconciliation and cleanup tasks.

## Architecture Notes For Enterprise Evaluation
- Extension architecture is strong for code-level modularity.
- Marketplace is the orchestration center and the highest coupling zone (`marketplace/apps.py`, `marketplace/models.py`, `marketplace/tasks.py`).
- Signal-driven cross-module behavior is heavily used (apps `ready()` methods wire many handlers).

## Assumptions
- Enterprise MCP/CMP direction needs strong multi-domain orchestration and integration breadth more than strict microservice decomposition.
- Existing extension model (Python package + deployment-time registration) is acceptable for at least initial enterprise customization.

## Open Questions
- Should MCP-facing capabilities be exposed as first-class external protocol endpoints, or remain internal tooling abstractions?
- What operational boundary is desired for enterprise deployments: single monolith scale-out vs service decomposition?
- Which modules are in-scope for hardening first (marketplace, identity, policy, support, chat)?
