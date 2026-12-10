<!-- markdownlint-disable-file -->
# Method 1: DMS Handoff Scope Boundaries

## Initial Request

Coach a short design thinking session to frame the DMS problem, identify user
needs, and define a focused opportunity area.

## Classification

* Initial request: Frozen
* Classification rationale: The scenario begins with a centralized DMS,
  document controls, and an agent-assisted Microsoft 365 solution. Method 1
  keeps the proposed solution visible while reframing around the user problem
  and handoff moment.

## Primary User and Moment

* Primary user: Project Manager
* Focused moment: Handing an approved client-delivery artifact to the delivery
  team
* Excluded from this first slice: broader discovery for New Hires, Presales
  Consultants, Records and Compliance Coordinators, and administrators

## Current Problem Frame

The Project Manager must give delivery a client document that is safe to use,
but uncertainty about version authority, approval status, ownership, review
currency, permissions, or sensitivity can cause the handoff to stop.

The current synthetic workshop evidence reports repeated searching, colleague
escalation, uncertain versions, outdated material, and missing ownership or
review metadata. The coached scope emphasizes the consequence of using
outdated or incorrect client material rather than assuming that storage or
retrieval speed is the primary problem.

## Current Workaround

The Project Manager pauses the client task or handoff until another person
verifies the document.

This workaround:

* Creates dependence on another person's availability
* Delays the handoff to delivery
* Leaves approval evidence implicit
* Increases the possibility that different people interpret authority
  differently

## Core User Need

At the handoff moment, the Project Manager needs a concise, trustworthy
combination of:

* Approved status
* Named owner
* Current review information
* Authoritative source
* Permission context
* Sensitivity or classification context

This need is proposed from the coaching conversation and the synthetic DMS
evidence. It is not validated user research.

## Focused Opportunity Area

How might we help a Project Manager hand delivery a client artifact that the
delivery team can identify as the current approved source and use without a
second verification request?

## Success Signal

Delivery can identify the approved source and use it without rechecking.

## Stakeholders to Validate

* Project Managers who prepare and transfer client-delivery artifacts
* Delivery-team recipients who decide whether to use the artifact
* Library or content owners who establish approval and review authority
* Records and Compliance stakeholders who define sensitivity and retention
  boundaries
* Microsoft 365 administrators who can confirm permission behavior and
  supported surfaces

## Frozen Constraints

* The experience shall preserve existing access controls
* Restricted titles or content shall not be exposed
* Only approved, authorized content is eligible for the handoff
* Production or sensitive evidence remains outside the workshop repository
* Human approval remains required for implementation and publication

## Fluid Areas

* The exact entry point: Teams, Microsoft 365 Copilot, Outlook, SharePoint,
  or Knowledge Hub
* The form of the handoff: link, source card, package, or another interaction
* The minimum trust evidence displayed at handoff
* The recovery path when authority, access, metadata, or service availability
  is uncertain
* The measured benefit and baseline

## Assumptions and Open Questions

* Is the Project Manager always the accountable person for the handoff, or
  can another role initiate it?
* What does the delivery team recheck today, and why?
* Does a successful handoff require a persistent artifact, an audit event, or
  only a shared source?
* Which approval authority is recognized when status, owner, or review
  metadata conflicts?
* How should the experience behave if the handoff source is Approved but
  restricted from the recipient?
* What evidence proves that no second verification request occurred?

## Validation Direction for Method 2

Observe or interview a Project Manager and a delivery-team recipient around
one recent, non-sensitive client-artifact handoff. Capture:

* Trigger and deadline
* Current repositories and handoff channels
* How approval is established
* What the recipient independently verifies
* What happens when metadata or access is incomplete
* How both parties know the handoff is complete

## Human Review

- [ ] Reviewed and validated by a qualified human reviewer
