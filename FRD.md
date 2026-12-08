# Functional Requirements Document (FRD)
## Enterprise Digital Transformation & Business Process Optimization

| Document control | Value |
|---|---|
| ID | BA-FRD-003 |
| Portfolio | Asem Makahleh |
| Version | 1.0 |
| Status | Proposed functional baseline |
| Related documents | [BRD](BRD.md) · [Business Case](Business-Case.md) |

> Independent simulated consulting case study. No affiliation with Deloitte or other consulting firms is implied. Functional designs and acceptance scenarios are proposals, not implemented or tested capabilities.

## 1. Purpose and context

Translate the business requirements for a hypothetical professional services organization of 250 employees, six business units and four offices into observable system behavior. The platform supports 180 active clients, 120 annual projects and approximately 3,000 monthly workflow transactions. Existing accounting and payroll systems remain authoritative; the platform does not replace statutory accounting or payroll.

## 2. Functional architecture

```mermaid
flowchart TD
 CRM[Client and opportunity management] --> WF[Engagement approval]
 WF --> PM[Project management]
 HR[Approved HR source] --> RM[Resource planning]
 PM --> RM
 RM --> TS[Time capture and approval]
 TS --> BI[Management reporting]
 FIN[Existing accounting system] --> REC[Reconciliation]
 REC --> BI
 PM --> BI
 WF --> AUD[Audit service]
 TS --> AUD
 REC --> AUD
```

Access control applies to every module, including exports and integration endpoints.

## 3. Functional requirements catalogue

M = Must; S = Should; C = Could. Priorities inherit the parent BRD requirement. All acceptance checks are planned.

| ID | Parent | Priority | System behavior | Acceptance check |
|---|---|---|---|---|
| FR-01 | BR-01 | M | Create client with generated unique ClientID, legal name, country, owner and status | Missing mandatory fields prevent activation |
| FR-02 | BR-01 | M | Flag potential duplicates using normalized name and available registration identifier; route to authorized reviewer | Duplicate candidate remains pending until reviewed |
| FR-03 | BR-02 | M | Record opportunity with client, owner, stage, estimated value and currency | Active opportunity without owner is rejected |
| FR-04 | BR-02 | M | Track stage changes and closure reason | Closed-lost opportunity requires reason; history remains visible |
| FR-05 | BR-03 | M | Submit engagement for approval with client, scope, owner and required supporting information | Incomplete engagement cannot be submitted |
| FR-06 | BR-03 | M | Activate project only after engagement approval and assignment of project owner | Pending or rejected engagement cannot activate project |
| FR-07 | BR-04 | M | Maintain project milestones, due dates, responsible owners and status | Authorized manager can update milestone and see history |
| FR-08 | BR-04 | M | Provide consolidated project status with filters for office, unit and owner | Results respect engagement permissions |
| FR-09 | BR-05 | M | Display employee capacity from approved HR data and existing allocations | Available capacity reflects approved working hours and absences |
| FR-10 | BR-05 | M | Detect overlapping allocations and over-capacity requests | Conflicting allocation cannot be confirmed without authorized resolution |
| FR-11 | BR-06 | M | Capture time by employee, project, date, hours and billable classification | Invalid hours or unauthorized project rejected |
| FR-12 | BR-06 | M | Submit, approve, return and correct timesheets with version history | Approved time cannot be silently overwritten |
| FR-13 | BR-07 | M | Import approved accounting actuals with unique source reference, project mapping, period and currency | Replaying identical source record does not duplicate totals |
| FR-14 | BR-07 | M | Reconcile imported totals against source control totals | Mismatch prevents publication of affected period |
| FR-15 | BR-08 | M | Calculate project profitability from approved revenue and cost data | Revenue minus cost matches reconciled source values |
| FR-16 | BR-08 | M | Compare actual cost with approved budget using consistent period and currency | Missing budget displays unavailable, not zero variance |
| FR-17 | BR-09 | M | Resolve approver from versioned authority rules | Request with no matching rule enters exception queue |
| FR-18 | BR-09 | M | Enforce separation of duties and record authorized delegation | Requester cannot approve own critical request |
| FR-19 | BR-10 | S | Track due dates using agreed business calendar and issue reminders | Overdue request is visible; notification outcome recorded |
| FR-20 | BR-11 | M | Display governed KPIs with period, definition, source and refresh timestamp | KPI reconciles to approved inputs |
| FR-21 | BR-11 | M | Permit authorized drill-down and export using same scope filters | Export cannot expose unauthorized records |
| FR-22 | BR-12 | M | Enforce role and engagement scope on server-side operations | Direct unauthorized record access denied |
| FR-23 | BR-12 | M | Support approved access assignment and revocation | Revoked permission prevents subsequent protected requests |
| FR-24 | BR-13 | M | Record actor, timestamp, action, object, outcome and correlation ID for critical events | Ordinary users cannot edit audit history |
| FR-25 | BR-14 | M | Validate incoming data and assign exceptions to domain owners | Invalid record cannot enter approved reporting dataset |
| FR-26 | BR-15 | M | Stage, map, validate and reconcile legacy migration batches | Batch requires reconciliation and authorized sign-off before activation |
| FR-27 | BR-16 | S | Capture structured feedback linked to authorized engagement | Survey result is included once in agreed satisfaction measure |
| FR-28 | BR-17 | M | Maintain training materials, completion evidence and support ownership register | Release checklist identifies training and handover status |
| FR-29 | BR-18 | C | Keep AI summarization disabled until privacy and feasibility approval; require human review if enabled | Disabled feature cannot transmit client information externally |

## 4. Workflow and state transitions

```mermaid
stateDiagram-v2
 [*] --> Draft
 Draft --> Submitted: Valid request
 Submitted --> PendingApproval: Authority resolved
 Submitted --> Exception: No valid approver
 Exception --> Submitted: Authorized resolution
 PendingApproval --> Approved: Authorized decision
 PendingApproval --> Rejected: Reason recorded
 PendingApproval --> Returned: Changes requested
 Returned --> Draft
 Approved --> [*]
 Rejected --> [*]
```

Project activation is a separate action requiring an approved engagement and assigned owner. A returned request must be revalidated. Material changes to approved requests require a new approval cycle. Approval and delegation limits are configurable and remain subject to DEC-02.

## 5. Data requirements and validation

| Entity | Key fields | Validation and ownership |
|---|---|---|
| Client | ClientID, legal name, country, owner, status | Unique ID; duplicate review; Client Services |
| Opportunity | OpportunityID, ClientID, owner, stage, value, currency | Valid client and stage; Sales |
| Engagement | EngagementID, ClientID, scope, approval status | Valid approval before project activation; COO |
| Project | ProjectID, EngagementID, owner, office, unit, status | Valid engagement and owner; PMO |
| Employee capacity | EmployeeID, period, available hours | Approved HR source; Resource Management |
| Allocation | AllocationID, EmployeeID, ProjectID, period, hours | Positive hours; capacity check; Resource Management |
| Timesheet | TimeID, EmployeeID, ProjectID, date, hours, billable flag, status | Valid project and employee; approved versions retained |
| Financial actual | AccountingReference, ProjectID, period, amount, currency, type | Unique source reference and reconciliation; Finance |
| Approval | ApprovalID, object ID, requester, approver, decision, rule version | Separation of duties; COO |
| Audit event | EventID, actor, time, action, object, outcome | Protected history; Compliance |

Identifiers must remain stable across integrations. Retention, classification and hosting decisions remain subject to DEC-04. Field lengths and source schemas require technical validation.

## 6. Proposed role and access matrix

| Role | Permitted functions | Restrictions |
|---|---|---|
| Sales / client services | Client and opportunity management | Assigned client scope |
| Project manager | Engagement submission, project and milestone management | Assigned engagements; no self-approval |
| Resource manager | Capacity and allocation management | Authorized units and employees |
| Consultant | Own time entry and assigned project view | No access to unrelated engagements |
| Finance | Reconciliation, approved financial reporting and authorized adjustments | Finance scope; no bypass of engagement controls |
| Approver | Decide assigned approval requests | Authority limits and separation of duties |
| Executive | Governed dashboards | Authorized reporting scope |
| Compliance | Audit review and exception oversight | Read-only audit evidence |
| System administrator | Approved configuration and access administration | No automatic business approval authority |

Deny by default. All role assignments, revocations and privileged actions must be attributable. Final access matrix requires owner approval.

## 7. Integration and exception handling

| Interface | Proposed direction | Failure behavior |
|---|---|---|
| HR capacity | HR to platform | Flag stale data; prevent confirmation when required capacity is unavailable |
| Accounting actuals | Accounting to platform | Stage and validate; quarantine unmapped records; reconcile before publishing |
| Notifications | Platform to approved notification service | Record failed delivery and retry under approved policy |
| Identity | Approved identity source to platform | Deny access when authorization cannot be established |

Integration schedules, schemas and retry limits are pending DEC-03. Reprocessing must be idempotent. Exceptions retain source reference, reason, owner, status and resolution history. Sensitive data must not appear in unrestricted error messages.

## 8. Reporting logic and benefit measurement

| Objective | Proposed calculation | Baseline → target |
|---|---|---|
| BO-01 | Mean business days from submission to final decision | 5 → 3 days |
| BO-02 | Monthly time study for defined administrative activities | 1,000 → 400 hours |
| BO-03 | Correct sampled records / sampled records | 82% → at least 95% |
| BO-04 | Billable hours / available working hours | 65% → 75% |
| BO-05 | Business days from period close to approved report | 5 → 1 day |
| BO-06 | Comparable process cost / baseline cost × 100 | 100 → 70 |
| BO-07 | Critical decisions with complete evidence / all critical decisions | 60% → 100% |
| BO-08 | Positive responses / valid survey responses | 78% → 90% |

Zero denominators display N/A. Show measurement period, data freshness and definition. Administrative effort requires a time study rather than an invented system estimate. All baselines and targets are hypothetical and pending DEC-01. Review benefits at 30, 90 and 180 days after go-live.

## 9. Acceptance scenarios

| Test ID | Requirement | Given / When | Expected result |
|---|---|---|---|
| AT-01 | FR-02 | Potential duplicate client submitted | Flagged and held for review |
| AT-02 | FR-06 | Pending engagement; activate requested | Activation denied |
| AT-03 | FR-10 | 40 available hours; 35 allocated; 10 requested | Conflict raised; confirmation blocked absent authorized exception |
| AT-04 | FR-12 | Approved timesheet; correction requested | Controlled correction with history |
| AT-05 | FR-13 | Same accounting reference and payload imported twice | One effective financial record |
| AT-06 | FR-14 | Source total SAR 100,000; imported total SAR 99,000 | Period publication blocked pending reconciliation |
| AT-07 | FR-15 | Approved revenue SAR 100,000 and cost SAR 60,000 | Profit SAR 40,000; margin 40% |
| AT-08 | FR-18 | Requester attempts critical self-approval | Denied and audited |
| AT-09 | FR-22 | User requests another engagement by direct identifier | Access denied |
| AT-10 | FR-24 | Ordinary user attempts audit record edit | Denied |
| AT-11 | FR-26 | Migration batch contains unresolved discrepancies | Activation blocked |
| AT-12 | FR-29 | AI feature disabled; summarization requested | No external transmission |

These are illustrative test cases with synthetic inputs. Execution status: Not run. Full UAT coverage will be maintained separately.

## 10. Non-functional alignment and release gates

Retain BRD NFR-01 through NFR-07: proposed 99.5% availability, p95 response at most 3 seconds for agreed transactions at 100 concurrent users, encryption in transit and at rest, RTO at most 8 hours and RPO at most 24 hours, accessibility, applicable privacy obligations including Saudi PDPL where relevant, and monitored integration recovery. These targets require technical and legal validation.

All Must requirements must be accepted, critical UAT scenarios passed, critical security defects resolved, financial reconciliation approved, and training and support handover completed before release. No implementation or release approval is claimed.

## 11. Open decisions and next deliverables

DEC-01 through DEC-06 remain open as recorded in the BRD. Proposed workflow states, field definitions and role allocations in this FRD require stakeholder validation. Changes must follow BRD change control and update the requirements traceability matrix and test baseline.

Next deliverables: system requirements, process mapping, user stories, requirements traceability and UAT catalogue.
