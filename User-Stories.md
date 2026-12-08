# User Stories & Acceptance Criteria
## Enterprise Digital Transformation & Business Process Optimization

| Document control | Value |
|---|---|
| Reference | BA-US-009 |
| Portfolio owner | Asem Makahleh |
| Version | 1.0 |
| Status | Proposed backlog |
| Related documents | [BRD](BRD.md), [FRD](FRD.md), [SRS](SRS.md), [Process Mapping](Process-Mapping.md) |

> Independent simulated case study. No consulting firm affiliation or actual stakeholder approval is claimed. All acceptance criteria are proposed; tests have not been executed.

## 1. Backlog conventions

Stories use role, capability and business value. MoSCoW priorities inherit the FRD. INVEST is a refinement checklist, not a claim that stories have been estimated or approved. Split stories further where integration or security work cannot fit a sprint.

## 2. Story catalogue

### Client and opportunity management

#### US-01 — FR-01
**Priority:** M | **Business requirement:** BR-01

As a Client services officer, I want the system to create client with generated unique ClientID, legal name, country, owner and status, so that I can maintain reliable client records.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Missing mandatory fields prevent activation.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-02 — FR-02
**Priority:** M | **Business requirement:** BR-01

As a Client data reviewer, I want the system to flag potential duplicates using normalized name and available registration identifier; route to authorized reviewer, so that I can avoid duplicate client records.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Duplicate candidate remains pending until reviewed.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-03 — FR-03
**Priority:** M | **Business requirement:** BR-02

As a Sales officer, I want the system to record opportunity with client, owner, stage, estimated value and currency, so that I can maintain an accountable pipeline.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Active opportunity without owner is rejected.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-04 — FR-04
**Priority:** M | **Business requirement:** BR-02

As a Sales manager, I want the system to track stage changes and closure reason, so that I can understand opportunity outcomes.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Closed-lost opportunity requires reason; history remains visible.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

### Engagement and project delivery

#### US-05 — FR-05
**Priority:** M | **Business requirement:** BR-03

As a Project manager, I want the system to submit engagement for approval with client, scope, owner and required supporting information, so that I can obtain a controlled engagement decision.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Incomplete engagement cannot be submitted.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-06 — FR-06
**Priority:** M | **Business requirement:** BR-03

As a Project manager, I want the system to activate project only after engagement approval and assignment of project owner, so that I can prevent unauthorized project initiation.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Pending or rejected engagement cannot activate project.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-07 — FR-07
**Priority:** M | **Business requirement:** BR-04

As a Project manager, I want the system to maintain project milestones, due dates, responsible owners and status, so that I can track delivery commitments.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Authorized manager can update milestone and see history.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-08 — FR-08
**Priority:** M | **Business requirement:** BR-04

As a PMO analyst, I want the system to provide consolidated project status with filters for office, unit and owner, so that I can monitor delivery across authorized units.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Results respect engagement permissions.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

### Resource and time management

#### US-09 — FR-09
**Priority:** M | **Business requirement:** BR-05

As a Resource manager, I want the system to display employee capacity from approved HR data and existing allocations, so that I can plan against actual availability.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Available capacity reflects approved working hours and absences.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-10 — FR-10
**Priority:** M | **Business requirement:** BR-05

As a Resource manager, I want the system to detect overlapping allocations and over-capacity requests, so that I can avoid overbooking staff.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Conflicting allocation cannot be confirmed without authorized resolution.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-11 — FR-11
**Priority:** M | **Business requirement:** BR-06

As a Consultant, I want the system to capture time by employee, project, date, hours and billable classification, so that I can record billable and nonbillable effort.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Invalid hours or unauthorized project rejected.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-12 — FR-12
**Priority:** M | **Business requirement:** BR-06

As a Timesheet approver, I want the system to submit, approve, return and correct timesheets with version history, so that I can preserve accountable time approvals.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Approved time cannot be silently overwritten.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

### Finance and reconciliation

#### US-13 — FR-13
**Priority:** M | **Business requirement:** BR-07

As a Finance analyst, I want the system to import approved accounting actuals with unique source reference, project mapping, period and currency, so that I can avoid duplicated financial actuals.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Replaying identical source record does not duplicate totals.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-14 — FR-14
**Priority:** M | **Business requirement:** BR-07

As a Finance controller, I want the system to reconcile imported totals against source control totals, so that I can publish only reconciled figures.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Mismatch prevents publication of affected period.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-15 — FR-15
**Priority:** M | **Business requirement:** BR-08

As a Finance analyst, I want the system to calculate project profitability from approved revenue and cost data, so that I can understand project profitability.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Revenue minus cost matches reconciled source values.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-16 — FR-16
**Priority:** M | **Business requirement:** BR-08

As a Finance analyst, I want the system to compare actual cost with approved budget using consistent period and currency, so that I can identify budget deviations.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Missing budget displays unavailable, not zero variance.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

### Workflow governance

#### US-17 — FR-17
**Priority:** M | **Business requirement:** BR-09

As a Workflow administrator, I want the system to resolve approver from versioned authority rules, so that I can route requests to the correct authority.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Request with no matching rule enters exception queue.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-18 — FR-18
**Priority:** M | **Business requirement:** BR-09

As a Approver, I want the system to enforce separation of duties and record authorized delegation, so that I can preserve independent decisions.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Requester cannot approve own critical request.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-19 — FR-19
**Priority:** S | **Business requirement:** BR-10

As a Process owner, I want the system to track due dates using agreed business calendar and issue reminders, so that I can reduce approval delays.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Overdue request is visible; notification outcome recorded.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

### Reporting and access

#### US-20 — FR-20
**Priority:** M | **Business requirement:** BR-11

As a Executive, I want the system to display governed KPIs with period, definition, source and refresh timestamp, so that I can make evidence-based decisions.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: KPI reconciles to approved inputs.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-21 — FR-21
**Priority:** M | **Business requirement:** BR-11

As a Executive, I want the system to permit authorized drill-down and export using same scope filters, so that I can analyze results without exposing confidential data.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Export cannot expose unauthorized records.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-22 — FR-22
**Priority:** M | **Business requirement:** BR-12

As a Authorized user, I want the system to enforce role and engagement scope on server-side operations, so that I can protect engagement confidentiality.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Direct unauthorized record access denied.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-23 — FR-23
**Priority:** M | **Business requirement:** BR-12

As a Access administrator, I want the system to support approved access assignment and revocation, so that I can maintain least privilege.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Revoked permission prevents subsequent protected requests.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

### Audit, data and operational readiness

#### US-24 — FR-24
**Priority:** M | **Business requirement:** BR-13

As a Compliance officer, I want the system to record actor, timestamp, action, object, outcome and correlation ID for critical events, so that I can retain reliable evidence.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Ordinary users cannot edit audit history.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-25 — FR-25
**Priority:** M | **Business requirement:** BR-14

As a Data owner, I want the system to validate incoming data and assign exceptions to domain owners, so that I can prevent inaccurate reporting.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Invalid record cannot enter approved reporting dataset.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-26 — FR-26
**Priority:** M | **Business requirement:** BR-15

As a Migration lead, I want the system to stage, map, validate and reconcile legacy migration batches, so that I can preserve migration integrity.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Batch requires reconciliation and authorized sign-off before activation.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-27 — FR-27
**Priority:** S | **Business requirement:** BR-16

As a Client services officer, I want the system to capture structured feedback linked to authorized engagement, so that I can measure client satisfaction.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Survey result is included once in agreed satisfaction measure.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-28 — FR-28
**Priority:** M | **Business requirement:** BR-17

As a Training coordinator, I want the system to maintain training materials, completion evidence and support ownership register, so that I can prepare users for operational handover.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Release checklist identifies training and handover status.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

#### US-29 — FR-29
**Priority:** C | **Business requirement:** BR-18

As a CIO, I want the system to keep AI summarization disabled until privacy and feasibility approval; require human review if enabled, so that I can evaluate AI without compromising confidentiality.

**Acceptance criteria**

- Given the relevant record and an authorized actor, when the feature is exercised, then the following outcome must be verified: Disabled feature cannot transmit client information externally.
- Given an actor outside the authorized scope, when a protected action is attempted, then access is denied and no unauthorized change occurs.

## 3. Cross-story acceptance scenarios

| Scenario | Stories | Given / When | Then |
|---|---|---|---|
| AC-01 | US-05, US-06, US-17, US-18 | Engagement submitted with no independent approver | Route to exception queue; do not activate project |
| AC-02 | US-09, US-10 | 40 available hours, 35 allocated, 10 requested | Block confirmation unless authorized exception resolved |
| AC-03 | US-13, US-14, US-15 | Source total SAR 100,000 and import SAR 99,000 | Block affected period publication until reconciled |
| AC-04 | US-15 | Approved revenue SAR 100,000 and cost SAR 60,000 | Profit SAR 40,000 and margin 40% |
| AC-05 | US-21, US-22, US-23 | Revoked user attempts direct access or export | Deny protected operation |
| AC-06 | US-29 | AI disabled and summary requested | No external transmission |

## 4. Proposed delivery sequence

| Increment | Stories | Dependency / exit condition |
|---|---|---|
| Foundation | US-22–25 | Approved access model, audit and data ownership |
| Client and engagement | US-01–08, US-17–19 | Authority matrix validated; activation gate tested |
| Resource and time | US-09–12 | HR capacity rules and source access validated |
| Finance and reporting | US-13–16, US-20–21 | Source reconciliation and KPI definitions approved |
| Transition | US-26–28 | Migration sign-off, training and support readiness |
| Optional discovery | US-29 | Privacy and feasibility approval; disabled by default |

## 5. Definition of ready and done

Ready: accountable owner, agreed scope, testable criteria, known dependencies, validated policy parameters and team estimate. Done: implemented, reviewed, tested, traceable, documented and accepted by authorized owner; critical security defects resolved. Neither status is asserted here.

## 6. Open decisions

DEC-01 through DEC-06 remain subject to BRD validation. Approval thresholds, retention, source schemas, business calendar and capacity exception rules must be agreed before implementation. No story points or sprint durations are assumed.

## 7. Traceability and next step

Each US identifier maps one-to-one to the corresponding FR identifier and its parent BR identifier. The next deliverable, RTM.md, will consolidate business, functional, technical and test coverage.
