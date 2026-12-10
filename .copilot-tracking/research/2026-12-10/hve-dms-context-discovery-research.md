<!-- markdownlint-disable-file -->
# Task Research: HVE DMS Context Discovery

| Field              | Value                        |
|--------------------|------------------------------|
| Date               | 2026-12-10                   |
| Researcher / agent | RPI Agent using rpi-research |
| Output mode        | analysis                     |
| Session            | hve-dms-implementation       |

## Executive Summary

* Bottom line: The approved package describes a coherent synthetic context for
  an internal Microsoft 365 Knowledge Hub pilot. It supports a concrete
  document-discovery problem, five recurring user roles, explicit information
  rules, a bounded three-library MVP, known failure cases, and a defined set of
  AI and governance controls.
* Why this matters: Later workshop roles can use one shared baseline without
  treating the scenario assumptions, proposed targets, or illustrative test
  result as established client or product evidence.
* Research status: Complete for the approved evidence and context-discovery
  scope.
* Confidence and uncertainty: High confidence in the synthetic workshop facts
  and proposed control model. Low confidence in production prevalence, measured
  baselines, licensing, sponsor authority, and commercial viability.

## What You May Not Know

The package contains two context layers. The business scenario and design
artifacts are internally consistent, but several numbers are deliberately
illustrative: approximately 900 users, 40+ SharePoint sites, about 150 pilot
users, 10 to 15 minutes per search, an 8- to 10-week pilot, and multiple target
thresholds. They are assumptions or proposed targets, not measured results.

The package also contains a material metadata tension. It proposes an 85%
readiness threshold before a library is grounded but separately requires 100%
required-field completeness as a pilot success criterion. These values need a
clear release-gate definition rather than being treated as interchangeable.

## Findings

### The approved scenario has a specific problem and affected users

Employees cannot reliably identify the current approved document. Reported pain
includes repeated search, asking colleagues, uncertainty between similar files,
outdated material used in client work, onboarding dependence on colleagues,
and difficulty proving governed content is controlled. The inventory observes
duplicates, conflicting copies, blank owners and review dates, unmanaged
locations, and older or obsolete versions.

The primary user roles are Project Manager Alex, Presales Consultant Sam, New
Hire Jordan, Records and Compliance Coordinator Riley, and Microsoft 365
administrator Taylor. The first illustrated journey belongs to the Project
Manager finding an approved fixed-price kickoff template.

* Questions: Q10
* Evidence state: Evidence-backed synthetic finding
* Evidence: C32, C33, C34, C39
* Confidence and limits: High for the workshop scenario. Frequency, duration,
  workforce size, site count, and organizational prevalence remain assumed or
  unmeasured.

### The pilot is bounded by three libraries and a known workflow

The first release covers Policies and Standards, Delivery Templates, and Sales
Enablement. A user asks a natural-language question, the agent searches only
connected and permitted sources, prefers an approved source, returns a citation
and trust metadata, and supports a one-step report-outdated-content action.

This is a retrieval, trust, and quality-loop pilot. It does not authorize
organization-wide migration, OCR, retention automation, personal OneDrive
ingestion, ERP or CRM sources, external customer access, or broad repository
reorganization.

* Questions: Q10, Q11
* Evidence state: Evidence-backed synthetic scope
* Evidence: C32, C36, C37, C40, C41
* Confidence and limits: High for workshop scope. The final library inventory,
  metadata readiness, permissions, and operational ownership still require
  tenant validation.

### The governing business rules are explicit

The standard defines four classification levels: Public, Internal,
Confidential, and Highly Confidential. Documents use Draft, In Review,
Approved, and Archived statuses; only Approved content is current. Names
follow Department-Type-Title-vMajor.Minor, with FINAL and similar uncontrolled
suffixes discouraged. Required metadata includes document type, department,
owner, status, review date, and classification.

Policies and templates are reviewed every 12 months, guides every 24 months,
and every document needs a named owner role. Existing SharePoint permissions are
the access authority; the agent must not widen them.

* Questions: Q11
* Evidence state: Evidence-backed workshop rule
* Evidence: C32, C35
* Confidence and limits: High for the supplied standard. Whether all production
  tenant content follows the standard is not established.

### Known failure cases cover search, access, quality, and platform behavior

The package names multiple failure conditions:

* Similar or duplicate files create version uncertainty
* A user requests a document they cannot access
* A grounded answer or source does not exist
* Approved, draft, archived, or conflicting versions are ranked together
* Required owner, status, or review metadata is missing
* Highly Confidential or restricted content appears through a disallowed path
* A source card cannot expose metadata on a chosen surface
* Label behavior differs between Teams, Copilot, and connected sources
* Licensing prevents a required surface from being available
* An outdated-content report has no identifiable owner or service process
* The agent responds slowly, invents an answer, or overclaims certainty

Negative tests require no title or content leakage for inaccessible content.
The no-answer path must disclose the failure and offer a human handoff. The
quality loop must bind a reported source to an owned Content Quality item.

* Questions: Q11, Q12
* Evidence state: Evidence-backed failure model
* Evidence: C36, C37, C38, C40, C41
* Confidence and limits: High for expected workshop tests; failure frequency
  and production behavior are not measured.

### The AI guardrail model is concrete but partly proposed

The guardrails are:

* Ground responses only in a named, approved library scope
* Retrieve in the signed-in user's security context
* Never reveal inaccessible titles or content
* Exclude Highly Confidential content from Wave 1, subject to Compliance
  confirmation
* Prefer Approved versions and show owner, status, modification date, next
  review date, and citation
* Say `I could not find` when evidence is absent rather than speculate
* Disclose AI generation and offer a human or service-desk fallback
* Use no custom model training on tenant content and confirm Microsoft data
  protection terms during Security review
* Apply accessibility, plain-language, screen-reader, keyboard, contrast, and
  alt-text requirements
* Review ranking across departments because metadata quality can advantage
  well-described content
* Keep an accountable owner on content, the agent, feedback, and release

These controls align the reliability, privacy, transparency, accountability,
inclusiveness, and fairness concerns described in the design material. A full
Responsible AI assessment is still explicitly pending.

* Questions: Q12
* Evidence state: Proposed and traceable control set
* Evidence: C36, C37, C38, C39
* Confidence and limits: Medium. Requirements are specific, but tenant
  behavior, labels, platform limits, and data-protection terms require review.

### Microsoft Foundry is a conditional extension, not the default MVP

Copilot Studio remains the recommended MVP because it is low-code,
permission-aware in user context, and fits the intended internal surfaces. A
declarative agent remains a viable parallel option for licensed Microsoft 365
Copilot users.

The current product name is `Microsoft Foundry`, not `Copilot Foundry`. It is a
realistic option in limited roles:

* A Copilot Studio agent can consume a Foundry Toolbox through an authenticated
  MCP connection when specialized pro-code tools are required.
* A Foundry Agent Service agent can use the SharePoint grounding tool for a
  controlled prototype or evaluation.
* A published Foundry agent can participate in Agent 365 inventory and
  governance when the tenant is licensed and configured for Agent 365.

These options do not establish Foundry as the default Teams-first DMS path.
The direct SharePoint grounding tool is preview, requires delegated user
identity, same-tenant access, Foundry project roles, and Microsoft 365 Copilot
licensing or an approved pay-as-you-go model. It currently does not work when
the agent is published to Microsoft Teams. The preview Microsoft Copilot
harness for Foundry prompt agents also does not support the SharePoint
grounding tool.

Custom Azure retrieval offers more control but has the highest cost and
operating burden and remains unjustified for the current pilot.

Internal publication is the first path. The Copilot Agent Store and Marketplace
options are deferred until repeatability, partner program enrollment,
validation, packaging, security, operations, and commercial ownership are
resolved.

* Questions: Q13
* Evidence state: Evidence-backed design comparison
* Evidence: C37, C43, W1-W4
* Confidence and limits: Medium. Current Microsoft documentation supports these
  routes, but preview status, licensing, region, identity, consent, and
  publishing behavior require tenant-specific validation.

### Material questions remain decision gates, not research mistakes

The package leaves these decisions open:

1. Who is the executive sponsor and budget owner?
2. What is the measured baseline for time to find a document?
3. Which sensitivity labels and HR libraries may be grounded?
4. Which licences and capacity model apply to the pilot and rollout?
5. Do HR restricted libraries stay outside Wave 1?
6. Who owns the Content Quality list and five-business-day service target?
7. Are the 85% metadata readiness gate and 100% pilot completeness target
   intended as separate pre-release and acceptance measures?
8. Can source cards expose all required metadata on each selected surface?
9. Which support, release, rollback, security, Responsible AI, accessibility,
   and publication gates have named approvers?

The package is therefore sufficient to define the context and candidate
decision space, but not to claim production, financial, or publication
readiness.

* Questions: Q13
* Evidence state: Evidence-backed unresolved questions
* Evidence: C32, C36, C37, C40, C42, C43
* Confidence and limits: High for the existence of these gaps.

## Recommendation and Alternatives

* Recommendation or decision state: Retain the approved three-library internal
  pilot as the context baseline. Treat broader migration, custom retrieval, and
  external publication as alternatives, not implicit requirements.
* Rationale: The bounded pilot directly addresses the evidenced synthetic pain
  while preserving the existing Microsoft 365 security and operating model
  (C32-C43, W1-W4).
* What could change this result: Measured tenant evidence, approved licensing
  and labels, named ownership, completed role reviews, or a new business
  outcome that requires broader reach or custom retrieval.

| Option | Benefits | Costs and risks | Evidence | Disposition |
|--------|----------|-----------------|----------|-------------|
| Copilot Studio internal pilot | Bounded, permission-aware, low-code, fast feedback | Requires metadata, permissions, capacity, and support ownership | C37, C40 | Recommended for the workshop context |
| Declarative Microsoft 365 Copilot agent | Native Copilot discovery for licensed users | Limited to licensed users; still needs instructions and source scope | C37 | Viable parallel alternative |
| Microsoft Foundry Toolbox through Copilot Studio | Adds specialized pro-code tools while preserving the current internal experience | Requires Foundry roles, OAuth or MCP consent, Power Platform policy, and toolbox access | W3 | Conditional extension |
| Microsoft Foundry Agent Service with SharePoint grounding | Supports a user-permission-trimmed prototype or evaluation | Preview, delegated-identity and same-tenant constraints, additional licensing, and no Teams publication for this tool | W1, W2 | Prototype or evaluation only |
| Custom Azure retrieval | Maximum ranking control and extensibility | Highest cost and operating burden; unnecessary for current scope | C37 | Deferred unless validation shows a gap |
| Broad migration and reorganization | Could improve more repositories | Larger change, permissions, retention, and adoption risk | C32, C36 | Outside current context |
| External publication first | Potential partner reuse and revenue | Unresolved security, operations, packaging, and commercial gates | C25, C43 | Rejected for first release |

## Scope and Questions

* Goal: Establish a shared, evidence-backed context for later workshop roles.
* Audience and use: SME, Project Management, Design, Technical, Security,
  Accessibility, Responsible AI, Operations, and publication roles.
* In scope: Business facts, users, rules, constraints, failure cases, AI
  guardrails, open questions, and credible alternatives.
* Out of scope: Requirements authoring, backlog work, planning, implementation,
  review, production validation, or external publication.
* Decision and evidence criteria: Use observed or reported synthetic evidence
  where available; label assumptions and proposals; preserve the smallest
  missing evidence for each unresolved decision.
* Requested output: Dated primary context-discovery research.

| ID  | Question | Source | Status |
|-----|----------|--------|--------|
| Q10 | What business facts and affected users are evidenced? | Session package and prior research | Answered with fact and assumption boundaries |
| Q11 | Which business rules, constraints, and failure cases are evidenced? | Context, standard, requirements, design, validation | Answered |
| Q12 | Which AI guardrails and safe-failure behaviors are required or proposed? | Requirements, design, architecture, and validation | Answered with pending tenant review |
| Q13 | Which questions, contradictions, and alternatives materially affect context? | Cross-package synthesis | Answered with explicit gates |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact |
|-------|---------------------------|--------|-------|---------------------------|----------|--------|
| D10 | Latest session identity | Confirmed | Research | One matching session-context artifact exists | C32 | No ambiguity blocks research |
| D11 | Research posture and boundary | Confirmed | User instruction | Focused approved-evidence discovery only | C32 | No external or production widening |
| D12 | Workshop context baseline | Proposed for continued use | Downstream human owner | Three-library internal pilot is the most evidence-backed scope | C32-C43 | Preserves a bounded baseline |
| D13 | Metadata readiness threshold | Unresolved | Product, Technical, and content owners | Clarify 85% source-connection gate versus 100% pilot acceptance | C36, C41 | Prevents contradictory release criteria |
| D14 | External publication | Deferred | Product, Commercial, Security, and Operations | Current evidence supports internal publication only | C37, C43 | Prevents premature commercial claims |
| D15 | Microsoft Foundry role | Conditional option | Product and Technical leads | Retain Copilot Studio as default and add Foundry only for a validated tool, evaluation, or governance need | W1-W4 | Adds a realistic extension without changing the MVP boundary |

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------------------|--------|------------------------------------|-------|
| High | Security | Permission errors or label behavior could expose restricted content | Trust or security incident | Permission review, label matrix, and negative tests | M365 admin and Compliance |
| High | Authority | Sponsor and budget owner are unnamed | No approved commitment or metric authority | Name sponsor and approval boundary | Programme sponsor |
| High | Measurement | Search and support baselines are absent | Value cannot be demonstrated | Time representative tasks and capture service-desk counts | PMO, SME, and Service Desk |
| High | Dependency | Licensing and capacity are not confirmed | Required surfaces may not be available | Approved pilot licensing decision | IT and Procurement |
| High | Governance | Library and Content Quality owners may be unavailable | Metadata and reports may remain unresolved | Named owners and operating target | Department heads and Records |
| Medium | Internal consistency | 85% readiness and 100% acceptance differ | Release decision may be disputed | Define distinct gate and final acceptance criteria | Product and Technical lead |
| Medium | Quality | Metadata sparsity or uneven quality may bias retrieval | Wrong or incomplete sources can rank highly | Readiness audit and cross-library test review | Library owners and QA |
| Medium | Accessibility and RAI | Review is designed but not completed | Users or restricted groups could receive an unsafe or inaccessible experience | Complete accessibility and Responsible AI review | Assigned reviewers |
| Medium | Operations | Support, release, rollback, and quality SLA are incomplete | Pilot issues may not be owned or reversed | Complete operational handoff checklist | Product owner and Operations |
| Medium | Platform and preview | Foundry routes may be previewed, licensed differently, or unavailable on the target surface | The option could be mistaken for a production-ready Teams route | Confirm preview, licensing, identity, roles, region, and publishing behavior before selection | Technical lead, Security, and Procurement |

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Research disposition | executed |
| Decision participation | user-retained; manual RPI context |
| Planning Readiness | Ready for context-informed planning; Copilot Studio remains the baseline while D13-D15 and the open operational gates must be carried forward |
| Research depth and helpers | One complete internal-evidence cycle plus a complete external Foundry revalidation cycle; no helper use |
| Blockers | No blocker prevents planning for the bounded workshop scenario; implementation remains gated by sponsor, baseline, labels, licensing, permissions, ownership, and role reviews |
| Output mode and planning support | analysis; supports a planning handoff without selecting implementation or widening scope |
| Continuation owner | User / manual RPI Agent |
| Required gates or confirmations | Approved evidence boundary satisfied; prior human review applies to the source baseline; new metadata-threshold decision and role gates remain visible |
| Next action | Wait for an explicit `/rpi-plan` request |
| Primary evidence file | .copilot-tracking/research/2026-12-10/hve-dms-context-discovery-research.md |

## Research Record

### Method and Boundaries

| Field | Record |
|-------|--------|
| Research posture and provenance | focused; caller named context discovery over approved workshop inputs |
| Helper lane effort | auto; no helper selected because the evidence was bounded and directly readable |
| Completion basis | All requested categories were covered; Wider, Deeper, and Contrarian waves completed; remaining gaps are decision or production evidence needs, not missing workshop categories |
| Explicit limits or deadline | No planning, implementation, review, backlog mutation, publication, or production access; external research limited to current official Microsoft Foundry documentation |
| Codebase and external scope | Approved `.copilot-tracking/research/workshop-input/` package and session research; external scope limited to Microsoft Learn Foundry, Copilot, and Agent 365 documentation |
| Initial candidate areas | Session context, SME evidence, requirements, design, architecture, backlog, validation, integration, publication, prior synthesis, and lean canvas |
| Evidence root | .copilot-tracking/research/ |
| Constraints and excluded sources | No sensitive production evidence; no unsupported client, Microsoft capability, financial, or commercial claims |
| Prior knowledge | Earlier canvas and workflow research were reused only where primary uploaded evidence corroborated them |
| Date source | Explicit session date, 2026-12-10 |
| Resolved path | .copilot-tracking/research/2026-12-10/hve-dms-context-discovery-research.md |

### Extensions and Participation

#### Extension Registry

| Kind | Candidate | Provenance and scoped contract | Selected or skipped reason |
|------|-----------|--------------------------------|----------------------------|
| Instruction | Copilot tracking conventions | Governs research files and state | Selected |
| Instruction | Markdown and writing-style conventions | Governs tracking Markdown | Selected |
| Skill | rpi-research | Explicit user invocation | Selected |
| Skill | requirements-author | Could interpret requirements | Skipped because this pass does not author or revise requirements |
| Skill | outcome-hypothesis | Could formalize an investment hypothesis | Skipped because the caller requested context discovery, not outcome-hypothesis approval |
| Skill | owasp-agentic or owasp-llm | Could broaden AI threat analysis | Skipped because the requested scope is existing guardrail discovery, not a security assessment |
| Skill | untrusted-content-boundary | Governs treatment of external pages as evidence | Selected for official Microsoft documentation |

#### Direction and Participation Log

| Checkpoint or change | Question, direction, or rationale | Answer or no-interaction reason | Result and revalidation effect |
|----------------------|-----------------------------------|---------------------------------|--------------------------------|
| Intake | Is the session context missing or ambiguous? | One matching dated context exists | Continued without asking |
| Direction | Keep research to context discovery | Explicit caller instruction | No planning or implementation |
| Participation | Do unresolved options require a new user decision before this research closes? | No; they are recorded as downstream context gates and are not needed to answer the discovery questions | Completed without a decision walkthrough |

### Research Cycle Log

#### Cycle 1

* Active posture, controls, and limits: focused; approved synthetic workshop
  inputs and existing session research; no external or production evidence.

##### Wave 1: Wider

* Focus and questions: Inventory the package and map the requested context
  categories across SME, requirements, design, architecture, validation,
  backlog, integration, and publication evidence.
* Evidence: The package covers the problem, users, rules, scope, failures,
  guardrails, alternatives, risks, and open gates (C32-C43).
* Reflection: Business and technical context are available, but business scale,
  targets, sponsor, and licensing remain assumptions or decisions.

##### Wave 2: Deeper

* Focus and questions: Trace the user journey, governance rules, failure
  scenarios, safe-answer behavior, security controls, and platform
  alternatives to their source artifacts.
* Evidence: The journey and mockup support a cited Approved-source workflow;
  requirements and design define no-answer, permission, accessibility,
  feedback, and Responsible AI behavior; architecture evaluates three agent
  options and the internal publication boundary (C36-C41).
* Reflection: The strongest context is the internal three-library retrieval and
  correction loop. Production feasibility still depends on tenant validation.

##### Wave 3: Contrarian

* Focus and questions: Challenge whether the evidence proves scale, benefit,
  architecture choice, or readiness, and look for internal inconsistencies.
* Evidence: Core scale and time statements are assumptions; the test workbook
  contains only an illustrative populated result; a custom Azure option is not
  justified by the scope; external publication is deferred. The 85% metadata
  readiness gate conflicts semantically with the 100% pilot completeness
  criterion and needs clarification (C36, C37, C41, C43).
* Reflection: The workshop context remains useful, but it must not be read as
  production evidence or as publication approval.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|-------------------|----------|-------------|-----------|--------------------|
| Three-library internal pilot is supported | C32-C41 | Accepted | It matches the problem, journey, scope, controls, and backlog | Retained as the context baseline |
| Production scale, time savings, and target achievement are proven | C32, C36, C41 | Rejected | Values are assumed, proposed, or illustrative | Preserves measurement gaps |
| Copilot Studio is sufficient for MVP | C37 | Accepted as recommendation | It is the lowest operational-burden bounded option, subject to current capability review | Keeps custom Azure deferred |
| External publication is ready | C37, C43 | Rejected | Security, operations, packaging, partner, and commercial gates are incomplete | Internal-first boundary retained |
| 85% and 100% metadata rules are one requirement | C36, C41 | Deferred for clarification | They appear to serve different lifecycle stages but are not explicitly reconciled | Adds D13 as a planning gate |

* Another complete three-wave cycle needed: No.
* Trigger or stop basis: All requested context categories are covered; remaining
  material items require owner decisions or production evidence rather than
  another pass through the same approved package.
* Readiness or revalidation effect: Planning may use the context, with open
  decisions and implementation gates preserved.

#### Cycle 2

* Active posture, controls, and limits: focused external revalidation of the
  requested Microsoft Foundry option; no source choice or implementation
  commitment.

##### Wave 1: Wider

* Focus and questions: Establish the accurate product terminology and identify
  current Foundry routes related to SharePoint, Copilot Studio, Microsoft 365,
  and agent governance.
* Evidence: Current Microsoft documentation uses Microsoft Foundry and covers
  SharePoint grounding, a Copilot harness, Foundry Toolbox connections to
  Copilot Studio, and Agent 365 governance (W1-W4).
* Reflection: Foundry is applicable, but its role must remain separate from the
  default Copilot Studio experience.

##### Wave 2: Deeper

* Focus and questions: Verify identity, licensing, preview, publishing, and
  integration constraints for this scenario.
* Evidence: Direct SharePoint grounding is preview, delegated-user,
  same-tenant, and role-dependent. The route requires Microsoft 365 Copilot
  licensing or an approved pay-as-you-go model and does not work when published
  to Teams. The Copilot harness is preview and does not support the SharePoint
  grounding tool. A Foundry Toolbox can be consumed by Copilot Studio through
  authenticated MCP (W1-W3).
* Reflection: Foundry fits as specialized tooling or a separate evaluation path,
  not as the default Teams-first pilot agent.

##### Wave 3: Contrarian

* Focus and questions: Test whether Foundry materially improves the first slice
  after preview, licensing, identity, governance, and publishing constraints
  are considered.
* Evidence: Foundry adds pro-code tools, evaluation, model flexibility, and
  Agent 365 governance. It also adds Azure resource, role, consent, region,
  data-residency, licensing, and operating decisions (W1-W4).
* Reflection: Use Foundry only when the pilot identifies a need Copilot Studio
  cannot meet. Preserve direct Foundry SharePoint as prototype or evaluation
  behavior until its preview and publication constraints change.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|-------------------|----------|-------------|-----------|--------------------|
| `Copilot Foundry` is the current product name | W1-W4 | Rejected | Official documentation names Microsoft Foundry and separately names the Microsoft Copilot harness | Use accurate terminology |
| Foundry replaces Copilot Studio in Wave 1 | W1, W2 | Rejected | Preview and Teams publishing constraints conflict with the current route | Preserve Copilot Studio as default |
| Foundry Toolbox extends a Copilot Studio agent | W3 | Accepted as conditional option | It preserves the existing internal user experience while adding specialized tools | Adds D15 |
| Direct Foundry SharePoint grounding is production-ready for Teams | W1, W2 | Rejected | Preview, licensing, identity, and Teams constraints remain | Limit to prototype or evaluation |
| Agent 365 governance may justify later Foundry use | W4 | Deferred | Tenant licensing, enablement, ownership, and data-residency decisions remain | Preserve a future governance option |

* Another complete three-wave cycle needed: No.
* Trigger or stop basis: Official sources cover current Foundry naming, tools,
  preview limitations, publishing behavior, and Agent 365 governance. Remaining
  decisions require tenant-specific evidence.
* Readiness or revalidation effect: Planning can include a gated Foundry option
  without changing the Copilot Studio MVP.

### Evidence Log

* Helpers: None.

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|----|------------------|--------------------|-----------------------|------|------------|-------|
| C32 | Session identity, evidence boundary, date, and output roots | `.copilot-tracking/research/2026-12-10/hve-dms-implementation-session-context.md`, Session Identity and Evidence Boundary | not applicable | read | High | Latest and only session-context artifact |
| C33 | Reported stakeholder pain and workarounds | `.copilot-tracking/research/workshop-input/sme/01a-stakeholder-interview-notes.pdf` | 2026-12-10 workshop upload | read and prior extraction | Medium | Synthetic stakeholder evidence |
| C34 | Problem, inventory issues, user roles, libraries, rules, assumptions, and open questions | `.copilot-tracking/research/workshop-input/sme/01-context-pack.docx`, sections 3, 5-9 | 2026-12-10 workshop upload | read/extract | High | Labels Observed, Reported, and Assumed |
| C35 | Naming, ownership, review, classification, access, and governance standard | `.copilot-tracking/research/workshop-input/sme/01d-sample-knowledge-source-document-management-standard.pdf` | 2026-12-10 workshop upload | read and prior extraction | High | Synthetic governing standard |
| C36 | Requirements, acceptance criteria, dependencies, constraints, AI and data rules, and open questions | `.copilot-tracking/research/workshop-input/requirements/02-requirements.docx` | 2026-12-10 workshop upload | read/extract | High | Draft v0.4 with pending reviews |
| C37 | Architecture options, controls, risks, data flow, and publication alternatives | `.copilot-tracking/research/workshop-input/architecture/05-architecture-and-publication-notes.docx` | 2026-12-10 workshop upload | read/extract | High | Capabilities and licensing require build-time confirmation |
| C38 | Accessibility and Responsible AI responses, personas, scenarios, and conversation behavior | `.copilot-tracking/research/workshop-input/design/04-experience-draft.docx` | 2026-12-10 workshop upload | read/extract | High | RAI assessment remains pending |
| C39 | Current and proposed Project Manager journey, assumptions, pain, and feedback loop | `.copilot-tracking/research/workshop-input/design/04a-user-journey-map.png` | 2026-12-10 workshop upload | image read | High | Fictional illustrative persona |
| C40 | Illustrative source card, metadata, citation, permission-aware response, and feedback behavior | `.copilot-tracking/research/workshop-input/design/04b-agent-conversation-mockup.png` | 2026-12-10 workshop upload | image read | Medium | Illustrative design, not implementation evidence |
| C41 | Test questions, expected behavior, illustrative result, and target rates | `.copilot-tracking/research/workshop-input/architecture/05c-agent-validation-test-set.xlsx` | 2026-12-10 workshop upload | extract | Medium | Only Q01 is populated as an example |
| C42 | Delivery work, dependencies, risk owners, and validation tasks | `.copilot-tracking/research/workshop-input/backlog/03-backlog.xlsx` | 2026-12-10 workshop upload | extract | High | Backlog is draft and unexecuted |
| C43 | Integration and publication readiness gates, owners, limitations, and internal-first path | `.copilot-tracking/research/workshop-input/integration/06-solution-integration-handoff.pdf`; `.copilot-tracking/research/workshop-input/publication/07-publication-readiness-checklist.pdf` | 2026-12-10 workshop upload | read and prior extraction | High | Pending checklist items remain unresolved |
| W1 | Foundry SharePoint grounding, delegated identity, licensing, and preview limits | [Use SharePoint tool with the agent API (preview)](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/sharepoint) | 2026-12-10; Microsoft Learn | external research | High | Direct route is preview and does not work when published to Teams |
| W2 | Foundry Copilot harness prerequisites and current limitations | [Use the Microsoft Copilot harness with prompt agents](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/use-tools-skills-copilot-harness) | 2026-12-10; Microsoft Learn | external research | High | Preview; SharePoint grounding tool is unsupported by the harness |
| W3 | Foundry Toolbox integration with Copilot Studio and Microsoft 365 Copilot | [Use a toolbox in Microsoft Foundry with Microsoft Copilot](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/use-toolbox-copilot) | 2026-12-10; Microsoft Learn | external research | High | Authenticated MCP requires app consent, user roles, and policy review |
| W4 | Agent 365 registry and governance for Foundry agents | [Microsoft Agent 365 integration with Foundry](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/agent-365-integration) | 2026-12-10; Microsoft Learn | external research | High | Requires Agent 365 licensing and tenant enablement; residency models differ |

#### Contradictions and Conflicts

* The requirements propose 100% required-field completeness as an acceptance
  result while the data-readiness rule proposes an 85% connection threshold
  (C36). Resolution: preserve D13 as an explicit distinction to clarify during
  Planning.
* The value canvas and user experience imply faster retrieval and trust, but
  10- to 15-minute and 3-minute values are assumptions without measured baselines
  (C25, C34, C36). Resolution: retain the causal hypothesis, not the measured
  benefit claim.
* The validation workbook shows passing formulas for one populated example
  (C41). Resolution: treat it as test design and tooling, not pilot validation.
* The requested term `Copilot Foundry` is not used as a standalone product
  name in the official sources. Microsoft Foundry, the Microsoft Copilot
  harness, Foundry Agent Service, and Copilot Studio are separate named
  capabilities (W1-W4). Resolution: use accurate platform names and name the
  specific integration route.

### Artifact Self-Check

* [x] Executive summary, findings, alternatives, scope, decisions, risks, and readiness are complete
* [x] Every question is answered or names the smallest missing evidence
* [x] Facts, stakeholder reports, assumptions, proposals, and open decisions are distinguished
* [x] Wider, Deeper, and Contrarian waves are complete with reflections and dispositions
* [x] AI guardrails and known failure cases are traced to approved workshop evidence
* [x] Internal contradictions and alternatives are preserved
* [x] Current external platform evidence is cited with stable `W#` IDs and retrieval dates
* [x] No planning, implementation, review, backlog, publication, or external mutation occurred
* Checked sections: All
* Missing or limited sections: No production evidence, completed pilot, measured baseline, tenant-specific Foundry need, or final platform/licensing review exists
