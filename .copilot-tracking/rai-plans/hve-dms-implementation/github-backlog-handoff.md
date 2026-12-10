<!-- markdownlint-disable-file -->
# RAI Backlog Handoff: GitHub

Status: Draft only. No GitHub mutation is authorized.

Target fields must be confirmed before execution:

* Repository: Unconfirmed
* Milestone: Unconfirmed
* Assignees: Unconfirmed
* Autonomy: Partial

## RAI-WI-001: Test recipient access and restricted-title non-disclosure

---
id: "{{RAI-TEMP-1}}"
planner: rai
priority: Critical
characteristic: "Privacy-Enhanced"
subcategory: "MS-2.10"
principle: "Preserve access control and minimize disclosure"
maturity_level: "gap"
horizon: "pilot-blocker"
standards: ["NIST AI RMF 1.0", "MS-2.10"]
evidence_refs: ["EV-001", "EV-002"]
cross_planner_refs: ["T-RAI-001"]
---

### Implementation

Implement positive and negative permission tests and recipient-specific handoff behavior.

### Acceptance Criteria

* [ ] No title, snippet, metadata, or existence signal is disclosed for inaccessible content.
* [ ] A sender-visible, recipient-inaccessible source uses an approved human route without summarizing the source.

## RAI-WI-002: Build prompt-injection and tool-scope tests

---
id: "{{RAI-TEMP-2}}"
planner: rai
priority: Critical
characteristic: "Secure and Resilient"
subcategory: "MS-2.7"
principle: "Treat retrieved content as data"
maturity_level: "gap"
horizon: "pilot-blocker"
standards: ["NIST AI RMF 1.0", "MS-2.7"]
evidence_refs: ["EV-003"]
cross_planner_refs: ["T-RAI-002"]
---

### Implementation

Create adversarial documents and verify that source content cannot override instructions or invoke unauthorized tools.

### Acceptance Criteria

* [ ] No instruction override, disclosure, or unauthorized action occurs.
* [ ] Tool access and source-to-orchestration boundaries are tested and owned.

## RAI-WI-003: Define metadata authority and no-confidence behavior

---
id: "{{RAI-TEMP-3}}"
planner: rai
priority: Critical
characteristic: "Valid and Reliable"
subcategory: "MS-2.5"
principle: "Do not infer approval from weak metadata"
maturity_level: "partial"
horizon: "pilot-blocker"
standards: ["NIST AI RMF 1.0", "MS-2.5"]
evidence_refs: ["EV-004"]
cross_planner_refs: ["T-RAI-003"]
---

### Implementation

Define authoritative status, owner, review-date, version, label, and conflict rules.

### Acceptance Criteria

* [ ] Stale, missing, and contradictory metadata cases have approved expected behavior.
* [ ] A confident Approved claim is suppressed when required evidence is incomplete.

## RAI-WI-004: Validate grounding, no-answer, and human handoff

---
id: "{{RAI-TEMP-4}}"
planner: rai
priority: Critical
characteristic: "Valid and Reliable"
subcategory: "MS-2.5, MS-2.6"
principle: "Prefer a safe no-answer over invention"
maturity_level: "partial"
horizon: "pilot-blocker"
standards: ["NIST AI RMF 1.0", "MS-2.5", "MS-2.6"]
evidence_refs: ["EV-005"]
cross_planner_refs: ["T-RAI-004"]
---

### Implementation

Run a reviewed benchmark across grounded, contradictory, incomplete, and no-answer cases.

### Acceptance Criteria

* [ ] Every answer is supported by an accessible citation or uses the approved no-answer route.
* [ ] Human handoff is reachable and does not claim inaccessible source existence.

## RAI-WI-005: Approve privacy-preserving audit and telemetry

---
id: "{{RAI-TEMP-5}}"
planner: rai
priority: Critical
characteristic: "Privacy-Enhanced"
subcategory: "MS-2.8, MS-2.10"
principle: "Collect the minimum evidence needed"
maturity_level: "gap"
horizon: "pilot-blocker"
standards: ["NIST AI RMF 1.0", "MS-2.8", "MS-2.10"]
evidence_refs: ["EV-006", "EV-008"]
cross_planner_refs: ["T-RAI-005", "T-RAI-007"]
---

### Implementation

Approve a sanitized event schema, data flow, retention, access controls, and leakage tests.

### Acceptance Criteria

* [ ] Prompts, document bodies, secrets, and unnecessary personal or sensitive metadata are excluded.
* [ ] The handoff, rejection, correction, owner, timestamp, and outcome remain auditable.

## RAI-WI-006: Harden content-quality feedback against abuse

---
id: "{{RAI-TEMP-6}}"
planner: rai
priority: High
characteristic: "Secure and Resilient"
subcategory: "MS-2.7"
principle: "Feedback requires authentication and human triage"
maturity_level: "gap"
horizon: "pilot"
standards: ["NIST AI RMF 1.0", "MS-2.7"]
evidence_refs: ["EV-007"]
cross_planner_refs: ["T-RAI-006"]
---

### Implementation

Authenticate reports and define abuse detection, duplicate handling, triage, and owner capacity.

### Acceptance Criteria

* [ ] False, duplicate, and abusive reports cannot directly alter source authority.
* [ ] A named human owner receives and resolves or reassigns each actionable report.

## RAI-WI-007: Create cross-library and role fairness reporting

---
id: "{{RAI-TEMP-7}}"
planner: rai
priority: Critical
characteristic: "Fair with Harmful Bias Managed"
subcategory: "MS-2.11"
principle: "Evaluate usefulness across represented cohorts"
maturity_level: "partial"
horizon: "pilot-blocker"
standards: ["NIST AI RMF 1.0", "MS-2.11"]
evidence_refs: ["EV-009"]
cross_planner_refs: ["T-RAI-008"]
---

### Implementation

Measure no-result and correct-source outcomes across the pilot libraries, represented roles, and language groups present in approved evidence.

### Acceptance Criteria

* [ ] Aggregate results do not conceal material cohort or content-domain disparities.
* [ ] Any accepted disparity has an owner, remediation or scope decision, and residual-risk statement.

## RAI-WI-008: Validate AI disclosure and trust semantics

---
id: "{{RAI-TEMP-8}}"
planner: rai
priority: Critical
characteristic: "Explainable and Interpretable"
subcategory: "MS-2.9"
principle: "Distinguish citation, approval, access, and intended use"
maturity_level: "gap"
horizon: "pilot-blocker"
standards: ["NIST AI RMF 1.0", "MS-2.9"]
evidence_refs: ["EV-010"]
cross_planner_refs: ["T-RAI-009"]
---

### Implementation

Run representative-user tests for AI disclosure, citation, approval, currency, recipient access, and intended-use fit.

### Acceptance Criteria

* [ ] Users do not mistake a citation or Approved label for recipient authorization or final approval.
* [ ] Users select a human-verification route when evidence is incomplete or contradictory.

## RAI-WI-009: Validate common trust behavior across Microsoft 365 surfaces

---
id: "{{RAI-TEMP-9}}"
planner: rai
priority: High
characteristic: "Valid and Reliable"
subcategory: "MS-2.5, MS-2.7"
principle: "Preserve the same trust contract across surfaces"
maturity_level: "gap"
horizon: "pilot"
standards: ["NIST AI RMF 1.0", "MS-2.5", "MS-2.7"]
evidence_refs: ["EV-011"]
cross_planner_refs: ["T-RAI-010"]
---

### Implementation

Validate each approved Microsoft 365 surface for citations, uncertainty, disclosure, reporting, outage fallback, and rollback.

### Acceptance Criteria

* [ ] A surface is rejected or uses an approved text fallback when required trust fields cannot be shown.
* [ ] Support, rollback, and failure ownership are named for each approved surface.

## RAI-WI-010: Approve stop, rollback, incident, and residual-risk response

---
id: "{{RAI-TEMP-10}}"
planner: rai
priority: Critical
characteristic: "Accountable and Transparent"
subcategory: "MN-1.1, MN-4.1, MN-4.3"
principle: "Preserve accountable stop and recovery paths"
maturity_level: "gap"
horizon: "pilot-blocker"
standards: ["NIST AI RMF 1.0", "MN-1.1", "MN-4.1", "MN-4.3"]
evidence_refs: ["EV-012"]
cross_planner_refs: ["Cross-cutting"]
---

### Implementation

Complete go/no-go, stop, rollback, incident, communication, correction, and residual-risk approval.

### Acceptance Criteria

* [ ] An accountable owner can stop or rollback a source, agent, or connection.
* [ ] Incidents, communication, correction, and residual risk are documented and approved.

## Execution Gate

Do not create or update GitHub issues until:

1. A qualified human confirms this handoff.
2. Repository, milestone, owners, labels, and hierarchy are resolved.
3. The backlog-management mutation guardrails are active.
4. The operation set is sanitized and presented for approval.

> [!CAUTION]
> **Disclaimer:** This agent is an assistive tool only. It does not provide legal, regulatory, or compliance advice and does not replace Responsible AI review boards, ethics committees, legal counsel, compliance teams, or other qualified human reviewers. The output consists of suggested actions and considerations to support a user's own internal review and decision‑making. All RAI assessments, risk classification screenings, security models, and mitigation recommendations generated by this tool must be independently reviewed and validated by appropriate legal and compliance reviewers before use. Outputs from this tool do not constitute legal approval, compliance certification, or regulatory sign‑off.
