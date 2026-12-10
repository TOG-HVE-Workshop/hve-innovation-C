<!-- markdownlint-disable-file -->
# Accessibility Issues Plan: HVE DMS Implementation

## Accessibility Review Summary

| Field | Value |
|-------|-------|
| Project | HVE DMS Implementation |
| Date | 2026-12-10 |
| Risk tier | Comprehensive |
| Suggested review status | Additional attention suggested |
| Target | GitHub draft only |
| Autonomy | Supervised; critical items require manual approval |
| Qualified reviewer | Accessibility lead with Product and Technical review |

## Frameworks in Scope

| Framework | Version | Conformance level |
|-----------|---------|-------------------|
| WCAG 2.2 | 2.2 | AA |
| COGA | Working Group Note | N/A |
| Revised Section 508 | ICT Refresh | N/A |

## Surfaces and Audience

| Surface | Channels | Primary affected users |
|---------|----------|------------------------|
| Desktop | Teams, Outlook, desktop-hosted Copilot | Screen-reader, keyboard-only, speech-input, reduced-memory users |
| Web | Copilot web, Knowledge Hub, SharePoint web | Magnification, zoom, reflow, screen-reader, keyboard-only users |
| Documents | SharePoint-linked Word, PowerPoint, Excel, PDF, and tables | Screen-reader, keyboard-only, and low-vision users |

## A11Y-TEMP-1: Validate keyboard, focus, names, roles, values, and announcements

---
id: "{{A11Y-TEMP-1}}"
planner: accessibility
priority: Critical
framework: wcag-22
criterion: "2.1.1, 2.4.3, 4.1.2, 4.1.3"
surface: desktop
wcag_level: "A / AA"
severity: critical
category: "Monitoring and Audit Setup"
evidence: ["EV-A11Y-001", "EV-A11Y-002", "EV-A11Y-003", "EV-A11Y-004"]
tradeoff_ref: "A11Y-TRADEOFF-003"
standards: ["WCAG 2.2 2.1.1", "WCAG 2.2 2.4.3", "WCAG 2.2 4.1.2", "WCAG 2.2 4.1.3"]
---

## Accessibility Control: Complete keyboard and announcement path

Validate query, generated result, citation, metadata, Open, feedback, Helpful,
Not helpful, Report, and human-handoff states on each desktop or hybrid host.

### Acceptance Criteria

* [ ] Every action is keyboard-operable in a logical order without a trap.
* [ ] Focus is visible, unobscured, and restored predictably after actions.
* [ ] Names, roles, values, expanded state, and relationships match the visual interface.
* [ ] Loading, completion, no-result, report, error, and recovery messages are announced correctly.
* [ ] Evidence includes manual AT or accessibility-tree results for each selected host.

Labels: `a11y:wcag-22`, `a11y:desktop`, `a11y:cross-ref-rai`, `priority:immediate`, `severity:critical`

## A11Y-TEMP-2: Validate contrast, zoom, reflow, text spacing, and non-text contrast

---
id: "{{A11Y-TEMP-2}}"
planner: accessibility
priority: High
framework: wcag-22
criterion: "1.4.3, 1.4.4, 1.4.10, 1.4.11, 1.4.12"
surface: web
wcag_level: "AA"
severity: major
category: "Monitoring and Audit Setup"
evidence: ["EV-A11Y-005", "EV-A11Y-006"]
standards: ["WCAG 2.2 1.4.3", "WCAG 2.2 1.4.4", "WCAG 2.2 1.4.10", "WCAG 2.2 1.4.11", "WCAG 2.2 1.4.12"]
---

## Accessibility Control: Adaptive rendering and visual access

Test generated answers, cards, actions, trust metadata, empty, error, and
recovery states under the selected visual-adaptation conditions.

### Acceptance Criteria

* [ ] Rendered contrast evidence covers text, controls, links, focus, and status boundaries.
* [ ] The task remains usable at 200 percent zoom and the selected narrow reflow state.
* [ ] Text-spacing changes do not clip metadata, controls, or recovery actions.
* [ ] High-contrast and non-text states preserve status and focus without color-only cues.

Labels: `a11y:wcag-22`, `a11y:web`, `priority:near-term`, `severity:major`

## A11Y-TEMP-3: Validate plain-language trust, uncertainty, and recovery

---
id: "{{A11Y-TEMP-3}}"
planner: accessibility
priority: High
framework: coga
criterion: "1.4, 3.1, 3.6, 3.11, 4.10, 4.11"
surface: web
wcag_level: "N/A"
severity: major
category: "Control Implementation"
evidence: ["EV-A11Y-007"]
tradeoff_ref: "A11Y-WATCH-006"
standards: ["COGA 1.4", "COGA 3.1", "COGA 3.6", "COGA 3.11", "COGA 4.10", "COGA 4.11"]
---

## Accessibility Control: Understandable source trust and recovery

Validate that representative users understand citation, Approved status,
currentness, permission, sensitivity, uncertainty, and human handoff.

### Acceptance Criteria

* [ ] Participants explain what the response verified and what remains a human decision.
* [ ] Users select the safe next step for no-answer, permission, metadata conflict, or service failure.
* [ ] The primary source summary is concise, with optional detail available without losing task context.
* [ ] No action or warning depends on unexplained jargon, memory of an earlier step, or color.

Labels: `a11y:coga`, `a11y:web`, `priority:near-term`, `severity:major`

## A11Y-TEMP-4: Create accessible support, handoff, feedback, and operating documentation

---
id: "{{A11Y-TEMP-4}}"
planner: accessibility
priority: Critical
framework: section-508
criterion: "E208.2, E208.3, E208.4"
surface: desktop
wcag_level: "N/A"
severity: critical
category: "Documentation"
evidence: ["EV-A11Y-008"]
standards: ["Section 508 E208.2", "Section 508 E208.3", "Section 508 E208.4"]
---

## Accessibility Control: Accessible support and documentation

Provide an accessible human route outside the assistant and publish accessible
user, recovery, correction, support, and operations guidance.

### Acceptance Criteria

* [ ] Human support is reachable through a non-AI, accessible path.
* [ ] Feedback and correction instructions are clear, keyboard-operable, and attributable.
* [ ] User and operations documentation has appropriate structure, links, contrast, and alternatives.
* [ ] A qualified reviewer verifies the support and documentation path.

Labels: `a11y:section-508`, `a11y:desktop`, `priority:immediate`, `severity:critical`

## A11Y-TEMP-5: Audit representative source documents

---
id: "{{A11Y-TEMP-5}}"
planner: accessibility
priority: High
framework: section-508
criterion: "E205.3, E205.9, E205.10"
surface: documents
wcag_level: "N/A"
severity: major
category: "Documentation"
evidence: ["EV-A11Y-010"]
standards: ["Section 508 E205.3", "Section 508 E205.9", "Section 508 E205.10"]
---

## Accessibility Control: Accessible source documents

Audit representative Word, PowerPoint, Excel, PDF, and table-heavy source
documents before treating them as approved content.

### Acceptance Criteria

* [ ] Headings, reading order, language, links, tables, and alternatives are usable with assistive technology.
* [ ] PDFs are tagged from accessible source content where possible.
* [ ] Image-only or scanned documents have an approved accessible alternative.
* [ ] Accessibility defects are assigned to a content owner and correction route.

Labels: `a11y:section-508`, `a11y:documents`, `priority:near-term`, `severity:major`

## A11Y-TEMP-6: Define and execute the cross-surface accessibility test matrix

---
id: "{{A11Y-TEMP-6}}"
planner: accessibility
priority: Critical
framework: wcag-22
criterion: "cross-surface"
surface: desktop
wcag_level: "AA"
severity: critical
category: "Monitoring and Audit Setup"
evidence: ["EV-A11Y-011"]
standards: ["WCAG 2.2 AA"]
---

## Accessibility Control: Cross-surface evidence matrix

Define supported browser, operating-system, screen-reader, keyboard, speech,
magnification, zoom, and high-contrast combinations for every approved channel.

### Acceptance Criteria

* [ ] Teams, Copilot, Outlook, and SharePoint each have route and state-level evidence.
* [ ] Exact environment versions and qualified reviewer responsibilities are named.
* [ ] A pass from one host is not reused as evidence for another host.
* [ ] Missing method coverage remains visible and blocks affected release claims.

Labels: `a11y:wcag-22`, `a11y:desktop`, `priority:immediate`, `severity:critical`

## A11Y-TEMP-7: Confirm regulatory, exception, reviewer, and attestation requirements

---
id: "{{A11Y-TEMP-7}}"
planner: accessibility
priority: Critical
framework: section-508
criterion: "E202.1, E207.2"
surface: desktop
wcag_level: "N/A"
severity: critical
category: "Documentation"
evidence: ["EV-A11Y-012"]
standards: ["Section 508 E202.1", "Section 508 E207.2"]
---

## Accessibility Control: Regulatory and attestation scope

Confirm whether Section 508, EN 301 549, VPAT, ACR, procurement, or other
reporting obligations apply and who may approve them.

### Acceptance Criteria

* [ ] Jurisdiction and procurement applicability are recorded by an accountable owner.
* [ ] Exceptions have a rationale, mitigation, review date, and qualified reviewer.
* [ ] VPAT or ACR emission remains blocked until required audit evidence exists.
* [ ] AI-assisted assessment is not treated as conformance or regulatory sign-off.

Labels: `a11y:section-508`, `a11y:desktop`, `priority:immediate`, `severity:critical`

## A11Y-TEMP-8: Validate status, prompt, and result announcements across hosts

---
id: "{{A11Y-TEMP-8}}"
planner: accessibility
priority: High
framework: section-508
criterion: "E207.6"
surface: desktop
wcag_level: "N/A"
severity: major
category: "Monitoring and Audit Setup"
evidence: ["EV-A11Y-009"]
standards: ["Section 508 E207.6", "WCAG 2.2 4.1.3"]
---

## Accessibility Control: Status, prompts, and results

Verify loading, generated-answer completion, no-result, permission, report,
error, and recovery announcements on each approved host.

### Acceptance Criteria

* [ ] Announcements occur for the user-visible status change without reading the entire response again.
* [ ] No inaccessible or restricted source is implied by a status or error announcement.
* [ ] Announcements use plain language and remain understandable at the selected speech settings.
* [ ] The pattern is verified by an accessibility-tree assertion or manual assistive-technology pass.

Labels: `a11y:section-508`, `a11y:desktop`, `priority:near-term`, `severity:major`

## AI-Generated Content Note

Every issue, evidence link, severity, and tradeoff requires qualified human
accessibility review. No issue may be treated as an approved external claim or
conformance determination without that review.

> [!CAUTION]
> **Disclaimer:** This agent is an assistive tool only. It does not provide legal, regulatory, accessibility conformance, or compliance advice and does not replace accessibility specialists, accessibility review boards, VPAT auditors, ACR signers, or EAA conformance assessors. The output consists of suggested actions and considerations to support a user's own internal accessibility review and decision-making. All accessibility assessments, framework selections, control mappings, evidence registers, tradeoff records, conformance summaries, and backlog items generated by this tool must be independently reviewed and validated by appropriate accessibility and compliance reviewers before use. Outputs from this tool do not constitute accessibility conformance approval, compliance certification, VPAT attestation, EAA conformance, or regulatory sign-off. This AI-assisted plan requires qualified human review before any external publication, customer disclosure, procurement response, or regulatory submission.
