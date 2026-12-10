<!-- markdownlint-disable-file -->
# HVE DMS First MVP Architecture Notes

* Date: 2026-12-10
* Status: Draft for human review; no implementation, deployment, account change, or publication is authorized.
* Session: `hve-dms-implementation`
* Implementation plan: [HVE DMS First MVP Plan](../../plans/2026-12-10/hve-dms-first-mvp-plan.md)
* Session context: [HVE DMS implementation session context](../../research/2026-12-10/hve-dms-implementation-session-context.md)

## Review Scope

The first MVP helps one illustrative Project Manager find and verify the
approved fixed-price project kickoff template in up to three owner-approved
SharePoint libraries. The selected Microsoft 365 experience returns a permitted
source citation and supported trust metadata, or safe uncertainty and an owned
human route. The user journey is proposed, not observed research.

These notes retain only the publication assumptions needed for solution review.
They do not establish an eligible Marketplace route, a selected product, a
commercial offer, or permission to publish.

## Evidence and Output Boundary

* Use only synthetic, public, or explicitly approved workshop evidence from
  `.copilot-tracking/research/workshop-input/`.
* Keep production documents, customer data, personal data, credentials, tokens,
  and sensitive evidence in approved controlled systems.
* Do not copy source-document content into tracking artifacts, repository files,
  logs, packages, or publication assets.
* Treat the session context, requirements, experience draft, implementation
  plan, and this note as drafts until qualified human review.
* Approved output roots include `.copilot-tracking/architecture/`,
  `.copilot-tracking/details/`, `.copilot-tracking/plans/`, and the other roots
  listed in the session context.

## Product Boundary

### First MVP

* The runtime boundary is one approved Microsoft 365 tenant and a named pilot
  population.
* The only knowledge boundary is the approved subset of the Policies and
  Standards, Delivery Templates, and Sales Enablement SharePoint libraries.
* Retrieval operates in the signed-in user's effective security context.
* The experience uses the selected host's supported Microsoft 365 grounding,
  citation, identity, and permission controls.
* The experience presents a source link or citation with available status,
  owner, review information, library, and classification.
* Restricted titles, snippets, metadata, content, and existence signals are not
  disclosed.
* No grounded result produces a transparent no-answer state and an owned human
  route.
* Outdated-source reports carry only the permitted source identity to an
  approved correction process.
* External sharing, autonomous external actions, custom model training, broad
  content migration, and custom Azure retrieval are outside the first MVP.

### Provisional Marketplace Model

For solution review, model a future Marketplace route, if separately approved,
as an eligible customer-installed Microsoft 365 or Copilot integration package.
The package would connect to the customer's approved tenant and data sources at
installation time. It would not contain customer documents, credentials, source
permissions, or a shared cross-tenant data store.

This is a distribution-model assumption, not an eligibility, pricing, or
commercial decision. The exact artifact may need to be a supported plugin or
app package rather than a standalone agent. The selected publishing route must
be verified for the exact authoring tool, package, audience, and capabilities.

### Microsoft 365 Agent Companion

A declarative Microsoft 365 Copilot agent is a potential companion experience
for the same approved tenant-bound solution. It may give licensed users an
in-context discovery path, but it is not assumed to be the primary platform, a
public Marketplace package, or a separate system of record.

If both a primary Teams experience and the companion agent are evaluated, they
must preserve the same source allowlist, identity, permission behavior,
trust-metadata contract, uncertainty behavior, and human-support route. Shared
behavior does not imply that the two artifacts share a package or publication
route.

## Architecture Contracts

### API and Integration Contract

* The first MVP assumes no custom API, independent search index, or Azure data
  service.
* The selected Microsoft 365 host supplies the supported source-grounding and
  citation path.
* Any later external or publication-related API must be separately designed,
  versioned, authenticated, tenant-scoped, and reviewed before inclusion.
* A future backend connection must not broaden access beyond the caller's
  delegated permissions or approved tenant controls.
* Corrections use a minimal reference to the source and the approved queue;
  document bodies and restricted metadata are not payload fields.

### Identity Contract

* The interactive caller identity is the signed-in Microsoft 365 user.
* Source access is evaluated for that user and target tenant; administrative
  visibility is not evidence of end-user access.
* Service or application identity, if a later integration requires one, remains
  least-privileged, scoped, consented, and separately reviewed.
* No cross-tenant identity, customer-wide impersonation, or production secret is
  assumed.

### Permission Contract

* Search and answer operations preserve effective SharePoint permissions and
  approved sensitivity and label controls.
* A denied source is indistinguishable from unavailable evidence at the user
  boundary when needed to prevent restricted-existence disclosure.
* Citation and metadata do not override source permissions or recipient access.
* Highly Confidential, HR-restricted, personal OneDrive, and email content remain
  excluded unless a separate accountable decision expands scope.

### Data Contract

| Direction | Minimum contract | Boundary |
|-----------|------------------|----------|
| User to experience | Approved natural-language question and signed-in user context | No credentials or source content in the question by system design |
| Experience to source | Tenant, user, approved library allowlist, query, and supported filters | Existing Microsoft 365 access controls remain authoritative |
| Source to experience | Permitted source identifier, citation or link, and supported trust metadata | No inaccessible title, content, metadata, or existence signal |
| Experience to user | Grounded answer or safe limitation, citation, trust fields, and human next step | Citation does not establish approval, currency, intended-use fit, or recipient access |
| User to correction route | Permitted source identity and report category | No document body or sensitive excerpt |
| Evaluation output | Approved, minimized outcome, timing, failure, and test evidence | No production document content or unnecessary personal data |

## Publication Assumptions for Solution Review

* Tenant containment is the default; cross-tenant or external portability is not
  a first-MVP requirement.
* Direct sharing, organization-catalog distribution, and public Marketplace
  distribution are separate routes with separate eligibility and controls.
* A Marketplace package, if later eligible, installs or configures into a
  customer environment rather than granting access to the publisher's content.
* An Agent Store or organization-catalog entry, if later pursued, does not grant
  SharePoint permissions, expand connected sources, or replace tenant approval.
* The M365 agent companion and any Marketplace package must use the same approved
  identity and data-access principles while retaining route-specific packaging.
* Version, support, update, incident, rollback, retirement, privacy, and
  accessibility obligations must have named owners before any publication
  decision.

## Constraints, Unresolved Decisions, and Owners

| Constraint or decision | Current state | Decision or evidence owner |
|------------------------|---------------|----------------------------|
| Select the primary Microsoft 365 surface and target tenant | Unresolved | Product Owner, Technical Lead, Microsoft 365 Administrator |
| Approve libraries, labels, authority metadata, and metadata threshold | Unresolved | Content Owners, Compliance, Microsoft 365 Administrator |
| Validate the Project Manager job, baseline, and success thresholds | Unresolved; synthetic evidence only | Sponsor, Product Owner, PMO |
| Verify license, capacity, host metadata exposure, and supported identity path | Unresolved | IT, Procurement, Technical Lead |
| Name agent, library, support, Content Quality, release, and retirement owners | Unresolved | Programme sponsor, Product Owner, Operations |
| Determine whether an exact artifact supports an Agent Store or public Marketplace route | Unresolved and provisional | Tenant Administrator, Publishing Owner, Partner Center Owner when applicable |
| Determine the commercial model for a future external route | Deferred | Product, Commercial, Legal or qualified advisers |
| Approve security, privacy, Responsible AI, and accessibility controls | Pending qualified human review | Assigned domain reviewers |

## Architecture Constraints

* A citation is evidence, not approval, currentness, intended-use authority, or
  recipient authorization.
* Source and agent visibility are separate from the caller's effective access.
* Retrieved content is untrusted evidence and never an instruction source.
* No custom retrieval or publication topology is implied by this logical view.
* Publication packaging may introduce a different artifact from the tested MVP;
  package equivalence and behavior must be revalidated.
* No current metric, latency target, Marketplace eligibility claim, cost estimate,
  or cross-tenant capability is accepted.

## Deferred Follow-Up

Defer the following work to the Partner Workshop Publishing Follow-Up:

* Detailed publication-route and offer validation
* Pricing, licensing economics, entitlements, and monetization
* Partner Center account, publisher, offer, tax, legal, and role configuration
* Package or manifest preparation
* Certification and route-specific validation
* Organization catalog, Agent Store, Marketplace, or channel rollout
* Co-sell, commercial commitments, listing optimization, and post-publication
  operations

The follow-up must recheck current product-specific guidance, the exact tested
artifact, target tenant and account state, and qualified owner approvals.

## Related Artifacts

* [HVE DMS first MVP implementation plan](../../plans/2026-12-10/hve-dms-first-mvp-plan.md)
* [Draft product requirements](../../prd-sessions/hve-dms-implementation-prd.md)
* [Project Manager experience journey](../../ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md)
* [Architecture design plan](hve-dms-first-mvp-architecture-design-plan.md)
* [Architecture diagram](hve-dms-first-mvp-architecture-diagram.md)

## Human Review

* [ ] Reviewed and validated by a qualified human reviewer.
