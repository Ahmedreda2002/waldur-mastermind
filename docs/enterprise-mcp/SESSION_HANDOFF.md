# Session Handoff (Enterprise MCP/CMP Mapping)

## What Was Analyzed
- Repository bootstrapping and extension architecture:
  - `pyproject.toml`
  - `src/waldur_core/core/__init__.py`
  - `src/waldur_core/server/base_settings.py`
  - `src/waldur_core/server/urls.py`
  - `src/waldur_core/server/celery_settings.py`
  - `src/waldur_core/server/celeryconf.py`
- Core backend/domain boundaries:
  - `src/waldur_core/structure/models.py`
  - `src/waldur_core/structure/apps.py`
  - `src/waldur_core/permissions/models.py`
  - `src/waldur_core/core/authentication.py`
  - `src/waldur_core/logging/models.py`
  - `src/waldur_core/logging/views.py`
- Business orchestration and integrations:
  - `src/waldur_mastermind/marketplace/models.py`
  - `src/waldur_mastermind/marketplace/apps.py`
  - `src/waldur_mastermind/marketplace/plugins.py`
  - representative integration modules (`openstack`, `marketplace_openstack`, `marketplace_remote`, `marketplace_site_agent`, etc.)
- API/OpenAPI surface and schema customization:
  - `src/waldur_core/server/openapi_settings.py`
  - `src/waldur_core/core/openapi_generators.py`
  - `src/waldur_core/core/openapi_inspector.py`
  - `src/waldur_core/core/schema_hooks.py`
- Operational/docs references:
  - `docs/admin/scheduled.md`
  - `docs/guides/openapi.md`
  - `docs/guides/event-subscription-queues.md`
  - `docs/identity-bridge.md`
  - `docs/user-data-access-tracking.md`

## What Files Were Changed
- Created:
  - `docs/enterprise-mcp/ARCHITECTURE_MAP.md`
  - `docs/enterprise-mcp/BACKEND_MAP.md`
  - `docs/enterprise-mcp/API_SURFACE_NOTES.md`
  - `docs/enterprise-mcp/ENTERPRISE_FIT_GAPS.md`
  - `docs/enterprise-mcp/SESSION_HANDOFF.md` (this file)
- No production/backend code files were modified.

## What Remains To Do
- Expand mapping depth from high-level to module-level call paths for:
  - marketplace order/resource lifecycle
  - identity/federation flows (OIDC/SAML2/SCIM/identity bridge)
  - eventing and async reconciliation flows
- Add explicit fit-gap matrix by enterprise capability area (governance, integration, runtime ops, compliance, API lifecycle).
- Identify concrete candidate customization packages (low/medium/high risk) with probable effort bands.
- Propose phased implementation options for MCP-facing architecture (internal-only vs external protocol surface).

## Open Questions
- Should Waldur expose an external MCP server/protocol interface, or keep MCP-like tooling internal to chat/tool APIs?
- Is deployment-time plugin registration sufficient, or is runtime connector onboarding required?
- Do enterprise consumers need URL-level API versioning and contract tiers?
- What tenant isolation/compliance guarantees are required beyond current RBAC/shared deployment model?
- Which coupling hotspots should be refactored first to reduce enterprise customization risk?

## Risks / Assumptions
- Assumption: Current evaluation is architecture/fit-gap oriented, not feature delivery.
- Assumption: Existing extension model is acceptable for initial enterprise customization.
- Risk: Heavy signal coupling (especially around marketplace) can raise regression risk during deep customization.
- Risk: API breadth without explicit contract tiering/version policy may hinder external partner integrations.
- Risk: MCP externalization path is not yet defined; current “MCP-compatible” tooling appears mostly internal.
