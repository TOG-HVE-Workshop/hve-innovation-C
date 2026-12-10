<!-- markdownlint-disable-file -->
# HVE DMS First MVP Architecture Design Plan

* Date: 2026-12-10
* Status: Draft for qualified human review; no implementation, deployment, account change, or publication is authorized.
* Session: `hve-dms-implementation`, explicitly selected over the newer, separately scoped HVE-C session.
* Authority: [First MVP implementation plan](../../plans/2026-12-10/hve-dms-first-mvp-plan.md); requirements and experience are draft inputs, not approvals.

## Outcome and Boundary

The illustrative Project Manager finds and verifies an approved fixed-price kickoff template in up to three owner-approved SharePoint libraries. The agent returns an accessible citation with available trust context, or a safe uncertainty response and an owned human route. The scenario and benefits are not validated user research.

Only synthetic, public, or explicitly approved workshop evidence belongs in tracking. Production content, credentials, personal or sensitive data stay in their controlled source systems. Wave 1 excludes external sharing, external actions, custom Azure retrieval, broad migration, and additional journeys. Copilot Studio in Teams and a declarative Microsoft 365 Copilot agent remain candidates until P01; no platform is selected here.

## Logical Cloud Architecture

```text
Project Manager
    |
    v
Selected Microsoft 365 experience and agent (P01 choice; P02 configuration)
    | signed-in user context; source boundary and controls require verification
    v
Approved SharePoint libraries (source-of-record documents and trust metadata)
    |
    v
Citation + permitted trust fields OR safe uncertainty and human support
    |
    +--> Named content-correction route using source identity, not document body

Admin / content owners: access, labels, source authority, change and audit controls
Operations: approved minimized telemetry, incident response, disable and rollback
P04: separate route assessment; no package submission or publication
```

This is a logical target, not proof of a deployable integration. Microsoft 365 identity, SharePoint access, agent knowledge and channel behavior, metadata presentation, processing location, logging and operational controls must be verified for the selected tenant and artifact. No custom API, independent search index, database, Azure deployment, or IQ API is assumed. The platform may use managed services internally; this plan does not assert their runtime topology or data residency.

### Trust and Information Flows

1. A permitted pilot user asks through the selected surface. The agent must search only the approved library boundary under the user's effective access, including relevant label controls. Test this property; do not infer it from an agent's visibility or an admin's access.
2. Source content is untrusted evidence, not instructions. Ground a response in accessible source evidence and separate citation from claims of approval, currency, intended-use fit, and recipient access.
3. If evidence or metadata is absent, conflicting, inaccessible, or a dependency fails, do not invent facts or confirm a restricted item's existence. Offer a safe next step; a denied source and an absent source may require the same outward no-accessible-match message. Explicit service failure may be shown only without exposing protected existence or metadata.
4. An outdated-source report references the permitted source identity and routes to the named owner without copying content. No Wave 1 external action is exposed. A future consequential action needs a specific preview, recipient authorization, and explicit confirmation before execution.
5. Record only approved minimized outcome and failure signals. Verify vendor-managed logging, retention, data location, access, and policy separately; excluding content from project telemetry does not establish vendor log contents.

## Architecture by Implementation Phase

### P01: Qualify the One-Job Pilot

* Approach: Validate the task and baseline with a representative Project Manager; name the sponsor, Product, library, technical, security, and operations decision owners. Approve source authority, labels, permitted identities, and the 85% connection versus 100% accepted-scope metadata question before connecting sources.
* Cloud architecture: Map the target tenant, candidate agent and host, three proposed libraries, identity/consent path, native knowledge scope, source fields, and support path. Demonstrate feasibility with synthetic evidence and authorized tenant owners, not production access assumed by the plan.
* Trade-off: Copilot Studio in Teams offers a candidate channel-oriented authoring route; a declarative agent uses the Microsoft 365 Copilot experience. The exact experience, licensing, trust-field rendering, supported authentication, and source scoping differ and require a side-by-side capability check. Neither is preselected. Custom retrieval offers control but adds cost and operations and is outside this MVP.
* Well-Architected: Security depends on identity, label and source-boundary evidence; reliability and operations depend on named owners and recovery; cost and performance need license/capacity inputs and a baseline rather than promised figures.
* Exit evidence: P01-T01 to P01-T03 and AC-MVP-001/002 as applicable: validated job, sponsor/resource authority, approved source and permission rules, named owners, chosen supported surface and tenant/license evidence. Negative permission tests are later evidenced in P02/P03; do not represent the full AC-MVP-002 as already passed merely from approval.

### P02: Deliver Trusted Source Finding

* Approach: On the P01-selected surface, configure only approved source knowledge; verify actual caller identity and effective permissions, source scoping, label behavior, citation and trust-field display. Present supported results, uncertainty, source-link opening, an owned correction route, and no external action.
* Cloud architecture: Selected managed agent/host invokes the supported source-grounding path into approved SharePoint; authorized source metadata and links flow back to the user. Source access and agent access are separate. Do not copy production documents into the tracking repository or embed uploaded content as a substitute for permission-aware source access.
* Trade-off: A native grounding path reduces custom infrastructure, but may not expose all authority fields or enforce the desired source boundary on the chosen surface. An approved text fallback can address a display limitation; it cannot substitute for authorization, verified source provenance, or a missing control. Reject the surface or return to P01 if required behavior cannot be demonstrated.
* Well-Architected: Security includes negative access tests and untrusted-content isolation; reliability requires no-answer and dependency-failure routes; cost/performance are bounded by actual licensing and measured pilot usage, not an assumed SLO.
* Exit evidence: P02-T01 to P02-T03, plan FR-001 through FR-006 and AC-MVP-002/003/005: positive and negative permission behavior, citation and trust states, owned recovery, and a test proving no external action.

### P03: Validate and Operate the Internal Pilot

* Approach: Exercise the existing 20-question synthetic workbook with owner-approved one-job coverage, adding at most five permitted missing-condition cases. Check approved versus archived, metadata gaps/conflicts, inaccessible and recipient-access cases, no answer, service failure, and no external action. A representative user and accessibility reviewer test the selected surface.
* Cloud architecture: The target tenant and selected host are the test boundary. Capture only approved, minimized evidence outside production content; verify incident handling, source correction, ownership, monitoring, disable and rollback for the selected deployment. Do not assume telemetry or availability features not verified in the tenant.
* Trade-off: Managed host interfaces reduce custom maintenance but restrict control over interaction states and observability. Test the actual host independently, document unsupported behavior, and use an approved accessible fallback or reject it.
* Well-Architected: Reliability and operational excellence require a staffed recovery path, change control, rollback and error visibility. Security and accessibility outcomes are release gates, not averaged away by aggregate benchmark scores. Approve performance and accuracy measures before use; no existing threshold is accepted by this design.
* Exit evidence: P03-T01 to P03-T03 and AC-MVP-002 through AC-MVP-006: recorded permission, grounding, usability and accessibility tests; minimized telemetry; named operating owners; and separate human release approval. A pilot release needs separate authorization.

### P04: Assess Distribution Readiness

* Approach: After P01-T03 and P03-T03, identify the exact tested artifact, authoring tool, audience, channel and route. Have authorized owners check current Microsoft guidance, account state where applicable, tenant controls, and support arrangements. Record missing evidence as provisional.
* Cloud architecture: Compare direct pilot sharing, administrator-reviewed organization catalog, and an eligible public Marketplace route as separate delivery paths. Determine which package and version are actually supported; installation, audience assignment, user sign-in, consent, knowledge access, backend connections and admin governance are distinct integration steps. An organization catalog listing does not grant source permissions.
* Trade-off: Internal sharing is smaller and easier to contain but does not establish org-catalog or public discoverability. Public distribution adds publisher/account, security, support, legal, packaging and customer onboarding obligations, and may require a different eligible artifact. A tested package does not establish certification or publication.
* Well-Architected: Operational excellence requires support, versioning, known limitations, incident and retirement ownership. Security requires least privilege, source/tenant boundaries and separately reviewed data handling. Compare costs only after licenses, offer route and expected use are known.
* Exit evidence: P04-T01/T02 and AC-MVP-007: dated route-specific guidance; identity/version and supported package checks; authorized admin and, for applicable public routes, Partner Center verification; explicit gap and owner register. No submission, deployment, certification, or publication is part of this phase.

## Candidate Surface Decision Matrix

| Decision driver | Copilot Studio in an approved Teams experience | Declarative Microsoft 365 Copilot agent | Evidence / owner |
|-----------------|-----------------------------------------------|----------------------------------------|------------------|
| Workflow fit and accessibility | Candidate; actual invocation and host behavior untested | Candidate; actual invocation and host behavior untested | Product, representative PM and Accessibility; P01-T01/T03 |
| Source scope, signed-in identity and labels | Must verify exact knowledge path and tenant policy | Must verify exact knowledge path and tenant policy | M365 Admin, Security, Content owners; P01-T02/T03 |
| Citation and status, owner, review and classification fields | Must demonstrate required fields or approved accessible fallback | Must demonstrate required fields or approved accessible fallback | Technical Lead and Content owners; P01-T03 |
| Licensing, capacity, deployment and support | Tenant-specific costs and channel permissions unverified | Tenant-specific costs and agent availability unverified | Technical Lead, M365 Admin and Operations; P01-T03 |
| Distribution | Check Copilot Studio channel-specific route for actual artifact | Check actual authoring tool's direct-share and org-catalog route | Partner and tenant admins; P04 |

Neither option is selected, approved, or rejected by this plan. If neither satisfies the job and safeguards, stop and request a new evidence-backed direction.

## Publication Readiness Checklist

All rows are **unverified for this product**. They are assessment work, not permission to publish.

| Area | Evidence to obtain | Accountable role | Gate |
|------|--------------------|------------------|------|
| Route and packaging | Exact artifact type, authoring tool, audience, supported host, package format and current schema; tested version and any separately hosted component. Verify route-specific rules rather than assuming a standalone agent qualifies as a public plugin. | Technical Lead / publishing owner | P04-T01 |
| Discoverability | Accurate name, short description, icon and supported experiences; distinguish direct sharing, organization catalog review, and a public listing. Verify the actual channel and required assets. | Product / tenant admin | P04-T01/T02 |
| Supportability | Named support and escalation contacts, accessible documentation, known limitations, update/version and rollback ownership, incident and offboarding process; privacy and terms links as required for the selected route. | Operations / Product / counsel | P03-T03, P04-T02 |
| Integration and governance | Target tenant and admin policies; identity, user access, consent, source permissions/labels, supported experiences, connector or endpoint setup, residency, retention and lifecycle; test a representative user in the target experience. | M365 Admin / Security / Technical Lead | P01-T03, P03, P04-T02 |
| Public Marketplace | Determine whether the exact artifact supports a documented public route; authorized owners verify publisher enrollment, seller roles, offer/package, listing assets, certification evidence and customer setup. No account or eligibility facts are supplied. | Partner Center owner / Product / counsel | P04-T01/T02 |
| Commerce | Pricing, offer economics, entitlements, tax, legal and co-sell are not required for this internal pilot. If a separate external commercial route is approved, commission a shared monetization plan and qualified reviews. | Product / Commercial / qualified advisers | Separate approval |

Microsoft documentation retrieved 2026-12-10: [distribution routes](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish), [Agent Builder sharing and catalog](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-share-manage-agents), [Copilot Studio Teams channel](https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-add-bot-to-microsoft-teams), and [public plugin publication](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/publish-plugin-publicly). Recheck exact-route requirements before P04. The documented public plugin path is for an eligible tested plugin; it does not prove that either candidate or an unpackaged agent qualifies.

## Microsoft IQ Implications

Microsoft describes IQ as a family including Work IQ, Fabric IQ, Foundry IQ and Web IQ ([Microsoft IQ](https://learn.microsoft.com/en-us/microsoft-iq), retrieved 2026-12-10). Work IQ is potentially relevant to Microsoft 365 organizational context and describes user-scoped access and governance ([Work IQ overview](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq), retrieved 2026-12-10). That general description does **not** establish that the chosen candidate can enforce the three-library boundary, expose required trust metadata, meet no-disclosure tests, or is available and licensed in the target tenant.

Do not add an IQ API, MCP tool, workspace, connector, write action, external knowledge source, or separate Foundry/Fabric service by assumption. In P01, the Technical Lead and M365 Admin should check whether the chosen authoring/grounding path uses or exposes IQ capabilities, its release status, permissions, source scoping, data handling, licensing and incremental cost. Enable no additional data or action scope without an explicit decision. Foundry IQ and Fabric IQ may warrant later evaluation for separately approved knowledge or data work; Web IQ is outside the approved internal source boundary. No IQ product is required or ruled out by the present evidence.

## Open Decisions and Human Review

| Open item | Decision owner | Required evidence or stop |
|-----------|----------------|---------------------------|
| Sponsor, baseline, representative user and resources | Sponsor / Product Owner | Validate the actual job and authorize pilot resources; stop P02 if missing. |
| Libraries, permissions, labels and authority metadata | Content owners / M365 Admin / Compliance | Approve the matrix and resolve the metadata threshold; stop source connection and reject misleading approval claims. |
| Agent surface, tenant, licenses and trust-field exposure | Technical Lead / M365 Admin | Demonstrate supported path for both candidates; stop if neither passes. |
| Support, accessible handoff and release | Operations / Accessibility / release owner | Name staffed routes, review tests, logging and rollback; no pilot release without approval. |
| Agent Store and Marketplace applicability | Partner / tenant admins | Verify exact artifact and account state; keep readiness provisional and do not submit. |
| Security, privacy, RAI and accessibility | Qualified domain reviewers | Review architecture, data flows and tests independently; this plan is not a compliance determination. |

Significant platform, deployment or identity decisions remain deferred. Record an ADR only after the accountable human decides; no ADR here asserts a choice.

## Sources

* [Session context and output roots](../../research/2026-12-10/hve-dms-implementation-session-context.md)
* [MVP implementation plan](../../plans/2026-12-10/hve-dms-first-mvp-plan.md)
* [Synthetic workshop research](../../research/2026-12-10/hve-dms-implementation-research.md)
* [Draft BRD](../../brd-sessions/hve-dms-implementation-brd.md) and [draft PRD](../../prd-sessions/hve-dms-implementation-prd.md)
* [Experience journey](../../ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md), [accessibility plan](../../accessibility/hve-dms-implementation/experience-plan.md) and [RAI plan](../../rai-plans/hve-dms-implementation/rai-plan.md)
* [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/architecture/framework/), retrieved 2026-12-10; use the pillars as review lenses, not evidence that an Azure deployment is required.

## Human Review

* [ ] Reviewed and validated by a qualified human reviewer.
