# Backend Map

## Purpose
Map backend module boundaries, ownership zones, and extension points relevant to enterprise MCP/CMP customization.

## Facts
- Top-level backend packages are split across:
`src/waldur_core`, `src/waldur_mastermind`, and many provider/integration apps under `src/` with names prefixed by `waldur_`.
- The repository currently includes dozens of extension modules (`extension.py`) and URL modules (`urls.py`), showing broad plugin coverage.
- Core app wiring happens through `AppConfig.ready()` in many modules, where signals, handlers, and registry hooks are connected.

## Module Boundaries (High-Level)
1. `waldur_core` (platform substrate)
- `core`: shared primitives, auth helpers, openapi customizations, base viewsets/executors/tasks.
- `structure`: org/project/resource hierarchy, service settings, permission reviews, cleanup orchestration.
- `permissions`: role and permission models + role lifecycle signals.
- `users`: invitations, user lifecycle, SCIM sync hooks.
- `logging`: event/audit models, webhook/email hooks, event subscriptions and queue tracking.
- `quotas`, `onboarding`, `media`, `user_actions`, `checklist`.

2. `waldur_mastermind` (business orchestration)
- `marketplace`: dominant orchestration domain (offerings, plans, resources, orders, usage, access endpoints).
- `billing`, `invoices`, `policy`, `proposal`, `support`, `analytics`, `notifications`, `booking`, `chat`, and marketplace-specialized integration modules.

3. Provider / Integration apps (`waldur_*`)
- Cloud/HPC/back-office connectors and adapters (OpenStack, AWS, Azure, Rancher, SLURM, VMware, OpenPortal, FreeIPA, Keycloak, etc.).
- Service backend registration is done via `SupportedServices.register_backend(...)` in provider app startup.

## Key Extension Points
1. `WaldurExtension` contract (`src/waldur_core/core/__init__.py`)
- `django_app()`, `django_urls()`, `rest_urls()`, `celery_tasks()`, `get_cleanup_executor()`, settings hooks.

2. Provider registry (`src/waldur_core/structure/registry.py`)
- Runtime mapping between service type and backend implementation.

3. Marketplace plugin manager (`src/waldur_mastermind/marketplace/plugins.py`)
- Offering-type registration for processors, component model, resource actions, import/pull hooks, limits behavior.

4. Signal bus (many `signals.py` + `apps.py`)
- Cross-module lifecycle integration without hard synchronous coupling in request handlers.

## Worker / Async Boundary
- Core executor chain model in `src/waldur_core/core/executors.py`.
- Project/resource cleanup orchestration in `src/waldur_core/structure/executors.py`.
- Major task density in:
`marketplace/tasks.py`, `proposal/tasks.py`, `marketplace_remote/tasks.py`, `support/tasks.py`, `logging/tasks.py`, `users/tasks.py`.

## Customization Zones (Enterprise-Relevant)
- Low-risk configurable zones:
Constance settings, feature flags, extension settings, additional offering types.
- Medium-risk zones:
new provider integrations, marketplace plugin registrations, policy automation extensions.
- High-coupling zones:
`marketplace/apps.py` signal graph, large task modules, and cross-module event flows.

## Assumptions
- Enterprise adoption will likely prioritize controlled customization through extensions/settings instead of deep core rewrites.
- Marketplace-centric orchestration remains the main backend domain for CMP use cases.

## Open Questions
- Which customizations must be hot-pluggable at runtime versus deployed as code extensions?
- Is per-tenant backend isolation needed beyond the current shared-app + RBAC model?
- Which signal-driven flows should be formalized into explicit service contracts for maintainability?
