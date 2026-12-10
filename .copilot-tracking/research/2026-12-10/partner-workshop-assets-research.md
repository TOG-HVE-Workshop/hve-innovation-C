<!-- markdownlint-disable-file -->
# Task Research: Partner Workshop HVE Core Assets

| Field              | Value                        |
|--------------------|------------------------------|
| Date               | 2026-12-10                   |
| Researcher / agent | RPI Agent using rpi-research |
| Output mode        | analysis                     |

## Executive Summary

* Bottom line: The partner workshop is best run as an evidence-to-artifact
  handoff, not as a collection of isolated agent demonstrations. Start with
  setup and a shared session-context artifact, run SME to Project Management to
  Design to Technical, integrate the outputs, assess publication readiness,
  and hand approved work to implementation.
* Why this matters: Each role should consume a named upstream artifact and
  produce a draft for the next role. This preserves traceability and prevents
  agents from inventing context, requirements, architecture, or commercial
  commitments.
* Research status: Complete for the repository-scoped review.
* Confidence and uncertainty: The workshop lifecycle and primary role agents
  are well supported by current docs. The package identity and several
  displayed command names in the workshop docs conflict with current
  installation guidance and the checked-out plugin manifest, so live discovery
  must be part of facilitator preflight.

## What You May Not Know

* `HVE Core All` and `ise-hve-essentials.hve-core-all` are retired in current
  migration guidance. The current choices are the `hve-core` plugin or the
  `ise-hve-essentials.hve-core` extension, and only one HVE Core route should be
  active to avoid duplicate agents.
* The role guide names `RPI-Plan` and `Arch Diagram Builder`, but the current
  repository exposes planning through the `rpi-plan` skill and diagrams through
  the `architecture-diagrams` skill.
* `.github/plugin.json` currently names some paths that are not present in this
  checkout, including several data-science, marketplace, and pull-request
  assets. The facilitator should not assume the installed package matches this
  working tree until discovery and manifest validation are checked.
* The workshop is planning and facilitation, not certification. Marketplace,
  Agent Store, security, legal, tax, privacy, accessibility, and production
  readiness still require accountable human owners and external approvals.

## Findings

### The workshop is a traceable artifact chain

The default workshop sequence is: overview, environment setup, one role-exercise
path, shared-solution integration, publication-readiness planning, and
implementation handoff. Within the role exercises, the SME establishes facts and
constraints first; Project Management creates requirements and a plan; Design
creates the user experience and inclusion needs; Technical creates architecture,
security, and data considerations; the team then reconciles them as one solution
pack.

The practical invariant is that downstream roles use the prior role's durable
artifact rather than restating the scenario in every prompt. The session-context
artifact is the common pointer for topic, evidence location, evidence boundary,
date, and production output roots.

* Questions: Q1
* Evidence state: Evidence-backed finding
* Evidence: C1, C2, C3, C4, C5, C6
* Confidence and limits: High. The workflow is repeated consistently across the
  overview, setup, role, solution, publishing, and implementation guides.

### The single-team path is the default; multi-team is conditional

A cross-functional team of four to six people is the default workshop model.
Use the single-team path when the participants work toward one business
outcome. Use the multi-team path when separate product teams own distinct
outcomes and need explicit cross-team contracts, shared capabilities, and
program-level ownership.

Multi-team should not multiply every exercise. Its guide explicitly allows teams
to choose only the exercises that clarify outcomes, boundaries, dependencies,
and contracts. This limits workshop sprawl.

* Questions: Q1, Q4
* Evidence state: Evidence-backed finding
* Evidence: C1, C3, C7
* Confidence and limits: High for the workshop selection rule; actual team
  composition still depends on the chosen scenario.

### Likely agents and skills map directly to role handoffs

| Role or stage | Primary HVE asset | Main use in the workshop |
|---------------|-------------------|--------------------------|
| Workshop orchestration | RPI Agent; rpi-research, rpi-plan, rpi-implement, rpi-review skills | Coordinate evidence, planning, implementation, and review without losing durable context |
| SME and discovery | RPI Agent with rpi-research; BRD Builder for business framing | Create the lean canvas, evidence-backed context, constraints, risks, and BRD draft |
| Project Management | BRD Builder or PRD Builder; RPI rpi-plan; Functional Planner; Backlog Manager | Refine outcomes and acceptance criteria, sequence an MVP, plan backlog hierarchy, and create tracker items only after review |
| Design | UX UI Designer; DT Coach; DT Learning Tutor | Produce user journeys, experience drafts, and Design Thinking artifacts grounded in evidence |
| Accessibility and RAI | Accessibility Planner and Reviewer; RAI Planner and Reviewer | Add inclusion, responsible AI, impact, guardrail, and review requirements |
| Technical | System Architecture Reviewer; Security Planner; architecture-diagrams skill | Frame architecture and trade-offs, security follow-up, and a text-based architecture diagram |
| Data science | Data Science and Engineering Coach | Confirm a catalog job, then an analysis job, for synthetic data and notebook work |
| Multi-team | RPI Agent plus specialist agents above | Create team-owned artifacts, shared contracts, dependencies, and program-level guardrails |
| Publication | Microsoft Marketplace Coach; Copilot Agent Store Coach | Plan Marketplace and Agent Store routes, monetization, readiness gates, and owners without publishing |
| Delivery | RPI Agent | Implement and review only approved work in the target repository |

Backlog Manager is the read-only orchestrator. Tracker mutation belongs to the
matching executor and requires confirmed destination, permission, sanitization,
and review. For the workshop, creation of GitHub Issues is optional and should
follow a dry-run and facilitator approval.

* Questions: Q2
* Evidence state: Evidence-backed finding
* Evidence: C3, C4, C5, C8, C9, C10, C11, C12, C13
* Confidence and limits: High for core roles. Live availability of individual
  agents remains a preflight check because of package and manifest drift.

### Before role exercises, the team needs technical, evidence, and governance preflight

Required technical preflight:

* GitHub account with Copilot access and an organization policy that permits
  Copilot Chat
* VS Code or Codespaces with the Copilot harness and GitHub Copilot Chat
* One current HVE Core install route: preferably the `hve-core` plugin, or the
  single `ise-hve-essentials.hve-core` extension
* A cloned, trusted workshop repository and a workshop branch created by the
  technical lead
* Verified agent discovery for RPI Agent, BRD Builder, UX UI Designer, and
  System Architecture Reviewer, plus the role-specific agents the team plans
  to use
* Verified RPI skills after typing `/`, with plugin prefixes accounted for
* `.copilot-tracking/` available for generated state and added to `.gitignore`
  in the implementation repository

Required workshop-data preflight:

* A confirmed single-team or multi-team format
* Named roles, a scenario, known facts, constraints, and approved evidence
* Synthetic or public workshop inputs under
  `.copilot-tracking/research/workshop-input/`
* A session-context artifact that records topic, evidence location, boundary,
  date, and output roots and is marked for human review
* A clear rule that production, confidential, regulated, personal, customer, or
  credential-bearing evidence stays in an approved system unless the
  environment explicitly permits use
* Agreement that generated content stays draft until a responsible human
  reviews it

Optional or stage-specific preflight:

* GitHub CLI authentication, GitHub MCP write access, target repository
  confirmation, labels, milestone, and approval if issues will be created
* Figma MCP, a supported Figma seat and OAuth approval only when external
  design artifacts are part of the exercise
* A writable, approved data environment for notebook execution and an explicit
  synthetic-data policy for the Data Science track
* Partner Center access and current account-state verification only when moving
  beyond planning into publication readiness or submission

* Questions: Q3
* Evidence state: Evidence-backed finding
* Evidence: C2, C3, C5, C8, C14
* Confidence and limits: High. Model selection is environment-dependent and
  should not be treated as a hard prerequisite if a suitable approved model is
  available.

### Human review and stage boundaries are explicit workshop controls

The workshop produces drafts and evidence, but it does not grant agents authority
to approve requirements, check human review boxes, mutate external systems,
deploy infrastructure, publish offers, or represent certification as complete.
External actions remain with accountable people. Implementation begins only from
reviewed artifacts and an explicitly approved first task.

This also means Marketplace and Copilot Agent Store publication is a post-role
planning activity. The role exercise records only provisional product
boundaries, architecture constraints, and unresolved commercial assumptions.

* Questions: Q3, Q4
* Evidence state: Evidence-backed finding
* Evidence: C3, C4, C5, C6, C12, C13
* Confidence and limits: High.

### The current repository exposes documentation drift that can block a workshop

The checked-out repository and its workshop docs use several conflicting asset
names and paths:

* Workshop setup directs participants to retired `HVE Core All`, while current
  installation and migration docs identify the single HVE Core plugin or
  extension.
* Workshop prose selects `RPI-Plan` and `Arch Diagram Builder`, while current
  asset guidance names `rpi-plan` and `architecture-diagrams` as skills.
* `.github/plugin.json` references missing marketplace, data-science, supply-chain,
  and pull-request paths relative to `.github/`, even though similarly named
  assets exist elsewhere in the checkout.

This is not a reason to abandon the workshop, but it is a reason to require a
facilitator preflight and a small name-mapping note before participants begin.

* Questions: Q2, Q3, Q4
* Evidence state: Evidence-backed finding
* Evidence: C2, C6, C7, C8, C15, C16
* Confidence and limits: High for the named conflicts in this checkout. It does
  not establish what a participant's installed Marketplace or plugin version
  contains.

## Recommendation and Alternatives

* Decision state: Use the single-team workshop path by default. Select the
  multi-team path only for multiple independently owned business outcomes that
  require shared contracts. Before exercises, verify live HVE asset discovery
  and resolve the documented naming differences.
* Rationale: The single-team path covers the complete workflow and minimizes
  coordination overhead; the multi-team path reuses it and adds governance only
  where distinct outcomes require it (C1, C3, C7).
* What could change this result: A facilitator may choose multi-team earlier
  when the scenario has explicit outcome-owning teams, or may narrow agent use
  when local policy or installed capabilities omit an optional agent.

| Option | Benefits | Costs and risks | Evidence | Disposition |
|--------|----------|-----------------|----------|-------------|
| Single-team path | Fast, coherent handoff across four role tracks | Less suitable for multiple outcome owners or heavy cross-team contracts | C1, C3 | Preferred default |
| Multi-team path | Makes program ownership, shared capabilities, and contracts visible | More facilitation and artifact coordination; risk of completing too many optional exercises | C7 | Viable when multiple outcomes exist |
| Agent-per-role without shared artifacts | Easy to demonstrate agents quickly | Breaks traceability and encourages duplicate context and invented assumptions | C2, C3, C4 | Rejected |

## Scope and Questions

* Goal: Identify the most relevant HVE Core assets for a partner workshop and
  summarize the workflow, agents, and prerequisites.
* Audience and use: Facilitators and participants preparing role exercises.
* In scope: Workshop lifecycle and setup docs, role tracks, solution integration,
  publishing, implementation handoff, and current agent and skill definitions.
* Out of scope: Running exercises, creating workshop outputs, publishing,
  external web verification, live account configuration, and production-data
  handling.
* Decision and evidence criteria: Prefer canonical repository guidance, current
  agent definitions, and package migration information; preserve current
  contradictions rather than guessing.
* Requested output: A concise, evidence-backed summary and reusable workshop
  preflight.

| ID | Question | Source | Status |
|----|----------|--------|--------|
| Q1 | Which assets define the partner workshop lifecycle? | User request; repository workshop docs | Answered |
| Q2 | Which agents are primary by role and by handoff? | Role, integration, and publishing guides | Answered |
| Q3 | What must be ready before role exercises begin? | Setup, install, role, and packaging docs | Answered |
| Q4 | Which steps are optional, conditional, or post-workshop? | Overview, multi-team, publishing, and implementation guides | Answered |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact of answer |
|-------|---------------------------|--------|-------|---------------------------|----------|------------------|
| D1 | Working mode | Confirmed | User | Work through each phase with the user | User request | Research is complete and waits for explicit advancement |
| D2 | Default role-exercise path | Proposed | Facilitator | Use single-team unless multiple outcome-owning teams are confirmed | C1, C3, C7 | Determines agenda, artifacts, and coordination load |
| D3 | HVE install route | Input requested | Facilitator | Choose plugin or extension, verify the agent list, and do not run duplicate routes | C2, C8, C9 | Determines whether the named agents and skills are discoverable |

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------------------|--------|------------------------------------|-------|
| H | Risk | Retired or renamed assets are used because setup prose is stale | Participants cannot find expected agents or commands | Run agent and slash-command discovery in the target Codespace or VS Code image | Facilitator |
| H | Risk | Production or confidential evidence is copied into the repository | Violates data-handling boundaries and may create exposure | Use synthetic or approved external evidence and record the boundary in session context | Technical lead |
| M | Risk | Backlog or publication actions occur before human approval | Unwanted external mutations or commitments | Keep agents in planning or dry-run mode and require named approval | Facilitator and role owner |
| M | Risk | Teams try to complete every optional multi-team exercise | Workshop loses focus and creates shallow artifacts | Select only outcome- and contract-critical exercises | Workshop lead |
| M | Open question | Is the installed HVE package current with the checkout's intended workshop asset set? | Agent availability may differ by environment | Compare discovered assets with the role-specific agent table | Facilitator |

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Research disposition | executed |
| Decision participation | user-owned; manual RPI mode selected by the user |
| Planning Readiness | Ready; the lifecycle, assets, prerequisites, and caveats are evidence-backed |
| Research depth and helpers | Wider, Deeper, and Contrarian waves completed; no subagent used |
| Blockers | None for summarization; live-environment asset discovery remains a facilitator preflight action |
| Output mode and planning support | analysis; supports a facilitator runbook or remediation plan, but no plan is required by the request |
| Continuation owner | User / manual RPI Agent |
| Required gates or confirmations | Research complete; Plan requires explicit user advancement |
| Next action | Use `/rpi-plan` only if a workshop facilitator runbook or preflight remediation plan is wanted |
| Primary evidence file | .copilot-tracking/research/2026-12-10/partner-workshop-assets-research.md |

## Research Record

### Method and Boundaries

| Field | Record |
|-------|--------|
| Research posture and provenance | balanced; repository workshop review with adjacent setup and packaging checks |
| Helper lane effort | auto; no helper was selected because direct repository review covered the bounded scope |
| Completion basis | All workshop phases, primary agents, prerequisites, optional paths, and current naming conflicts had direct repository evidence |
| Explicit limits or deadline | Repository evidence only; no external web lookup; no source or tracker mutation |
| Codebase and external scope | docs/getting-started/partner-workshop*.md, installation and package docs, HVE agent definitions, skills, and `.github/plugin.json`; no external sources |
| Initial candidate areas | Workshop docs, project-planning agents, RPI assets, design and governance agents, publishing coaches, installation and manifest metadata |
| Evidence root | .copilot-tracking/research/ |
| Constraints and excluded sources | Read-only; no production evidence, live environment, Marketplace account, or issue tracker |
| Prior knowledge | User supplied the setup guide and exact verification prompt; prior knowledge was not used to replace repository citations |

### Extensions and Participation

#### Extension Registry

| Kind | Candidate | Provenance and scoped contract | Selected or skipped reason |
|------|-----------|--------------------------------|----------------------------|
| Instruction | copilot-tracking instructions | Governs RPI evidence and state writes | Selected |
| Instruction | markdown and writing-style instructions | Governs the generated research artifact | Selected |
| Skill | rpi-research | Governs this read-only phase | Selected |
| Skill | rpi-plan | Governs later planning | Skipped until explicit user advancement |

#### Direction and Participation Log

| Checkpoint or change | Question, direction, or rationale | Answer or no-interaction reason | Result and revalidation effect |
|----------------------|-----------------------------------|---------------------------------|--------------------------------|
| Intake | Select RPI working mode | Work through each phase with me | Manual mode and user-owned decisions |
| Opening | Internal repository scope | User requested repository review and supplied one guide | Balanced posture; no external research |
| Synthesis | No additional material decision was needed to answer the request | Current evidence resolves all four questions | Research completed; live-environment checks remain downstream preflight |

### Research Cycle Log

#### Cycle 1

* Active posture, controls, and limits: balanced; internal repository scope;
  read-only; no external publication-policy lookup.

##### Wave 1: Wider

* Focus and questions: Inventory workshop lifecycle guides, artifacts, role
  paths, publishing, and implementation.
* Evidence: C1-C7 established the six-stage flow, artifact tree, role order,
  multi-team alternative, and post-workshop boundary.
* Reflection: The workshop is an integrated handoff workflow; RPI phases are
  not the only role agents.

##### Wave 2: Deeper

* Focus and questions: Verify named agents, agent responsibilities, package
  membership, current install identity, and required or optional prerequisites.
* Evidence: C8-C16 confirmed the current agent set, read-only planner boundary,
  current plugin/extension identity, and workshop setup requirements.
* Reflection: The primary role map is clear, but live discovery is a required
  gate because workshop naming and package metadata are not fully synchronized.

##### Wave 3: Contrarian

* Focus and questions: Challenge whether every agent, multi-team exercise,
  external integration, and publication step is mandatory.
* Evidence: The workshop overview, multi-team guide, and role guide classify the
  single-team path as the default and label exercises, Figma, backlog mutation,
  publication, and implementation as optional or later-stage.
* Reflection: The facilitator should reduce scope, not maximize agent use. Naming
  drift weakens the premise that setup prose alone is sufficient.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|-------------------|----------|-------------|-----------|--------------------|
| Shared artifact handoff is the core workflow | C1-C6 | Accepted | Repeated across all workshop guides | Leads the response and prerequisite checklist |
| Single-team is the default | C1, C3, C7 | Accepted | The overview and multi-team guide explicitly state the selection rule | Recommends default scope |
| Current package and workshop names conflict | C2, C8, C9, C16 | Accepted | Direct path and identity contradictions are present | Makes asset discovery a mandatory preflight |
| All named agents and integrations are required | C3, C5, C7 | Rejected | Guides label many agents, Figma, backlog writes, and publication work conditional | Separates core from optional prerequisites |
| Publication is part of the role exercise | C1, C5 | Rejected | Publication planning is a separate agenda step after solution integration | Prevents premature commercial or account work |

* Another complete three-wave cycle needed: No.
* Trigger or stop basis: Source redundancy and direct role, setup, packaging, and
  agent evidence cover every question; remaining uncertainty depends on the
  live participant environment rather than more repository research.
* Readiness or revalidation effect: Research is ready to stop or hand to
  facilitator-oriented planning.

### Evidence Log

* Helpers: None.

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|----|------------------|--------------------|-----------------------|------|------------|-------|
| C1 | Workshop agenda, outcomes, default roles, artifact tree, and publication boundary | docs/getting-started/partner-workshop.md headings Workshop Agenda, Outcomes, Audience and Roles, Participant Flow | not applicable | read | High | Canonical workshop overview |
| C2 | Codespaces or VS Code prerequisites, agent discovery, session context, evidence boundary, and draft interaction pattern | docs/getting-started/partner-workshop-setup.md headings Shared Prerequisites, Verify The Environment, Prepare The Workshop Workspace | not applicable | read | High | Also contains retired package names |
| C3 | SME, PM, Design, Technical, and Data Scientist role agents and outputs | docs/getting-started/partner-workshop-role-tracks.md headings HVE Agent Guide, Subject Matter Expert track, Design Track, Project Management track, Technical track, Data Scientist Track | not applicable | read | High | Main role-to-agent mapping |
| C4 | Solution integration, traceability, backlog review, and architecture checks | docs/getting-started/partner-workshop-solution.md headings Suggested solution flow, Traceability review, Project Manager, Engineer | not applicable | read | High | Human review and ownership gates |
| C5 | Publication coaches, plan-only boundaries, monetization, and external account gates | docs/getting-started/partner-workshop-publishing.md headings Marketplace FastTrack Coaching, Marketplace track, Microsoft 365 Copilot Agent track | not applicable | read | High | Microsoft volatile facts remain verify-current |
| C6 | Reviewed-artifact handoff, implementation readiness, explicit approval, RPI implement and review | docs/getting-started/partner-workshop-implementation.md headings From Workshop to Solution Implementation, Step 1A, Step 1B, Step 2, Step 3 | not applicable | read | High | Post-workshop engineering boundary |
| C7 | Single-team default and multi-team outcome, ownership, contract, and shared capability structure | docs/getting-started/partner-workshop-multi-team.md headings Run the role tracks, Direction and Ownership Team, Expected outcome | not applicable | read | High | Multi-team is conditional and selective |
| C8 | Current package identity, plugin preference, Copilot harness, one-route rule, and tracking `.gitignore` | docs/getting-started/install.md headings Use the Copilot Harness, Choose an Install Route, Use One Route at a Time, Check That It Works, Post-Installation | not applicable | read | High | Conflicts with retired HVE Core All references |
| C9 | Retired `hve-core-all` identity and replacements | docs/getting-started/package-migration.md headings Replace Retired Identities and Retired extension identities | not applicable | read | High | Establishes current installation identity |
| C10 | RPI Agent coordinates Research, Plan, Implement, Review, and Follow-up with resumable state | .github/agents/hve-core/rpi-agent.agent.md frontmatter and RPI Agent heading | not applicable | read | High | Lifecycle coordinator |
| C11 | BRD and PRD builders own structured requirements and human-gated quality workflows | .github/agents/project-planning/brd-builder.agent.md Core Mission; .github/agents/project-planning/prd-builder.agent.md Core Mission and Lifecycle Dispatch | not applicable | read | High | Requirements roles |
| C12 | UX, DT, accessibility, RAI, and data-science roles preserve evidence labels and human decisions | .github/agents/project-planning/ux-ui-designer.agent.md Non-negotiable output rules and Capability map; .github/agents/design-thinking/dt-coach.agent.md Core Philosophy; .github/agents/accessibility/accessibility-planner.agent.md Six-Phase Architecture; .github/agents/rai-planning/rai-planner.agent.md Six-phase journey; .github/agents/data-science-engineering/data-science-engineering-coach.agent.md Goal | not applicable | read | High | Design and governance agents |
| C13 | Architecture agent uses scoped framework review, ADRs, and a diagram skill | .github/agents/project-planning/system-architecture-reviewer.agent.md Core Principles and Required Steps; .github/skills/hve-core/architecture-diagrams/SKILL.md Goal and Constraints | not applicable | read | High | Current diagram route is a skill, not an agent |
| C14 | Backlog Manager is read-only and delegates mutation to a platform executor with preflight and approvals | .github/agents/project-planning/backlog-manager.agent.md Backlog Manager and Core Directives | not applicable | read | High | External issue mutation is not a default step |
| C15 | Marketplace and Agent Store coaches are plan-only, current-source-driven, and human-owned at external gates | .github/agents/ms-marketplace-coach.agent.md Coaching approach and Six-phase journey; .github/agents/copilot-agent-store-coach.agent.md Outcome and boundaries | not applicable | read | High | Planning, not publication execution |
| C16 | Manifest and checkout contain path drift for several distributable assets | .github/plugin.json agent, command, rule, and skill arrays compared with .github/agents and .github/skills inventory | not applicable | read and local path check | High | Current checkout-specific caveat |

#### Contradictions and Conflicts

* Workshop setup names `HVE Core All` (C2), while current install and migration
  guidance names `hve-core` or `ise-hve-essentials.hve-core` and marks
  `hve-core-all` retired (C8, C9). Resolution: use current identity guidance and
  verify actual agent discovery in the workshop host.
* Workshop role prose names `RPI-Plan` and `Arch Diagram Builder` (C3, C4), while
  current assets expose `rpi-plan` and `architecture-diagrams` as skills (C8,
  C13). Resolution: invoke the discovered skill name or have RPI Agent or System
  Architecture Reviewer route to it.
* The manifest names assets under data-science and marketplace paths that are
  absent from the checkout, while similarly named assets exist elsewhere (C16).
  Resolution: treat manifest validation and installed-package discovery as a
  facilitator blocker to be checked before exercises, not as proof that those
  agents will load.

### Artifact Self-Check

* [x] User-facing sections explain the result, scope, findings, alternatives, decisions, risks, readiness, and next action.
* [x] Every question is answered, and every material result distinguishes evidence from uncertainty.
* [x] Findings keep explanations, implications, evidence, confidence, and counter-evidence together.
* [x] Every codebase finding has a C# ID and workspace-relative location.
* [x] The executed cycle records Wider, Deeper, Contrarian, synthesis, and a stop decision.
* [x] Posture, candidates, participation, provenance, constraints, and helper use are recorded.
* [x] The analysis output preserves decision state without forcing an implementation recommendation.
* [x] Decision participation and open facilitator inputs are recorded.
* [x] Readiness, blockers, next action, and uncertainty are evidence-backed.
* Checked sections: Executive Summary through Artifact Self-Check
* Missing or limited sections: Live participant environment and Marketplace or
  Partner Center state were intentionally out of scope
