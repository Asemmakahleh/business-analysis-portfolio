# Business Requirements Document (BRD)
## Enterprise Digital Transformation & Business Process Optimization

| Document control | Value |
|---|---|
| ID | BA-BRD-002 |
| Prepared for portfolio of | Asem Makahleh |
| Version | 1.0 |
| Status | Draft for simulated stakeholder validation |
| Related document | [Business Case](Business-Case.md) |
| Industry | Professional Services & Consulting |

> Independent simulated case study. Not commissioned, endorsed or validated by Deloitte or any other consulting firm. All baselines, targets and stakeholder roles are hypothetical. No actual interviews or acceptance tests have been conducted.

## 1. Executive summary

A hypothetical consulting organization with 250 employees, six business units, four offices, 180 active clients and 120 annual projects requires an integrated operating model. Annual revenue is assumed to be SAR 45 million and operating expenditure SAR 30 million. Approximately 3,000 workflow transactions occur monthly.

The initiative will connect client management, project delivery, resource planning, financial reporting and approvals while retaining statutory accounting and payroll systems. The intended outcome is reliable operational information and measurable efficiency improvements without compromising client confidentiality or governance.

## 2. Business objectives and success measures

| Objective | Baseline | Target | Accountable owner | Measurement |
|---|---:|---:|---|---|
| BO-01 Approval cycle | 5 days | 3 days | COO | Mean elapsed business days from submission to final decision |
| BO-02 Administrative effort | 1,000 h/month | 400 h/month | COO | Monthly time study for defined administrative activities |
| BO-03 Data accuracy | 82% | >=95% | Data owner | Correct sampled records / sampled records |
| BO-04 Billable utilization | 65% | 75% | Resource director | Billable hours / available working hours |
| BO-05 Reporting cycle | 5 days | 1 day | CFO | Business days from period close to approved report |
| BO-06 Targeted process cost | Index 100 | 70 | CFO | Comparable process cost / baseline cost x 100 |
| BO-07 Audit coverage | 60% | 100% | Compliance lead | Critical decisions with complete audit evidence / all critical decisions |
| BO-08 Client satisfaction | 78% | 90% | Client services director | Positive responses / valid survey responses |

Targets require baseline validation and agreed measurement definitions before implementation. Review benefits at 30, 90 and 180 days after go-live.

## 3. Scope and boundaries

**In scope:** CRM and opportunities, project lifecycle, resource allocation, approval workflows, financial reporting integration, executive dashboards, access management, audit logging, data migration, training and UAT.

**Out of scope:** statutory accounting replacement, payroll processing, full infrastructure replacement, autonomous AI decisions, external client mobile applications and international regulatory certification.

**Dependencies:** approved funding, access to source systems, named data owners, integration feasibility, stakeholder availability and jurisdiction-specific legal review.

## 4. Stakeholder and elicitation plan

| Stakeholder | Interest | Proposed elicitation method | Expected evidence |
|---|---|---|---|
| Executive sponsor | Value and strategic alignment | Executive workshop | Approved objectives and scope |
| COO / process owners | Efficiency and standardization | Process walkthrough | Validated AS-IS and TO-BE maps |
| CFO / finance | Financial accuracy and benefits | Reconciliation workshop | Source mapping and KPI definitions |
| Sales / client services | Client records and pipeline | Interviews and observation | CRM fields and lifecycle rules |
| Project / resource managers | Delivery and capacity | Scenario workshop | Allocation and project rules |
| CIO / security | Integration and access | Technical workshop | Interface and security constraints |
| Compliance / privacy | Confidentiality and controls | Control review | Control and retention requirements |
| End users | Usability and adoption | Prototype review | Feedback and UAT scenarios |

These are planned activities, not completed interviews. Conflicts are recorded in a decision log and escalated to the sponsor where process owners cannot agree.

## 5. Target operating model

```mermaid
flowchart LR
    A[Client and opportunity] --> B[Engagement approval]
    B --> C[Project initiation]
    C --> D[Resource allocation]
    D --> E[Delivery and time capture]
    E --> F[Finance reconciliation]
    F --> G[Executive reporting]
    B --> H[Audit evidence]
    C --> H
    F --> H
```

The model uses shared identifiers and accountable data owners. Financial transactions remain authoritative in the accounting system. The proposed platform consumes approved financial information for management reporting.

## 6. Business requirements catalogue

MoSCoW: M = Must, S = Should, C = Could. All requirements are proposed. Acceptance criteria describe business outcomes; detailed functional behavior will be specified in the FRD.

| ID | Business requirement | Priority | Owner | Objective | Acceptance measure |
|---|---|---|---|---|---|
| BR-01 | Maintain a governed client master with unique identifiers and duplicate review | M | Client services | BO-03 | Duplicate test records are flagged before activation |
| BR-02 | Track opportunities from qualification to closure with accountable owners | M | Sales director | BO-03, BO-08 | Every sampled active opportunity has owner, stage and client |
| BR-03 | Standardize engagement approval before project activation | M | COO | BO-01, BO-07 | Unapproved engagement cannot activate a project |
| BR-04 | Manage project milestones, ownership and delivery status centrally | M | PMO | BO-02, BO-05 | Sample project status is available without spreadsheet consolidation |
| BR-05 | Provide capacity and allocation visibility across offices | M | Resource director | BO-04 | Allocation conflicts are flagged against available capacity |
| BR-06 | Capture and approve project time consistently | M | Resource director | BO-04, BO-07 | Approved time can be traced to employee and project |
| BR-07 | Integrate approved financial actuals with project identifiers | M | CFO | BO-03, BO-05 | Test totals reconcile with source ledger at agreed precision |
| BR-08 | Provide project profitability and variance reporting | M | CFO | BO-05, BO-06 | Report matches approved revenue and cost inputs |
| BR-09 | Route approvals using configurable authority rules | M | COO | BO-01, BO-07 | Test requests reach correct approver; unauthorized decisions fail |
| BR-10 | Track overdue approvals and notify responsible owners | S | COO | BO-01 | Overdue test item is visible and notification recorded |
| BR-11 | Provide governed executive KPI dashboards | M | Executive sponsor | BO-05, BO-06 | Dashboard values reconcile with approved KPI definitions |
| BR-12 | Restrict information by role and authorized engagement scope | M | CIO | BO-07 | Cross-engagement unauthorized access is denied |
| BR-13 | Maintain attributable audit evidence for critical actions | M | Compliance | BO-07 | All critical test actions record actor, time, object and outcome |
| BR-14 | Establish data quality ownership and exception handling | M | Data owner | BO-03 | Invalid records enter an assigned remediation queue |
| BR-15 | Migrate approved legacy records with reconciliation | M | CIO | BO-03 | Migration counts and financial totals reconcile; exceptions signed off |
| BR-16 | Collect structured client feedback | S | Client services | BO-08 | Survey results link to authorized engagement records |
| BR-17 | Support user training and operational handover | M | COO | BO-02, BO-06 | Named support owners and training completion evidence exist |
| BR-18 | Evaluate AI-assisted summarization with human review | C | CIO | BO-02 | Separate privacy and feasibility assessment completed before activation |

## 7. Business rules

| Rule | Definition | Related requirement |
|---|---|---|
| RULE-01 | Client identifiers are unique; potential duplicates require authorized review. | BR-01 |
| RULE-02 | Project activation requires approved engagement and assigned project owner. | BR-03 |
| RULE-03 | Requesters cannot approve their own critical requests. Delegation must be recorded. | BR-09, BR-13 |
| RULE-04 | Allocations exceeding available capacity require documented resolution or authorized exception. | BR-05 |
| RULE-05 | Financial reporting uses approved source records; adjustments require finance authorization. | BR-07, BR-08 |
| RULE-06 | Access is denied by default and restricted to authorized business and engagement scope. | BR-12 |
| RULE-07 | Critical audit records cannot be altered by ordinary business users. | BR-13 |
| RULE-08 | Client information must not be sent to external AI services without approved controls. | BR-18 |

Approval limits, delegation periods and retention schedules are unresolved policy parameters; they must not be hard-coded before validation.

## 8. Information and reporting requirements

| Information domain | Proposed authoritative source | Data owner |
|---|---|---|
| Client and opportunity | Governed CRM | Client services |
| Engagement and project | Project management module | PMO |
| Employee capacity | Approved HR source | Resource management |
| Time records | Approved time capture | Resource management |
| Revenue and costs | Existing accounting system | Finance |
| Approval and audit events | Workflow and audit services | Compliance |

Shared identifiers: ClientID, EngagementID, ProjectID, EmployeeID, ApprovalID and AccountingReference. Define data lineage, validation rules, classification, retention and reconciliation before migration.

## 9. Non-functional business expectations

| ID | Expectation | Proposed validation |
|---|---|---|
| NFR-01 | 99.5% monthly availability, excluding agreed maintenance | Monitoring report and service definition |
| NFR-02 | 95th percentile response <=3 seconds for agreed common transactions | Load test at 100 concurrent users, subject to validation |
| NFR-03 | Protect confidential data in transit and at rest | Security design and configuration review |
| NFR-04 | Recovery time <=8 hours; recovery point <=24 hours | Documented recovery exercise |
| NFR-05 | Support accessible desktop workflows and responsive interfaces | Usability and accessibility review |
| NFR-06 | Support applicable privacy and cybersecurity obligations, including Saudi PDPL where relevant | Legal and security assessment before release |
| NFR-07 | Provide monitored integrations with retry and exception handling | Simulated interface failure and recovery |

Service targets are design proposals, not measured system performance or compliance certifications.

## 10. Constraints and financial alignment

The business case assumes initial investment of SAR 950,000, annual operating costs of SAR 300,000 and annual gross benefits of SAR 1,200,000. The three-year undiscounted ROI is 94.59% under full-benefit assumptions. No funding is approved in this simulation. Finance must validate benefit attribution, adoption ramp-up and cost estimates before investment approval.

## 11. Open decisions and assumptions

| ID | Decision required | Owner | Required before |
|---|---|---|---|
| DEC-01 | Validate baselines and KPI calculation rules | CFO / COO | Requirements baseline |
| DEC-02 | Confirm approval authority and delegation matrix | COO | Functional design |
| DEC-03 | Confirm integration access and source schemas | CIO | Integration design |
| DEC-04 | Approve confidentiality, retention and hosting controls | Compliance / CIO | Solution approval |
| DEC-05 | Confirm capacity calculation and exception policy | Resource director | Functional design |
| DEC-06 | Confirm pilot office and rollout sequence | Sponsor | Delivery planning |

## 12. Change control and acceptance

1. Record proposed changes with identifier, rationale and requesting stakeholder.
2. Assess scope, cost, schedule, risk, requirements and test impacts.
3. Obtain approval from the accountable owner and sponsor for material changes.
4. Update the BRD, FRD, traceability matrix and test baseline together.
5. Communicate the approved version to affected stakeholders.

Release gates: all Must requirements accepted; critical UAT scenarios passed; no unresolved critical security defects; financial reconciliation approved; training and support handover complete. Exceptions require documented approval and cannot override legal or critical security obligations.

## 13. Approval register

| Role | Approval status |
|---|---|
| Executive sponsor | Pending simulated validation |
| COO | Pending simulated validation |
| CFO | Pending simulated validation |
| CIO | Pending simulated validation |
| Compliance lead | Pending simulated validation |

## 14. Next deliverable

The Functional Requirements Document will translate BR-01 through BR-18 into testable system behavior, data validation, permissions and exception handling. Requirement identifiers will be retained in the traceability matrix and UAT catalogue.

---
Independent portfolio exercise. Review, adapt and be prepared to explain the assumptions and design choices before presenting this work in an interview.
