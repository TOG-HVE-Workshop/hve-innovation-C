---
brd_id: "BRD-2026-12-001"
title: "HVE DMS Implementation Business Requirements Outline"
status: "draft"
version: "0.1.0"
owners: ["Programme sponsor (TBC)"]
reviewers: ["SME", "Product Owner", "Design Lead", "Technical Lead", "Compliance", "Accessibility", "Responsible AI", "Operations"]
created_date: "2026-12-10"
last_updated: "2026-12-10"
business_goal_ids: ["BG-001", "BG-002", "BG-003", "BG-004"]
business_goal_smart_status: "deferred"
fr_to_ac_coverage_threshold_pct: 80.0
diagram_format: "none"
lineage:
  supersedes: []
  superseded_by: []
  last_brd_id: null
requirement_id_prefixes:
  fr: "FR"
  ac: "AC"
  nfr: "NFR"
  con: "CON"
  br: "BR"
license: "CC-BY 4.0 (Microsoft HVE-Core)"
---

> [!IMPORTANT]
> This is a concise discovery-stage BRD outline for human review. It uses
> approved synthetic workshop evidence only. Proposed targets and decisions are
> not approved customer commitments.

## Executive Summary

The workshop scenario concerns a Microsoft 365 document environment in which
employees cannot reliably identify the current approved document. Stakeholders
report repeated searching, colleague escalation, uncertainty among similar
files, use of outdated material, onboarding friction, and difficulty proving
that governed content is controlled. The inventory observes duplicates,
conflicting versions, missing metadata, absent owners, and overdue review dates.

The proposed business outcome is a bounded internal pilot that helps users find
and verify approved content without widening access. The candidate first scope
is three SharePoint libraries: Policies and Standards, Delivery Templates, and
Sales Enablement. A Microsoft 365-based search and navigation agent is a
candidate enabler, not an approved implementation commitment.

Business benefit remains a hypothesis until baselines and pilot results are
measured. Proposed search-time, citation-quality, adoption, metadata, response
time, and feedback-closure targets require human acceptance and validation.

## Business Problem

| Evidence state | Statement |
|----------------|-----------|
| Evidence-backed | Employees cannot reliably identify the current approved version of a document when similar copies exist across Microsoft 365 locations and shared channels. |
| Evidence-backed | The sample inventory contains duplicate or conflicting documents, missing ownership or review metadata, stale review dates, and unmanaged locations. |
| Reported | Users repeatedly search, ask colleagues, and use personal or team copies as workarounds. |
| Reported | New hires depend on colleagues because they do not know where key policies and templates are stored. |
| Reported | Outdated material may be used in client-facing work. |
| Assumption | The current median search duration is 10 to 15 minutes. This value must be baselined. |
| Assumption | Broader organization-scale and volume figures are not yet production facts. |

## Stakeholders

| Stakeholder or role | Interest and impact | Current decision right |
|---------------------|---------------------|------------------------|
| Executive sponsor | Business value, risk, funding, and adoption | Name TBC; budget authority unconfirmed |
| Product owner | Scope, outcomes, backlog priority, and release decisions | Name TBC |
| Project Manager | Finds approved delivery templates and uses them in client work | Primary illustrated user |
| Presales Consultant | Finds approved proposal and case-study material before client use | Affected user |
| New Hire | Finds role-relevant policies and starter documents | Affected user |
| Records and Compliance Coordinator | Content governance, ownership, review, and audit readiness | Reviewer and content-quality role |
| Library and content owners | Metadata quality, review dates, and source corrections | Operational ownership required |
| Microsoft 365 administrator | Permissions, publication, environments, and supportability | Required technical authority |
| IT and Procurement | Licensing and capacity decisions | Required decision owner |
| IT Service Desk | First-line support and support-volume evidence | Operational stakeholder |
| Security, Accessibility, and RAI reviewers | Safety, privacy, inclusive access, and publication controls | Review gates pending |

## Business Goals and Measurable Outcomes

| ID | Evidence-backed goal | Proposed target and evidence needed | Evidence state |
|----|----------------------|-------------------------------------|----------------|
| BG-001 | Help authorized employees reach the correct approved source with less search effort. | Proposed: median time below 3 minutes after a measured baseline is captured. | Outcome and target are proposed; baseline is open. |
| BG-002 | Increase confidence that returned content is current and governed. | Proposed: at least 90% of the 20 benchmark questions return the correct approved source in the top 3 citations. | Proposed; test set exists, but no completed pilot evidence exists. |
| BG-003 | Improve content governance and correction. | Proposed: 100% required metadata completeness for in-scope pilot documents and at least 80% of outdated-content reports closed within 5 business days. | Proposed; metadata owner and service target require approval. |
| BG-004 | Reduce support demand and improve adoption. | Proposed: at least 60% weekly active use after 6 weeks and a downward trend in `where is X` support requests. | Proposed; population and baseline remain open. |
| BG-005 | Provide a permission-aware and accessible experience. | Proposed acceptance: no inaccessible titles or content are revealed, and custom interaction surfaces pass keyboard and screen-reader checks. | Evidence-backed requirement direction; thresholds and test completion remain pending. |

## Scope

### In Scope

* Three pilot SharePoint libraries: Policies and Standards, Delivery
  Templates, and Sales Enablement
* A governed metadata and naming foundation for in-scope pilot content
* Natural-language document discovery for named pilot users
* Approved-source preference, source citation, and trust metadata
* Permission-aware retrieval using the signed-in user's access
* Safe no-answer and human-handoff behavior
* Outdated-content feedback to a named content owner
* Internal publication through approved Microsoft 365 surfaces
* Baseline measurement, benchmark testing, usability validation, and
  accessibility validation

### Non-Goals

* Migration of every legacy file share or personal OneDrive
* OCR or digitization of scanned archives
* Customer-facing or externally shared agent experiences in Wave 1
* Automated deletion, retention enforcement, or records declaration
* ERP, CRM, ticketing-system, email, or personal OneDrive knowledge ingestion
* Replacing the internal Copilot Studio experience with a custom platform or
  custom model
* A Microsoft Foundry-hosted end-user agent as the default production path. A
  conditional Foundry prototype or tool extension remains a proposed option.
* Marketplace or Copilot Agent Store publication in Wave 1
* Guaranteed commercial revenue, pricing, or product-market fit

## Business Rules

* BR-001: Only documents with `Approved` status shall be treated as current.
* BR-002: Access shall follow the signed-in user's existing SharePoint
  permissions; the solution shall not widen access.
* BR-003: In-scope documents shall carry required governance metadata:
  document type, department, owner, status, review date, and classification.
* BR-004: Draft, In Review, Approved, and Archived shall remain distinct
  document states.
* BR-005: Document names shall follow the approved department, type, title,
  and major/minor version convention. Uncontrolled suffixes such as `FINAL`
  shall not identify authority.
* BR-006: Public, Internal, Confidential, and Highly Confidential classifications
  shall remain distinct. Whether any Highly Confidential content may be
  grounded is an open Compliance decision; the proposed Wave 1 rule excludes it.
* BR-007: A cited document shall identify its owner and review information so a
  user can assess currency.
* BR-008: The solution shall not invent an answer when no grounded, accessible
  source exists and shall offer an approved human handoff.
* BR-009: The solution shall read content only; Wave 1 shall not change
  retention or records policy.

## Business Requirement Outline

* FR-001: The business process shall allow an authorized pilot user to ask for
  an in-scope document in natural language so that the user can avoid
  repository-by-repository browsing.
* FR-002: The business process shall return only sources the user is permitted
  to access so that restricted content is not exposed.
* FR-003: The business process shall identify the current approved source and
  show citation and governance metadata so that the user can evaluate trust.
* FR-004: The business process shall disclose when no grounded accessible
  answer exists and offer an approved handoff so that uncertainty is visible.
* FR-005: The business process shall let a user report a cited document as
  outdated so that the named content owner can correct or review it.
* FR-006: The business process shall support baseline and pilot measurement for
  time to correct document, source accuracy, adoption, metadata completeness,
  support demand, and feedback resolution.
* FR-007: The business process shall provide an inclusive interaction on
  approved surfaces so that keyboard, screen-reader, contrast, and plain
  language needs can be validated.

## Constraints

* CON-001: Microsoft 365 services define the Wave 1 platform boundary; no
  third-party platforms are approved for this outline.
* CON-002: The pilot is limited to three libraries and a named user group.
  Final pilot size and 8- to 10-week duration remain proposed.
* CON-003: Libraries shall be connected only after permission review and the
  agreed metadata-readiness gate.
* CON-004: Existing SharePoint permissions, sensitivity controls, and
  tenant-governance policies constrain access behavior.
* CON-005: Licensing and Copilot Studio capacity are not yet confirmed.
* CON-006: Approved production Microsoft 365 content and sensitive evidence
  must remain in approved controlled systems and are not to be copied into the
  repository.
* CON-007: If Microsoft Foundry is selected, SharePoint grounding, user
  identity, project roles, preview acceptance, licensing, same-tenant access,
  region, consent, and Teams publication limitations shall be validated before
  commitment.

## Acceptance Criteria

| ID | Given | When | Then | Status |
|----|-------|------|------|--------|
| AC-001 | A pilot user has access to two versions of the same in-scope document, one Approved and one Archived | The user asks for the current document | The result presents the Approved version first and identifies its status, owner, and review information. | Proposed |
| AC-002 | A user lacks access to a restricted library | The user asks for content from that library | No title or content from that library is returned, and the response states that no accessible match was found. | Proposed |
| AC-003 | No grounded accessible source matches a user's question | The user submits the question | The response does not invent an answer and offers an approved human-handoff option. | Proposed |
| AC-004 | A cited document is outdated or incorrect | The user reports it through the approved experience | A Content Quality item identifies the source and routes it to a named owner. | Proposed |
| AC-005 | The approved benchmark set is run against the pilot | Twenty defined questions are evaluated | The agreed source-quality and correct-document thresholds are measured and recorded rather than assumed. | Proposed |
| AC-006 | Baseline search tasks and service-desk categories are available | Pilot measurements are performed | The same measures are recorded before and after the pilot so the claimed benefit can be evaluated. | Proposed |
| AC-007 | A custom interaction surface is presented to a keyboard or screen-reader user | Required actions are exercised | Actions are reachable, announced, and not conveyed through color alone. | Proposed |

## Assumptions and Proposed Decisions

| ID | Item | Status | Validation needed |
|----|------|--------|-------------------|
| ASM-001 | Approximately 150 users participate in the pilot. | Assumption | Sponsor and PMO confirmation |
| ASM-002 | The pilot lasts 8 to 10 weeks. | Assumption | Schedule and resource approval |
| ASM-003 | Search currently takes 10 to 15 minutes on average. | Assumption | Timed baseline using representative tasks |
| ASM-004 | Required metadata and permissions can be remediated within the pilot. | Assumption | Inventory and owner capacity review |
| ASM-005 | Licensing and capacity are available to the pilot group. | Assumption | IT and Procurement decision |
| DD-001 | Use an internal, three-library Copilot Studio pilot as the first delivery option. | Proposed decision | Human approval plus Technical validation |
| DD-002 | Use a declarative Microsoft 365 Copilot agent as a possible parallel option for licensed users. | Proposed alternative | Capability and licensing confirmation |
| DD-003 | Keep custom Azure retrieval and external publication out of the first scope. | Proposed decision | Confirmed by available workshop evidence, subject to review |
| DD-004 | Treat 85% metadata readiness as a possible connection gate and 100% completeness as a final pilot criterion. | Proposed decision | Product, Technical, and content-owner reconciliation |
| DD-005 | Keep Copilot Studio as the primary internal experience and consider Microsoft Foundry only as a conditional pro-code toolbox, evaluation, or governance extension. | Proposed decision | Validate the need, licensing, identity, preview, tenant, and publishing route |

## Dependencies

| ID | Dependency | Owner | Evidence state |
|----|------------|-------|----------------|
| DEP-001 | SharePoint permission review for all pilot libraries | Microsoft 365 administrator | Required |
| DEP-002 | Published and agreed sensitivity-label behavior | Compliance | Open decision |
| DEP-003 | Approved Power Platform environments and data policies | Power Platform administrator | Required |
| DEP-004 | Named owner for each in-scope library | Department heads | Required |
| DEP-005 | Approved licensing and capacity model | IT and Procurement | Open decision |
| DEP-006 | Product owner and Content Quality queue owner | Product and Operations | Required |
| DEP-007 | Security, Accessibility, Responsible AI, and publication-readiness reviews | Assigned reviewers | Pending |
| DEP-008 | If Foundry is selected, an approved Foundry project, user roles, MCP or SharePoint identity, licensing, consent, region, preview acceptance, and Agent 365 governance decision | Technical lead, Security, and Procurement | Conditional |

## Risks

| Priority | Risk | Impact | Required response |
|----------|------|--------|-------------------|
| High | Broken or inherited permissions expose unintended content. | Trust and security incident | Review access and run negative permission tests before connection. |
| High | Sparse or inaccurate metadata reduces source quality. | Wrong or missing results | Define readiness criteria and remediate pilot content. |
| High | Licensing or capacity is unavailable. | Required channels cannot launch | Confirm the model before implementation commitment. |
| High | Sponsor, budget, and success authority are unnamed. | Scope and investment cannot be approved | Name the accountable owners. |
| High | Users over-trust an AI answer or outdated source. | Incorrect business action | Require citations, review dates, disclosure, and no-answer behavior. |
| Medium | Uneven content quality biases ranking by department. | Unequal usefulness | Apply readiness review and cross-library tests. |
| Medium | Low adoption prevents value realization. | Investment produces no measurable benefit | Use in-flow channels, champions, onboarding, and adoption measurement. |
| Medium | Feedback reports lack an owner or service process. | Outdated content persists | Assign an owner and approve the service target. |
| Medium | Target metrics are optimized before a baseline is known. | False proof of improvement | Measure first, then confirm targets. |

## Open Questions

| ID | Question | Owner | Target phase | Status |
|----|----------|-------|--------------|--------|
| OQ-001 | Who is the executive sponsor and budget owner? | Programme sponsor | Before planning commitment | Open |
| OQ-002 | What is the measured baseline for time to find a document and support demand? | PMO, SME, Service Desk | Pilot baseline | Open |
| OQ-003 | Which sensitivity labels and HR libraries may be grounded? | Compliance and HR | PRD | Open |
| OQ-004 | Which licences and capacity apply to pilot and broader rollout? | IT and Procurement | PRD | Open |
| OQ-005 | Who owns each library and the Content Quality list? | Department heads and Records | PRD or Operations | Open |
| OQ-006 | How is the proposed five-business-day feedback target approved and staffed? | Records and Operations | Operations | Open |
| OQ-007 | Are 85% metadata readiness and 100% pilot completeness intentionally different gates? | Product and Technical leads | PRD | Open |
| OQ-008 | Can every required source field be shown on each approved interaction surface? | Technical lead | PRD | Open |
| OQ-009 | Which proposed outcome thresholds become committed pilot targets? | Executive sponsor and Product owner | Planning | Open |
| OQ-010 | Is the external commercial or publication path intentionally out of scope for the approved first release? | Product and Commercial owners | Planning | Open |
| OQ-011 | Does the pilot need a Microsoft Foundry tool, evaluation, or governance capability that Copilot Studio cannot satisfy? | Product and Technical leads | Planning | Open |

## Evidence Sources

* `.copilot-tracking/research/2026-12-10/hve-dms-implementation-session-context.md`
* `.copilot-tracking/research/2026-12-10/hve-dms-context-discovery-research.md`
* `.copilot-tracking/research/workshop-input/sme/01-context-pack.docx`
* `.copilot-tracking/research/workshop-input/sme/01a-stakeholder-interview-notes.pdf`
* `.copilot-tracking/research/workshop-input/sme/01c-document-inventory-sample.xlsx`
* `.copilot-tracking/research/workshop-input/sme/01d-sample-knowledge-source-document-management-standard.pdf`
* `.copilot-tracking/research/workshop-input/requirements/02-requirements.docx`
* `.copilot-tracking/research/workshop-input/design/04-experience-draft.docx`
* `.copilot-tracking/research/workshop-input/architecture/05-architecture-and-publication-notes.docx`
* `.copilot-tracking/research/workshop-input/architecture/05c-agent-validation-test-set.xlsx`
* `.copilot-tracking/research/workshop-input/integration/06-solution-integration-handoff.pdf`
* `.copilot-tracking/research/workshop-input/publication/07-publication-readiness-checklist.pdf`

## Human Review

* [ ] Reviewed and validated by a qualified human reviewer

## Document Metadata

* Template basis: `requirements-author/templates/brd/brd-full.md`
* Evidence status: Draft, synthetic, and discovery-stage
* Scope authority: The approved workshop session context and approved evidence
  package
