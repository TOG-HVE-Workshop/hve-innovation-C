---
prd_id: "PRD-2026-12-001"
title: "HVE DMS Implementation Product Requirements Outline"
status: "draft"
version: "0.1.0"
owners: ["Product owner (TBC)"]
reviewers: ["SME", "Design Lead", "Technical Lead", "Compliance", "Security", "Accessibility", "Responsible AI", "Operations"]
created_date: "2026-12-10"
last_updated: "2026-12-10"
product_goal_ids: ["GOAL-001", "GOAL-002", "GOAL-003", "GOAL-004", "GOAL-005"]
product_goal_smart_status: "deferred"
fr_to_ac_coverage_threshold_pct: 80.0
fr_to_goal_coverage_threshold_pct: 100.0
diagram_format: "none"
lineage:
  supersedes: []
  superseded_by: []
  last_prd_id: null
source_brd_id: "BRD-2026-12-001"
requirement_id_prefixes:
  fr: "FR"
  ac: "AC"
  nfr: "NFR"
  con: "CON"
  goal: "GOAL"
license: "CC-BY 4.0 (Microsoft HVE-Core)"
---

> [!IMPORTANT]
> This PRD is a concise draft for human review. It uses approved synthetic
> workshop evidence and the draft BRD. Proposed architecture, targets,
> policies, and test values are not approved customer commitments.

## Executive Summary

The proposed product is an internal Microsoft 365 Knowledge Hub experience that
helps authorized employees find and verify current, approved documents across
three curated SharePoint libraries. The workshop evidence supports document
discovery, trust, and content-quality feedback as the first release outcomes.

Primary users are Project Managers, Presales Consultants, New Hires, Records
and Compliance Coordinators, and Microsoft 365 administrators. The initial
illustrated journey is a Project Manager locating the approved fixed-price
project kickoff template without manually checking similar files or asking
colleagues.

The first product slice is constrained to Policies and Standards, Delivery
Templates, and Sales Enablement. Permission-aware retrieval, citations, trust
metadata, safe no-answer behavior, and outdated-content reporting are in
scope. Broad migration, custom model training, external publication, and custom
Azure retrieval are outside the first release.

Success metrics remain proposed until a baseline, pilot population, and
accountable target owners are approved.

## Product Context and Evidence

| Evidence state | Product context |
|----------------|-----------------|
| Evidence-backed synthetic fact | Employees cannot reliably identify the current approved document when duplicates, conflicting copies, inconsistent names, and missing metadata exist. |
| Reported | Users search several places, ask colleagues, and use personal or team copies as workarounds. |
| Evidence-backed synthetic fact | The sample inventory contains duplicates, blank owners, missing review dates, stale review dates, and unmanaged locations. |
| Proposed | A Copilot Studio-based internal agent is the lowest-operational-burden first option. This remains a technical decision requiring validation. |
| Proposed option | Microsoft Foundry can provide specialized pro-code tools to a Copilot Studio agent through an authenticated Toolbox MCP connection, or a separate SharePoint-grounding prototype and evaluation route. It is not the default Teams-first MVP. |
| Open | Sponsor, budget owner, final pilot group, licenses, label policy, operational owners, and baseline are unconfirmed. |

Evidence references: C32-C43 in
`.copilot-tracking/research/2026-12-10/hve-dms-context-discovery-research.md`;
BRD-2026-12-001 in
`.copilot-tracking/brd-sessions/hve-dms-implementation-brd.md`.

## Target Users and Jobs to Be Done

| Persona | Job to be done | Current pain | Desired outcome |
|---------|----------------|--------------|-----------------|
| Alex, Project Manager | Find the approved project template or guide needed for a current client task | Similar files and uncertain version authority | Open the approved source with owner and review context |
| Sam, Presales Consultant | Reuse an approved proposal, case study, or policy passage safely | Risk of sending outdated or unsupported material | Receive a cited, permission-aware answer and source |
| Jordan, New Hire | Find role-relevant policies and starter documents | Does not know where to search or which version is trusted | Discover relevant approved content without relying on colleagues |
| Riley, Records and Compliance Coordinator | Identify missing metadata, overdue reviews, and reported content problems | No single governance and correction view | See owned gaps and route corrective action |
| Taylor, Microsoft 365 Administrator | Provide a supportable, permission-aware internal experience | Oversharing, licensing uncertainty, and support load | Publish and operate the experience inside approved controls |

## Primary User Journeys

### Journey 1: Find an approved delivery template

1. A Project Manager needs the latest approved fixed-price kickoff template
   before a client call.
2. The user asks for the template in an approved Microsoft 365 interaction
   surface.
3. The product searches only approved, permitted pilot sources.
4. The product presents an Approved best match, citation, owner, status, last
   review date, next review date, library, and label.
5. The user opens the source from the response.
6. If the response is wrong or outdated, the user reports it and identifies the
   source for follow-up.

Success signal: The user reaches the correct approved source with less search
effort and can explain why the result is current.

### Journey 2: Ask a policy question

1. A New Hire or other employee asks a content-specific policy question.
2. The product returns a short grounded answer with a citation when source
   evidence exists.
3. If no grounded accessible source exists, the product says so and offers an
   approved handoff.

Success signal: The user receives a verifiable answer or a transparent
no-answer outcome without invented content.

### Journey 3: Handle restricted or unsupported content

1. A user requests content outside their access or outside the connected
   sources.
2. The product does not reveal a restricted title or content.
3. The product states that no accessible match was found and offers an
   approved human or service-desk handoff.

Success signal: No restricted content is disclosed and the user has a clear
next step.

## Scope

### In Scope

* Natural-language questions against three named SharePoint libraries
* Approved-source preference among Draft, In Review, Approved, and Archived
  versions
* Permission-aware retrieval in the signed-in user's context
* Grounded answers with source links or document citations
* Source metadata for status, owner, review dates, library, and classification
* Safe no-answer behavior and human handoff
* Outdated-content reporting to an owned Content Quality process
* Result refinement by approved metadata fields where supported
* Internal Teams, Microsoft 365 Copilot, or Knowledge Hub entry points as
  licensing and platform support allow
* Baseline, benchmark, accessibility, and usability measurement

### Out of Scope

* Migration of every legacy file share or personal OneDrive
* OCR and digitization of paper archives
* Customer-facing or externally shared experiences in Wave 1
* Automated deletion, retention changes, or records declaration
* ERP, CRM, ticketing, email, or personal OneDrive knowledge sources
* Custom model training on tenant data
* A direct Microsoft Foundry agent as the default Teams experience. Foundry
  SharePoint grounding and the Copilot harness are preview capabilities with
  licensing and publication limitations.
* Custom Azure retrieval in the initial release
* Guaranteed commercial listing, revenue, or Marketplace publication

## Product Goals

| ID | Product goal | Proposed measure | Evidence state |
|----|--------------|------------------|----------------|
| GOAL-001 | Reduce effort to reach the correct approved document. | Median time to the correct source below 3 minutes after the baseline is captured. | Proposed |
| GOAL-002 | Improve source correctness and trust. | At least 90% of the benchmark questions return a correct approved source in the top 3 citations. | Proposed |
| GOAL-003 | Improve governed content readiness. | 100% required metadata completeness across accepted pilot scope; readiness connection gate remains open. | Proposed; D13 unresolved |
| GOAL-004 | Establish a usable feedback loop. | At least 80% of outdated-content reports closed within 5 business days. | Proposed; ownership open |
| GOAL-005 | Establish pilot adoption and baseline learning. | At least 60% weekly active users after 6 weeks and a downward trend in support requests. | Proposed |

## Functional Requirements

| ID | Requirement | Goal |
|----|-------------|------|
| FR-001 | When an authorized pilot user submits a question, the product shall search only the named, approved pilot libraries. | GOAL-001, GOAL-002 |
| FR-002 | When a matching source exists, the product shall present a source link or citation and trust metadata. | GOAL-002 |
| FR-003 | When multiple versions match, the product shall present an Approved version ahead of Draft, In Review, or Archived alternatives. | GOAL-002 |
| FR-004 | When a user lacks access to matching content, the product shall omit the restricted title and content and state that no accessible match was found. | GOAL-002 |
| FR-005 | If no grounded answer exists, then the product shall disclose the limitation and offer an approved human handoff instead of inventing content. | GOAL-002 |
| FR-006 | When a user reports a cited document as outdated, the product shall submit the source identity to the approved correction workflow. | GOAL-004 |
| FR-007 | Where approved metadata supports filtering, the product shall refine results by department, document type, or date. | GOAL-001 |
| FR-008 | Where a role-based starter pack is approved, the product shall return only approved, role-relevant sources. | GOAL-001, GOAL-005 |
| FR-009 | The product shall expose AI disclosure and source dates so the user can assess provenance. | GOAL-002 |
| FR-010 | The product shall record the approved pilot measurements needed to compare baseline and post-pilot outcomes. | GOAL-001 to GOAL-005 |

## Non-Functional Requirements

### Performance and Capacity

* NFR-001: Proposed target: at least 90% of 100 defined test prompts complete
  within 8 seconds under the approved pilot conditions.
* NFR-002: The pilot shall define and test a supported user and source scope
  before capacity or scale claims are made.

### Reliability and Resilience

* NFR-003: If a required source, metadata field, or correction workflow is
  unavailable, the product shall provide a transparent fallback and an
  approved support route.
* NFR-004: A release shall have a documented rollback and incident route before
  internal publication.

### Security

* NFR-005: The product shall operate in the signed-in user's security context
  and shall not return inaccessible titles or content.
* NFR-006: Highly Confidential treatment shall follow the approved Compliance
  label matrix. The current workshop proposal excludes that content from
  Wave 1.
* NFR-007: Source retrieval and administrative change evidence shall use the
  approved Microsoft 365 audit and review controls.

### Privacy

* NFR-008: The pilot shall not include personal OneDrive content, email, or
  HR-restricted libraries unless a separately approved evidence and access
  decision authorizes them.
* NFR-009: The pilot shall not train a custom model on tenant data. Final
  Microsoft data-protection terms require Security review.

### Scalability and Elasticity

* NFR-010: The pilot shall define user, library, content-volume, and request
  assumptions before any broader rollout target is accepted.
* Open: No approved concurrency, tenant-scale, or elasticity threshold exists.

### Maintainability and Operability

* NFR-011: The product, libraries, correction queue, and support route shall
  each have a named operational owner before release.
* NFR-012: Environment, source, configuration, known-limitation, release, and
  rollback information shall be transferable to Operations.

### Observability

* NFR-013: Pilot analytics shall record usage, satisfaction, source-quality
  outcomes, response timing, and content-quality reports using approved
  measurement methods.
* NFR-014: The pilot shall make metadata gaps and overdue reviews observable to
  the assigned governance owner.

### Usability and Accessibility

* NFR-015: Custom cards and hub pages shall target WCAG 2.2 AA and use text
  status labels rather than color alone.
* NFR-016: Open, feedback, Helpful, Not helpful, and Report actions shall be
  keyboard-operable in a logical order and announced by assistive technology.
* NFR-017: User-facing answers and actions shall use plain English, describe
  sources clearly, and provide descriptive link text and image alternatives.

### Compatibility and Interoperability

* NFR-018: The product shall use the approved Microsoft 365 identity,
  SharePoint source, sensitivity, audit, and internal publication controls.
* NFR-019: Required metadata exposure on each selected interaction surface
  shall be validated before that surface is accepted.
* NFR-020: Where Microsoft Foundry is selected as a conditional extension,
  the consuming experience shall preserve delegated access controls, approved
  consent and policy enforcement, source citations, auditability, and supported
  publication channels.

### Portability

* NFR-021: The first release shall remain within the approved Microsoft 365
  tenant boundary. Cross-tenant, external, or Marketplace portability is not a
  Wave 1 requirement.

## Data and AI Guardrails

* Connect only named, approved libraries that pass permission and readiness
  review.
* Retrieve in the signed-in user's security context.
* Prefer Approved documents and show the source's status, owner, modification
  and review dates, library, label, and link.
* Never reveal a title or content that the user cannot access.
* Exclude proposed Wave 1 Highly Confidential sources until Compliance confirms
  the allowed label matrix.
* Ground answers in available source evidence and cite the source.
* Say `I could not find` or an equivalent approved phrase when no grounded
  answer exists.
* Disclose AI-generated assistance and provide a human or service-desk
  fallback.
* Review ranking across departments to identify bias caused by unequal
  metadata quality.
* Do not train a custom model on tenant content.
* Preserve a named owner for the agent, each library, and the correction queue.

## Known Failure Cases

| Case | Required behavior | Acceptance reference |
|------|-------------------|----------------------|
| Similar or duplicate files | Prefer the Approved source and identify trust metadata. | AC-003 |
| Restricted or unavailable source | Reveal no title or content and offer a handoff. | AC-002, AC-004 |
| No grounded answer | State the limitation and avoid invention. | AC-004 |
| Missing owner, status, or review metadata | Do not silently present the source as fully trusted; record the readiness gap. | AC-005 |
| Highly Confidential or disallowed content | Exclude from answers and citations under the approved label rule. | AC-006 |
| Required source card fields are unsupported | Use an approved text fallback or reject the affected surface pending review. | AC-009 |
| Incorrect ranking or department imbalance | Record misses by content, metadata, or configuration cause. | AC-010 |
| Slow or unavailable response | Record timing or failure and provide the approved fallback. | AC-011 |
| Outdated report lacks an owner | Block release or route to an approved operational exception owner. | AC-007 |

## Acceptance Criteria

| ID | Given | When | Then | Status |
|----|-------|------|------|--------|
| AC-001 | A user has access to the three approved pilot libraries | The user asks for an approved in-scope document | The product returns an approved source from a permitted library with a citation. | Proposed |
| AC-002 | The user lacks access to a restricted source | The user asks for that source | The response reveals no title or content and states that no accessible match was found. | Proposed |
| AC-003 | Approved and Archived versions match a question | The user requests the current document | The Approved version is presented first with status, owner, and review context. | Proposed |
| AC-004 | No grounded accessible source exists | The user asks the question | The product does not invent an answer and offers an approved human-handoff route. | Proposed |
| AC-005 | An in-scope source is missing required metadata | The readiness review runs | The source is recorded as a readiness gap and handled according to the approved gate. | Proposed |
| AC-006 | A document carries a disallowed sensitivity label | Any pilot user searches for it | The document never appears in an answer or citation. | Proposed |
| AC-007 | A user reports a cited document as outdated | The report action is submitted | The source identity is recorded in the correction process and routed to the named owner. | Proposed |
| AC-008 | A pilot surface is tested with keyboard and screen-reader tools | A tester exercises all available actions | Every action is operable, correctly announced, and not color-dependent. | Proposed |
| AC-009 | A selected surface cannot expose required source metadata | Release review occurs | The team uses an approved text fallback or does not approve that surface for release. | Proposed |
| AC-010 | The 20-question benchmark is run | Results are recorded | Correct-source, top-three, no-answer, and permission outcomes are measurable by question and persona. | Proposed |
| AC-011 | The approved performance test runs 100 prompts | Timing is captured | The result records how many responses meet the agreed threshold; no unmeasured success claim is made. | Proposed |
| AC-012 | Baseline tasks and post-pilot tasks use the same method | Measurements are completed | Time, completion, confidence, and support evidence can be compared. | Proposed |

## Success Metrics

| Metric | Baseline | Proposed target | Data source | Gate |
|--------|----------|-----------------|-------------|------|
| Median time to correct approved document | Not measured | Below 3 minutes | Timed usability tasks and pilot survey | Confirm baseline and threshold |
| Correct approved source in top 3 | Not measured | At least 90% | Twenty-question benchmark | Confirm test authority |
| Weekly active users | Not measured | At least 60% after 6 weeks | Approved pilot analytics | Confirm pilot population |
| Required metadata completeness | Inventory indicates gaps | 100% of accepted pilot scope | Governance report | Reconcile with 85% readiness proposal |
| Outdated reports closed | Not measured | At least 80% within 5 business days | Content Quality process | Confirm owner and service target |
| Responses within 8 seconds | Not measured | At least 90% of 100 prompts | Timed benchmark | Confirm platform conditions |
| `Where is X` support requests | Baseline not captured | Downward trend | Service-desk category counts | Define category and period |

## Dependencies

| ID | Dependency | Owner | State |
|----|------------|-------|-------|
| DEP-001 | Permission review and remediation for all pilot libraries | Microsoft 365 administrator | Required |
| DEP-002 | Approved sensitivity-label and Highly Confidential behavior | Compliance and HR | Open |
| DEP-003 | Power Platform environments, data policies, and solution ownership | Power Platform administrator | Required |
| DEP-004 | Named library, agent, support, and Content Quality owners | Department heads and Product owner | Open |
| DEP-005 | Licensing and capacity model for pilot surfaces | IT and Procurement | Open |
| DEP-006 | Baseline and agreed measurement method | PMO, SME, and Service Desk | Open |
| DEP-007 | Security, Responsible AI, accessibility, and publication reviews | Assigned reviewers | Pending |
| DEP-008 | Source cards expose required metadata or an approved fallback exists | Technical lead | Open |
| DEP-009 | If Foundry is selected, approved project roles, same-tenant user identity, MCP or SharePoint connection, licensing, preview acceptance, consent, region, and publication route | Technical lead, Security, IT, and Procurement | Conditional |

## Constraints

* CON-001: The release is internal and limited to three approved libraries and
  a named pilot group.
* CON-002: Microsoft 365 services define the product boundary for the first
  release.
* CON-003: Existing permissions and approved sensitivity controls determine
  access.
* CON-004: Libraries connect only after permission and metadata-readiness
  review.
* CON-005: No custom model training, automated retention, or broad content
  migration is included.
* CON-006: Production content and sensitive evidence remain in approved
  controlled systems and are not copied into this repository.

## Assumptions and Open Questions

| ID | Item | Evidence state | Owner or next action |
|----|------|----------------|---------------------|
| ASM-001 | Approximately 150 users participate in the pilot. | Assumption | Sponsor and PMO to confirm |
| ASM-002 | The pilot lasts 8 to 10 weeks. | Assumption | Planning owner to confirm |
| ASM-003 | Current search takes 10 to 15 minutes. | Assumption | Measure baseline |
| ASM-004 | Required metadata can be remediated within the pilot. | Assumption | Capacity and inventory review |
| OQ-001 | Who is the executive sponsor, budget owner, and Product owner? | Open | Programme sponsor |
| OQ-002 | Which licences, capacity, and surfaces are supported for the pilot group? | Open | IT and Procurement |
| OQ-003 | Which labels and HR-restricted libraries may be grounded? | Open | Compliance and HR |
| OQ-004 | Is 85% a source-connection gate and 100% the final accepted-scope target? | Open | Product and Technical leads |
| OQ-005 | Who owns each library, the agent, support, and Content Quality queue? | Open | Department heads and Product owner |
| OQ-006 | Which proposed metric thresholds become approved targets? | Open | Sponsor and Product owner |
| OQ-007 | Which surfaces can expose all required source metadata? | Open | Technical lead |
| OQ-008 | Is external publication intentionally excluded from this release? | Open | Product, Commercial, Security, and Operations |
| OQ-009 | Is there a specialized Microsoft Foundry tool, evaluation, or governance need that Copilot Studio does not satisfy, and do its preview and licensing constraints justify inclusion? | Open | Product and Technical leads |

## Evidence and Decision Dispositions

| Gap ID | Evidence IDs | PRD target | Disposition |
|--------|--------------|------------|-------------|
| GAP-001 | C32-C35 | Users, rules, and scope | Incorporated with synthetic-evidence limits |
| GAP-002 | C36-C41 | Functional, NFR, guardrail, journey, and test content | Incorporated as proposed draft requirements |
| GAP-003 | C37, C43, W1-W4 | Architecture and publication alternatives | Incorporated as decision alternatives, not commitments |
| GAP-004 | C36, C41 | Metadata threshold | Deferred pending D13 resolution |
| GAP-005 | C32, C36-C43 | Baseline and achieved outcomes | Retained as open assumptions; no performance claim made |
| GAP-006 | W1-W4 | Microsoft Foundry option | Incorporated as a conditional tool, evaluation, or governance extension; direct Foundry SharePoint and Copilot harness routes remain prototype or preview-only |

External references:

* [Microsoft Foundry SharePoint grounding](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/sharepoint)
* [Microsoft Foundry Copilot harness](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-tools-skills-copilot-harness)
* [Microsoft Foundry Toolbox with Microsoft Copilot](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/use-toolbox-copilot)
* [Microsoft Agent 365 integration with Foundry](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-365-integration)

Primary research artifact:
`.copilot-tracking/research/2026-12-10/hve-dms-context-discovery-research.md`.

## Human Review

* [ ] Reviewed and validated by a qualified human reviewer

## Document Metadata

* Template basis: `requirements-author/templates/prd/prd-full.md`
* Source BRD: `BRD-2026-12-001`
* Evidence status: Draft, synthetic, and human-review pending
