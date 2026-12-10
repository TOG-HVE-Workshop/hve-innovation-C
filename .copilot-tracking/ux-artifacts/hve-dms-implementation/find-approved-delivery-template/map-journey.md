<!-- markdownlint-disable-file -->
# UX Artifact: Find an Approved Delivery Template

## Artifact Context

* Project: hve-dms-implementation
* Subject: Find an approved delivery template
* Mode: map-journey
* Status: complete
* Sources:
  * .copilot-tracking/research/2026-12-10/hve-dms-implementation-session-context.md
  * .copilot-tracking/research/2026-12-10/hve-dms-implementation-research.md
  * .copilot-tracking/research/2026-12-10/hve-dms-context-discovery-research.md
  * .copilot-tracking/brd-sessions/hve-dms-implementation-brd.md
  * .copilot-tracking/prd-sessions/hve-dms-implementation-prd.md

## Observed

* The supplied synthetic document inventory contains duplicate or conflicting documents, missing or blank ownership and review metadata, stale review dates, and unmanaged locations. This is evidence about the workshop inventory, not observed user behavior.
* No direct observation of a Project Manager performing this task or timing the current workflow is recorded in the supplied sources.

## Reported

* The synthetic stakeholder evidence reports that employees repeatedly search, ask colleagues, encounter similar or uncertain versions, and may use personal or team copies as workarounds.
* Stakeholders report concern that outdated material could be used in client-facing work.
* The context pack identifies a Project Manager finding the approved fixed-price project kickoff template as the first illustrated journey.
* The available source materials identify New Hires, Presales Consultants, Project Managers, Records and Compliance Coordinators, and Microsoft 365 administrators as relevant roles.
* The synthetic evidence proposes in-flow access through an internal Microsoft 365 experience and identifies Teams, Microsoft 365 Copilot, or a Knowledge Hub entry point as possible pilot surfaces when licensing and platform support allow.

## Assumed

* A Project Manager needs the approved fixed-price kickoff template before a client call. This is an illustrative workshop scenario and requires validation with a representative Project Manager.
* The Project Manager begins in an approved Microsoft 365 interaction surface. The exact entry point depends on licensing, tenant support, and usability validation.
* The proposed experience searches three approved SharePoint libraries in the signed-in user's permission context.
* Showing an Approved source with a citation, owner, status, review information, library, and classification will give the user enough confidence to proceed. A usability test must validate this assumption.
* A single report action can route a cited source to an owned Content Quality process. Ownership, handoff behavior, and service targets remain unconfirmed.
* A Microsoft 365 Copilot entry point may reduce context switching because the proposed task is already part of preparing client work. No source demonstrates that users prefer Copilot over a portal or SharePoint search.
* A Teams integration may make the experience available where Project Managers and delivery teams coordinate client work. The current evidence does not show where in Teams participants would invoke it or whether that location improves task completion.
* An Outlook integration may help Project Managers or Presales Consultants retrieve an approved document while preparing client correspondence. This is a product hypothesis only; no supplied source identifies Outlook as an evidenced or approved pilot surface.
* No claim is made that the proposed three-minute search target, 8-second response threshold, or current 10- to 15-minute search duration has been measured.

## Unresolved

* Which approved Microsoft 365 surface is the primary entry point for the pilot, and which surfaces are available under the approved licensing model?
* Which Teams or Outlook context is meaningful to the primary job, if either channel is supported, and what user action or artifact should preserve the source citation?
* What does a representative Project Manager do today, including the actual start location, search terms, repositories, decisions, and completion condition?
* Which sensitivity labels may be searched, and does Highly Confidential content remain excluded from Wave 1?
* Which source or version is authoritative when metadata is missing or contradictory?
* Who owns the agent, each pilot library, the human-handoff route, and the Content Quality queue?
* Can the selected result surface expose status, owner, review dates, library, classification, and citation without an additional step?
* What event should be captured as user confidence or task completion?
* What measured baseline and pilot threshold will be approved by the sponsor and Product Owner?
* What exact recovery experience is approved when no accessible source, grounded answer, or supported metadata is available?

## Scenario

* Users: Alex, an illustrative Project Manager role in the synthetic workshop evidence; the experience may later serve authorized Presales Consultants and New Hires, but those journeys require separate validation.
* Starting context: The Project Manager needs the approved fixed-price project kickoff template before a client engagement and wants to avoid manually checking similar files or asking a colleague.
* Intended outcome: Reach the correct Approved source, understand why it is current, open it in the authoritative Microsoft 365 location, and report it if the source is outdated or incorrect.

## Journey Stages

| Stage                         | User actions                                                                 | Thoughts or questions                                                                                                 | Pain points                                                                                                                     | Opportunities                                                                                                              | Basis and source                                                                                                      |
|-------------------------------|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Recognize the document need   | Identifies that an approved fixed-price kickoff template is required before client work | "Which version is current, and where is the authoritative copy?"                                                      | Similar files, uncertain version authority, inconsistent names, and a reported need to ask colleagues or check several places | Help the user name the content need without requiring knowledge of a site, library, folder, or exact file name             | Reported problem in the synthetic context discovery and BRD; source: hve-dms-context-discovery-research.md, hve-dms-implementation-brd.md |
| Ask for the document          | Opens an approved Microsoft 365 interaction surface and asks for the current fixed-price kickoff template | "Will this search the right repositories and respect what I can access?"                                              | Entry point and supported phrasing remain unknown; the user may not know the approved terminology                         | Offer a clear prompt entry point and explain the approved repository boundary without asking the user to choose it manually | Assumed future journey from PRD Journey 1; source: hve-dms-implementation-prd.md, Primary User Journeys              |
| Search permitted sources      | Submits the question while the experience searches connected, permitted pilot libraries | "Is the result limited to documents I am allowed to see?"                                                             | Current permissions or labels may be incomplete; slow or unavailable dependencies may interrupt the task                 | Make permission-aware search behavior dependable and provide a transparent recovery path without exposing restricted titles | Reported scope plus proposed requirement; source: hve-dms-context-discovery-research.md and PRD FR-001, FR-004, NFR-005 |
| Choose the approved source    | Reviews the candidate, citation, status, owner, review information, library, and classification | "Is this the current Approved version, and can I trust its currency?"                                                  | Duplicate or conflicting versions, missing metadata, and uneven content quality can make authority unclear                  | Present an Approved source before Draft, In Review, or Archived versions and show the trust information needed for a decision | Proposed future behavior supported by BRD AC-001 and PRD Journey 1, AC-003, FR-002, FR-003 |
| Open and use the source       | Opens the authoritative document from the result and continues the client task | "Does this link take me to the source of record, and can I verify who owns it?"                                        | A result can lack required metadata, or the selected interaction surface may not expose the full trust context             | Preserve a direct source link and provide an approved text fallback when a result card cannot show the required fields       | Assumed future behavior; source: hve-dms-implementation-prd.md, Journey 1 and Known Failure Cases                     |
| Report an incorrect source    | Selects the report action when the cited document is outdated or incorrect     | "Who receives this report, and will I know that it is being handled?"                                                 | The correction process may have no named owner, no visible status, or an unstaffed service target                           | Connect the source identity to an owned Content Quality workflow and show a concise acknowledgment or next step               | Reported requirement direction and proposed flow; source: hve-dms-implementation-brd.md FR-005, PRD FR-006 and AC-007  |
| Recover from no accessible answer | Requests a result when none is permitted or grounded                         | "Does no result mean the document does not exist, I cannot access it, or the experience cannot find it?"               | A generic failure can hide the distinction between no match, no permission, disallowed content, and service failure         | State the limitation without revealing restricted titles, avoid invented content, and offer the approved human or service-desk handoff | Proposed behavior; source: hve-dms-implementation-brd.md BR-008 and PRD FR-004, FR-005, AC-002, AC-004               |

## Cross-Journey Findings

* Trust depends on both retrieval and governance. A correct link is insufficient when the user cannot determine status, ownership, review currency, or classification.
* The experience must preserve a clear difference between "found an Approved accessible source," "no accessible source found," and "the service or source is unavailable."
* Permission failure is a first-class user path. The system must provide a useful next step without confirming that a restricted document exists.
* Feedback is part of the primary journey, not an operational afterthought, because reported outdated or incorrect content can otherwise persist.
* The current pain is reported in synthetic workshop evidence, but the future sequence and interface behavior remain proposed until a representative Project Manager validates them.
* The same evidence base describes related New Hire, Presales, governance, and administrator jobs, but this asset intentionally does not merge those distinct journeys.

## Microsoft 365 Channel Fit and Potential Benefits

| Experience                        | Supported basis                                                                                  | Potential end-user benefit to validate                                                                                 | Fit within the existing workflow                                                                                                    | Evidence state |
|-----------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|----------------|
| Microsoft 365 Copilot             | The product scope allows a declarative agent as a parallel option for licensed users; the core task is permission-aware, natural-language discovery with citations. | Reach a cited, Approved source through one question without manually browsing several repositories, while retaining access boundaries and visible trust metadata. | A Project Manager can ask for the fixed-price kickoff template while preparing for a client engagement, then open the cited source and continue the work. | Supported product option; benefit remains unvalidated |
| Teams                             | Teams is an intended internal surface for the proposed Copilot Studio experience, subject to licensing, permissions, and metadata display support. | Keep document discovery near project collaboration and reduce switching between a conversation and a separate knowledge portal. | A Project Manager can invoke the approved experience in the team's working context, open the source, and continue project preparation. The exact tab, chat, meeting, or channel placement is unresolved. | Supported channel candidate; workflow benefit is assumed |
| Outlook                           | The evidence does not currently identify Outlook as an approved surface.                          | Let a Project Manager or Presales Consultant retrieve or verify an approved proposal, policy, or template while preparing client correspondence. | The user could ask for an approved source before attaching or referencing a document in an email, then use the citation and review metadata to assess currency. This workflow has not been evidenced. | Assumed and unvalidated |
| SharePoint or Knowledge Hub       | The three pilot libraries are SharePoint sources, and a Knowledge Hub is listed as a possible internal entry point. | Preserve a familiar document-oriented starting point for users who already search by library, project, or metadata. | A user can move from a governed hub into a natural-language result and then open the authoritative SharePoint source. | Supported product context; user preference remains unvalidated |

These channel options do not themselves establish benefit. A benefit should be promoted to reported or observed only after a representative user demonstrates the workflow and the pilot captures the agreed evidence.

## Benefit Validation Research

| Candidate benefit or question                                                     | Users to involve                                                                 | Method                                                                                                  | Evidence of success                                                                                      | Evidence boundary |
|-----------------------------------------------------------------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------|
| Can Copilot help users reach the correct Approved source with less search effort? | Project Managers, Presales Consultants, and selected New Hires                  | Baseline timed task, moderated task with a Copilot prototype, and follow-up confidence interview         | Comparable tasks completed with a correct cited source, recorded time, confidence rating, and fewer human escalations | Benefits are assumed until measured |
| Is Teams the useful entry point during project preparation and collaboration?     | Project Managers and delivery-team members who regularly use Teams              | Contextual inquiry in real project work, then a prototype test from the proposed Teams placement        | Users can invoke the experience without losing task context, open the correct source, and explain why it is current | Use non-sensitive examples; channel placement remains open |
| Does Outlook fit the client-communication moment without disrupting email work?  | Project Managers and Presales Consultants who prepare client correspondence     | Structured interviews about recent email-preparation tasks, followed by a low-fidelity Outlook prototype only if the task is confirmed | A recurring, evidenced task; correct source selected without disrupting draft review or attachment decisions | No supplied evidence currently supports Outlook as a pilot surface |
| Does in-flow access reduce switching compared with the current workaround?         | At least one representative from each primary job type                          | Observation of the existing workflow and paired comparison of existing search versus the proposed flow | Measured navigation switches, completed task rate, task duration, and whether the user retains the source citation | Do not infer benefit from a prototype alone |
| Do citations and trust metadata improve confidence without slowing the decision?   | Project Managers, Presales Consultants, and New Hires                           | Think-aloud usability testing with Approved-versus-Archived, incomplete-metadata, and no-answer cases    | Users identify the Approved source and its owner or review context, reject stale sources, and understand uncertainty | Existing targets remain proposed |
| Is permission-aware behavior understandable when no accessible source is shown?  | Users across roles plus Records and Compliance and Microsoft 365 administration | Scenario tests using synthetic restricted content and denied access                                      | No restricted title or content is revealed; users select the approved next step and do not infer hidden content | Requires safe synthetic fixtures |
| Does an Outlook or Teams result preserve the Content Quality reporting path?      | Project Managers, Records and Compliance Coordinator, and the assigned queue owner | End-to-end synthetic report task from the selected surface into the correction process                   | Source identity is captured, the owner receives the item, and the user receives an accurate acknowledgment | Blocked if operational ownership is not assigned |

## Validation Priorities

1. Conduct a representative Project Manager walkthrough of one recent non-sensitive document-finding task. Capture the real trigger, starting point, repositories, wording, workarounds, decisions, endpoint, and failure behavior.
2. Time a representative search without the proposed experience and record task success, duration, colleague escalation, and confidence so the proposed three-minute target can be assessed.
3. Test an Approved-versus-Archived result and verify which trust fields the user actually uses to decide.
4. Test a restricted-source request to verify that the response reveals no restricted title or content and still provides a useful next step.
5. Test no-source, incomplete-metadata, unavailable-service, and unsupported-surface cases with distinct plain-language recovery behavior.
6. Validate that the outdated-content action identifies the exact source, routes to a named owner, and sets an accurate expectation for acknowledgment or resolution.
7. Ask users where Copilot would naturally appear in the existing task. Compare Teams, Outlook, Copilot, and SharePoint or Knowledge Hub entry points before selecting a primary pilot surface.
8. Validate one approved Microsoft 365 entry surface with the affected pilot population before creating a visual or implementation specification.

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
