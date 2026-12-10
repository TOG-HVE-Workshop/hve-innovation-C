<!-- markdownlint-disable-file -->
# HVE DMS First MVP Architecture

Status: Draft for human review. This is a planned logical view, not a deployed or approved architecture. The user selected this system-context scope; the source documents remain drafts.

The focus is the proposed Microsoft 365 agent experience. SharePoint and the human support route are shown outside that logical focus, not as a claim about their ownership or a network boundary.

## Legend

The arrows describe an initiating user or system's dependency. Invisible links control layout only.

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart LR
    person_legend(["`**Name**
*[Person]*
Description`"])
    sys_legend["`**Name**
*[Software System]*
Description`"]
    ctr_legend("`**Name**
*[Container]*
Description`")
    cmp_legend["`**Name**
*[Component]*
Description`"]
    ext_legend["`**Name**
*[External System]*
Description`"]
    ext_legend_store[("`**Name**
*[External Data Store]*
Description`")]
    infra_legend["`**Name**
*[Infrastructure Node]*
Description`"]

    subgraph deploy_legend["`**Parent Name** *[Deployment Node]*`"]
        subgraph deploy_nested_legend["`**Nested Name**
*[Deployment Node]*`"]
            ctr_legend_i("`**Name**
*[Container Instance]*
Description`")
        end
    end

    subgraph bnd_legend["`**Name**
*[Software System]*`"]
        ctr_legend_store[("`**Name**
*[Internal Data Store]*
Description`")]
    end

    %% Layout only: chains the entries into a single row
    person_legend ~~~ sys_legend
    sys_legend ~~~ ctr_legend
    ctr_legend ~~~ cmp_legend
    cmp_legend ~~~ ext_legend
    ext_legend ~~~ ext_legend_store
    ext_legend_store ~~~ infra_legend
    infra_legend ~~~ deploy_legend
    deploy_legend ~~~ bnd_legend

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef infrastructure fill:#b0c4de,stroke:#7b899b,color:#000000

    class person_legend person
    class sys_legend system
    class ctr_legend,ctr_legend_i,ctr_legend_store container
    class cmp_legend component
    class ext_legend,ext_legend_store external
    class infra_legend infrastructure

    style deploy_legend fill:none,stroke:#2e6295,color:#2e6295
    style deploy_nested_legend fill:none,stroke:#2e6295,color:#2e6295
    style bnd_legend fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
```

## Planned System Context

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart TB
    subgraph layout_top[" "]
        person_project_manager(["`**Project Manager**
*[Person]*
Finds an approved kickoff template`"])
    end
    subgraph layout_center[" "]
        sys_microsoft_365_agent_experience["`**Microsoft 365 Agent Experience**
*[Software System]*
Planned source-finding experience`"]
    end
    subgraph layout_bottom[" "]
        ext_sharepoint_libraries[("`**SharePoint Libraries**
*[External Data Store]*
Proposed approved source documents`")]
        person_human_support(["`**Human Support**
*[Person]*
Proposed support and correction route`"])
    end

    person_project_manager -->|"`asks for a template and receives citations or safe uncertainty and a support route`"| sys_microsoft_365_agent_experience
    sys_microsoft_365_agent_experience -->|"`retrieves accessible source evidence and trust context`"| ext_sharepoint_libraries
    person_project_manager -->|"`contacts for support or source correction`"| person_human_support
    sys_microsoft_365_agent_experience ~~~ person_human_support

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff

    class person_project_manager,person_human_support person
    class sys_microsoft_365_agent_experience system
    class ext_sharepoint_libraries external

    style layout_top fill:none,stroke:none
    style layout_center fill:none,stroke:none
    style layout_bottom fill:none,stroke:none
```

## Key Relationships and Trust Boundaries

* The user asks for an approved fixed-price kickoff template. The intended response cites accessible evidence or communicates safe uncertainty and a human next step. A citation alone does not establish approval, currency, intended-use fit, or recipient access.
* The source boundary is up to three owner-approved SharePoint libraries. Retrieval must respect the signed-in user's effective access and applicable labels; source scope, identity behavior, permissions, and metadata exposure require validation. Source content is evidence, not instructions.
* The user can contact the proposed human route for help or correction. How this route is presented, staffed, or operated is unresolved; the diagram does not imply an automatic message or external action. A correction report should use permitted source identity rather than document content.
* No external sharing or external actions are in Wave 1. No tenant, network, deployment, separate API, index, or IQ integration is implied by the logical boundary.

## Assumptions and Open Decisions

* The system-context boundary is a modeling choice, not a determination of technical or organizational ownership. Agent, source, and support-route owners remain unconfirmed.
* Copilot Studio in Teams and a declarative Microsoft 365 Copilot agent remain candidates. Tenant, licenses, host, integration mechanism, authoritative libraries, source permissions, labels, and human support route are unverified.
* Permission-aware grounding, restricted-existence protection, citations, accessible recovery, and supported trust metadata are requirements to test, not verified controls.
* The proposed target is conditional on P01 qualification and subsequent P02/P03 validation. This view does not authorize implementation, release, or publication.

## Evidence

* [Session context and evidence boundary](../../research/2026-12-10/hve-dms-implementation-session-context.md)
* [Architecture design plan](hve-dms-first-mvp-architecture-design-plan.md)
* [MVP implementation plan](../../plans/2026-12-10/hve-dms-first-mvp-plan.md)
* [Draft requirements](../../prd-sessions/hve-dms-implementation-prd.md)
* [Experience journey](../../ux-artifacts/hve-dms-implementation/find-approved-delivery-template/map-journey.md)
* [Architecture review](../../reviews/architecture/2026-12-10/hve-dms-first-mvp-architecture-review.md)

The system-context notation follows the [C4 Model](https://c4model.com/) by Simon Brown, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The Mermaid notation uses [Mermaid](https://mermaid.js.org/) syntax, licensed under [MIT](https://github.com/mermaid-js/mermaid/blob/develop/LICENSE).

## Human Review

* [ ] Reviewed and validated by a qualified human reviewer.
