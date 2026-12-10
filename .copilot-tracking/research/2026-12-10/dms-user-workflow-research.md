<!-- markdownlint-disable-file -->
# Task Research: DMS Primary User Workflow

| Field              | Value                        |
|--------------------|------------------------------|
| Date               | 2026-12-10                   |
| Researcher / agent | RPI Agent using rpi-research |
| Output mode        | analysis                     |

## Executive Summary

* Bottom line: Research is partially complete. No primary-user workflow is
  evidenced in the approved session materials. The strongest result is a
  candidate workflow hypothesis plus a focused validation protocol, not an
  observed or reported user journey.
* Why this matters: Requirements, UX, permissions, acceptance criteria, and
  architecture depend on knowing which user is doing what, where they start,
  which repositories they touch, what failure looks like, and what completion
  means.
* Research status: Complete for the available approved evidence; blocked on
  primary stakeholder or synthetic workflow evidence.
* Confidence and uncertainty: High confidence that the approved evidence set
  does not establish a workflow. Low confidence in the candidate flow until a
  real or synthetic user scenario validates it.

## What You May Not Know

The product idea combines two distinct potential jobs: organizing files and
helping a user find and navigate content. Treating them as one automatically
could hide different users, triggers, permissions, governance rules, and success
measures. The first workshop slice should validate one recurring job rather
than an end-to-end “DMS platform” abstraction.

## Findings

### A primary user workflow is not yet evidenced

The session confirms the intended solution but does not identify a primary user,
trigger, current task, starting repository, sequence, workaround, successful
endpoint, or failure case. The lean canvas also leaves all user roles unknown.
No approved workshop-input files exist to fill those gaps.

This means a current-state journey would be invented if written now. The
research can only preserve the uncertainty and define how to obtain the evidence.

* Questions: Q9-Q12
* Evidence state: Evidence-backed finding
* Evidence: C17, C18, C20
* Confidence and limits: High for the evidence gap. The gap may be filled by
  material outside the repository, but no such source is currently approved for
  this workflow.

### A candidate workflow can be tested without being presented as fact

The following is a workshop hypothesis for validation, not an observed journey:

1. A knowledge worker starts with a business task that requires a document.
2. The worker expresses the information need in natural language.
3. The system searches only approved locations the worker is allowed to access.
4. The user reviews matching files, repository context, metadata, and citations.
5. The user selects a result and navigates to its authoritative Microsoft 365
   location.
6. If access, freshness, duplication, or ambiguity prevents confident selection,
   the system explains the limitation and routes the user to the appropriate
   content owner or approved escalation path.

This candidate is useful because it exposes the decisions a stakeholder
interview must resolve: identity, trigger, query type, repository boundary,
permissions, ranking, citations, navigation destination, uncertainty, and
recovery.

* Questions: Q9-Q12
* Evidence state: Unverified hypothesis
* Evidence: C17, C21
* Confidence and limits: Low. It is plausible from the stated product intent,
  but no source shows that this is how the client or a target user currently
  works.

### The first validated job should be narrow and outcome-led

The workshop guidance requires selecting one primary user and one core job
before journey mapping. The UX artifact contract further requires a supported
scenario and sequence; when those are unavailable, it stops with a partial
journey rather than manufacturing stages.

The smallest credible research target is therefore one recurring content-finding
task that:

* has an identifiable user role and trigger
* spans only confirmed Microsoft 365 repository types
* ends in an observable user decision or action
* includes at least one known failure or ambiguity case
* has a baseline for time, completion, or support effort

* Questions: Q9-Q12
* Evidence state: Evidence-backed finding
* Evidence: C20, C21
* Confidence and limits: High for the workshop and UX method. The specific job
  remains unresolved.

### Organization and retrieval may represent separate jobs

The intended solution includes organizing files first and agent-assisted search
and navigation afterward. This may involve:

* a content-owner job to classify, move, label, or standardize documents
* a knowledge-worker job to locate and interpret an existing document
* an administrator job to govern repositories, permissions, or exceptions

These are not necessarily the same person or journey. Conflating them could
produce an agent that searches content without solving the filing problem, or a
governance process that does not improve discovery.

* Questions: Q9-Q12
* Evidence state: Unresolved possibility
* Evidence: C17, C18
* Confidence and limits: Medium as a structural risk; the existence and priority
  of each role remain unverified.

## Recommendation and Alternatives

* Recommendation or decision state: Run a focused workflow evidence session with
  the SME and one representative user before requirements or journey mapping.
  Use the candidate flow as a prompt, not as a fact.
* Rationale: This is the smallest evidence step that can distinguish the primary
  user, recurring job, repository boundary, failure behavior, and success
  measure (C17-C21).
* What could change this result: One approved process record or stakeholder
  interview may establish a different primary job, sequence, or user.

| Option | Benefits | Costs and risks | Evidence | Disposition |
|--------|----------|-----------------|----------|-------------|
| Validate one recurring task with a representative user | Narrow scope; produces observable sequence and acceptance signals | Requires stakeholder participation | C20, C21 | Recommended |
| Synthesize a broad journey from the product idea | Fast-looking workshop output | Invents stages, pain, and user intent | C18, C21 | Rejected |
| Start with repository inventory only | Clarifies technical boundaries | Does not establish the user job or outcome | C18 | Deferred as supporting evidence |

## Scope and Questions

* Goal: Establish the evidence needed to select a primary DMS user workflow.
* Audience and use: SME, Product Manager, Design, and requirements roles.
* In scope: User, trigger, task sequence, repositories, decisions, failures,
  recovery, endpoint, and candidate measures.
* Out of scope: UI composition, technical design, implementation, publication,
  or validated accessibility and RAI claims.
* Decision and evidence criteria: Use only confirmed workshop evidence; label
  hypothetical flow and preserve unresolved facts as explicit research gaps.
* Requested output: A focused workflow finding and validation protocol.

| ID | Question | Source | Status |
|----|----------|--------|--------|
| Q9 | Who is the primary user and what event triggers the task? | Stakeholder or approved workflow evidence | Blocked by missing evidence |
| Q10 | What are the current steps, workarounds, and Microsoft 365 repository touchpoints? | Process evidence | Blocked by missing evidence |
| Q11 | What outcome defines successful completion, and how is it measured? | Product and SME evidence | Blocked by missing evidence |
| Q12 | Which access, missing-content, duplicate, stale-content, and navigation failures require recovery or escalation? | Workflow and governance evidence | Blocked by missing evidence |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact of answer |
|-------|---------------------------|--------|-------|---------------------------|----------|------------------|
| D6 | Candidate workflow scope | Proposed | User / SME | Select one recurring user task for direct validation | C20, C21 | Unlocks UX and requirements research |
| D7 | Organization versus retrieval priority | Unresolved | Product Manager and SME | Determine whether the first slice targets content owner, knowledge worker, or administrator work | C17, C18 | Changes the primary user, sequence, and success measure |

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|----------|------|----------------------------------|--------|------------------------------------|-------|
| H | Evidence gap | The primary role and task trigger are unknown | No evidence-backed journey or requirements can start | Interview one representative user or supply a synthetic scenario | User / SME |
| H | Scope risk | Organization, retrieval, and administration may be conflated | The workshop could produce a generic, unactionable workflow | Select one core job and explicitly defer the others | Product Manager |
| H | Access risk | Repository permissions and content-owner escalation are unknown | Search/navigation behavior cannot be safely specified | Provide an approved permission and denial scenario | Governance owner |
| M | Measurement gap | No baseline or success endpoint is known | Value cannot be tested | Record current task duration, success rate, or support burden | SME and Product Manager |

### Evidence Collection Guide

Ask a representative user to walk through one recent, non-sensitive example:

1. What task were you trying to complete?
2. What event or question triggered it?
3. Where did you start, and which Microsoft 365 locations did you use?
4. How did you decide which file, version, site, library, or team location was
   relevant?
5. What did you do when the content was missing, duplicated, stale, inaccessible,
   or uncertain?
6. How did the task end, and how did you know it was complete?
7. What workaround or human escalation did you use?
8. How long did this take, and what evidence could measure a better outcome?

Also ask a content owner or administrator:

1. Who can see, move, classify, rename, or delete this content?
2. Which repository or metadata source is authoritative?
3. What retention, labeling, access, audit, and owner-notification rules apply?

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Research disposition | executed |
| Decision participation | user-owned |
| Planning Readiness | Not ready; a primary user, recurring task, and success endpoint remain unresolved |
| Research depth and helpers | One complete Wider, Deeper, and Contrarian cycle; no helper use |
| Blockers | Approved stakeholder, workflow, repository, and failure-case evidence is absent |
| Output mode and planning support | analysis; no planning handoff until the primary workflow is evidenced |
| Continuation owner | User / manual RPI Agent |
| Required gates or confirmations | Obtain one approved user-workflow example and confirm the primary job |
| Next action | Supply a synthetic or approved workflow example and rerun `/rpi-research` for this task |
| Primary evidence file | .copilot-tracking/research/2026-12-10/dms-user-workflow-research.md |

## Research Record

### Method and Boundaries

| Field | Record |
|-------|--------|
| Research posture and provenance | focused; user explicitly selected user-workflow research |
| Helper lane effort | auto; no helper selected because the approved evidence set was bounded |
| Completion basis | Primary role, trigger, sequence, repository touchpoints, completion, failures, and measurement were checked |
| Explicit limits or deadline | Approved internal evidence only; no external research, requirements, architecture, or implementation |
| Codebase and external scope | Session context, lean canvas, DMS research, UX journey contract, and workshop role guide; no external scope |
| Initial candidate areas | DMS tracking artifacts and UX/workshop workflow guidance |
| Evidence root | .copilot-tracking/research/ |
| Constraints and excluded sources | No production evidence; no invented observed or reported workflow |
| Prior knowledge | The lean canvas is context for gaps, not evidence of user behavior |

### Extensions and Participation

#### Extension Registry

| Kind | Candidate | Provenance and scoped contract | Selected or skipped reason |
|------|-----------|--------------------------------|----------------------------|
| Instruction | copilot-tracking instructions | Governs research artifacts | Selected |
| Skill | rpi-research | Explicitly invoked | Selected |
| Skill | ux-artifacts | Governs evidence labels and journey stop rules | Selected as research guidance only; no UX artifact created |
| Skill | ux-coaching | Could facilitate primary-user discovery | Skipped because this request is a research pass |

#### Direction and Participation Log

| Checkpoint | Question, direction, or rationale | Answer or no-interaction reason | Result |
|------------|-----------------------------------|---------------------------------|--------|
| Intake | Research target | User selected primary user workflow; no additional evidence supplied | Focused posture |
| Synthesis | Select a primary user | Evidence is absent | Recorded as blocker rather than guessed |

### Research Cycle Log

#### Cycle 1

* Active posture, controls, and limits: focused; only the user-workflow slice;
  no external research or unsupported observed claims.

##### Wave 1: Wider

* Focus and questions: Search the approved DMS artifacts for roles, triggers,
  workflows, repositories, workarounds, pain, failures, and outcomes.
* Evidence: The session and canvas contain the product intent and unknowns only;
  no approved workflow files exist (C17, C18).
* Reflection: No role or stage can be treated as observed or reported.

##### Wave 2: Deeper

* Focus and questions: Determine the minimum fields required for a supported
  workflow and test repository guidance on journey construction.
* Evidence: The workshop requires one primary user and core job before journey
  mapping. The UX contract requires at least one supported scenario and stage,
  and forbids manufacturing sequence (C20, C21).
* Reflection: A candidate hypothesis and interview guide can be produced, but a
  journey or requirement flow would overstate evidence.

##### Wave 3: Contrarian

* Focus and questions: Challenge whether the user workflow should combine
  organization, retrieval, and administration, and whether any plausible flow
  should be adopted provisionally.
* Evidence: The intent names organization followed by agent-assisted search,
  but no source shows the same user owns both jobs (C17, C18). The UX contract
  does not permit an assumed sequence to become journey evidence (C21).
* Reflection: Keep the three potential jobs distinct and require selection of
  one recurring task before proceeding.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|-------------------|----------|-------------|-----------|--------------------|
| A current workflow can be selected from the product idea | C17, C18, C21 | Rejected | No stakeholder or workflow evidence exists | Blocks journey and requirements claims |
| A candidate flow can guide evidence collection | C17, C21 | Accepted | It is explicitly labelled as a hypothesis | Provides a safe validation protocol |
| One primary job is needed before design | C20, C21 | Accepted | Workshop and UX contracts require a supported scenario and sequence | Defines the re-entry criterion |
| Organization and retrieval may have different users | C17, C18 | Deferred | Plausible but unverified | Product Manager and SME must prioritize |

* Another complete three-wave cycle needed: No, until new approved evidence exists.
* Trigger or stop basis: Internal evidence sources are saturated; another cycle
  would repeat the same absence unless the user supplies a workflow example or
  stakeholder evidence.
* Readiness or revalidation effect: Research is complete but not ready for
  planning. Re-enter when evidence for Q9-Q12 arrives.

### Evidence Log

* Helpers: None.

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|----|------------------|--------------------|-----------------------|------|------------|-------|
| C17 | Session confirms only a DMS intent followed by a search/navigation agent | `.copilot-tracking/research/2026-12-10/hve-dms-implementation-session-context.md` Session Identity | not applicable | read | High | No primary user or workflow |
| C18 | Lean canvas leaves users, minimum workflow, success measures, and repository scope unknown | `.copilot-tracking/research/workshop-input/leancanvas.md` Canvas and Consolidated Unknowns | not applicable | read | High | No approved workshop inputs existed |
| C20 | Workshop design requires one primary user, one core job, a current journey, and pain points | `docs/getting-started/partner-workshop-role-tracks.md` Design Track | not applicable | read | High | Defines the intended discovery sequence |
| C21 | A journey requires supported context and stages; a source without sequence produces a partial artifact rather than invented steps | `.github/skills/design-thinking/ux-artifacts/references/map-journey.md` Contract and Stop conditions | not applicable | read | High | Applied as evidence-handling guidance, not invoked as UX authoring |

#### Contradictions and Conflicts

* The product intent describes an end-to-end DMS and agent, but the workshop
  method requires one primary user and one core job (C17, C20). Resolution:
  separate the candidate content-owner, knowledge-worker, and administrator
  jobs until evidence selects one.

### Artifact Self-Check

* [x] User-facing sections explain the result, findings, alternatives, decisions, risks, readiness, and next action.
* [x] Every question is answered with evidence or its smallest missing source.
* [x] Candidate workflow behavior is labelled as a hypothesis, not observed behavior.
* [x] Every codebase finding has a C# ID and workspace-relative location.
* [x] One complete Wider, Deeper, Contrarian cycle is recorded with synthesis.
* [x] Method, posture, extensions, participation, boundaries, and helper use are recorded.
* [x] Analysis mode does not force an implementation decision.
* [x] Readiness and blockers are evidence-backed.
* Checked sections: All sections
* Missing or limited sections: Client or stakeholder workflow evidence
