<!-- markdownlint-disable-file -->
# Task Research: HVE DMS Implementation Evidence Synthesis

| Field              | Value                         |
|--------------------|-------------------------------|
| Date               | 2026-12-10                    |
| Researcher / agent | RPI Agent using rpi-research  |
| Output mode        | analysis                      |
| Session            | hve-dms-implementation        |

## Executive Summary

* Bottom line: The uploaded workshop package now supplies a coherent synthetic
  scenario for a Microsoft 365 Knowledge Hub. It supports the problem, user
  groups, minimum viable workflow, architecture direction, test corpus,
  success hypotheses, and delivery risks.
* The strongest first slice is an internal pilot across three curated
  SharePoint libraries. A permission-aware, cited agent should help users find
  an approved source, while a feedback loop supports content correction.
* The evidence does not yet establish the sponsor, budget, measured baseline,
  licensing decision, final label policy, or completed role reviews. Commercial
  pricing and external publication remain assumptions.
* Research status: Complete for the approved uploaded package.
* Planning readiness: Not ready for planning until a qualified human reviews
  the refreshed canvas and synthesis and the critical decision gates are
  accepted or assigned.

## What You May Not Know

The package is synthetic workshop evidence, not proof of a real client state.
Its business targets are proposed, and the validation workbook's sample result
is illustrative. A polished business canvas therefore does not remove the need
for a measured baseline, owner decisions, Microsoft 365 tenant verification, or
the pending Design, Technical, Security, Accessibility, Responsible AI, and
publication checks.

## Findings

### A specific, recurring user problem is supported

The evidence reports that employees cannot reliably identify the current
approved document. The inventory observes duplicates, missing owners or review
dates, conflicting copies, and unmanaged locations across Teams, SharePoint,
OneDrive, email, and a legacy file share. Stakeholders report manual searching,
colleague escalation, outdated client material risk, and onboarding friction.

The package does not provide measured frequency or duration. The 10- to
15-minute search estimate is a placeholder requiring baseline observation.

* Questions: Q5, Q6
* Evidence state: Evidence-backed problem with an unmeasured baseline
* Evidence: C20, C21, C22, C23
* Confidence and limits: High for the synthetic scenario; low for real-client
  prevalence and quantified impact.

### The target users and likely decision roles are identifiable

The primary personas are Project Manager Alex, Presales Consultant Sam, New
Hire Jordan, Records and Compliance Coordinator Riley, and Microsoft 365
administrator Taylor. Delivery, Sales and Presales, HR, Finance, Legal and
Compliance, and IT are represented.

The executive sponsor and budget owner remain unconfirmed. The canvas assumes
an operations budget owner, but it does not establish a named payer or final
approval authority.

* Questions: Q5, Q7
* Evidence state: Supported users; unresolved decision-maker
* Evidence: C20, C24, C25, C26
* Confidence and limits: High for persona scope; low for accountable sponsor,
  payer, and commercial buyer.

### The minimum viable workflow is concrete enough to validate

The first slice is intentionally small: three SharePoint libraries, one
permission-aware agent, one feedback loop, and one 20-question test set. The
primary workflow is a Project Manager asking for the approved fixed-price
project kickoff pack and receiving a cited, approved source with owner and
review information.

The agent must prefer approved content, preserve existing permissions, safely
decline unsupported questions, and route outdated-content reports. This is a
retrieval-and-trust MVP, not a migration of all Microsoft 365 content.

* Questions: Q6, Q8
* Evidence state: Evidence-backed MVP
* Evidence: C20, C24, C27, C28, C29
* Confidence and limits: High for the workshop scope; technical feasibility still
  depends on platform, licensing, metadata, permissions, and card behavior.

### Value is plausible but not yet proven

The value proposition connects current approved content, citations, owner and
review data, in-flow access, and content-quality correction. It responds
directly to the reported pain. Proposed outcomes include faster retrieval,
reduced use of outdated content, improved onboarding, and fewer support
requests.

No measured search baseline, support trend, adoption result, financial benefit,
or completed usability study exists. The candidate targets are testable but
remain hypotheses.

* Questions: Q6, Q8
* Evidence state: Supported hypothesis, not realized value
* Evidence: C20, C24, C25, C29
* Confidence and limits: Medium. The causal chain is coherent, but benefit
  realization requires pilot evidence.

### Costs and commercial value are bounded assumptions

The package identifies Copilot Studio capacity, Microsoft 365 Copilot licensing,
Power Platform environments, implementation, content cleanup, permission
review, support, governance, and change-management effort as cost drivers. A
custom Azure retrieval architecture is deliberately rejected for the pilot
because of higher cost and operations burden.

Internal productivity and risk reduction are the current value-capture model.
Fixed-fee assessment and optional managed service are later assumptions. No
price, margin, package, buyer approval, billing unit, or external publication
commitment is approved.

* Questions: Q7, Q8
* Evidence state: Supported assumptions and explicit unknowns
* Evidence: C25, C27, C30
* Confidence and limits: Medium for cost categories; low for amounts and
  commercial viability.

### Measurement and risks are sufficiently structured for a planning gate

The package proposes outcome, quality, performance, accessibility, governance,
and adoption measures. It includes a 20-question corpus and acceptance
criteria. The largest delivery risks are oversharing, incomplete metadata,
unclear licensing, missing ownership, low adoption, and external publication
before required review.

These measures and risks support planning, but the human review and owner
decisions remain preconditions. The generated materials must not be treated as
approved implementation authority.

* Questions: Q8
* Evidence state: Proposed evaluation and risk framework
* Evidence: C24, C28, C29, C30, C31
* Confidence and limits: High for framework completeness; no pilot results yet.

## Recommendation and Alternatives

* Recommendation: Use the refreshed canvas as the reviewed scenario baseline
  for an internal, three-library pilot. Keep Planning blocked until a human
  confirms the synthesis and the sponsor, label, licensing, baseline, and
  ownership gates have explicit disposition.
* Rationale: The evidence supports a bounded retrieval, trust, and content-
  quality pilot. It does not support broad migration, commercial claims,
  external publication, or production implementation.

| Option | Benefits | Costs and risks | Evidence | Disposition |
|--------|----------|-----------------|----------|-------------|
| Three-library internal MVP | Fast feedback on findability, trust, and governance | Depends on permissions, metadata, licensing, and owners | C20-C31 | Selected |
| Broad enterprise migration | Addresses more repositories | High scope, remediation, and change risk; weak fit to available evidence | C20, C24 | Rejected |
| Custom Azure retrieval | Greater ranking control | Highest cost and operating burden; pilot need not require it | C27 | Rejected |
| Marketplace-first publication | Potential repeatability and revenue | Security, commercial, licensing, and publication gates unresolved | C25, C27, C30, C31 | Deferred |

## Scope and Questions

* Goal: Synthesize the uploaded workshop evidence and update the lean canvas
  without drafting requirements, backlog items, a plan, or implementation.
* Audience: SME, Project Management, Design, Technical, Security, Accessibility,
  Responsible AI, Operations, and publication reviewers.
* In scope: Problem, users, decision-maker, value, MVP, channels, revenue and
  value capture, cost, metrics, risks, dependencies, and unknowns.
* Out of scope: Production validation, implementation, external publication,
  backlog mutation, live tenant access, and sensitive production evidence.
* Criteria: Separate facts, reported observations, assumptions, and unresolved
  decisions. Do not treat draft targets or an illustrative result as evidence
  of achieved performance.

| ID | Question | Status |
|----|----------|--------|
| Q5 | What problem and target users are supported? | Answered with evidence |
| Q6 | What value proposition and minimum workflow are supported? | Answered with caveats |
| Q7 | What channels, decision-maker, revenue, and commercial assumptions are known? | Partially answered; decision gates remain |
| Q8 | What costs, metrics, dependencies, risks, and unknowns are evidenced? | Answered as proposed targets and open gates |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact |
|-------|---------------------------|--------|-------|---------------------------|----------|--------|
| D6 | Pilot slice | Confirmed for workshop use | Research synthesis | Three libraries and one agent form a bounded hypothesis | C20, C24, C27 | Enables focused human review |
| D7 | Human review | Approved | User / qualified human reviewer | User approved the refreshed canvas and synthesis as the workshop evidence baseline on 2026-12-10 | Human review response; C20-C31 | Removes the Research-to-Plan review gate; critical implementation gates remain |
| D8 | Sponsor and funding | Open | Programme sponsor | No named executive owner or budget authority exists | C20, C24, C25 | Blocks kickoff |
| D9 | Internal versus external route | Confirmed for Wave 1 | Workshop package | Internal pilot is in scope; Marketplace and external experiences are deferred | C24, C25, C27 | Prevents scope expansion |

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest resolution | Owner |
|----------|------|----------------------------------|--------|---------------------|-------|
| High | Authority | Who is the executive sponsor and budget owner? | No approved funding or metric authority | Named decision and approval | Programme sponsor |
| High | Measurement | What is the measured search baseline? | Benefit cannot be compared | Time representative tasks in pilot week 1 | PMO and SME |
| High | Security | Which labels and HR libraries may be grounded? | Restricted content could be queried incorrectly | Approved label and exclusion matrix | Compliance and HR |
| High | Dependency | Which licences and capacity apply? | Pilot channels or publication could be unavailable | Approved licensing and capacity model | IT and Procurement |
| High | Governance | Who owns libraries and the feedback queue? | No one may maintain content or close issues | Named operational owners and service target | Department heads and Records |
| High | Platform | Are current permissions and metadata ready? | Search could expose or rank unintended sources | Permission review and metadata readiness gate | M365 administrator and owners |
| Medium | Commercial | Is there an approved external offer? | Revenue and publication claims remain speculative | Explicit internal-only decision or commercial case | Product and commercial owner |
| Medium | Validation | Are targets realistic and test evidence complete? | The pilot could optimize to unsupported thresholds | Baseline, pilot results, and role review | PMO, QA, and technical lead |

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Research disposition | executed |
| Decision participation | user-owned; manual RPI phase-by-phase context |
| Planning Readiness | Ready for planning, with sponsor, baseline, label, licensing, ownership, and role-review decisions carried forward as explicit plan gates |
| Research depth and helpers | One complete Wider, Deeper, and Contrarian revalidation cycle; no helper use |
| Blockers | Sponsor, baseline, sensitivity policy, licensing, permissions, metadata ownership, and role reviews remain open for Planning; no blocker prevents planning itself |
| Output mode and planning support | analysis; suitable as a decision input, not implementation authority |
| Continuation owner | User / manual RPI Agent |
| Next action | Wait for an explicit `/rpi-plan` request |
| Primary evidence file | .copilot-tracking/research/2026-12-10/hve-dms-implementation-research.md |

## Research Record

### Method and Boundaries

| Field | Record |
|-------|--------|
| Research posture and provenance | balanced; the scope spans business, user, product, technical, governance, and commercial claims |
| Helper lane effort | auto; no helper used because the approved package was bounded and direct |
| Completion basis | The package was cross-checked for all seven requested output categories and for contradictions |
| Explicit limits | Approved synthetic evidence only; no external research, planning, requirements mutation, backlog, implementation, or publication |
| Evidence root | .copilot-tracking/research/workshop-input/ |
| Constraints | No sensitive production evidence; unsupported client, product, cost, or commercial claims remain labelled |
| Prior knowledge | Earlier research correctly established unknowns but was superseded by the new uploads |

### Extensions and Participation

| Kind | Candidate | Selected or skipped reason |
|------|-----------|----------------------------|
| Instruction | Copilot tracking instructions | Selected |
| Instruction | Markdown and writing-style instructions | Selected |
| Skill | rpi-research | Selected by the active workflow |
| Skill | outcome-hypothesis | Skipped as a separate workflow; measurable hypotheses are captured in the source requirements |

### Research Cycle Log

#### Cycle 2: Revalidation after evidence upload

##### Wave 1: Wider

* The context pack, stakeholder notes, inventory, standard, requirements,
  backlog, design, architecture, validation, integration, and publication
  artifacts were treated as one scenario package.
* Evidence maps the problem, personas, libraries, channels, MVP, metrics, cost
  drivers, dependencies, commercial assumptions, and role gates.

##### Wave 2: Deeper

* The three-library pilot, approved-version rules, permission-aware retrieval,
  citations, metadata, feedback, and safe failure behavior were traced across
  requirements, backlog, architecture, and validation assets.
* The open sponsor, baseline, licensing, label, ownership, and review decisions
  were retained rather than converted into facts.

##### Wave 3: Contrarian

* A broad migration, custom search platform, or Marketplace-first path is not
  supported by the pilot evidence and increases unresolved cost and governance
  exposure.
* The 3-minute target and 10- to 15-minute baseline could bias the result because
  the baseline is not measured. The actual pilot must record behavior before
  judging value.
* One illustrative validation row does not prove 90% source accuracy or 8-second
  performance.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition |
|-------------------|----------|-------------|
| The synthetic package supports a concrete internal MVP | C20-C31 | Accepted |
| Quantified outcomes and commercial value are proven | C24, C25, C28, C29 | Rejected |
| Human review is optional before Planning | User request and completed review response | Rejected |
| A second research cycle is needed now | Package coverage and retained open gates | No; re-enter after review if material corrections are raised |

### Evidence Log

| ID | Source or location | Finding |
|----|--------------------|---------|
| C20 | `.copilot-tracking/research/workshop-input/sme/01-context-pack.docx` | Scenario problem, users, libraries, constraints, assumptions, and open questions |
| C21 | `.copilot-tracking/research/workshop-input/sme/01a-stakeholder-interview-notes.pdf` | Reported workflow, trust, onboarding, and permissions pain |
| C22 | `.copilot-tracking/research/workshop-input/sme/01c-document-inventory-sample.xlsx` | Observed duplicate, stale, metadata, ownership, and location issues |
| C23 | `.copilot-tracking/research/workshop-input/sme/01d-sample-knowledge-source-document-management-standard.pdf` | Naming, metadata, review, sensitivity, ownership, and access rules |
| C24 | `.copilot-tracking/research/workshop-input/requirements/02-requirements.docx` | Outcomes, personas, requirements, acceptance criteria, dependencies, and risks |
| C25 | `.copilot-tracking/research/workshop-input/requirements/02a-lean-business-canvas.png` | Value, channel, cost, commercial, metric, and advantage assumptions |
| C26 | `.copilot-tracking/research/workshop-input/design/04-experience-draft.docx` | Personas, answer pattern, accessibility, RAI, and usability needs |
| C27 | `.copilot-tracking/research/workshop-input/architecture/05-architecture-and-publication-notes.docx` | MVP architecture, platform alternatives, risks, and publication boundary |
| C28 | `.copilot-tracking/research/workshop-input/architecture/05c-agent-validation-test-set.xlsx` | Twenty benchmark questions and illustrative timing/output fields |
| C29 | `.copilot-tracking/research/workshop-input/backlog/03-backlog.xlsx` | Delivery slices, ownership, dependencies, risks, and validation tasks |
| C30 | `.copilot-tracking/research/workshop-input/integration/06-solution-integration-handoff.pdf` | Cross-role decisions, readiness gaps, and handoff state |
| C31 | `.copilot-tracking/research/workshop-input/publication/07-publication-readiness-checklist.pdf` | Internal publication target and unresolved publication gates |

### Artifact Self-Check

* [x] User-facing sections lead with findings, recommendation, risks, and readiness
* [x] Every material result separates observed, reported, assumed, and open evidence
* [x] The seven requested canvas categories are covered
* [x] One complete revalidation cycle records Wider, Deeper, and Contrarian waves
* [x] The synthesis preserves unresolved sponsor, baseline, licensing, governance, and review gates
* [x] No requirements, backlog, plan, implementation, or publication mutation was performed
* Checked sections: All
* Missing or limited sections: No production evidence, measured baseline, completed pilot, or human review exists

## Human Review

* [ ] Reviewed and validated by a qualified human reviewer
