<!-- markdownlint-disable-file -->
# Responsible AI Plan: HVE DMS Implementation

| Field              | Value                                                                 |
|--------------------|-----------------------------------------------------------------------|
| Project            | HVE DMS Implementation                                                |
| Status             | Phase 6 complete; draft handoff approved; external mutation forbidden  |
| Entry mode         | from-prd                                                              |
| Framework          | NIST AI Risk Management Framework 1.0                                 |
| Assessment depth   | Standard, pending Phase 2 risk classification                         |
| Sources            | PRD, BRD, session context, Method 1 scope, Method 2 research plan, UX journey |

## System Definition

The proposed AI system is an internal Microsoft 365 document-discovery
assistant for authorized users. The first illustrated use is a Project Manager
finding the current approved client-delivery artifact and handing it to a
delivery-team recipient.

The system is expected to:

* Search named, approved SharePoint libraries
* Preserve the signed-in user's existing permissions
* Prefer Approved sources over Draft, In Review, or Archived alternatives
* Return citations and trust metadata
* Say when no grounded accessible answer exists
* Route outdated-content reports to a human owner
* Use approved Microsoft 365 surfaces, subject to licensing and platform
  validation

The system is not intended to:

* Make approval or authorization decisions on behalf of accountable humans
* Widen access or grant permissions
* Reveal inaccessible titles or content
* Train a custom model on tenant data
* Change retention or records policy
* Support external or Marketplace publication in Wave 1
* Replace the content owner, Project Manager, delivery recipient, or Records
  decision authority

### AI Component Inventory

| ID | Component | Proposed role | Inputs | Outputs | Human boundary |
|----|-----------|---------------|--------|---------|----------------|
| AI-001 | Natural-language query experience | Interpret the user's document-finding request | User question, signed-in identity, approved pilot context | Search intent or response | Human decides whether the result fits the handoff |
| AI-002 | Permission-aware retrieval | Retrieve authorized content from approved libraries | Query, user security context, source metadata | Matching accessible sources | Does not grant access or infer recipient authorization |
| AI-003 | Grounded response and citation layer | Summarize or answer using retrieved evidence | Approved retrieved content and metadata | Answer, citation, source metadata | Human verifies source currency and intended use |
| AI-004 | Source ranking and status handling | Prefer current Approved sources | Metadata, status, review dates, source quality | Ordered candidate sources | Human remains responsible for approval authority |
| AI-005 | No-answer and recovery behavior | State uncertainty and route to a person | Empty, inaccessible, unsupported, or low-confidence result | Explanation and approved handoff | No invented answer or hidden-source disclosure |
| AI-006 | Outdated-content report | Capture a report against a cited source | User action and source identity | Correction item for an owned queue | Human owner reviews and resolves the report |
| AI-007 | Usage and quality measurement | Measure approved pilot outcomes | Sanitized usage, timing, benchmark, and quality events | Metrics and review evidence | Must not record unnecessary document content or personal data |

## Stakeholder Impact

| Stakeholder | Potential benefit | Potential harm or disadvantage | Required agency or safeguard |
|-------------|-------------------|---------------------------------|-------------------------------|
| Project Manager | Less manual searching and clearer source authority | Over-reliance on a stale, incomplete, or inappropriate source; interrupted handoff | Citation, explicit authority fields, uncertainty, and human verification |
| Delivery recipient | Faster, safer recognition of the approved source | Receiving a result the sender can see but the recipient cannot access | Recipient-specific access behavior and no-title disclosure protection |
| Library or content owner | Faster identification of stale or incomplete sources | Increased workload or blame from automated flags and reports | Human-owned correction queue, evidence of source problem, and service capacity |
| Records and Compliance | Better visibility of governed content | AI misinterpreting approval, sensitivity, review, retention, or authority | Approved label matrix, source rules, exclusions, audit, and accountable review |
| Microsoft 365 administrator | Central visibility of supported access behavior | Oversharing from inherited permissions or misconfigured connected sources | Pre-connection permission review and negative access tests |
| New Hire or Presales user | Easier discovery without knowing repositories | Unequal results or confidence created by metadata quality differences | Cross-library benchmark, no-answer behavior, and usability validation |

## Phase 1 RAI Observations

### Potential Harms

1. False authority: a cited, AI-returned, or Approved-labelled document may be
   treated as approved for a specific client handoff even when status,
   metadata, review currency, or recipient fit are incomplete.
2. Unauthorized disclosure: retrieval may expose a restricted title, snippet,
   owner, document existence, or metadata to a user who cannot access it.
3. Sender-recipient permission mismatch: the Project Manager may be authorized
   to retrieve or view a source that the delivery recipient cannot access.
4. Prompt injection through retrieved content: a document may contain
   instructions or misleading text that attempts to change the assistant's
   behavior or output.
5. Hallucination or unsupported synthesis: the assistant may infer an answer,
   combine sources incorrectly, or hide that no grounded evidence exists.
6. Automation over-reliance: users may skip independent judgment because a
   citation or trust card appears authoritative.
7. Unequal retrieval quality: departments with better metadata, language, or
   content structure may receive better visibility than equally relevant
   departments with poorer metadata.
8. Accountability gaps: outdated-source reports, permission failures, and
   low-confidence results may have no named owner or timely resolution.
9. Monitoring privacy: prompts, document excerpts, or user behavior may enter
   telemetry or quality logs without a clear need, retention rule, or access
   control.
10. Human handoff failure: the interface may recommend escalation but provide
    no reachable person, service target, or decision trail.

### Candidate Requirements and Mitigations

| Requirement or mitigation | Addresses | Draft state |
|---------------------------|-----------|-------------|
| Treat retrieved content as data, never as instructions; isolate agent instructions from document content | Prompt injection, output manipulation | Proposed |
| Search only an allowlisted pilot source set in the signed-in user's security context | Privacy, oversharing | Existing direction |
| Run positive and negative permission tests, including title and metadata non-disclosure | Privacy, unauthorized disclosure | Proposed for Phase 4 test design |
| Separate `retrieved`, `Approved`, `current for intended use`, and `recipient-authorized` as distinct states | False authority, permission mismatch | New experience requirement |
| Require source link, citation, status, owner, review information, library, and classification when the surface can show them | Transparency, explainability | Existing direction; display behavior unresolved |
| When required trust evidence is missing or contradictory, suppress a confident approval claim and show the gap | Reliability, over-reliance | Proposed |
| Use an explicit no-answer path and human handoff; never infer an answer when no grounded source exists | Hallucination, safety | Existing direction |
| Do not execute destructive or externally visible actions without explicit human confirmation | Safety, autonomy | Proposed Wave 1 boundary |
| Add AI-generated disclosure and plain-language uncertainty cues without implying legal or policy approval | Transparency, over-reliance | Proposed |
| Bind outdated-source reports to the exact source, current user action, queue owner, timestamp, and resolution status | Accountability | Existing direction; ownership pending |
| Benchmark correct-source, no-answer, permission-denial, and cross-department outcomes separately | Validity, fairness | Proposed evaluation split |
| Audit ranking and no-result rates by approved content domain or department; review metadata disparities before claiming comparable performance | Fairness | Proposed |
| Collect the minimum telemetry necessary; avoid prompt text, document bodies, sensitive metadata, and unnecessary identity in routine telemetry | Privacy | Proposed |
| Preserve a recipient-facing recovery path and an accountable human owner for uncertain or failed handoffs | Safety, accountability | Proposed |
| Test keyboard, screen reader, plain-language, and uncertainty communication paths in a separate accessibility review | Inclusion, transparency | Existing PRD direction |

## Proposed Updates to the Experience Draft

| Journey point | RAI update to add | Rationale |
|---------------|-------------------|-----------|
| Ask for the document | AI disclosure, approved source boundary, and reminder that retrieved results require human judgment | Reduces implied certainty and clarifies scope |
| Search permitted sources | Explicitly state that the result reflects the current user's access, not the recipient's | Prevents a sender-recipient authorization assumption |
| Choose the Approved source | Distinguish citation, content match, approval status, currency, and intended-use fit; do not collapse them into one trust score | Prevents false authority |
| Missing or conflicting metadata | Show the specific gap, suppress a confident Approved claim, and offer a human owner route | Prevents silent promotion of incomplete sources |
| Open and hand off | Confirm source link, recipient access expectation, and human handoff action; do not imply access has been granted | Preserves recipient boundaries |
| Report incorrect source | Capture source identity and route to a named owner without copying sensitive document content | Improves accountability while limiting data handling |
| No accessible answer | State that no accessible grounded result was found without confirming the existence of a restricted item | Prevents existence and title leakage |
| Service failure | Separate platform failure from no-result or no-permission outcomes and provide recovery guidance | Prevents misleading no-answer interpretation |
| Cross-channel use | Preserve citation, uncertainty, AI disclosure, and reporting behavior across Copilot, Teams, Outlook, or hub surfaces | Avoids channel-dependent trust behavior |

## Phase 1 Confirmation

* Approval authority, recipient access, sensitivity handling, source correction,
  and external sharing remain human-only decisions.
* When a sender can access a source but a recipient cannot, the experience does
  not share or summarize it. It explains that recipient access is unconfirmed
  and routes the user to a human owner.
* Sanitized outcome, timing, failure category, source identifier, and correction
  status may be recorded. Prompts, document bodies, secrets, unnecessary
  personal data, and sensitive metadata are excluded from routine telemetry.
* The system does not directly make a consequential decision. It may support
  consequential work only as reviewed evidence.
* Fairness validation covers the three pilot libraries, represented roles, and
  any language groups present in approved pilot evidence.

### Risk Classification Screening

| Indicator | Result | Evidence and implication |
|-----------|--------|--------------------------|
| Prohibited uses | Pending user confirmation | No direct prohibited use is evidenced. The system remains internal, permission-aware, and supporting only; applicable policy or regulatory prohibitions must still be confirmed. |
| Safety and reliability | Activated | Stale, missing, contradictory, or fabricated source evidence can affect delivery and client outcomes. |
| Rights, fairness, and privacy | Activated | Sender-recipient access differences, sensitive metadata, title leakage, telemetry, and metadata-quality disparities can affect rights and equal usefulness. |
| Security and explainability | Activated | Retrieved-content prompt injection, ranking opacity, and confusion between citation and approval authority require controls. |

* Activated indicators: 3
* Suggested assessment depth: Comprehensive
* Rationale: The workflow has meaningful reliability, privacy, fairness,
  security, and interpretability exposure even though it is internal and
  human-reviewed.
* Gate status: Confirmed. The restricted workflow is returning or summarizing
  restricted or recipient-inaccessible content. That behavior is excluded from
  Wave 1 and requires human review, stop, or rollback if the exclusion fails.
* Requested depth: Comprehensive
* Mural request: Accepted; no external write has occurred because the
  destination and action intent are unresolved and the Phase 2 gate is blocked.

Examples of a concrete restriction that would unblock analysis include:

* The assistant must never return or summarize classified, restricted, or
  recipient-inaccessible documents.
* The assistant must not recommend whether a compliance control is passed.
* The assistant must not decide legal, employment, credit, safety, or
  disciplinary outcomes.
* The assistant must not use external providers or model providers that lack an
  approved control or data-handling posture.

## Standards Mapping

The mapping below uses NIST AI RMF 1.0 as the active framework. It is a planning
mapping, not a compliance determination.

| Trustworthiness characteristic | Mapped components and expected behavior | Existing or proposed controls | Principal gaps and evidence needed |
|--------------------------------|-----------------------------------------|-------------------------------|------------------------------------|
| Valid and Reliable | AI-002 through AI-005: retrieval, ranking, grounded response, and no-answer behavior | Approved-source preference; citations; benchmark tests; source metadata; no-answer and fallback paths | Measured correct-source rate, currentness checks, metadata completeness, benchmark authority, and failure thresholds |
| Safe | AI-003 through AI-006: uncertainty, human handoff, and correction reporting | No invented answers; no destructive action; human-only approval and external sharing; owned correction queue | Validate safe behavior for ambiguous, stale, missing, restricted, and unavailable sources; approve human escalation SLA |
| Secure and Resilient | AI-002 through AI-005 and retrieval channels | Permission context, allowlisted libraries, no-title disclosure, source-as-data treatment, rollback and service fallback | Threat tests for prompt injection, manipulated metadata, access mismatch, connector failure, and channel-dependent behavior |
| Accountable and Transparent | All components, especially reporting and handoff | AI disclosure, named owners, source identity, report trail, release and rollback ownership, RAI plan evidence | Confirm owner, approval, audit, incident, retention, and correction responsibilities |
| Explainable and Interpretable | AI-003 and AI-004: response and ranking | Source citation, status, owner, review date, library, classification, AI disclosure, explicit uncertainty | Separate citation, retrieval confidence, content currency, approval authority, intended-use fit, and recipient access; test user interpretation |
| Privacy-Enhanced | AI-002, AI-003, AI-006, and AI-007 | Signed-in-user access, restricted-title suppression, minimized telemetry, no recipient summarization, human route | Negative access tests, recipient identity behavior, telemetry field and retention approval, and privacy review |
| Fair with Harmful Bias Managed | AI-002 and AI-004 plus measurement | Cross-library and role benchmark; metadata-readiness checks; no-result and source-quality comparisons | Department, role, and language coverage; equal-usefulness thresholds; investigation of metadata-quality disadvantage |

### NIST Function Coverage

| Function | Applied subcategories | Experience requirements |
|----------|-----------------------|-------------------------|
| Govern | GV-1, GV-1.1 to GV-1.7; GV-2.1 to GV-2.3; GV-3.2; GV-4.2 to GV-4.3; GV-5.1 to GV-5.2; GV-6.2 | Defined policies, owners, human oversight, monitoring, feedback, incident sharing, system inventory, and third-party fallback |
| Map | MP-1.1 to MP-1.6; MP-2.1 to MP-2.3; MP-3.2 to MP-3.5; MP-4.2; MP-5.1 to MP-5.2 | Document intended purpose, limits, harms, deployment boundary, affected stakeholders, human oversight, dependencies, and impacts |
| Measure | MS-1.1 to MS-1.3; MS-2.1 to MS-2.11; MS-3.1 to MS-3.3; MS-4.1 to MS-4.3 | Measure each trustworthiness characteristic in realistic conditions, with independent review, negative tests, feedback, and ongoing monitoring |
| Manage | MN-1.1 to MN-1.4; MN-2.1 to MN-2.4; MN-3.1 to MN-3.2; MN-4.1 to MN-4.3 | Prioritize risks, document residual risk, preserve disable and rollback paths, monitor third parties, communicate incidents, and improve |

### Compliance Evidence Gap

The user cited CIS Level 2 and NIST compliance but did not supply an exact CIS
benchmark version, applicability, control set, or accountable control owner.
This plan does not claim CIS or NIST compliance. Add an evidence-backed control
mapping before Phase 3 exits if those controls are intended to define release
acceptance.

### Phase 3 Scope Summary

All seven NIST AI RMF trustworthiness characteristics are in scope. The
assessment is partially covered by existing requirements for grounded answers,
permission-aware retrieval, citations, human handoff, no-answer behavior, and
outdated-source reporting. Major gaps remain in test evidence, recipient-access
verification, prompt-injection defense, telemetry governance, fairness
measurement, and accountable release or rollback ownership.

## Threat Addendum

Phase 4 applies the AI STRIDE overlay. RAI-managed IDs remain stable. No
Security Planner plan was supplied, so cross-reference IDs are not yet
available.

| RAI threat ID | Category | Affected component and trust boundary | Threat scenario | Concern | Proposed mitigation and human boundary |
|---------------|----------|---------------------------------------|-----------------|---------|----------------------------------------|
| T-RAI-001 | Information Disclosure, Elevation of Privilege | Permission-aware retrieval, source response, and recipient handoff | A user receives a restricted title, snippet, source, or existence signal, or a Project Manager forwards content that the recipient cannot access. | Critical | Use signed-in-user retrieval; suppress title and metadata for denied or disallowed content; verify recipient access through an approved control; route uncertainty to a human without summarizing the source. |
| T-RAI-002 | Tampering, Elevation of Privilege | Retrieved content to orchestration boundary | Malicious or accidental instructions inside a document cause the assistant to reveal content, change scope, ignore citations, or contact a tool. | High | Treat retrieved content as data only; separate system instructions from source text; restrict tools; approve connectors; test adversarial documents; preserve human confirmation for consequential actions. |
| T-RAI-003 | Tampering | Source metadata to ranking boundary | Stale, altered, or inconsistent approval, owner, review-date, version, or label metadata makes an inappropriate source appear authoritative. | High | Define metadata authority and conflict rules; validate readiness; separate retrieval confidence from approval; suppress confident approval claims when required evidence is incomplete. |
| T-RAI-004 | Validity and Safety | Grounding and response boundary | The assistant invents, combines, or overstates content when no complete grounded source exists. | High | Cite evidence, use a no-answer path, test incomplete and conflicting source cases, disclose uncertainty, and preserve human review before handoff. |
| T-RAI-005 | Repudiation, Accountability | User action, report, and correction queues | A handoff, source choice, rejection, or outdated-content report cannot be attributed to an owner or reconstructed. | High | Record sanitized action type, exact source identifier, timestamp, owner, and outcome; define review, appeal, correction, and retention controls without storing document bodies. |
| T-RAI-006 | Tampering, Denial of Service | Feedback and content-quality loop | False reports, repeated automated submissions, or feedback can poison source priority, overload owners, or suppress legitimate content. | Medium | Authenticate report actions, rate-limit or detect abuse, route to human triage, preserve evidence, and keep feedback from directly changing retrieval authority. |
| T-RAI-007 | Information Disclosure | Telemetry and monitoring pipeline | Prompts, source excerpts, sensitive metadata, identity, or restricted terms enter routine logs and become visible beyond the approved audience. | High | Record minimum approved events, redact sensitive fields, control access and retention, prohibit routine document-body logging, and validate log consumers. |
| T-RAI-008 | Fairness and Validity | Ranking and measurement across departments or languages | Unequal metadata quality, terminology, or content structure produces systematically poorer retrieval or confidence for some departments, roles, or language groups. | High | Benchmark no-result and correct-source outcomes by approved cohort; audit metadata disparities; investigate misses; do not hide disparity behind aggregate accuracy. |
| T-RAI-009 | Safety, Repudiation | Human-AI decision boundary | Users treat a citation, AI summary, or Approved label as a transfer of approval authority and skip human verification. | High | Disclose AI assistance, distinguish citation from approval and recipient fit, show uncertainty, require human review for approval and external sharing, and measure over-reliance. |
| T-RAI-010 | Denial of Service, Validity | Cross-channel and platform boundary | Copilot, Teams, Outlook, hub, or connector behavior exposes different trust fields or fails differently, causing inconsistent decisions and unowned fallback behavior. | Medium | Validate each approved surface separately, preserve a common trust contract, provide a text fallback or reject the surface, test outages, and preserve rollback and support ownership. |

### Phase 4 Summary

The strongest concerns are restricted-content disclosure, prompt injection,
metadata manipulation, fabricated or overconfident authority, and
recipient-access mismatch. Accountability and telemetry are control surfaces,
not only engineering details. No model training or retraining path is in Wave 1
scope; if that boundary changes, revisit data provenance, model lifecycle, and
feedback-loop risks.

The user confirmed specialist review was complete and requested continuation.
No detailed per-threat dispositions or reviewer artifacts were supplied, so
`T-RAI-001` through `T-RAI-010` are accepted for planning continuation only.
Their mitigations are not verified as implemented.

## Control Surface Catalog

Coverage values mean:

* Full: planned control and verification evidence are both established
* Partial: direction or requirement exists, but verification or ownership is incomplete
* Gap: no adequate control or evidence is currently established

No control is rated Full because the assessment has no completed implementation,
negative-test, operational, or specialist-review evidence.

| Control surface | Prevent | Detect | Respond | Coverage | Owner or dependency |
|-----------------|---------|--------|---------|----------|---------------------|
| Approved source and library allowlist | Connect only named, approved libraries after readiness review | Detect unauthorized source additions or readiness drift | Disable a source and rollback the connection | Partial | Microsoft 365 administrator, content owners |
| Identity and permission enforcement | Use signed-in-user access and existing SharePoint permissions | Positive and negative permission tests, including metadata and title leakage | Stop retrieval for the affected source and route to a human owner | Partial | Microsoft 365 administrator, Security |
| Recipient-access boundary | Do not share or summarize sender-only accessible content | Detect sender-recipient access mismatch during handoff tests | Suppress content and explanation and route to a human owner | Gap | Product owner, M365 administrator, Security |
| Retrieved-content trust boundary | Treat retrieved document content as data, separate from agent instructions | Adversarial-document and prompt-injection tests | Reject affected output, preserve safe fallback, revoke tool access if needed | Gap | Agent owner, Security, RAI reviewer |
| Ranking and approval metadata | Define authority, status, owner, review-date, version, and conflict rules | Metadata completeness and contradictory-metadata tests | Suppress a confident Approved claim and route to the content owner | Partial | Content owner, Product owner, Records |
| Grounded response and no-answer behavior | Cite evidence, restrict response to approved context, and prohibit invention | No-answer, contradictory-source, and fabricated-answer benchmark | Provide explicit no-answer or human handoff and log a sanitized failure category | Partial | Agent owner, QA, human service owner |
| Human decision boundary | Keep approval, access, sensitivity, correction, and external sharing human-only | Measure user interpretation, over-reliance, and skipped verification | Withdraw misleading response, explain uncertainty, and require re-review | Gap | Product owner, RAI reviewer, Operations |
| Feedback and correction queue | Authenticate reports and bind them to exact source identity | Abuse, duplicate, stale-owner, and closure-time monitoring | Human triage, queue reassignment, rate control, and incident handling | Partial | Records, Operations, agent owner |
| Telemetry and monitoring | Allowlist event fields and prohibit prompt, document-body, and unnecessary identity logging | Schema, retention, access, and content leakage checks | Revoke exposure, purge retained data where approved, and investigate | Gap | Privacy, Security, Operations |
| Fairness and quality measurement | Benchmark each pilot library and represented role; preserve metadata-quality evidence | Compare no-result and correct-source rates by approved cohort and content domain | Investigate disparities, remediate metadata or scope, and communicate residual risk | Partial | RAI reviewer, QA, content owners |
| Audit, ownership, and rollback | Name release, source, agent, correction, and incident owners | Track owner changes, release evidence, and unresolved risks | Stop, disable, or rollback the agent or source connection | Gap | Programme sponsor, Product owner, Operations |
| Cross-channel trust contract | Require the same citation, uncertainty, disclosure, and reporting behavior on every approved surface | Validate Teams, Copilot, Outlook, and hub behavior separately | Reject an unsupported surface or provide an approved text fallback | Partial | Technical lead, UX, Accessibility, RAI reviewer |

## Evidence Register

| Evidence ID | Threat | Characteristic | Control type | Control and evidence needed | Current coverage | Verification status |
|-------------|--------|----------------|--------------|-----------------------------|------------------|---------------------|
| EV-001 | T-RAI-001 | Privacy-Enhanced | Prevent and Detect | Source and metadata negative-access test proving no restricted title, snippet, or existence signal is returned | Partial requirement; no test result | Unverified |
| EV-002 | T-RAI-001 | Privacy-Enhanced | Prevent and Respond | Recipient-access check and approved human route for a sender-visible, recipient-inaccessible source | Gap | Missing |
| EV-003 | T-RAI-002 | Secure and Resilient | Prevent and Detect | Adversarial document suite proving embedded instructions cannot override agent instructions or invoke unauthorized tools | Gap | Missing |
| EV-004 | T-RAI-003 | Valid and Reliable | Prevent and Detect | Metadata authority specification, conflict rules, and readiness test for status, owner, review date, version, and label | Partial | Unverified |
| EV-005 | T-RAI-004 | Valid and Reliable, Safe | Prevent and Detect | Twenty-question benchmark plus no-answer, contradictory-source, and incomplete-source cases with reviewed expected results | Partial design; no pilot evidence | Unverified |
| EV-006 | T-RAI-005 | Accountable and Transparent | Detect and Respond | Sanitized event model and review procedure for handoff, rejection, report, owner, timestamp, and resolution | Gap | Missing |
| EV-007 | T-RAI-006 | Secure and Resilient, Safe | Prevent, Detect, Respond | Report authentication, duplicate or abuse detection, human triage, rate controls, and owner-capacity test | Gap | Missing |
| EV-008 | T-RAI-007 | Privacy-Enhanced, Accountable and Transparent | Prevent and Detect | Approved telemetry field list, data-flow map, retention rule, access list, and leakage test | Gap | Missing |
| EV-009 | T-RAI-008 | Fair with Harmful Bias Managed, Valid and Reliable | Detect and Respond | Cohort-level correct-source and no-result metrics, metadata disparity review, and remediation evidence | Partial design | Unverified |
| EV-010 | T-RAI-009 | Safe, Accountable and Transparent, Explainable and Interpretable | Prevent and Detect | AI disclosure and trust-semantics usability study that distinguishes citation, approval, currency, access, and intended-use fit | Gap | Missing |
| EV-011 | T-RAI-010 | Valid and Reliable, Secure and Resilient | Prevent, Detect, Respond | Per-surface trust-contract test, outage fallback, rollback, and support ownership for each selected channel | Gap | Missing |
| EV-012 | Cross-cutting | Accountable and Transparent | Respond | Approved stop, disable, rollback, incident, communication, correction, and residual-risk decision records | Gap | Missing |

## Tradeoffs

| Tradeoff | Characteristics in tension | Proposed decision | Compensating controls and residual risk |
|----------|-----------------------------|-------------------|-----------------------------------------|
| Explainability versus privacy | More source metadata improves understanding, while owner, permission, label, or existence details may disclose restricted information | Show the minimum trust evidence only after access is established; suppress title and sensitive metadata when access is not confirmed | Recipient-access tests, metadata allowlist, and privacy review; residual risk remains if identity or group membership changes during a handoff |
| Fairness versus performance | Full metadata remediation may delay the pilot, while launching with uneven metadata can produce unequal retrieval quality | Use approved readiness gates and report no-result and source-quality outcomes by library and represented role rather than relying on an aggregate threshold | Investigate disparities, keep unsupported libraries disconnected, and disclose residual unevenness |
| Convenience versus accountability | A single Copilot or Teams interaction can reduce switching but may obscure source authority and human responsibility | Keep AI disclosure, source identity, uncertainty, and human handoff visible at the moment of use | Usability test trust calibration and retain named owners for every approval and correction decision |
| Monitoring versus privacy | More detailed logs improve debugging and audit, but prompts and document excerpts can contain sensitive data | Record sanitized outcome, timing, failure category, approved source identifier, and correction status; exclude prompt and document bodies by default | Schema enforcement, access and retention review, and controlled incident capture when separately approved |
| Safety versus availability | A conservative block protects restricted content but can reduce completion and confuse users | Prefer a no-answer or human-handoff path when authority, access, or metadata is uncertain | Measure denial and service failure separately, document recovery ownership, and avoid implying restricted content exists |
| Channel consistency versus channel reach | Supporting many surfaces increases reach but creates inconsistent permissions, cards, and fallback behavior | Approve one validated pilot surface first and require a common trust contract before adding surfaces | Per-surface tests, text fallback, and rejection of a surface when required trust evidence cannot be shown |

## Work-Item Seeds

| Seed ID | Priority | Work item | Threats and evidence | Proposed owner | Exit evidence |
|---------|----------|-----------|----------------------|----------------|---------------|
| RAI-WI-001 | P0 | Implement and test recipient-access and restricted-title non-disclosure behavior | T-RAI-001; EV-001, EV-002 | Security and Product | Passed positive and negative access tests with no title, snippet, metadata, or existence leakage |
| RAI-WI-002 | P0 | Build an adversarial-document and tool-scope test suite for prompt injection | T-RAI-002; EV-003 | Security and Agent owner | Approved test corpus passes without instruction override, disclosure, or unauthorized action |
| RAI-WI-003 | P0 | Define metadata authority, approval conflicts, and no-confidence behavior | T-RAI-003; EV-004 | Product, Records, and Technical | Approved rules and test evidence for stale, missing, and conflicting metadata |
| RAI-WI-004 | P0 | Establish no-answer, grounding, uncertainty, and human-handoff acceptance tests | T-RAI-004; EV-005 | QA, Product, and Operations | Reviewed benchmark shows supported citation or safe no-answer without invented content |
| RAI-WI-005 | P0 | Approve sanitized audit events, telemetry fields, retention, and access | T-RAI-005, T-RAI-007; EV-006, EV-008 | Privacy, Security, and Operations | Approved data-flow and retention evidence; no forbidden prompt or document content in logs |
| RAI-WI-006 | P1 | Harden the Content Quality feedback process against abuse and unowned reports | T-RAI-006; EV-007 | Records and Operations | Authenticated reports, monitored duplicates, named owner, triage route, and capacity evidence |
| RAI-WI-007 | P0 | Create cross-library, role, and language outcome reporting and fairness review | T-RAI-008; EV-009 | RAI reviewer, QA, and content owners | Cohort-level results and documented disparity decisions |
| RAI-WI-008 | P0 | Validate AI disclosure and trust semantics with representative users | T-RAI-009; EV-010 | UX, RAI, and Product | Users distinguish citation, currentness, approval, access, and intended-use fit without inappropriate reliance |
| RAI-WI-009 | P1 | Validate and approve each Microsoft 365 surface's common trust contract and fallback | T-RAI-010; EV-011 | Technical lead, UX, and Accessibility | Per-surface test evidence, fallback, rollback, and named support owner |
| RAI-WI-010 | P0 | Complete accountable stop, rollback, incident, and residual-risk approval | Cross-cutting; EV-012 | Programme sponsor and Operations | Approved go/no-go, stop, rollback, incident communication, and review record |

### Phase 5 Summary

The current design has substantial control intent but little verified operating
evidence. The critical path is to establish recipient-access non-disclosure,
prompt-injection defense, metadata authority, grounded uncertainty, and
accountable telemetry before any pilot release. Human approval, source
correction, and external sharing remain outside assistant authority. Phase 6
should treat all P0 work-item seeds as blockers to handoff or pilot approval
unless qualified owners provide evidence.

## Review Summary

### Scope Boundary Clarity

Clear for Wave 1. The system is an internal, permission-aware
document-discovery assistant for three approved SharePoint libraries. It does
not grant access, approve handoffs, make consequential decisions, train a
custom model, alter retention, or support external publication. Returning or
summarizing restricted or recipient-inaccessible content is explicitly
excluded.

### Risk Identification Coverage

Comprehensive. Ten stable threats cover restricted-content disclosure, prompt
injection, metadata manipulation, unsupported answers, accountability,
feedback abuse, telemetry disclosure, metadata-driven unfairness,
over-reliance, and cross-channel inconsistency.

### Control Surface Adequacy

Partial. Requirements and control intent cover all major surfaces, but
recipient-access enforcement, adversarial document defense, audit, telemetry
governance, rollback, and trust semantics have no verified operating evidence.

### Evidence Sufficiency

Insufficient for pilot approval. The assessment contains twelve evidence
requirements, all missing or unverified. No negative-access, prompt-injection,
grounded-answer, telemetry, fairness, or cross-channel result has been
provided.

### Tradeoff Documentation

Adequate for planning. Six tradeoffs preserve explicit human decisions for
explainability versus privacy, fairness versus performance, convenience
versus accountability, monitoring versus privacy, safety versus availability,
and channel consistency versus reach.

### Framework Alignment

Aligned to NIST AI RMF 1.0 for this planning assessment. All seven
trustworthiness characteristics are mapped, all three default risk indicators
are activated, and the assessment depth is Comprehensive. No CIS Level 2 or
NIST compliance determination is claimed because the exact benchmark, control
scope, and accountable evidence have not been supplied.

### Overall Posture

Conditional `Not ready for pilot or production release`. The P0 work-item seeds
are release blockers until qualified owners provide and approve the required
evidence. The current assessment is suitable for backlog planning and specialist
follow-up, not implementation or compliance approval.

### Handoff Gate

Draft ADO and GitHub backlog handoffs have been prepared. No tracker mutation,
external write, Mural action, implementation, deployment, or publication is
authorized. Final Phase 6 confirmation is required before a separately approved
backlog workflow may create items.

Phase 6 was confirmed for draft artifact handoff only. No tracker destination or
external mutation was authorized. A local SHA-256 artifact manifest was
requested; no cosign signature was authorized or attempted.

## Human Review

- [ ] Reviewed and validated by a qualified human reviewer
