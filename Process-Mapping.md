# Process Mapping
## Enterprise Digital Transformation & Business Process Optimization

| Document control | Value |
|---|---|
| Reference | BA-PM-008 |
| Portfolio owner | Asem Makahleh |
| Version | 1.0 |
| Status | Proposed process baseline |
| Related documents | [BRD](BRD.md), [FRD](FRD.md), [SRS](SRS.md), [Gap Analysis](Gap-Analysis.md), [Stakeholder Analysis](Stakeholder-Analysis.md) |

> Independent simulated consulting case study. Current-state maps are hypotheses, future-state maps are proposed designs, and performance targets are not achieved results. No affiliation with Deloitte or other consulting firms is implied.

## 1. Process scope and notation

The hypothetical organization operates across four offices and six business units, with 250 employees, 180 active clients and 120 annual projects. The transformation connects CRM, engagement approval, project delivery, resource planning, time capture and management reporting. Existing accounting and payroll systems remain authoritative.

Mermaid flowcharts represent activity sequences and decision gates; they are not formal BPMN 2.0 models. Each process has a named owner, defined boundaries and exception handling. Cross-cutting access and audit controls apply to all proposed workflows.

## 2. Enterprise value stream

```mermaid
flowchart LR
 A[Client and opportunity] --> B[Engagement approval]
 B --> C[Project activation]
 C --> D[Resource allocation]
 D --> E[Delivery and time capture]
 E --> F[Financial reconciliation]
 F --> G[Executive reporting]
 E --> H[Client feedback]
 H --> G
```

## 3. Client onboarding and opportunity management

**Owner:** Client services / Sales director. **Trigger:** New client or opportunity. **Output:** Validated client and owned opportunity. **Traceability:** G-01, G-02; BR-01, BR-02; FR-01–FR-04.

### AS-IS hypothesis

```mermaid
flowchart TD
 A[Receive client details] --> B[Search local spreadsheets]
 B --> C[Create or reuse local record]
 C --> D[Record opportunity manually]
 D --> E[Email updates to manager]
 E --> F[Consolidate pipeline]
```

### TO-BE proposal

```mermaid
flowchart TD
 A[Enter client details] --> B{Mandatory fields valid?}
 B -- No --> A
 B -- Yes --> C{Potential duplicate?}
 C -- Yes --> D[Authorized duplicate review]
 D --> E{Resolved?}
 E -- No --> F[Keep pending]
 F --> D
 E -- Yes --> G[Use approved client record]
 C -- No --> G
 G --> H[Assign opportunity owner and stage]
 H --> I[Track stage and closure history]
```

Control: do not activate unresolved duplicate candidates. Closed-lost opportunities require a reason. Measure data accuracy against BO-03 (82% to at least 95%).

## 4. Engagement approval and project activation

**Owner:** COO / PMO. **Trigger:** Qualified engagement. **Output:** Approved engagement and activated project, or documented rejection. **Traceability:** G-03, G-08; BR-03, BR-09, BR-10, BR-13; FR-05, FR-06, FR-17–FR-19, FR-24.

### AS-IS hypothesis

```mermaid
flowchart TD
 A[Prepare engagement request] --> B[Email approver]
 B --> C[Manual follow-up]
 C --> D{Decision received?}
 D -- No --> C
 D -- Yes --> E[Record decision locally]
 E --> F[Notify project team]
 F --> G[Create project manually]
```

### TO-BE proposal

```mermaid
flowchart TD
 A[Prepare engagement] --> B{Submission valid?}
 B -- No --> A
 B -- Yes --> C[Resolve authority rule]
 C --> D{Valid independent approver?}
 D -- No --> E[Assigned exception queue]
 E --> C
 D -- Yes --> F[Pending approval]
 F --> G{Decision}
 G -- Return --> A
 G -- Reject --> H[Record reason and close]
 G -- Approve --> I{Project owner assigned?}
 I -- No --> J[Assign owner]
 J --> I
 I -- Yes --> K[Activate project]
 F --> L[Track overdue and reminders]
 L --> F
```

Control: requester cannot approve own critical request; delegation and decision history are recorded. Material changes require reapproval. Authority thresholds and business calendars remain subject to validation. Measure BO-01 (5 to 3 business days) and BO-07 (60% to 100% audit coverage).

## 5. Project delivery and resource allocation

**Owner:** PMO / Resource director. **Trigger:** Activated project. **Output:** Assigned resources and current milestone status. **Traceability:** G-04, G-05; BR-04, BR-05; FR-07–FR-10.

### AS-IS hypothesis

```mermaid
flowchart LR
 A[Request resources by email] --> B[Check local availability]
 B --> C[Negotiate allocation]
 C --> D[Update spreadsheet]
 D --> E[Collect milestone updates]
 E --> F[Consolidate status]
```

### TO-BE proposal

```mermaid
flowchart TD
 A[Define milestones and demand] --> B[Read approved HR capacity]
 B --> C[Compare existing allocations]
 C --> D{Conflict or over-capacity?}
 D -- Yes --> E[Revise allocation or request exception]
 E --> F{Authorized resolution?}
 F -- No --> A
 F -- Yes --> G[Confirm allocation]
 D -- No --> G
 G --> H[Update milestone status]
 H --> I[Publish scoped project view]
```

Control: availability includes approved absences; exception approval is recorded. Project views respect engagement permissions. Measure BO-04 (65% to 75% billable utilization) and BO-02 (1,000 to 400 administrative hours per month across defined activities).

## 6. Time capture and approval

**Owner:** Resource director. **Trigger:** Employee records project work. **Output:** Approved, versioned time records. **Traceability:** G-06; BR-06; FR-11, FR-12, FR-24.

### AS-IS hypothesis

```mermaid
flowchart LR
 A[Record hours locally] --> B[Send timesheet]
 B --> C[Manager reviews]
 C --> D[Manual corrections]
 D --> E[Consolidate approved hours]
```

### TO-BE proposal

```mermaid
flowchart TD
 A[Enter project date hours and classification] --> B{Valid hours and project access?}
 B -- No --> A
 B -- Yes --> C[Submit timesheet]
 C --> D[Authorized manager reviews]
 D --> E{Approved?}
 E -- No --> F[Return with reason]
 F --> A
 E -- Yes --> G[Lock approved version]
 G --> H[Include in governed reporting]
 G --> I[Correction request if needed]
 I --> C
```

Control: approved records cannot be silently overwritten; corrections create traceable versions. Measure BO-04 and BO-07.

## 7. Financial reconciliation and executive reporting

**Owner:** CFO / Executive sponsor. **Trigger:** Approved accounting extract and reporting period close. **Output:** Reconciled profitability, variance and KPI reports. **Traceability:** G-07, G-09; BR-07, BR-08, BR-11; FR-13–FR-16, FR-20, FR-21.

### AS-IS hypothesis

```mermaid
flowchart LR
 A[Export ledger] --> B[Collect project spreadsheets]
 B --> C[Match references manually]
 C --> D[Resolve discrepancies]
 D --> E[Build reports]
 E --> F[Management review]
```

### TO-BE proposal

```mermaid
flowchart TD
 A[Import approved accounting actuals] --> B[Validate source reference and project mapping]
 B --> C{Valid and reconciled?}
 C -- No --> D[Assign finance exception]
 D --> E[Correct authorized source or mapping]
 E --> B
 C -- Yes --> F[Calculate profitability and variance]
 F --> G[Apply approved KPI definitions]
 G --> H[Finance publication review]
 H --> I[Publish scoped dashboard and export]
```

Controls: replayed source records must not duplicate totals; mismatches block publication of affected periods; missing budgets show unavailable. Accounting remains the authoritative source. Measure BO-05 (5 to 1 business day), BO-03 and BO-06 (cost index 100 to 70).

## 8. Client feedback

**Owner:** Client services. **Traceability:** G-12; BR-16; FR-27.

AS-IS hypothesis: feedback arrives through unstructured emails and is manually consolidated. TO-BE: collect structured feedback against authorized engagements, validate response eligibility, deduplicate submissions and aggregate approved results. Target BO-08: 78% to 90% positive responses among valid survey responses.

## 9. Cross-process controls and exceptions

| Exception | Proposed response | Owner | Evidence |
|---|---|---|---|
| Duplicate client | Hold activation pending review | Client services | Review decision |
| Missing authority rule | Queue request; prohibit bypass | COO | Rule version and resolution |
| Capacity conflict | Revise or authorize exception | Resource director | Allocation decision |
| Invalid time entry | Reject or return for correction | Resource director | Version history |
| Ledger mismatch | Block affected publication | CFO | Reconciliation record |
| Unauthorized access | Deny server-side operation | CIO | Security event |
| Invalid incoming data | Assign remediation queue | Data owner | Exception status |
| Failed migration reconciliation | Hold batch activation | CIO / Data owner | Signed reconciliation |
| AI feature not approved | Keep disabled; no external client data transfer | CIO / Compliance | Approval record |

Access, audit, data quality and migration controls map to BR-12–BR-15 and FR-22–FR-26. Training and support handover map to BR-17 / FR-28. Optional AI assessment maps to BR-18 / FR-29 and is not a core workflow dependency.

## 10. Process performance and validation

| Measure | Baseline | Target | Validation approach |
|---|---:|---:|---|
| Approval cycle | 5 days | 3 days | Mean business days from submission to final decision |
| Administrative effort | 1,000 h/month | 400 h/month | Comparable activity time study |
| Data accuracy | 82% | >=95% | Correct sampled records / sampled records |
| Billable utilization | 65% | 75% | Billable hours / available working hours |
| Reporting cycle | 5 days | 1 day | Period close to approved report |
| Targeted process cost | 100 | 70 | Comparable process cost index |
| Audit coverage | 60% | 100% | Critical decisions with complete evidence / all critical decisions |
| Client satisfaction | 78% | 90% | Positive responses / valid responses |

All baselines and targets are inherited from the BRD and remain hypothetical. No per-step duration has been invented; collect timestamped evidence to distinguish waiting time from active processing time before quantifying bottlenecks. Avoid double counting administrative savings across workflows.

## 11. Validation and handover

1. Walk through current-state maps with process owners and representative users from each office.
2. Validate decision rules, handoffs, exceptions and evidence using representative records.
3. Review future-state maps with security, finance and operational owners.
4. Resolve DEC-01 through DEC-06 where applicable before baselining the relevant process.
5. Translate approved flows into user stories, traceability entries and UAT scenarios, including negative paths.
6. Obtain owner approval and review performance at 30, 90 and 180 days after go-live.

No walkthrough, approval, implementation or test execution has occurred in this simulation. Next deliverable: User-Stories.md.
