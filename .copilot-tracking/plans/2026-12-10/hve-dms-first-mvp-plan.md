<!-- markdownlint-disable-file -->
# RPI Plan: HVE DMS First MVP

## Task Metadata

* Task ID: `hve-dms-first-mvp`
* Task slug: `hve-dms-first-mvp`
* Plan date: 2026-12-10

## Executive Summary

* Bottom line: Plan one internal job: a Project Manager finds the approved fixed-price project kickoff template, verifies its source and trust context, and opens it for delivery work.
* Why this matters: The synthetic workshop evidence identifies uncertain document authority, duplicate versions, and missing governance metadata as risks in client-delivery work.
* Planning result: The staged plan is complete and its standard critique passed. P01 is the only eligible implementation starting point if separately authorized; later MVP work and any publication route remain gated by evidence and human decisions.
* Confidence and uncertainty: The workshop supports this as an illustrative, synthetic-evidence job, not as observed user research. Licensing, tenant feasibility, source permissions, label rules, and user behavior remain unverified.
* Acceptance gates: The criteria are explicit, but none are claimed as passed; owner approvals and later implementation evidence are required.

### What You May Not Know

* The task-specific session context, BRD, and PRD are drafts; their human-review checkboxes remain open. The UX journey explicitly says the task and proposed flow require validation with a representative Project Manager.
* Copilot Studio and a declarative Microsoft 365 Copilot agent remain candidates until tenant, licensing, capability, and user-workflow evidence selects a primary surface.
* Microsoft Learn guidance retrieved on 2026-12-10 distinguishes Agent Builder direct sharing and organization-catalog publication from public Marketplace plugin publication. Neither account nor target-tenant readiness is established for this product.
* The plan will use only synthetic or approved public workshop evidence. Production and sensitive documents remain in their approved controlled systems.

## Phase Checklist

### After

```mermaid
flowchart LR
    accTitle: After: the kickoff-template job returns a trusted source or a human route
    accDescr: A Project Manager asks a selected Microsoft 365 agent, which searches approved SharePoint libraries, returns a cited result or escalates uncertainty, and is checked through a pilot evaluation and a separate publication-readiness record.
    subgraph tenant["`<code>Microsoft 365 pilot tenant, to be verified in P01</code>`"]
        pm["Project Manager"]
        libraries["Three approved SharePoint libraries"]
        agent["`**Selected Microsoft 365 agent**`
        searches with the signed-in user's access
        new · P01, P02`"]
        owner["Named human content or service owner"]
        evaluation["`**Pilot evaluation**`
        checks the one-job outcome and safeguards
        new · P03`"]
    end
    subgraph changes["`<code>.copilot-tracking/changes/2026-12-10/</code>
    new folder · P03`"]
        changesRecord["`**<code>hve-dms-first-mvp-changes.md</code>**
        records implementation and test evidence
        new · P03`"]
    end
    subgraph readiness["`<code>.copilot-tracking/details/2026-12-10/</code>
    new folder · P04`"]
        readinessRecord["`**<code>hve-dms-first-mvp-publishing-readiness.md</code>**
        records provisional route evidence and gaps
        new · P04`"]
    end
    pm -->|asks for the approved template| agent
    agent -->|retrieves permitted sources from| libraries
    agent -->|returns citations or uncertainty to| pm
    agent -->|escalates unresolved cases to| owner
    evaluation -.->|tests| agent
    evaluation -->|records results in| changesRecord
    owner -.->|checks route evidence for| agent
    owner -->|records route evidence in| readinessRecord
    classDef new stroke-dasharray: 6 4,stroke-width:2px
    class agent,evaluation,changes,changesRecord,readiness,readinessRecord new
```

Key: arrows point from a part to what it uses; dotted arrows, tests and docs; dashed border, new; each tag names the phases that make the change.

The Project Manager asks for one approved kickoff template; the selected agent searches only approved, permitted SharePoint sources and returns citations or a safe uncertainty response. P03 validates that journey and records evidence, while P04 separately records provisional Marketplace and Agent Store route findings. The implementation target tenant and repository location must be confirmed in P01; this plan does not choose or configure them.

<!-- rpi:phase id=P01 -->
### [ ] P01: Qualify the one-job pilot

Goals:
* Confirm the illustrative kickoff-template job, safe source boundary, accountable owners, and feasible Microsoft 365 surface so later work does not assume unapproved user behavior, permissions, or platform capabilities.

Dependencies:
* None.

Changes in the map: Selects the Microsoft 365 agent surface and pilot boundary used by the new agent.

<!-- rpi:task id=P01-T01 -->
#### [ ] P01-T01: Validate the Project Manager job and outcome

Goals:
* Establish a user-validated completion condition for finding and verifying the approved fixed-price kickoff template, including what the delivery recipient needs to trust and open the source.

Requirements:
* Plan requirements: `FR-001`, `NFR-002`, and `AC-MVP-001`.
* `BRD-2026-12-001 BG-001, FR-001, FR-006` ([.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md)) and `PRD-2026-12-001 GOAL-001, FR-010, AC-012` ([.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md)).
* `research C20-C31, D6, D9`: use the kickoff-template scenario as synthetic workshop evidence, not as observed user research.
* A representative Project Manager validates the trigger, current steps, verification needed, and completion condition with a synthetic or approved non-sensitive artifact; any delivery-recipient check remains part of this same handoff job.
* Name the sponsor or delegated decision owner and confirm decision authority, budget/resource ownership, and pilot sponsorship; stop before P02 if no accountable sponsor is assigned.
* Record baseline method and task-success evidence before comparing outcomes; do not adopt the proposed three-minute target or claim benefit without approval from the named Product Owner or sponsor.
* Record the validated workflow, baseline method, named sponsor/decision authority, resource ownership, and unresolved assumptions in `.copilot-tracking/changes/2026-12-10/hve-dms-first-mvp-changes.md`; satisfy `AC-MVP-001` before P02 begins.

Details:
* The supplied sources describe the job but explicitly say that no direct Project Manager observation or measured baseline exists. A result is ready for subsequent work only when its assumed steps and evidence gaps are recorded; a failed validation returns to product planning rather than expanding into other personas' jobs.

References:
* [.copilot-tracking/ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md](../../ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md): scenario, evidence labels, validation priorities, and unresolved workflow assumptions.
* [.copilot-tracking/dt/hve-dms-implementation/method-01-scope-boundaries.md](../../dt/hve-dms-implementation/method-01-scope-boundaries.md) and [.copilot-tracking/dt/hve-dms-implementation/method-02-research/research-plan.md](../../dt/hve-dms-implementation/method-02-research/research-plan.md): handoff moment and research method.

Dependencies:
* None.

<!-- rpi:task id=P01-T02 -->
#### [ ] P01-T02: Approve the pilot sources and trust rules

Goals:
* Define an approved three-library content boundary and source-authority rules that prevent restricted or untrustworthy material from being treated as an approved answer.

Requirements:
* Plan requirements: `FR-002`, `FR-003`, `NFR-001`, and `AC-MVP-002`.
* `BRD-2026-12-001 BR-001, BR-002, BR-003, BR-006, CON-003, CON-004` ([.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md)) and `PRD-2026-12-001 FR-001, FR-003, FR-004, NFR-005, NFR-006` ([.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md)).
* `research C22-C24, C27, D6`: restrict the pilot to Policies and Standards, Delivery Templates, and Sales Enablement, subject to owner approval.
* Named library owners approve which statuses, labels, metadata, and review dates establish eligibility; resolve the proposed 85% connection gate versus 100% accepted-scope completeness with Product and Technical owners rather than choosing an unsupported threshold.
* The M365 administrator and Compliance/HR approve the permission and sensitivity matrix, recipient-access handling, and any exclusions before sources are connected; Highly Confidential and HR-restricted sources remain excluded unless separately approved.
* Record the approved source boundary, metadata rules, and permission evidence in `.copilot-tracking/changes/2026-12-10/hve-dms-first-mvp-changes.md`; satisfy `AC-MVP-002` before P02 begins.

Details:
* Missing or contradictory approval, owner, version, review-date, or classification metadata must not be silently promoted to an authoritative source. Keep production documents in controlled Microsoft 365 systems; use only approved synthetic fixtures in this repository.

References:
* [.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md): BR-001 through BR-007 and AC-001 through AC-002.
* [.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md): data and AI guardrails, known failure cases, and OQ-003 through OQ-005.
* [.copilot-tracking/rai-plans/hve-dms-implementation/rai-plan.md](../../rai-plans/hve-dms-implementation/rai-plan.md): permission mismatch, source authority, and title non-disclosure controls; draft handoff only.

Dependencies:
* P01-T01.

<!-- rpi:task id=P01-T03 -->
#### [ ] P01-T03: Select a feasible Microsoft 365 surface

Goals:
* Choose one primary internal surface from the two retained candidates only after its tenant, licensing, access, metadata, citation, human-handoff, and user-workflow requirements are evidenced.

Requirements:
* Plan requirements: `FR-001`, `FR-003`, `NFR-003`, and `AC-MVP-007`.
* `BRD-2026-12-001 CON-001, CON-005, CON-007` ([.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md)) and `PRD-2026-12-001 FR-001, FR-009, NFR-018, NFR-019, NFR-021` ([.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md)).
* `research C27, D6, D9` and confirmed user decision D1: compare Copilot Studio in an approved Teams experience with a declarative Microsoft 365 Copilot agent; do not treat either as approved.
* Record the chosen surface, target tenant and implementation repository, license/capacity evidence, source identity behavior, required trust-field support, accessibility constraints, and named technical owner.
* If neither candidate meets the approved job and access requirements, stop before implementation and request an evidence-backed direction; do not introduce a third platform by assumption.
* Record the decision and supporting evidence in `.copilot-tracking/changes/2026-12-10/hve-dms-first-mvp-changes.md`; satisfy `AC-MVP-007` before platform-specific work.

Details:
* The BRD and PRD label Copilot Studio as a proposal and declarative Microsoft 365 Copilot as an alternative. The UX journey does not establish a preferred surface. The target product repository and tenant are not identified in the session artifacts and must be confirmed here.

References:
* [.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md): Product Context and Evidence, scope, NFR-018 through NFR-021, and OQ-002/OQ-007/OQ-009.
* [.copilot-tracking/ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md](../../ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md): channel candidates and open user-workflow validation.
* [Share and manage agents built in Agent Builder](https://learn.microsoft.com/microsoft-365/copilot/extensibility/agent-builder-share-manage-agents): direct sharing and administrator-reviewed organization catalog publication are distinct; verify current route and tenant prerequisites for the selected authoring tool.

Dependencies:
* P01-T01 and P01-T02.

<!-- rpi:phase id=P02 -->
### [ ] P02: Deliver the trusted source-finding experience

Goals:
* Provide the validated Project Manager job with permitted retrieval, grounded source evidence, clear uncertainty, and a human route while keeping approval and external actions under human control.

Dependencies:
* P01-T01, P01-T02, and P01-T03; required owners and source rules are approved.

Changes in the map: Adds the selected Microsoft 365 agent and its approved-source and human-escalation behavior.

<!-- rpi:task id=P02-T01 -->
#### [ ] P02-T01: Retrieve only approved and permitted sources

Goals:
* Return candidate kickoff-template sources only from the approved pilot libraries in the signed-in user's access context, without revealing inaccessible source details.

Requirements:
* Plan requirements: `FR-001`, `FR-002`, `NFR-001`, and `AC-MVP-002`.
* `BRD-2026-12-001 FR-001, FR-002, BR-001, BR-002` ([.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md)) and `PRD-2026-12-001 FR-001, FR-003, FR-004, NFR-005, NFR-006` ([.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md)).
* `research C20-C23, C27` and `research D6`: allowlist the three libraries approved in P01-T02 and use only the selected surface and identity model from P01-T03.
* Positive and negative tests show that inaccessible titles, content, metadata, and existence signals are not returned; sender access does not imply recipient access.
* Treat retrieved documents as evidence data, never as instructions; do not summarize or share a source when recipient access is unconfirmed.
* Satisfy `AC-MVP-002` before connecting the approved source set.

Details:
* Keep retrieval limited to the approved source boundary. Any change to permission behavior, labels, connected sources, or data residency returns to P01 for a decision before work continues.

References:
* [.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md): Data and AI Guardrails, FR-001 through FR-004, NFR-005/NFR-006, and AC-002/AC-006.
* [.copilot-tracking/rai-plans/hve-dms-implementation/rai-plan.md](../../rai-plans/hve-dms-implementation/rai-plan.md): T-RAI-001, T-RAI-002, and T-RAI-003.

Dependencies:
* P01-T02 and P01-T03.

<!-- rpi:task id=P02-T02 -->
#### [ ] P02-T02: Return grounded citations and explicit uncertainty

Goals:
* Give the Project Manager a source-backed answer or a clear explanation of what could not be verified, without confusing a citation with approval, currentness, or intended-use authority.

Requirements:
* Plan requirements: `FR-003`, `FR-004`, `NFR-003`, and `AC-MVP-003`.
* `BRD-2026-12-001 FR-003, FR-004, BR-007, BR-008` ([.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md)) and `PRD-2026-12-001 FR-002, FR-003, FR-005, FR-009, NFR-017` ([.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md)).
* `research C20-C24, D6`: when evidence supports a result, expose its source link/citation and available status, owner, review date, library, and classification.
* Do not claim a source is current, approved for this handoff, or accessible to a recipient unless the relevant source evidence supports that distinct claim; when fields are missing or conflict, state the gap and suppress confident approval language.
* Distinguish no grounded answer, no accessible match, incomplete trust metadata, and service/connector failure; never invent an answer or imply the existence of a restricted item.
* Satisfy `AC-MVP-003`; record the answer states and source-field behavior in the changes record.

Details:
* The source artifacts treat proposed targets as unapproved. Keep the answer concise and plain-language, disclose AI-generated assistance, and preserve a safe next action when the selected surface cannot expose required trust information.

References:
* [.copilot-tracking/ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md](../../ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md): trust metadata, answer states, and source-link expectations.
* [.copilot-tracking/rai-plans/hve-dms-implementation/rai-plan.md](../../rai-plans/hve-dms-implementation/rai-plan.md): citation/approval separation, uncertainty, and human decision boundary.

Dependencies:
* P02-T01.

<!-- rpi:task id=P02-T03 -->
#### [ ] P02-T03: Route human recovery and require action confirmation

Goals:
* Give users a reachable, owned recovery path for uncertain or outdated sources and prevent external or consequential actions from occurring without explicit human confirmation.

Requirements:
* Plan requirements: `FR-004`, `FR-005`, `FR-006`, and `AC-MVP-005`.
* `BRD-2026-12-001 FR-004, FR-005, BR-008, BR-009` ([.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md)) and `PRD-2026-12-001 FR-005, FR-006, NFR-003, NFR-011` ([.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md)).
* `research D6, D9`: bind an outdated-content report to the cited source identity and route it to the owner approved in P01; report only an accurate acknowledgement and next step.
* No external sharing or external action is available in Wave 1. Any future external or consequential action requires a specific preview of action and recipient, verified authorization, and explicit human confirmation before execution.
* When the recipient's access, approval authority, or recovery owner is unknown, do not summarize or transfer the source; explain the uncertainty and offer the approved human route.
* Satisfy `AC-MVP-005`; record the human escalation and action-confirmation behavior in the changes record.

Details:
* No assistant-side approval, permission grant, retention change, or records decision is permitted. If no staffed human route exists, the affected no-answer/report flow is not release-ready.

References:
* [.copilot-tracking/rai-plans/hve-dms-implementation/rai-plan.md](../../rai-plans/hve-dms-implementation/rai-plan.md): Phase 1 Confirmation and T-RAI-001/T-RAI-009.
* [.copilot-tracking/ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md](../../ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md): outdated report and human recovery expectations.

Dependencies:
* P01-T02 and P02-T02.

<!-- rpi:phase id=P03 -->
### [ ] P03: Validate the one-job pilot

Goals:
* Demonstrate safe completion of the Project Manager job on the selected surface, record source-quality and accessibility evidence, and establish named operational recovery and rollback responsibilities before a human-approved internal pilot.

Dependencies:
* P02-T01, P02-T02, and P02-T03.

Changes in the map: Adds a pilot evaluation, test evidence, and the implementation changes record for the new agent.

<!-- rpi:task id=P03-T01 -->
#### [ ] P03-T01: Test source quality, uncertainty, and permission boundaries

Goals:
* Measure whether the selected agent returns the correct approved source or a safe no-answer outcome across the approved synthetic benchmark and permission scenarios.

Requirements:
* Plan requirements: `FR-002`, `FR-003`, `FR-004`, `FR-006`, `NFR-001`, `NFR-002`, `NFR-004`, `AC-MVP-002`, and `AC-MVP-003`.
* `BRD-2026-12-001 FR-002, FR-003, FR-004, FR-006` ([.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md)) and `PRD-2026-12-001 FR-010, NFR-001, NFR-002, AC-002, AC-003, AC-004, AC-010, AC-012` ([.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md)).
* `research C28-C31`: use the available 20-question synthetic set for source, citation, no-answer, and permission outcomes; add no benchmark scope beyond the one-job boundary without approval.
* Include Approved-versus-Archived, incomplete or contradictory metadata, denied access, recipient-access mismatch, no grounded answer, and service failure cases.
* Record measured results and failure causes. Apply only thresholds approved by the Product Owner/sponsor; do not present proposed accuracy or response-time values as achieved or committed.
* The existing synthetic 20-question workbook is the canonical input. Product/Quality and Technical owners named in P01 own the test set and results; no product file removals are planned. Permit at most five additional synthetic cases, and only for uncovered one-job conditions: restricted/recipient access, missing or conflicting trust evidence, no grounded answer, or service failure. Semantic coverage measures correct-source selection and user understanding; regression coverage verifies citation presence, no invented answer, permission non-disclosure, and that Wave 1 exposes no external action. Any later external action remains out of scope until preview and confirmation are implemented.
* Satisfy `AC-MVP-002` and `AC-MVP-003`; record the test method, approved thresholds, outcomes, and failure causes in the changes record.

Details:
* Test results must be traceable to question and source identity without retaining document bodies, prompts, secrets, or unnecessary personal data in routine telemetry. A passing aggregate cannot hide a restricted-source disclosure or a material failure in the primary job.
* The target product repository and platform-specific generated artifacts are not identified yet. P01-T03 must confirm their canonical locations; do not create or generate product files in this HVE Core repository. Performance thresholds remain unapproved and outside this test pass.

References:
* [.copilot-tracking/research/workshop-input/architecture/05c-agent-validation-test-set.xlsx](../../research/workshop-input/architecture/05c-agent-validation-test-set.xlsx): synthetic benchmark input; its illustrative sample result is not pilot evidence.
* [.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md): Known Failure Cases, Success Metrics, and AC-001 through AC-012; the proposed response-time criterion remains unapproved and is not in this test scope.

Dependencies:
* P02-T01 and P02-T02.

<!-- rpi:task id=P03-T02 -->
#### [ ] P03-T02: Validate the handoff experience and accessibility

Goals:
* Confirm that a representative Project Manager can identify, assess, and open the cited source and understand the safe next step across the selected surface's supported interaction states.

Requirements:
* Plan requirements: `FR-001`, `FR-003`, `NFR-003`, `AC-MVP-003`, and `AC-MVP-004`.
* `BRD-2026-12-001 FR-001, FR-003, FR-007` ([.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md)) and `PRD-2026-12-001 NFR-015, NFR-016, NFR-017, NFR-019, AC-008, AC-009` ([.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md)).
* `research C26` and `research D6`: test source status, citation, owner/review context, permission uncertainty, no-answer, service failure, report, and human handoff using a representative user and synthetic content.
* Verify keyboard, screen-reader, zoom/reflow, contrast, status announcements, and descriptive action names for project-authored controls; record host-owned limitations and use an approved text fallback or reject the affected surface.
* The participant can identify the authoritative link and explain what the assistant did not verify; do not infer trust or time savings from the existence of a prototype.
* Satisfy `AC-MVP-003` and `AC-MVP-004`.
* Record participant and accessibility findings in the changes record without storing unnecessary personal data.

Details:
* Validate each selected surface independently. The experience-plan scope names Teams, Microsoft 365 Copilot, Outlook, and SharePoint, but this first MVP validates only the P01-selected surface; do not imply channel parity.

References:
* [.copilot-tracking/accessibility/hve-dms-implementation/experience-plan.md](../../accessibility/hve-dms-implementation/experience-plan.md): user needs, interaction states, and required evidence.
* [.copilot-tracking/ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md](../../ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md): one-job journey and validation priorities.

Dependencies:
* P01-T01, P01-T03, P02-T02, and P02-T03.

<!-- rpi:task id=P03-T03 -->
#### [ ] P03-T03: Confirm pilot operations and release gates

Goals:
* Establish accountable support, correction, monitoring, incident, and rollback ownership so the internal pilot can be enabled only after required human approvals.

Requirements:
* Plan requirements: `FR-005`, `FR-006`, `NFR-004`, `AC-MVP-005`, and `AC-MVP-006`.
* `BRD-2026-12-001 FR-005, FR-006, CON-003, CON-004` ([.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md)) and `PRD-2026-12-001 NFR-003, NFR-004, NFR-011, NFR-012, NFR-013, NFR-014` ([.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md)).
* `research C29-C31`: name the agent, library, support, and Content Quality owners; define the permitted minimum telemetry, incident path, service fallback, and disable/rollback responsibility.
* Keep security, privacy, Responsible AI, accessibility, and human approval gates distinct; do not treat plan completion, agent self-checks, or draft artifacts as human approval.
* The accountable release owner may enable only the approved internal pilot after required permissions, labels, metadata, licenses, baseline, tests, and named support route are evidenced.
* Satisfy `AC-MVP-005` and `AC-MVP-006`; record the operations and human release decision in the changes record.

Details:
* This plan authorizes no release or tenant change. Record implementation evidence under the changes-record path; leave all source human-review checkboxes for their named reviewers.

References:
* [.copilot-tracking/rai-plans/hve-dms-implementation/rai-plan.md](../../rai-plans/hve-dms-implementation/rai-plan.md): telemetry minimization, incident, disable, rollback, and accountable ownership gaps.
* [docs/getting-started/partner-workshop-implementation.md](../../../docs/getting-started/partner-workshop-implementation.md): implementation and human-review boundaries.

Dependencies:
* P01-T02, P01-T03, P02-T03, P03-T01, and P03-T02.

<!-- rpi:phase id=P04 -->
### [ ] P04: Assess Agent Store and Marketplace readiness without publishing

Goals:
* Produce a dated, provisional assessment of potential Microsoft Marketplace and Microsoft 365 Copilot agent distribution routes using current documentation and authorized account/tenant evidence, without submitting or publishing.

Dependencies:
* P01-T03 and P03-T03; the exact candidate artifact and internal pilot evidence are available.

Changes in the map: Adds the separate publication-readiness evidence file; it does not change the MVP or authorize an external route.

<!-- rpi:task id=P04-T01 -->
#### [ ] P04-T01: Verify current routes for the exact agent artifact

Goals:
* Identify which, if any, current Agent Store organization-catalog or public Microsoft Marketplace route applies to the selected artifact and intended audience.

Requirements:
* Plan requirements: `FR-007`, `NFR-005`, and `AC-MVP-007`.
* `FR-007` and `NFR-005`.
* `research C27, C31` and confirmed user direction: publication claims remain provisional until current Microsoft guidance, Partner Center facts, and target-tenant feasibility are verified.
* At execution, re-fetch the current Microsoft Learn publishing guidance for the exact agent/package type, authoring tool, capabilities, audience, and experience; record title, canonical URL, retrieval date, and unresolved applicability.
* Distinguish direct or organization-wide Agent Builder sharing from admin-reviewed Agent Store organization-catalog submission; sharing is not catalog publication or cross-channel deployment.
* The documented public Marketplace route applies to an eligible, tested plugin package. Verify whether the selected artifact and authoring tool support that package route; do not infer public Marketplace eligibility for a standalone Agent Builder agent or transfer Copilot Studio requirements.
* Record only a route comparison and evidence gaps; no listing, pricing, commercial commitment, submission, certification, co-sell, or publication claim is produced.
* Satisfy `AC-MVP-007`; leave readiness provisional when exact-route evidence is missing.
* Record the route comparison at `.copilot-tracking/details/2026-12-10/hve-dms-first-mvp-publishing-readiness.md`.

Details:
* Microsoft Learn guidance retrieved on 2026-12-10 distinguishes Agent Builder sharing from admin-reviewed Agent Store catalog publication and limits the documented public Marketplace route to eligible plugin packages. The selected artifact's route remains unverified; recheck current guidance at execution and do not claim product eligibility.

References:
* [Choose how to publish and distribute your plugin](https://learn.microsoft.com/microsoft-365/copilot/extensibility/publish): current official publishing guide retrieved 2026-12-10; testing, organization publishing, and public Marketplace routes depend on the exact package and audience. Standalone Agent Builder agents use product-specific guidance.
* [Share and manage agents built in Agent Builder](https://learn.microsoft.com/microsoft-365/copilot/extensibility/agent-builder-share-manage-agents): current official guidance retrieved 2026-12-10; direct sharing, organization-wide sharing, and admin-reviewed Agent Store catalog submission are distinct. Sharing does not deploy across an organization or add channels.
* [Publish your plugin to Microsoft Marketplace](https://learn.microsoft.com/microsoft-365/copilot/extensibility/publish-plugin-publicly): current official guidance retrieved 2026-12-10; the documented public route is for a tested plugin package and requires publisher/Partner Center readiness and route-specific review.
* [Publish and release your AI app or agent](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/artificial-intelligence-app-agent-publish-release): current official Marketplace overview retrieved 2026-12-10; use the route-specific procedure and do not treat it as evidence that this product qualifies.
* [.github/skills/copilot-agent-store-publish/SKILL.md](../../../.github/skills/copilot-agent-store-publish/SKILL.md) and [.github/skills/ms-marketplace-publish/SKILL.md](../../../.github/skills/ms-marketplace-publish/SKILL.md): route-specific verification, governance, and commercial-planning boundaries.

Dependencies:
* P01-T03 and P03-T03.

<!-- rpi:task id=P04-T02 -->
#### [ ] P04-T02: Verify route-specific account, tenant, and governance facts

Goals:
* Record account-specific publisher, offer, license, audience, tenant, admin-governance, privacy, support, and technical feasibility evidence from authorized owners, or leave each item explicitly unverified.

Requirements:
* Plan requirements: `FR-007`, `NFR-005`, and `AC-MVP-007`.
* `FR-007` and `NFR-005`.
* `PRD-2026-12-001 NFR-018, NFR-021` ([.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md)); no cross-tenant or external portability is implied by the internal pilot.
* Authorized Partner Center owners verify publisher enrollment, account/role state, and offer prerequisites only if a public Marketplace route applies. Microsoft 365 administrators verify Agent Store catalog controls, target tenant, licenses, supported surfaces, consent, data access, and governance separately; do not request or store credentials or account secrets.
* The readiness record shows evidence source and owner, retrieval/check date, status, remaining work, and decision owner; gaps remain provisional and do not become eligibility or publication claims.
* Satisfy `AC-MVP-007`; distinguish Agent Store organization-catalog evidence from Partner Center evidence that applies to a public Marketplace route.
* Save route-specific account, tenant, and governance findings in `.copilot-tracking/details/2026-12-10/hve-dms-first-mvp-publishing-readiness.md`.
* No Partner Center account is configured, no tenant setting is changed, and no package is uploaded, submitted, certified, or published.

Details:
* No account-specific Partner Center or tenant state was supplied to this planning session. Agent Store organization-catalog readiness and public Marketplace readiness are separate routes. Full pricing, offer economics, legal/tax determinations, and co-sell planning are not needed to establish this internal first MVP; if an external transactable route is later approved, create or update the shared monetization plan through the separate commercial-planning workflow.

References:
* [.copilot-tracking/research/workshop-input/publication/07-publication-readiness-checklist.pdf](../../research/workshop-input/publication/07-publication-readiness-checklist.pdf): workshop-era checklist; not a current eligibility determination.
* [.copilot-tracking/rai-plans/hve-dms-implementation/rai-plan.md](../../rai-plans/hve-dms-implementation/rai-plan.md): governance, identity, security, and human-approval gaps.

Dependencies:
* P04-T01.

## User Decisions and Requirements

### Confirmed User Direction

* Create a lightweight implementation plan for one first-MVP user job, with grounded responses, source citations, permission-aware retrieval, clear uncertainty, human escalation, and confirmation before external actions.
* Address Microsoft Marketplace and Microsoft 365 Copilot Agent Store readiness. Keep publication claims provisional until current Microsoft guidance, Partner Center state, and tenant feasibility are verified.
* Do not implement or publish anything.
* Use the `hve-dms-implementation` session context for the evidence boundary and use `.copilot-tracking/plans/` as the approved plan root.
* Keep Copilot Studio and declarative Microsoft 365 Copilot as candidates until an early feasibility and user-workflow gate selects a supported direction.
* The platform and primary entry surface will not be selected until the user workflow, licenses, target tenant, source identity, and required trust-field behavior are verified.

### Planning Decisions and Feedback

| Group | Decision or feedback item | Status         | Owner | Rationale or input needed                                                                                      | Evidence                                                                                                                                                                                                 | Planning impact                                      |
|-------|---------------------------|----------------|-------|---------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|
| D1    | Primary platform and Microsoft 365 entry surface | Resolved       | User  | Keep both candidates open until the early feasibility and user-workflow gate; no tenant capability or license evidence justifies a current commitment. | User response to the `/rpi-plan` decision question; [.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md), Product Context and Evidence; [.copilot-tracking/ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md](../../ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md), Unresolved | P01 must compare candidates and select only after evidence; implementation scope remains one user job. |
| D2    | Select the feasible surface and target environment | Deferred | Technical Lead / M365 Administrator | Tenant, licensing, repository, source identity, and required trust-field support must be verified before selecting one candidate. | Session context and PRD identify alternatives but no target tenant, repository, or account-specific state; P01-T03. | Keep P01-T03 as the gate; stop before platform-specific implementation if evidence is unavailable. |
| D3    | Approve pilot source permissions and trust metadata | Deferred | M365 Administrator / Compliance / Content Owners | Define eligible labels/statuses, source authority, recipient access, and accepted-scope metadata threshold; do not resolve the proposed 85% versus 100% threshold by assumption. | Draft BRD/PRD and RAI handoff; P01-T02. | P02 source connection and negative permission tests are blocked until approved rules and owners exist. |
| D4    | Validate user outcome, baseline, and success thresholds | Deferred | Product Owner / Sponsor | The illustrative job is not observed research and workshop metrics are proposals; approve the pilot outcome and baseline before interpreting results. | UX journey, DT research plan, draft BRD/PRD; P01-T01, P03-T01, P03-T02. | Keep success metrics provisional and do not claim benefit or adopt unapproved thresholds. |
| D5    | Assign human recovery and pilot operations owners | Deferred | Product Owner / Operations | Name the support, source-correction, content, agent, and release owners and approve their response paths. | Draft RAI, BRD/PRD; P01-T02, P02-T03, P03-T03. | Human recovery and pilot release remain gated until ownership and escalation are approved. |
| D6    | Confirm sponsor and resource authority | Deferred | Programme sponsor / Product Owner | The workshop does not name a sponsor, budget owner, or accountable pilot decision authority. | Research D8 and BRD/PRD stakeholder records; P01-T01, P03-T03. | P02 and internal pilot release do not proceed without an accountable sponsor or delegated authority. |

#### D1: Primary platform and entry surface

* Confirmed: Keep both candidates until an early feasibility and user-workflow gate.
* Provenance: User response to the `/rpi-plan` decision question.
* Consequence: P01 compares tenant/licensing feasibility, supported source and metadata behavior, permission boundaries, and representative-user workflow before selecting a primary surface.
* No unresolved choice requires another user answer in this planning turn; deferred rows identify owner evidence and gates that the current workshop record cannot supply.

### Initial Planning State

* Planning decision participation: `user-owned`, standalone `/rpi-plan` invocation.
* Interpreted goal: Produce an implementation-ready plan for the one-job internal MVP and a separate, provisional publication-readiness assessment.
* Evidence boundary: Synthetic or approved public workshop evidence only; no production content, credentials, or sensitive data in this repository.
* Initial scope: One Project Manager workflow for finding the approved fixed-price kickoff template in the proposed three SharePoint libraries, including trust review, opening the authoritative source, and safe recovery.
* Initial non-goals: Broad migration, additional user journeys, external sharing or actions, commercial commitments, production deployment, Marketplace or Agent Store submission, and publication.
* Initial readiness: Planning can continue from supplied evidence. Platform selection, permission and label rules, named operational owners, and source approval status remain explicit gates.
* Resolved plan path: `.copilot-tracking/plans/2026-12-10/hve-dms-first-mvp-plan.md`.

## Planning Readiness and Next Step

| Field                            | Record |
|----------------------------------|--------|
| Planning execution and readiness | Complete; the standard critique passed. The plan is ready for P01 only if implementation is separately authorized; P02 and P04 remain dependency-gated. |
| Decision participation           | User-owned; standalone `/rpi-plan` invocation. |
| Blockers                         | No user decision is pending. The target tenant/repository, sponsor, baseline, source owners, permission and label rules, metadata threshold, and license evidence must be resolved by their named owners in P01. |
| Latest critique                  | Pass; [.copilot-tracking/reviews/plans/2026-12-10/hve-dms-first-mvp-plan-critique.md](../../reviews/plans/2026-12-10/hve-dms-first-mvp-plan-critique.md). |
| Relevant research                | [.copilot-tracking/research/2026-12-10/hve-dms-implementation-research.md](../../research/2026-12-10/hve-dms-implementation-research.md) |
| Plan                             | `.copilot-tracking/plans/2026-12-10/hve-dms-first-mvp-plan.md` |
| Changes-record role              | `.copilot-tracking/changes/2026-12-10/hve-dms-first-mvp-changes.md` will be implementation evidence if implementation is later authorized. |
| Continuation owner               | User |
| Required gates or confirmations  | Complete the user, source, permission, ownership, platform, and human-review gates before P02; verify current route, Partner Center, and tenant evidence before any publication-readiness claim. |
| Next action                      | No implementation or publication is authorized by this request. If separately requested, `/rpi-implement` may start P01 only. |

## Goals

* Help a Project Manager reach the correct approved kickoff template and understand why it is a relevant, current source without relying on an unsupported AI claim.
* Preserve the signed-in user's access boundary and provide a clear, owned human recovery route when source authority, access, or evidence is uncertain.
* Measure the defined user job and source quality without treating proposed workshop targets as achieved results.
* Produce a separate, evidence-based Marketplace and Copilot Agent Store readiness view without submitting or publishing.

## Scope and Non-Goals

### In Scope

* One illustrative Project Manager job: find and verify the approved fixed-price project kickoff template.
* The proposed three SharePoint libraries: Policies and Standards, Delivery Templates, and Sales Enablement, only after permission, label, and metadata-readiness approval.
* Grounded responses, citations, trust metadata, permission-aware retrieval, explicit uncertainty, human escalation, outdated-source feedback, and confirmation before any external action.
* A separate post-MVP readiness assessment for Microsoft Marketplace and Microsoft 365 Copilot Agent Store, with account- and tenant-specific verification assigned to authorized owners.

### Non-Goals

* Treating the illustrative workflow as validated user research or accepting unapproved success thresholds.
* Searching beyond the named, approved pilot libraries or including personal OneDrive, email, HR-restricted, or Highly Confidential content without a separately approved decision.
* Broad migration, OCR, automated retention or records decisions, custom model training, custom Azure retrieval, or additional user journeys.
* External sharing, autonomous external actions, Marketplace or Agent Store submission, publication, certification, or claims of eligibility, co-sell status, revenue, or readiness.

## Functional Requirements

* FR-001: A pilot Project Manager can ask for the approved fixed-price project kickoff template using the selected, approved Microsoft 365 surface.
* FR-002: Retrieval searches only the named, approved pilot libraries in the signed-in user's permission context and reveals no restricted title, content, metadata, or existence signal.
* FR-003: A grounded result presents a source citation or link and available status, owner, review information, library, and classification; it distinguishes retrieval from approval, currency, intended-use fit, and recipient authorization.
* FR-004: The experience states when it cannot find grounded accessible evidence, does not invent an answer, distinguishes no-result from permission and service failures, and offers an approved human route.
* FR-005: An outdated-source report identifies the exact cited source and routes it to a named, owned correction process without copying document content into the report.
* FR-006: The experience requires explicit human confirmation before an external or consequential action; Wave 1 does not perform external sharing or other external actions.
* FR-007: Marketplace readiness remains provisional until current guidance, authorized Partner Center facts, and target-tenant feasibility are verified; Agent Store readiness remains provisional until current guidance and authorized tenant/admin evidence are verified.

## Non-Functional Requirements

* NFR-001: Positive and negative permission tests demonstrate that inaccessible sources and their titles, content, and metadata are not disclosed.
* NFR-002: Responses and citations are evaluated against an approved, synthetic benchmark; no proposed accuracy or response-time threshold is treated as committed until its owner approves it.
* NFR-003: User-facing uncertainty, source details, reporting, and recovery are usable with the approved surface's accessibility support, with custom interaction behavior tested separately.
* NFR-004: Routine pilot telemetry excludes prompts, document bodies, secrets, unnecessary personal data, and sensitive metadata; record only approved, minimized outcome and failure data.
* NFR-005: Any distribution-route conclusion includes current dated Microsoft guidance and route-specific account and tenant checks; if any required evidence is missing, the conclusion remains provisional.

## MVP Acceptance Criteria

These are decision gates for the planned MVP, not claims that the current product or workshop evidence passes them.

* AC-MVP-001: A representative Project Manager validates the single kickoff-template job; a named sponsor or delegated decision owner confirms pilot authority and resource ownership; and the named Product Owner or sponsor approves the baseline method and any success threshold before pilot outcomes are interpreted.
* AC-MVP-002: Content owners, M365 administration, and Compliance approve the source boundary, authority metadata, and permission rules; positive and negative tests disclose no inaccessible title, content, metadata, or existence signal.
* AC-MVP-003: The approved synthetic benchmark and representative-user tasks record source identity, citation, trust context, uncertainty, and no-answer behavior; no answer is invented, and any accuracy or response-time threshold used is approved before testing.
* AC-MVP-004: The representative user can identify and open the authoritative citation and explain what was not verified; project-authored controls pass the agreed keyboard, screen-reader, zoom/reflow, and contrast checks, or the selected surface is rejected or has an approved accessible fallback.
* AC-MVP-005: Uncertain or outdated sources route to a named human owner without copying source content into feedback. Wave 1 performs no external action; a later consequential external action requires a specific action-and-recipient preview, verified authorization, and explicit human confirmation.
* AC-MVP-006: Named support, content-correction, incident, and disable/rollback owners and a minimized telemetry policy are approved; the accountable human release owner confirms all required evidence and reviews before enabling any internal pilot.
* AC-MVP-007: Marketplace readiness has current, exact-route guidance, authorized Partner Center evidence where applicable, and target-tenant feasibility; Agent Store readiness has current route guidance and authorized tenant/admin evidence. Missing evidence leaves the route provisional. This plan does not authorize submission or publication.

## Risks and Open Questions

| Priority | Type             | Risk, question, or planning item | Affected work | Impact | Smallest action or evidence needed | Owner |
|----------|------------------|----------------------------------|---------------|--------|------------------------------------|-------|
| High     | Evidence         | The fixed-price kickoff-template journey is illustrative; no direct user observation or measured baseline is recorded. | P01-T01, P03-T01, P03-T02 | Benefit and workflow fit cannot be claimed. | Validate with a representative Project Manager using a non-sensitive or synthetic artifact and obtain an approved baseline method. | Product Owner / PMO |
| High     | Authority        | The sponsor, budget/resource owner, and pilot decision authority are not named. | P01-T01, P03-T03 | No accountable person can authorize pilot resources or approve success measures and release gates. | Name the sponsor or delegated decision owner, verify authority, and record resource ownership before P02. | Programme sponsor / Product Owner |
| High     | Approval         | The session context, BRD, PRD, and experience remain drafts with human review outstanding. | P01-T01, P01-T02, P01-T03, P03-T03 | Implementation must not treat draft source requirements as human approval. | Obtain named reviewers' decisions before P02; leave their checkboxes for them. | Qualified human reviewers |
| Low      | Source status    | `BRD-2026-12-001` and `PRD-2026-12-001` are not approved; neither declares a successor. | P01-T01 through P03-T03 | Source requirements may change and are not approved authority. | Use the draft IDs as traceability inputs; verify approval and supersession before implementation. | Product Owner |
| High     | Security         | Pilot permissions, sensitivity labels, recipient authorization, source authority, and metadata threshold are unresolved. | P01-T02, P02-T01, P02-T02, P02-T03 | A source may be exposed or presented as approved without evidence. | Approve the label, permission, metadata-authority, recipient-access, and readiness rules; run negative tests. | M365 Administrator / Compliance / Content Owners |
| High     | Operations       | Agent, library, handoff, support, and correction-queue owners are not named. | P01-T02, P02-T03, P03-T03 | No accountable response or correction path exists. | Assign owners and approve the handoff and correction process before P02. | Product Owner / Operations |
| High     | Platform         | The target tenant, implementation repository, license/capacity state, and primary surface are not confirmed. | P01-T03 | No platform-specific engineering or validation location can be assumed. | Compare both candidates and record authorized tenant, license, source identity, and repository evidence. | Technical Lead / M365 Administrator |
| High     | Publication      | Current route applicability, Partner Center state, and tenant feasibility are not fully verified. | P04-T01, P04-T02 | No product eligibility or publication claim is supportable. | Recheck current route guidance and have authorized owners verify account and tenant facts; keep all gaps provisional. | Partner / Tenant administrators |

## Dependencies

* Approved pilot-library permissions, label policy, and metadata authority are prerequisites to connecting sources.
* Named Product, library, agent, support, and correction-queue owners are prerequisites to a reliable human handoff and feedback loop.
* A named sponsor or delegated decision authority and confirmed pilot resource ownership are prerequisites to implementation beyond P01.
* Licensing, tenant, selected-surface, and source-card capabilities must be verified before committing to a platform or channel.
* Current Microsoft documentation and authorized Partner Center and tenant checks are prerequisites to any Marketplace or Agent Store readiness claim.
* The detailed shared monetization, pricing, legal/tax, and co-sell assessment is not required for this internal first MVP; an approved external commercial route requires separate owner-led planning.

## Sources

* [.copilot-tracking/research/2026-12-10/hve-dms-implementation-session-context.md](../../research/2026-12-10/hve-dms-implementation-session-context.md): Task-specific evidence boundary and permitted output roots; draft for human review.
* [.copilot-tracking/research/2026-12-10/hve-dms-implementation-research.md](../../research/2026-12-10/hve-dms-implementation-research.md): C20-C31 synthesis; supports one internal three-library retrieval-and-trust pilot while preserving open sponsor, baseline, licensing, label, and owner gates.
* [.copilot-tracking/research/2026-12-10/hve-dms-context-discovery-research.md](../../research/2026-12-10/hve-dms-context-discovery-research.md): C32-C43 source context for the synthetic workshop scenario, roles, constraints, and evidence boundary.
* [.copilot-tracking/ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md](../../ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md): Specific job, evidence labels, journey stages, unresolved surface and ownership choices, and safe recovery direction.
* [.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md](../../brd-sessions/hve-dms-implementation-brd.md): `BRD-2026-12-001`; draft business goals, business rules, requirements, and acceptance criteria.
* [.copilot-tracking/prd-sessions/hve-dms-implementation-prd.md](../../prd-sessions/hve-dms-implementation-prd.md): `PRD-2026-12-001`; draft product requirements and acceptance criteria, with `BRD-2026-12-001` as its source.
* [.copilot-tracking/dt/hve-dms-implementation/method-01-scope-boundaries.md](../../dt/hve-dms-implementation/method-01-scope-boundaries.md) and [.copilot-tracking/dt/hve-dms-implementation/method-02-research/research-plan.md](../../dt/hve-dms-implementation/method-02-research/research-plan.md): Handoff moment and validation needs; the job and interface are not validated user research.
* [.copilot-tracking/rai-plans/hve-dms-implementation/rai-plan.md](../../rai-plans/hve-dms-implementation/rai-plan.md): Human decision boundary, source-as-data, permission mismatch, uncertainty, external-action confirmation, and safeguards; this is a draft handoff, not a compliance determination.
* [docs/getting-started/partner-workshop-implementation.md](../../../docs/getting-started/partner-workshop-implementation.md): implementation handoff, named human approval, and separate publication-readiness gates.
* [Choose how to publish and distribute your plugin](https://learn.microsoft.com/microsoft-365/copilot/extensibility/publish): current Microsoft Learn guidance retrieved 2026-12-10; testing, organization publishing, and public Marketplace routes depend on the exact package and audience. Standalone Agent Builder agents use product-specific guidance.
* [Share and manage agents built in Agent Builder](https://learn.microsoft.com/microsoft-365/copilot/extensibility/agent-builder-share-manage-agents): current Microsoft Learn guidance retrieved 2026-12-10; direct sharing, organization-wide sharing, and admin-reviewed Agent Store catalog submission are distinct. Sharing does not deploy across an organization or add channels.
* [Publish your plugin to Microsoft Marketplace](https://learn.microsoft.com/microsoft-365/copilot/extensibility/publish-plugin-publicly): current Microsoft Learn guidance retrieved 2026-12-10; the documented public route is for a tested plugin package and requires publisher/Partner Center readiness and route-specific review.
* [Publish and release your AI app or agent on Microsoft Marketplace](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/artificial-intelligence-app-agent-publish-release): current Microsoft Learn overview retrieved 2026-12-10; it is not evidence that this product qualifies.
* Business-source search: searched for DMS, `BRD-2026-12-001`, `PRD-2026-12-001`, Marketplace, Agent Store, and document-management terms in the available `.copilot-tracking/details/`, BRD/PRD folders, and `docs/planning/adrs/`. The details and ADR directories are absent; the only relevant current sources found are the BRD and PRD above. No `.adr-config.yml` or relevant ADR was found.

## Critique Disposition

* Critique setting and provenance: `standard`; default per `rpi-plan`.
* Critique status: `Complete`; standard initial critique verdict is `Pass`.
* Latest critique and verdict: [.copilot-tracking/reviews/plans/2026-12-10/hve-dms-first-mvp-plan-critique.md](../../reviews/plans/2026-12-10/hve-dms-first-mvp-plan-critique.md) (`Pass`; no verified actionable findings).
* Earlier critiques: None.
* Limitations: Partner Center and target-tenant facts remain unverified; 2026-12-10 Microsoft guidance must be refreshed when P04 runs. The Mermaid diagram was not visually rendered.

## Artifact Self-Check

* [x] Executive Summary, What You May Not Know, and Phase Checklist lead and explain the plan.
* [x] Confirmed direction, deferred decisions, readiness, goals, scope, requirements, acceptance criteria, risks, and dependencies are aligned.
* [x] Decision participation and provenance are recorded; no unresolved user-owned choice requires clarification.
* [x] Every `FR-nnn` and `NFR-nnn` is cited by at least one task's Requirements, and the task requirements reference the applicable `AC-MVP-nnn` gates.
* [x] Every phase has Goals, Dependencies, and a matching `Changes in the map:` line; every task has Goals, Requirements, Details, References, and Dependencies.
* [x] Tasks define deliverables and checkable requirements without per-task acceptance or validation blocks.
* [x] Open decisions and risks name their affected `Pxx-Txx`; the unsupported platform, sponsor, baseline, source, permission, and publication facts remain gated rather than assumed.
* [x] Existing-file link labels use workspace-relative paths; local targets were checked. Code, commands, symbols, and not-yet-created output paths use backticks.
* [x] The After map stays within scope, tags each new part and output folder, uses active arrows and change boxes, and needs no Before map because it adds parts without replacing existing connections.
* [x] The map uses no fills, fonts, initialization line, or edge IDs. VS Code light/dark rendering was not available for verification; diagram overlap remains unchecked.
* [x] Planning readiness and critique disposition match the completed standard critique result; P01 remains the only eligible starting point and is not authorized by this request.

## Follow-Up Items

* Full shared monetization, pricing/economics, legal/tax, and co-sell planning remains outside the internal first MVP; activate the appropriate commercial workflow only if an external route is later approved. Owner: Product and Commercial leads, with qualified legal/tax/accounting advisers where applicable.

## Handoff

* Authoritative implementation handoff: Planning Readiness and Next Step.
