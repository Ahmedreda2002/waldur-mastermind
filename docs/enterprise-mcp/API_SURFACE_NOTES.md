# API Surface Notes

## Facts
- Primary API namespace is `/api/` (`src/waldur_core/server/urls.py`).
- Route composition is router-driven:
core registries first, then extension-provided routes.
- API root uses sorted output via `SortedDefaultRouter` (`src/waldur_core/core/routers.py`).
- Nested resources are heavily used via `NestedSimpleRouter`.

## Authentication Surface
- Core DRF authentication classes include:
token impersonation auth, session auth, and OIDC bearer introspection (`src/waldur_core/server/base_settings.py`, `src/waldur_core/core/authentication.py`).
- Additional auth/IdP integrations exist as extensions (SAML2, social/OIDC integrations, Valimo, Keycloak modules).

## Major Endpoint Domains
1. Core governance/tenant model
- `customers`, `projects`, `users`, `permissions`, `quotas`, onboarding/checklists.

2. Marketplace/CMP domain
- Dense endpoint set under `marketplace-*` prefixes (`src/waldur_mastermind/marketplace/urls.py`).
- Service provider nested routes in `server/urls.py` expose provider-specific customer/project/user/account/reporting views.

3. Audit, eventing, and operations
- `events`, hook endpoints (`hooks-web`, `hooks-email`), event subscription APIs, system logs, email logs.
- Stats endpoints (`/api/stats/*`, plus legacy aliases).

4. AI/chat and tooling
- `chat`, `chat-quota`, `chat-tools`, `chat-sessions`, `chat-threads`, `chat-messages`.

## Metadata / Discovery Endpoints
- Public metadata endpoints for permissions, events, features, and settings:
`/api/metadata/permissions/`, `/api/metadata/events/`, `/api/metadata/features/`, `/api/metadata/settings/`.
- Configuration and feature values endpoints:
`/api/configuration/`, `/api/feature-values/`, `/api/override-settings/`.

## API Contract Generation
- OpenAPI generation is heavily customized:
endpoint filtering, operation ID control, custom schema hooks, enum extraction, pagination refactoring, polymorphic marketplace attributes.
- Main files:
`src/waldur_core/server/openapi_settings.py`,
`src/waldur_core/core/openapi_generators.py`,
`src/waldur_core/core/openapi_inspector.py`,
`src/waldur_core/core/schema_hooks.py`.

## API Behavior Notes Relevant To Enterprise
- Versioning is product-version oriented (`/api/version/`), while URL namespace itself is unversioned (`/api/...`).
- History/audit endpoints are available via history mixin for revisioned objects and are restricted to staff/support.
- Event subscription queue lifecycle is explicitly managed through API + RabbitMQ management backend.

## Assumptions
- Enterprise consumers will rely on OpenAPI-based client generation and stable operation IDs.
- API breadth is sufficient for CMP operations, but integration teams may need curated API subsets by persona/domain.

## Open Questions
- Should explicit API versioning (`/api/v1`) be introduced for long-lived enterprise contracts?
- Which endpoint families should be designated as “stable integration APIs” versus internal/admin-facing?
- Is external MCP protocol exposure required in addition to current REST + internal tool execution APIs?
