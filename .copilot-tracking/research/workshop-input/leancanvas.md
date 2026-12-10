<!-- markdownlint-disable-file -->
# Lean Business Canvas: Take One Global Knowledge Hub

> [!IMPORTANT]
> This canvas is a draft synthesized from the approved synthetic workshop
> package. It requires human review before requirements planning or
> implementation. `Reported` and `Assumed` content is not established client
> fact.

## Evidence Labels

* `Observed`: Present in an approved inventory, standard, architecture,
  test set, or other artifact.
* `Reported`: Stated by a workshop stakeholder in the interview notes.
* `Assumed`: A scenario or target assumption that must be validated.
* `Open`: No approved decision or measurable result exists yet.

## Canvas

| Business problem or pain | Target customer or user | Unique value proposition |
|--------------------------|-------------------------|--------------------------|
| `Reported` and `Observed`: Employees cannot reliably find the current approved document. Content is spread across Teams, SharePoint, OneDrive, email, local storage, and a legacy file share. Inconsistent names, duplicates, missing metadata, and varied permissions produce noisy search results. | `Observed`: Primary personas are Project Manager, Presales Consultant, New Hire, Records and Compliance Coordinator, and Microsoft 365 administrator. Delivery, Sales and Presales, HR, Finance, Legal, and IT staff are in scope for the scenario. | `Reported` and `Assumed`: Employees can ask in natural language and receive a cited, permission-aware link to the current approved source. The agent shows owner and review information instead of requiring folder browsing or colleague escalation. |
| `Reported` impact: repeated searching, use of outdated material in client work, onboarding dependence on colleagues, and weaker audit readiness. The 10- to 15-minute search baseline remains `Assumed` and must be measured. | `Assumed`: The operations budget owner is the payer. `Open`: The executive sponsor and final decision-maker, final pilot population, and commercial buyer are not confirmed. | `Observed` differentiation in this workshop scenario: permission-aware Microsoft 365 retrieval, governance metadata, approved-version preference, safe no-answer behavior, and a content-quality feedback loop. This is not independently validated market differentiation. |

| Solution or core offering | Distribution or channels | Revenue model or value capture |
|---------------------------|--------------------------|--------------------------------|
| `Observed`: A Knowledge Hub information foundation plus a Copilot Studio agent grounded in three curated SharePoint libraries. The agent answers with citations, respects existing permissions, prefers approved sources, supports safe no-answer behavior, and exposes outdated-content feedback. | `Observed` pilot channels: Microsoft Teams, Microsoft 365 Copilot for licensed users, and later a Knowledge Hub SharePoint site. Initial distribution is internal through an admin-approved agent assignment, publishing, and champion network. | `Observed` value capture: internal productivity and risk reduction for the pilot. `Assumed`: A later fixed-fee assessment, optional monthly managed service for content quality, and agent tuning. |
| `Observed` MVP scope: policies and standards, delivery templates, and sales enablement; one agent, one feedback loop, one governance report, and one validation set. Microsoft Foundry is a conditional option for specialized MCP tools, pro-code evaluation, or later Agent 365 governance, not the default Teams experience. Personal OneDrive migration, OCR, external experiences, retention automation, direct Foundry SharePoint publication, and Marketplace publication are excluded from Wave 1. | `Assumed` later channel: Microsoft Partner Center or the Copilot agent publishing ecosystem. A Foundry route must separately validate preview status, licensing, identity, roles, tenant, region, consent, and supported channels. | `Open`: No approved price, package, margin, billable unit, entitlement, tax position, finance approval, external customer segment, Foundry capacity, or recurring-revenue commitment exists. |

| Cost structure | Key metrics and success measures | Competitive advantage or unfair edge |
|----------------|----------------------------------|--------------------------------------|
| `Observed` or `Assumed` cost drivers: Copilot Studio capacity, Microsoft 365 Copilot licensing, Power Platform environments and DLP, SharePoint cleanup, metadata remediation, permission review, implementation, user research, support, governance, and change management. | `Assumed` outcome targets: median time to the correct document below 3 minutes; correct approved source in the top 3 for at least 90% of benchmark questions; at least 60% weekly active users after 6 weeks; 100% required metadata; at least 80% of outdated reports closed within 5 business days; and a downward trend in `where is X` support requests. | `Observed` workshop advantage: combines existing Microsoft 365 permissions and sensitivity labels with content-owner metadata, approved-version rules, in-flow Teams delivery, and a governed correction loop. |
| `Open`: licensing and capacity model, tenant scale, data volume, implementation estimate, operating cost, support allocation, and budget owner. Microsoft Foundry adds Azure region, Foundry roles, Agent 365, MCP or delegated identity, preview, and potential cross-platform governance cost. A custom Azure retrieval option remains the highest-burden route and is not recommended for the pilot. | `Open` evidence: measured search baseline, service-desk baseline, actual benchmark results, timed response results, adoption data, usability results, accessibility results, Foundry-specific evaluation results, and quality-loop performance. The supplied validation workbook contains a single illustrative result and is not production evidence. | `Open`: Competitor comparison, customer willingness to pay, repeatable IP, defensibility, and evidence that this experience is materially better than existing Microsoft 365 search are not established. |

## Minimum Viable Workflow

1. `Observed`: A pilot user asks for a document from Teams, Microsoft 365 Copilot,
   or the Knowledge Hub entry point.
2. `Observed`: The agent searches only the three approved libraries and only
   retrieves content the signed-in user can access.
3. `Observed`: The agent prefers an `Approved` source, returns a link and
   citation, and shows owner, status, modification date, and next review date.
4. `Observed`: If no accessible or grounded answer exists, the agent states that
   it could not find one and offers a handoff instead of inventing content.
5. `Observed`: The user can report an outdated source. The flow creates a Content
   Quality item and notifies the named owner.

## Risks, Dependencies, and Unknowns

| Priority | Item | Required resolution | Owner |
|----------|------|---------------------|-------|
| High | Executive sponsor and budget owner are unconfirmed | Confirm scope, funding, and success-metric authority before kickoff | Programme sponsor |
| High | Search baseline is not measured | Time representative pilot tasks before comparing results | PMO and SME |
| High | Permitted sensitivity labels and HR exclusions are unconfirmed | Confirm grounding rules and Highly Confidential treatment | Compliance and HR |
| High | Licensing and capacity are unconfirmed | Select pilot and rollout licensing and capacity model | IT and Procurement |
| High | Existing SharePoint permissions are inconsistent | Review and remediate pilot library access before connection | Microsoft 365 administrator |
| High | Content ownership is not fully assigned | Name an owner for every pilot library and operational queue | Department heads and Records |
| High | Metadata readiness may be insufficient | Reach the agreed required-field completeness threshold before grounding | Library owners |
| Medium | Proposed targets may not be feasible | Validate thresholds with baseline, pilot, and test evidence | Product owner and technical lead |
| Medium | Low adoption could prevent value realization | Use champions, in-flow channels, onboarding, and measured usage | Adoption lead |
| Medium | Commercial assumptions are unapproved | Confirm value-capture model, package, ownership, cost, price, and external route | Product and commercial owner |
| Medium | Designer, Technical, Security, Accessibility, RAI, and publication reviews are incomplete | Complete the named role gates before implementation or release | Assigned reviewers |

## Evidence Needed Before Planning Proceeds

* Name the executive sponsor and budget owner
* Record the measured baseline and approved target thresholds
* Confirm labels, HR exclusions, permissions, licensing, and capacity
* Name library and Content Quality owners and confirm the five-day service target
* Complete Design, Technical, Security, Accessibility, Responsible AI, and
  publication-readiness review
* If Microsoft Foundry is proposed, identify the specific tool, evaluation, or
  governance need that Copilot Studio cannot meet, then validate preview status,
  licensing, identity, roles, tenant, region, consent, and supported channels
* Confirm the commercial model, or explicitly keep commercial publication out of
  the implementation scope

## Sources

* `.copilot-tracking/research/2026-12-10/hve-dms-implementation-session-context.md`
* `.copilot-tracking/research/workshop-input/sme/01-context-pack.docx`
* `.copilot-tracking/research/workshop-input/sme/01a-stakeholder-interview-notes.pdf`
* `.copilot-tracking/research/workshop-input/sme/01c-document-inventory-sample.xlsx`
* `.copilot-tracking/research/workshop-input/sme/01d-sample-knowledge-source-document-management-standard.pdf`
* `.copilot-tracking/research/workshop-input/requirements/02-requirements.docx`
* `.copilot-tracking/research/workshop-input/requirements/02a-lean-business-canvas.png`
* `.copilot-tracking/research/workshop-input/architecture/05-architecture-and-publication-notes.docx`
* `.copilot-tracking/research/workshop-input/architecture/05c-agent-validation-test-set.xlsx`
* `.copilot-tracking/research/workshop-input/integration/06-solution-integration-handoff.pdf`
* `.copilot-tracking/research/workshop-input/publication/07-publication-readiness-checklist.pdf`

## Human Review

* [ ] Reviewed and validated by a qualified human reviewer
