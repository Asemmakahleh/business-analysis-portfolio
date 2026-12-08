# Enterprise Digital Transformation
### Business Analysis & Systems Analysis Portfolio

**Asem Makahleh | Business & IT Analyst**  
Riyadh, Saudi Arabia · Open to international opportunities

[Executive brief](Executive-Summary.md) · [Business case](Business-Case.md) · [Requirements](BRD.md) · [Delivery roadmap](Implementation-Roadmap.md)

> **Case study status:** Documentation complete (15 documents). Independent simulation; implementation, stakeholder validation and test execution are not claimed.

## Executive overview

How can a professional services organization replace fragmented workflows with an integrated, governed operating model while demonstrating measurable business value?

This portfolio explores that question through an end-to-end business analysis case study, from investment justification and stakeholder analysis to requirements engineering, process redesign, solution specification, acceptance planning and benefits realization.

| Case profile | Assumed scale |
|---|---:|
| Employees / business units / offices | 250 / 6 / 4 |
| Active clients / annual projects | 180 / 120 |
| Monthly workflow transactions | 3,000 |
| Annual revenue | SAR 45 million |
| Annual operating expenditure | SAR 30 million |

## Business challenge and proposed response

| Current-state challenge | Proposed target-state capability |
|---|---|
| Fragmented client records | Governed client master and opportunity management |
| Manual approvals and delayed decisions | Rules-based approval workflows and exception handling |
| Limited resource visibility | Capacity planning and controlled resource allocation |
| Inconsistent time and project records | Integrated delivery tracking and approved time capture |
| Manual financial reconciliation | Monitored accounting integration and profitability reporting |
| Limited management visibility | Governed KPI dashboards and audit trails |

The recommended approach retains statutory accounting and payroll systems rather than replacing them. A modular web application, relational data store and monitored integration services are proposed. Autonomous AI decisions are outside the initial scope.

```mermaid
flowchart TD
    A[Client and opportunity management] --> B[Engagement approval]
    B --> C[Project activation]
    C --> D[Resource allocation and delivery]
    D --> E[Time capture and approval]
    E --> F[Financial reconciliation]
    F --> G[Executive reporting and benefits review]
    H[Existing accounting system] --> F
    I[Access controls and audit trails] -.-> B
    I -.-> E
    I -.-> G
```

## Target business outcomes

| Performance indicator | Assumed baseline | Proposed target |
|---|---:|---:|
| Approval cycle | 5 days | 3 days |
| Administrative effort | 1,000 h/month | 400 h/month |
| Data accuracy | 82% | ≥95% |
| Billable utilization | 65% | 75% |
| Reporting cycle | 5 days | 1 day |
| Targeted process cost index | 100 | 70 |
| Audit coverage | 60% | 100% |
| Client satisfaction | 78% | 90% |

The proposed model targets a **60% reduction in administrative effort**, a **40% shorter approval cycle** and an **80% shorter reporting cycle**. These are planning targets, not achieved results. See the [KPI Framework](KPI-Framework.md) for measurement definitions and ownership.

## Investment scenario

| Financial measure | Illustrative value |
|---|---:|
| Initial investment | SAR 950,000 |
| Annual operating costs | SAR 300,000 |
| Annual gross benefits at full realization | SAR 1,200,000 |
| Annual net operating benefits | SAR 900,000 |
| Three-year undiscounted ROI | **94.59%** |
| Simple payback at full realization | 12.67 months |

ROI = (SAR 3.6m gross benefits − SAR 1.85m total costs) / SAR 1.85m total costs. The steady-state scenario excludes implementation timing, adoption ramp-up, tax and discounting. Funding and benefits require validation. At 50% gross benefit realization, three-year ROI falls to −2.70%.

## Analysis approach and requirements assurance

```mermaid
flowchart LR
    A[Business objectives] --> B[Business requirements]
    B --> C[Functional requirements]
    C --> D[System requirements]
    C --> E[User stories]
    D --> F[Planned verification]
    E --> F
    F --> G[Acceptance evidence and sign-off]
```

| Deliverable coverage | Documented | Execution status |
|---|---:|---|
| Business requirements | 18 | Proposed |
| Functional requirements | 29 | Proposed |
| System requirements | 18 | Proposed |
| User stories | 29 | Proposed |
| Functional acceptance tests | 29 | Not run |
| Non-functional verification tests | 7 | Not run |

For a concrete example, **BR-03 → FR-06 → SR-03 → US-06 → UAT-06** traces engagement approval to a planned acceptance test that prevents activation of a pending or rejected engagement. See the [RTM](RTM.md) for the complete mapping.

## Portfolio navigation

The following reading order follows the analysis lifecycle rather than the repository's alphabetical file listing.

| Phase | Document | What it demonstrates |
|---|---|---|
| Executive review | [Executive Summary](Executive-Summary.md) | Decision brief, value and governance |
| Strategy | [Business Case](Business-Case.md) | Investment justification and business value |
| Discovery | [Stakeholder Analysis](Stakeholder-Analysis.md) | Engagement, ownership and RACI |
| Discovery | [Gap Analysis](Gap-Analysis.md) | Current-to-target gaps and prioritization |
| Process design | [Process Mapping](Process-Mapping.md) | AS-IS and TO-BE workflows |
| Requirements | [BRD](BRD.md) | Business objectives, scope and requirements |
| Requirements | [FRD](FRD.md) | Functional behavior and business rules |
| Solution design | [SRS](SRS.md) | Proposed architecture and system specifications |
| Agile delivery | [User Stories](User-Stories.md) | Backlog and acceptance criteria |
| Assurance | [RTM](RTM.md) | Requirements traceability |
| Assurance | [UAT](UAT.md) | Acceptance scenarios and release readiness |
| Governance | [Risk Register](Risk-Register.md) | Risk assessment, ownership and mitigation |
| Value realization | [KPI Framework](KPI-Framework.md) | Performance measurement and benefits tracking |
| Delivery planning | [Implementation Roadmap](Implementation-Roadmap.md) | Phased delivery, migration and transition |

## Proposed delivery roadmap

| Phase | Weeks |
|---|---|
| Mobilization and discovery | 1–3 |
| Solution and control design | 4–6 |
| Foundation and CRM | 7–10 |
| Delivery and finance | 11–15 |
| Verification and pilot | 16–20 |
| Rollout and stabilization | 21–24 |

Benefits reviews are proposed at 30, 90 and 180 days after go-live. Release is conditional on acceptance of all Must requirements, critical UAT success, security readiness, approved reconciliation, training and operational handover.

## Competencies demonstrated

- Business and systems analysis: scope definition, BRD, FRD, SRS and business rules.
- Consulting and transformation: gap assessment, process optimization, investment appraisal and delivery planning.
- Stakeholder management: RACI, engagement planning, decision governance and escalation.
- Agile requirements: user stories, acceptance criteria and MoSCoW prioritization.
- Quality and governance: traceability, UAT design, risk assessment and release gates.
- Performance analysis: KPI definitions, financial sensitivity and benefits realization.

## About the author

**Asem Makahleh** holds a bachelor's degree in Management Information Systems and has professional experience across business development and analysis. Based in Riyadh, Saudi Arabia, with an interest in business analysis, systems analysis, digital transformation and data-driven decision-making.

[GitHub profile](https://github.com/Asemmakahleh)

## Portfolio disclaimer

This independent simulated case study demonstrates analysis methods and proposed solution design. The organization, baselines, financial assumptions and targets are hypothetical. No actual client engagement, stakeholder interviews, production deployment, executed tests or realized benefits are claimed. No affiliation with any consulting firm is implied. Documentation is complete for this portfolio scope; real-world approval and implementation remain outside its scope.
