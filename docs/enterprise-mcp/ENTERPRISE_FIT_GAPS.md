# Enterprise Fit / Gaps (MCP/CMP Direction)

## Facts
### Fit Signals
1. Strong CMP foundation
- Multi-tenant org/project/resource model is mature and central.
- Marketplace domain provides service catalog, order/resource lifecycle, usage/accounting hooks.
- Broad provider integration pattern already exists (cloud, HPC, IAM, support backends).

2. Extensibility model is explicit
- Extension contract (`WaldurExtension`) supports app, URL, settings, and scheduler injection.
- Marketplace plugin manager supports offering-type-specific processors and resource actions.

3. Enterprise governance capabilities exist
- RBAC with scoped roles and revocation lifecycle.
- Event/audit stack includes event logs, hook subscriptions, user data access logging, and revision history endpoints.
- Identity/federation features include OIDC/SAML2 integration, SCIM sync, and identity bridge patterns.

4. Operational depth
- Celery-based async orchestration with queue isolation and extensive reconciliation/cleanup schedules.
- Runtime stats endpoints for Celery/database/table-growth diagnostics.

## Gaps / Risks (Inference From Facts)
1. MCP-specific external contract is not first-class (gap)
- There is an internal chat tool framework with an `MCP-compatible` tool definition model.
- However, this appears embedded in AI assistant internals, not a repository-wide external MCP server contract for third-party clients.

2. High coupling in orchestration core (risk)
- `marketplace/apps.py` wires a large signal graph across domains.
- Heavy signal coupling can slow safe customization and increase regression risk during enterprise-specific changes.

3. API contract governance needs explicit policy (gap)
- API namespace is broad and unversioned at URL level (`/api/...`).
- Enterprise integration programs usually require stable contract tiers/versioning and deprecation policies.

4. Extension packaging is code/deploy-time (gap for some enterprise models)
- Extension loading is entry-point/package based.
- If enterprise direction requires runtime marketplace-style connector onboarding (without deployment), additional architecture may be needed.

5. Messaging model is RabbitMQ/STOMP-oriented for subscription workflows (fit + constraint)
- This is practical and implemented.
- If enterprise target requires Kafka/EventBridge/native MCP broker integration, adapter work is likely required.

## Assumptions
- “Enterprise-oriented MCP/CMP” means both:
high-confidence cloud/platform orchestration (CMP) and emerging AI/tool interoperability (MCP-like workflows).
- Existing chat tool substrate can be a seed for broader MCP-style capability exposure.

## Open Questions
1. Target protocol and boundary
- Should Waldur expose a dedicated external MCP server interface, or should MCP-like behavior remain inside chat assistant endpoints?

2. Integration lifecycle
- Must enterprise customers onboard connectors at runtime (UI/API) or is deployment-time extension registration acceptable?

3. API governance
- What stability guarantees are required for partner integrations (versioning, lifecycle, compatibility SLAs)?

4. Isolation and compliance
- Are there hard requirements for stronger tenant isolation models (data plane, execution plane, or both) beyond current RBAC + shared deployment?

5. Change safety
- Which high-coupling areas should be refactored first to reduce risk for enterprise customization (signal-heavy marketplace flows, task sprawl, identity integration surface)?
