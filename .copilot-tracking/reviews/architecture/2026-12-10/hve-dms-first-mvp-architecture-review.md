<!-- markdownlint-disable-file -->
# Architecture Review Record: HVE DMS First MVP

## Review Identity and Confirmed Scope

* Review slug: hve-dms-first-mvp
* Review date: 2026-12-10
* System or decision under review: HVE DMS Implementation one-job Microsoft 365 pilot.
* Confirmed focus areas: security and permission-aware grounding; reliability and operational readiness; platform/integration and publication feasibility, including cost and performance trade-offs.
* Scope confirmed by user on 2026-12-10. Decision owners are role placeholders pending P01.

## Evidence Sources and Research Artifacts

| Evidence ID | Source or artifact | Evidence state | Review use |
|-------------|--------------------|----------------|------------|
| E1 | .copilot-tracking/research/2026-12-10/hve-dms-implementation-session-context.md | Draft, synthetic evidence boundary | Session and output authority |
| E2 | .copilot-tracking/plans/2026-12-10/hve-dms-first-mvp-plan.md | Plan with gates; no implementation approval | Phase scope and acceptance |
| E3 | .copilot-tracking/prd-sessions/hve-dms-implementation-prd.md | Draft, human review pending | Requirements |
| E4 | .copilot-tracking/ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md | Proposed, unvalidated user journey | User workflow |
| E5 | .copilot-tracking/research/2026-12-10/hve-dms-implementation-research.md | Synthetic workshop research | Evidence and uncertainties |
| E6 | https://learn.microsoft.com/en-us/microsoft-iq and https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq | Microsoft guidance retrieved 2026-12-10 | IQ implications |
| E7 | https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish and https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-share-manage-agents | Microsoft guidance retrieved 2026-12-10 | Publication route distinctions |

## Context, Constraints, and Assumptions

| ID | Type | Statement | Evidence IDs | Status or owner |
|----|------|-----------|--------------|-----------------|
| CTX-1 | Context | The user selected HVE DMS Implementation and the three listed review areas; the newer HVE-C context is a separately scoped session. | E1, E2 | Confirmed for this request |
| CTX-2 | Constraint | One illustrative PM job, approved synthetic/public evidence, no production evidence in tracking, no external actions or custom Azure retrieval in Wave 1. | E1, E2, E4 | Subject to qualified human review |
| CTX-3 | Assumption | User workflow, sponsor, baseline, source owners and rules, target tenant, licenses and operational owners are not yet evidenced. | E2, E3, E4, E5 | Open; Product, sponsor, M365 Admin and Operations |
| CTX-4 | Constraint | Both Copilot Studio in Teams and a declarative Microsoft 365 Copilot agent remain candidates until P01 evidence supports a choice. | E2 | User-confirmed direction |

## Pillar Findings and Non-Findings

| Focus area or pillar | Disposition | Evidence IDs | Finding, non-finding, or unassessed limit | Priority |
|----------------------|-------------|--------------|------------------------------------------|----------|
| Security and permission-aware grounding | Finding | E1-E5 | The plan requires user-scoped retrieval and no restricted existence disclosure, but tenant-level source scoping, label behavior, trust-field authority and safe recovery have not been tested. Source identity and agent visibility must not be conflated. | High |
| Reliability and operational readiness | Finding | E2-E5 | Source/metadata failure, support staffing, accessible recovery, logging and rollback remain dependent on named owners and test evidence. Neither proposed targets nor synthetic sample results establish an SLO or production readiness. | High |
| Platform/integration and publication feasibility | Finding | E2, E3, E6, E7 | Candidate surfaces, exact artifact, licensing, channel behavior, and tenant/Partner Center state are unknown. Direct share, org catalog and public distribution have different eligibility and administrative steps. | High |
| Cost and performance | Unassessed limit | E2, E3, E5, E6 | No approved baseline, actual tenant usage, capacity, or price data support cost or performance estimates. Work IQ API use and charges must not be assumed for this MVP. | Not applicable |

## Options, Drivers, Trade-Offs, and Research Recommendation

### Decision Drivers

* Demonstrable permitted source boundary and authoritative citation/metadata, accessible workflow, viable operations, and lowest justified ownership burden.
* Product-specific license, audience and route applicability rather than general product support.

### Candidate Options

| Option | Benefits | Trade-offs | Evidence IDs | Current disposition |
|--------|----------|------------|--------------|---------------------|
| Copilot Studio in approved Teams experience | Candidate in-context channel and supported product-specific publication path | Requires tenant-specific validation of identity, source scope, metadata and channel governance | E2-E5, E7 | Viable candidate; not selected |
| Declarative Microsoft 365 Copilot agent | Candidate Microsoft 365 Copilot workflow with managed orchestration | Requires tenant licensing and exact authoring, source scope, trust field and distribution verification | E2-E5, E7 | Viable candidate; not selected |
| Custom Azure retrieval | Potential control over a separately designed retrieval layer | Additional operational and security burden; excluded from first MVP | E2, E3, E5 | Outside current scope |

### Research Recommendation

* Recommendation: Keep both confirmed candidates open; run the P01 side-by-side feasibility and workflow gate before selecting either. Use no additional IQ integration or action by assumption.
* Evidence IDs: E1-E7
* Confidence: Medium for the gate and boundary; low for relative candidate feasibility without tenant evidence.
* Rejected-alternative rationale: Custom retrieval is outside the approved first-MVP scope, not rejected as a universal architecture.
* Unresolved trade-offs: Exact channel fit, source/label behavior, display capabilities, licensing, deployment, operational costs and publication eligibility.

## Reviewer Disposition

| Recommendation or field | Disposition | Rationale | Decision owner |
|-------------------------|-------------|-----------|----------------|
| Keep both candidate surfaces through P01 | Accepted as the user's existing planning direction; implementation choice deferred | Evidence and tenant access are insufficient to select one. | Technical Lead / Product / M365 Admin |
| Do not add a separate IQ API or custom retrieval by assumption | Accepted as scope guard; later adoption deferred | General product documentation does not prove a needed or supported route for this tenant. | Technical Lead / Security |
| Internal and public publication readiness | Deferred | Exact artifact, policy, account and tenant facts require P04 verification; this review authorizes no submission. | Partner / tenant admins |

## Recommendations and Priorities

| Priority | Recommendation | Evidence IDs | Owner | Next action |
|----------|----------------|--------------|-------|-------------|
| High | Verify source and permission boundary with positive and negative tests; distinguish citation from approval. | E2-E4 | M365 Admin / Content owners / Security | Approve P01 rules, then validate in P02/P03. |
| High | Validate user workflow, sponsor, candidate platform and operating owners. | E2-E5 | Product / sponsor / Technical Lead / Operations | Complete P01 gates before implementation beyond P01. |
| High | Assess route-specific packaging, discoverability, support and tenant integration. | E2, E7 | Partner / tenant admins | Record current exact-route and account evidence in P04. |
| Medium | Check IQ availability, supported surface, identity, scope, data handling and incremental cost only if relevant. | E6 | Technical Lead / M365 Admin | Record actual evidence without expanding the source or action boundary. |

## Escalations and Human Decision Owners

| Escalation | Why human judgment is required | Decision owner | Required evidence or action |
|------------|--------------------------------|----------------|-----------------------------|
| Platform and pilot investment | Licensing, resource authority and workflow trade-offs have budget and operating consequences. | Sponsor / Product / Technical Lead | P01 evidence, estimated costs and named owner. |
| Permissions, label rules, AI safety and privacy | Protected content handling and identity scope require specialist approval. | Security / Compliance / M365 Admin | Approved data flows, permissions matrix, review and negative tests; route comprehensive security work to Security Planner. |
| Accessibility and release | A host or fallback may not meet the supported user needs. | Accessibility / release owner | Selected-host tests, remediation or an approved fallback and human release decision. |
| External route and commercial terms | Public distribution and contracts introduce separate organizational and legal commitments. | Partner / Product / counsel | Exact-route guidance, authorized account checks and, if approved, separate commercial planning. |

## ADR Links

| Significant decision | ADR path | Status | Authority note |
|----------------------|----------|--------|----------------|
| Agent surface, identity/grounding path and deployment/distribution topology | Not yet created | Deferred pending P01/P04 decisions | Accountable humans choose; create ADRs when substantive decisions are made. This review does not select or approve them. |

## Limits and Unassessed Areas

* The session, BRD and PRD are draft; no actual tenant, repository, account, license, source data, benchmark results or user observation was verified. The user's scope confirmation is not technical or human-review approval.
* Official guidance was retrieved 2026-12-10 and must be checked again for the exact artifact and route. Product-specific eligibility, Partner Center status, compliance, costs, data residency and tenant feasibility remain unverified.
* This record is advisory, not an ADR, security assessment, implementation authorization, or publication authorization.
