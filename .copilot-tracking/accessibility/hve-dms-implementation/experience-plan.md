<!-- markdownlint-disable-file -->
# Accessibility Experience Plan: HVE DMS Implementation

## Scope

This plan covers the internal Microsoft 365 DMS experience across:

* Teams agent or experience
* Microsoft 365 Copilot
* Outlook integration
* SharePoint document pages

The assessment applies to the default, focus, open, error, loading, empty, and
no-result states of each owned route or view. A pass on one Microsoft 365 host
does not establish coverage on the other hosts.

The active planning frameworks are:

* WCAG 2.2 AA
* COGA
* Revised Section 508

ARIA APG is disabled only while every interaction contract remains owned by an
upstream Microsoft host. Reopen framework selection if the project authors a
card, dialog, menu, live region, focus behavior, or custom action pattern.

EN 301 549 remains disabled pending European or EAA applicability.

## User Needs

The experience should let users:

* Complete the task without a pointing device
* Operate the interface with a keyboard and speech input
* Understand generated answers, source cards, and trust metadata with a screen
  reader or magnification
* Distinguish citation, approval, currentness, permission, sensitivity, and
  intended-use fit without relying on color or position
* Use zoom, reflow, high contrast, and text-spacing changes without losing
  actions, source context, or recovery paths
* Understand no-result, permission, service, metadata, and handoff messages in
  plain language
* Open, report, provide feedback, and request human help from the same task
  context
* Recover from an error without re-entering all information or assuming that a
  restricted source exists

## Experience Requirements

### Query and Entry

* Give the query field a persistent programmatic and visible label.
* Keep the approved source boundary and AI disclosure adjacent to the query.
* Do not change context when the user focuses a control.
* Support keyboard and speech-input activation of query submission.
* Provide text feedback for loading and completion without requiring movement
  or audio.

### Generated Answer

* Separate the AI-generated summary from the authoritative source card.
* Use a clear heading and reading sequence for the answer, source, trust
  information, and actions.
* Announce answer completion once, without excessive repeated live-region
  output.
* Do not rely on formatting, color, or the word `Approved` alone to convey
  confidence.
* Use plain language to explain what the assistant found, what it did not
  verify, and what the user still decides.

### Source Card and Trust Metadata

* Expose the action and destination in accessible names, including the source
  purpose rather than a generic `Open` label.
* Present citation, title, status, owner, review date, library, and
  classification in a logical sequence.
* Distinguish:
  * citation match
  * current approved version
  * sender access
  * recipient access
  * intended-use fit
* Keep the primary trust summary concise; place nonessential detail in an
  accessible disclosure pattern only when the upstream host supports it.
* Never reveal a restricted title, snippet, owner, metadata, or existence
  signal when access is not established.
* Provide text status labels; do not rely on badges, color, or iconography.

### Open, Feedback, Report, and Handoff Actions

* Make Open, Helpful, Not helpful, Report, and human-handoff actions keyboard
  operable with a logical focus order.
* Preserve visible names, matching accessible names, and predictable action
  placement across surfaces.
* Announce action result or failure without moving focus unexpectedly.
* Confirm that an outdated-content report captured the exact source and route
  it to an owner.
* If a handoff is blocked by recipient access or missing approval evidence,
  provide one clear human recovery route.

### Permission, No-Answer, Error, and Empty States

* Use distinct messages for:
  * no accessible result
  * no grounded answer
  * source metadata incomplete
  * permission not confirmed
  * service or connector failure
* Do not imply that a restricted or hidden document exists.
* Provide a safe next action: refine the request, review the cited source, or
  contact a named human service.
* Preserve query and result context after an error.
* Announce only the changed status, not the entire response, when recovery
  occurs.

### Layout, Magnification, and Input

* Preserve all actions at 200 percent zoom and at the selected narrow-reflow
  viewport.
* Keep focus visible and unobscured by panes, sticky headers, cards, composers,
  or overlays.
* Support high-contrast and forced-color environments without losing state
  labels, focus, separators, or action boundaries.
* Avoid hover-only content or controls.
* Avoid time-limited interactions unless the user can extend or disable the
  limit.

### Source Documents and Support

* Audit representative Word, PowerPoint, Excel, PDF, and table-heavy source
  documents for semantic structure, reading order, headings, alternatives, and
  keyboard access.
* Provide accessible support, recovery, correction, and service documentation.
* Provide an equivalent human path when the assistant, card, or selected
  Microsoft 365 surface cannot present required trust information.

## Updates to the Existing Experience Draft

Add the following sections to the journey:

1. Accessibility needs
   * Keyboard-only, screen-reader, magnification, speech-input, high-contrast,
     reduced-memory, and color-independent operation
2. State inventory
   * default, focus, open, loading, no-result, permission-denied, error,
     incomplete-metadata, and report-complete states
3. Announcement model
   * What the user should hear after query completion, result availability,
     no-answer, report completion, and recovery
4. Trust-language model
   * Plain-language distinction among citation, Approved source, currentness,
     access, sensitivity, intended-use fit, and human approval
5. Accessible recovery
   * One reachable human route and explicit expectation for ownership and next
     step
6. Channel parity
   * A record for each surface showing supported metadata, controls, focus,
     announcements, zoom, reflow, high contrast, and fallback
7. Evidence labels
   * Proposed, observed, reported, assumed, and unresolved status for every
     accessibility claim

## Implementation Follow-Up Questions

* Which exact Teams, Outlook, Copilot, browser, and desktop versions are in the
  pilot?
* Which screen reader, browser, speech-input, magnification, and high-contrast
  combinations must be supported?
* Which parts of each surface are host-owned, overridden, or project-authored?
* Can every required source field be exposed in each selected host, and what is
  the approved text fallback when it cannot?
* What should be announced for loading, completed answer, no result, no access,
  metadata conflict, report confirmation, and human handoff?
* Does focus move to the result, remain on the query, or use another approved
  pattern? Who owns that decision?
* What human action completes recipient-access confirmation?
* Which details are required for the primary user and which may move into
  progressive disclosure?
* What accessible source-document remediation owner and acceptance route exist?
* Which support channel is available outside the assistant when the user cannot
  operate or understand the experience?
* What regulatory, procurement, VPAT, ACR, or EAA evidence is required?

## Required Evidence

Evidence must cover:

* End-to-end keyboard interaction on every approved surface
* Screen-reader computed names, roles, values, relationships, and live status
* Focus order and visible, unobscured focus
* Reflow, 200 percent zoom, text spacing, contrast, and high contrast
* Permission-denied, no-answer, error, loading, empty, and report-complete states
* Plain-language comprehension and trust calibration
* Descriptive link and action purpose
* Source-document structure and alternative text
* Accessible support, handoff, recovery, and documentation

Static scans inform this plan but do not decide interaction, announcement,
adaptive-rendering, or cognitive-understanding outcomes.

## Human Review

- [ ] Reviewed and validated by a qualified accessibility reviewer
