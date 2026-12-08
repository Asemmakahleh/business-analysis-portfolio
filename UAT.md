# User Acceptance Testing (UAT)
## Enterprise Digital Transformation & Business Process Optimization

| Document control | Value |
|---|---|
| Reference | BA-UAT-011 |
| Portfolio | Asem Makahleh |
| Version | 1.0 |
| Status | Proposed test plan — not executed |
| Sources | [RTM](RTM.md), [FRD](FRD.md), [SRS](SRS.md), [User Stories](User-Stories.md), [BRD](BRD.md) |

> Independent simulated consulting case. All test data are synthetic; no implementation, actual test evidence or client acceptance is claimed.

## 1. Scope and execution approach

Validate business workflows, authorization, data integrity, reporting and operational readiness against the approved-for-testing baseline. Business owners accept outcomes; QA coordinates execution; technical specialists perform separate non-functional verification. Use a production-like isolated environment with synthetic records, configured approval rules, role-scoped accounts, representative integrations and a versioned build. Never use live client data without authorization.

Entry gates: baseline reviewed, environment available, smoke tests passed, test accounts provisioned, fixtures loaded, integrations available or explicitly simulated, and unresolved policy decisions documented. Reset fixtures between tests and record build, actor, date and evidence. A blocked test is not a pass.

## 2. Functional acceptance catalogue

Each test inherits its RTM priority (M = Must, S = Should, C = Could). For each protected action, additionally repeat with an unauthorized actor and verify denial without unauthorized state changes. Actual result and evidence are pending for every case.

### UAT-01 — FR-01

- **Traceability:** BO-03 / BR-01 / FR-01 / SR-01 / US-01
- **Priority / acceptance owner:** M / Client services
- **Preconditions and data:** Client officer; new client with missing legal name.
- **Execution:** Save incomplete record; attempt activation; complete mandatory fields and activate.
- **Expected result:** Unique ClientID and valid active record; incomplete activation denied. RTM criterion: Missing mandatory fields prevent activation.
- **Status:** Not run; evidence pending.

### UAT-02 — FR-02

- **Traceability:** BO-03 / BR-01 / FR-02 / SR-01 / US-02
- **Priority / acceptance owner:** M / Client services
- **Preconditions and data:** Data reviewer; existing client and matching normalized name.
- **Execution:** Submit duplicate candidate; inspect pending queue; resolve as authorized reviewer.
- **Expected result:** Candidate held until review; decision recorded. RTM criterion: Duplicate candidate remains pending until reviewed.
- **Status:** Not run; evidence pending.

### UAT-03 — FR-03

- **Traceability:** BO-03, BO-08 / BR-02 / FR-03 / SR-02 / US-03
- **Priority / acceptance owner:** M / Sales director
- **Preconditions and data:** Sales officer; valid client.
- **Execution:** Create active opportunity without owner; assign owner and retry.
- **Expected result:** Ownerless active record rejected; valid record saved. RTM criterion: Active opportunity without owner is rejected.
- **Status:** Not run; evidence pending.

### UAT-04 — FR-04

- **Traceability:** BO-03, BO-08 / BR-02 / FR-04 / SR-02 / US-04
- **Priority / acceptance owner:** M / Sales director
- **Preconditions and data:** Sales manager; open opportunity.
- **Execution:** Change to closed-lost without reason; add reason; inspect history.
- **Expected result:** Reason required; stage history retained. RTM criterion: Closed-lost opportunity requires reason; history remains visible.
- **Status:** Not run; evidence pending.

### UAT-05 — FR-05

- **Traceability:** BO-01, BO-07 / BR-03 / FR-05 / SR-03 / US-05
- **Priority / acceptance owner:** M / COO
- **Preconditions and data:** Project manager; draft engagement.
- **Execution:** Omit scope or required supporting information; submit; complete and resubmit.
- **Expected result:** Incomplete submission rejected; complete request routed. RTM criterion: Incomplete engagement cannot be submitted.
- **Status:** Not run; evidence pending.

### UAT-06 — FR-06

- **Traceability:** BO-01, BO-07 / BR-03 / FR-06 / SR-03 / US-06
- **Priority / acceptance owner:** M / COO
- **Preconditions and data:** Project manager; pending, rejected and approved engagements.
- **Execution:** Attempt activation for each; remove owner from approved case and retry; restore owner.
- **Expected result:** Only approved engagement with owner activates. RTM criterion: Pending or rejected engagement cannot activate project.
- **Status:** Not run; evidence pending.

### UAT-07 — FR-07

- **Traceability:** BO-02, BO-05 / BR-04 / FR-07 / SR-04 / US-07
- **Priority / acceptance owner:** M / PMO
- **Preconditions and data:** Project manager; assigned project milestone.
- **Execution:** Change due date and status; inspect history; repeat as unassigned user.
- **Expected result:** Authorized change recorded; unauthorized change denied. RTM criterion: Authorized manager can update milestone and see history.
- **Status:** Not run; evidence pending.

### UAT-08 — FR-08

- **Traceability:** BO-02, BO-05 / BR-04 / FR-08 / SR-04 / US-08
- **Priority / acceptance owner:** M / PMO
- **Preconditions and data:** PMO analyst; two units with different access.
- **Execution:** Filter by unit, office and owner; request restricted project directly.
- **Expected result:** Only authorized engagements visible. RTM criterion: Results respect engagement permissions.
- **Status:** Not run; evidence pending.

### UAT-09 — FR-09

- **Traceability:** BO-04 / BR-05 / FR-09 / SR-05 / US-09
- **Priority / acceptance owner:** M / Resource director
- **Preconditions and data:** Resource manager; 40 working hours, 8 hours approved absence, 12 allocated.
- **Execution:** Open capacity view for period; compare source hours.
- **Expected result:** 32 workable hours and 20 remaining hours under fixture assumptions. RTM criterion: Available capacity reflects approved working hours and absences.
- **Status:** Not run; evidence pending.

### UAT-10 — FR-10

- **Traceability:** BO-04 / BR-05 / FR-10 / SR-05 / US-10
- **Priority / acceptance owner:** M / Resource director
- **Preconditions and data:** Resource manager; 20 remaining hours.
- **Execution:** Request 24 hours; attempt confirmation; route exception to authorized reviewer.
- **Expected result:** Conflict blocked until authorized documented resolution. RTM criterion: Conflicting allocation cannot be confirmed without authorized resolution.
- **Status:** Not run; evidence pending.

### UAT-11 — FR-11

- **Traceability:** BO-04, BO-07 / BR-06 / FR-11 / SR-06 / US-11
- **Priority / acceptance owner:** M / Resource director
- **Preconditions and data:** Consultant; assigned and unassigned projects.
- **Execution:** Submit negative hours; submit to unassigned project; submit valid hours to assigned project.
- **Expected result:** Invalid submissions rejected; valid submission recorded. RTM criterion: Invalid hours or unauthorized project rejected.
- **Status:** Not run; evidence pending.

### UAT-12 — FR-12

- **Traceability:** BO-04, BO-07 / BR-06 / FR-12 / SR-06 / US-12
- **Priority / acceptance owner:** M / Resource director
- **Preconditions and data:** Consultant and approver; approved timesheet.
- **Execution:** Attempt direct edit; initiate correction workflow; inspect original and new version.
- **Expected result:** Original approval preserved; correction follows authorized workflow. RTM criterion: Approved time cannot be silently overwritten.
- **Status:** Not run; evidence pending.

### UAT-13 — FR-13

- **Traceability:** BO-03, BO-05 / BR-07 / FR-13 / SR-07 / US-13
- **Priority / acceptance owner:** M / CFO
- **Preconditions and data:** Finance officer; source transaction of SAR 1,000.
- **Execution:** Import record twice using same source identifier; inspect totals.
- **Expected result:** Total remains SAR 1,000; replay recorded. RTM criterion: Replaying identical source record does not duplicate totals.
- **Status:** Not run; evidence pending.

### UAT-14 — FR-14

- **Traceability:** BO-03, BO-05 / BR-07 / FR-14 / SR-07 / US-14
- **Priority / acceptance owner:** M / CFO
- **Preconditions and data:** Finance officer; source total SAR 1,000 and imported SAR 900.
- **Execution:** Reconcile; attempt publication; resolve mismatch and reconcile again.
- **Expected result:** Publication blocked until reconciliation approved. RTM criterion: Mismatch prevents publication of affected period.
- **Status:** Not run; evidence pending.

### UAT-15 — FR-15

- **Traceability:** BO-05, BO-06 / BR-08 / FR-15 / SR-08 / US-15
- **Priority / acceptance owner:** M / CFO
- **Preconditions and data:** Finance analyst; reconciled revenue SAR 100,000 and cost SAR 70,000.
- **Execution:** Open profitability report; compare to source.
- **Expected result:** Profit SAR 30,000; margin 30% where displayed. RTM criterion: Revenue minus cost matches reconciled source values.
- **Status:** Not run; evidence pending.

### UAT-16 — FR-16

- **Traceability:** BO-05, BO-06 / BR-08 / FR-16 / SR-08 / US-16
- **Priority / acceptance owner:** M / CFO
- **Preconditions and data:** Finance analyst; project with no approved budget.
- **Execution:** Open variance report; add approved budget and refresh.
- **Expected result:** Missing budget shown unavailable; valid variance calculated. RTM criterion: Missing budget displays unavailable, not zero variance.
- **Status:** Not run; evidence pending.

### UAT-17 — FR-17

- **Traceability:** BO-01, BO-07 / BR-09 / FR-17 / SR-09 / US-17
- **Priority / acceptance owner:** M / COO
- **Preconditions and data:** Requester; request outside configured rules.
- **Execution:** Submit request; inspect exception queue.
- **Expected result:** No silent approval; exception routed for resolution. RTM criterion: Request with no matching rule enters exception queue.
- **Status:** Not run; evidence pending.

### UAT-18 — FR-18

- **Traceability:** BO-01, BO-07 / BR-09 / FR-18 / SR-09 / US-18
- **Priority / acceptance owner:** M / COO
- **Preconditions and data:** Requester with approver role; own critical request.
- **Execution:** Attempt self-approval; route to independent authorized approver.
- **Expected result:** Self-approval denied; independent decision recorded. RTM criterion: Requester cannot approve own critical request.
- **Status:** Not run; evidence pending.

### UAT-19 — FR-19

- **Traceability:** BO-01 / BR-10 / FR-19 / SR-10 / US-19
- **Priority / acceptance owner:** S / COO
- **Preconditions and data:** Approver; request past configured deadline.
- **Execution:** Trigger scheduled check; inspect queue and notification log.
- **Expected result:** Overdue status visible; notification outcome recorded. RTM criterion: Overdue request is visible; notification outcome recorded.
- **Status:** Not run; evidence pending.

### UAT-20 — FR-20

- **Traceability:** BO-05, BO-06 / BR-11 / FR-20 / SR-11 / US-20
- **Priority / acceptance owner:** M / Executive sponsor
- **Preconditions and data:** Executive; approved KPI inputs: 750 billable hours, 1,000 eligible hours.
- **Execution:** Open utilization dashboard; compare source and filters.
- **Expected result:** 75% utilization for fixture; approved inputs used. RTM criterion: KPI reconciles to approved inputs.
- **Status:** Not run; evidence pending.

### UAT-21 — FR-21

- **Traceability:** BO-05, BO-06 / BR-11 / FR-21 / SR-11 / US-21
- **Priority / acceptance owner:** M / Executive sponsor
- **Preconditions and data:** Executive; authorized unit and restricted unit.
- **Execution:** Export dashboard; inspect rows and attempt restricted export.
- **Expected result:** Export respects authorized scope. RTM criterion: Export cannot expose unauthorized records.
- **Status:** Not run; evidence pending.

### UAT-22 — FR-22

- **Traceability:** BO-07 / BR-12 / FR-22 / SR-12 / US-22
- **Priority / acceptance owner:** M / CIO
- **Preconditions and data:** User outside project scope; known restricted record ID.
- **Execution:** Attempt direct record URL and API request.
- **Expected result:** Access denied; no protected data disclosed. RTM criterion: Direct unauthorized record access denied.
- **Status:** Not run; evidence pending.

### UAT-23 — FR-23

- **Traceability:** BO-07 / BR-12 / FR-23 / SR-12 / US-23
- **Priority / acceptance owner:** M / CIO
- **Preconditions and data:** Administrator and user with active session.
- **Execution:** Revoke permission; repeat protected request using existing session.
- **Expected result:** Subsequent protected request denied. RTM criterion: Revoked permission prevents subsequent protected requests.
- **Status:** Not run; evidence pending.

### UAT-24 — FR-24

- **Traceability:** BO-07 / BR-13 / FR-24 / SR-13 / US-24
- **Priority / acceptance owner:** M / Compliance
- **Preconditions and data:** Compliance reviewer and ordinary user; recorded approval.
- **Execution:** Inspect audit event; attempt edit/delete as ordinary user.
- **Expected result:** Audit visible to authorized reviewer; modification denied. RTM criterion: Ordinary users cannot edit audit history.
- **Status:** Not run; evidence pending.

### UAT-25 — FR-25

- **Traceability:** BO-03 / BR-14 / FR-25 / SR-14 / US-25
- **Priority / acceptance owner:** M / Data owner
- **Preconditions and data:** Data steward; invalid mandatory field.
- **Execution:** Run validation; attempt approved reporting inclusion; correct record.
- **Expected result:** Invalid record excluded; corrected record eligible after validation. RTM criterion: Invalid record cannot enter approved reporting dataset.
- **Status:** Not run; evidence pending.

### UAT-26 — FR-26

- **Traceability:** BO-03 / BR-15 / FR-26 / SR-15 / US-26
- **Priority / acceptance owner:** M / CIO
- **Preconditions and data:** Migration owner; batch with mismatched totals.
- **Execution:** Attempt activation; reconcile and obtain authorized sign-off; retry.
- **Expected result:** Activation blocked until reconciliation and sign-off. RTM criterion: Batch requires reconciliation and authorized sign-off before activation.
- **Status:** Not run; evidence pending.

### UAT-27 — FR-27

- **Traceability:** BO-08 / BR-16 / FR-27 / SR-16 / US-27
- **Priority / acceptance owner:** S / Client services
- **Preconditions and data:** Client services; survey response with unique identifier.
- **Execution:** Submit response; replay same response; calculate agreed measure.
- **Expected result:** Response counted once. RTM criterion: Survey result is included once in agreed satisfaction measure.
- **Status:** Not run; evidence pending.

### UAT-28 — FR-28

- **Traceability:** BO-02, BO-06 / BR-17 / FR-28 / SR-17 / US-28
- **Priority / acceptance owner:** M / COO
- **Preconditions and data:** Operations lead; incomplete training and handover checklist.
- **Execution:** Review release readiness; record completion evidence.
- **Expected result:** Incomplete items visible; readiness not falsely marked complete. RTM criterion: Release checklist identifies training and handover status.
- **Status:** Not run; evidence pending.

### UAT-29 — FR-29

- **Traceability:** BO-02 / BR-18 / FR-29 / SR-18 / US-29
- **Priority / acceptance owner:** C / CIO
- **Preconditions and data:** CIO; AI feature disabled; synthetic client record.
- **Execution:** Attempt AI action; inspect outbound traffic and logs.
- **Expected result:** No external client-data transmission while disabled. RTM criterion: Disabled feature cannot transmit client information externally.
- **Status:** Not run; evidence pending.

## 3. Non-functional verification (specialist-led)

| ID | Requirement | Method and acceptance threshold | Status |
|---|---|---|---|
| NVT-01 | SN-01 | Review monitoring over agreed monthly window; availability >=99.5% excluding agreed maintenance | Not run |
| NVT-02 | SN-02 | Representative load test at 100 concurrent users; p95 <=3 seconds for agreed common transactions | Not run |
| NVT-03 | SN-03 | Inspect TLS and storage encryption configuration; verify encryption in transit and at rest | Not run |
| NVT-04 | SN-04 | Restore backup in isolation; measure RTO <=8 hours and RPO <=24 hours | Not run |
| NVT-05 | SN-05 | Review responsive desktop workflows and keyboard navigation; verify agreed accessibility criteria | Not run |
| NVT-06 | SN-06 | Security and legal specialists review applicable privacy and cybersecurity obligations; obtain documented approval | Not run |
| NVT-07 | SN-07 | Simulate integration outage; verify monitored failure, retry, exception handling and recovery without duplicates | Not run |

## 4. End-to-end regression scenarios

| Scenario | Test references | Acceptance outcome |
|---|---|---|
| Engagement lifecycle | UAT-05, 06, 17, 18, 24 | Independent approval precedes activation; audit evidence retained |
| Financial reporting | UAT-13, 14, 15, 16, 20, 21 | Reconciled inputs and scoped outputs; no duplicate transactions |
| Resource and time | UAT-09, 10, 11, 12 | Capacity conflicts controlled; approved time preserved |
| Access and audit | UAT-22, 23, 24 | Restricted access denied; revocation effective; audit protected |
| Disabled AI | UAT-29 | No external transmission while disabled |

## 5. Defect management

| Severity | Definition | Release treatment |
|---|---|---|
| S1 Critical | Security exposure, data loss, material financial integrity failure or critical workflow unavailable | Block release; fix and retest |
| S2 High | Essential requirement fails without acceptable workaround | Block affected Must requirement acceptance |
| S3 Medium | Noncritical impairment with controlled workaround | Document remediation and owner approval if deferrable |
| S4 Low | Cosmetic or minor usability issue | Track in backlog with owner |

Workflow: New → Triaged → Assigned → Fixed → Retest → Closed or Reopened. Preserve original evidence. Severity and remediation priority are separate decisions.

## 6. Execution dashboard

| Measure | Initial status |
|---|---:|
| Functional cases planned | 29 |
| Must cases | 26 |
| Should cases | 2 |
| Could cases | 1 |
| Non-functional checks planned | 7 |
| Functional cases executed | 0 |
| Non-functional checks executed | 0 |
| Pass rate | Not applicable (no executed cases) |

Execution coverage = executed cases / planned cases. Pass rate = passed / (passed + failed). Report blocked and not-run separately; never count them as passes.

## 7. Release and sign-off gates

All Must requirements accepted; critical UAT passed; no unresolved critical security defects; financial reconciliation approved; training and handover complete. Should/Could deferrals require documented business approval; mandatory legal and security obligations cannot be waived. Availability evidence requiring a monthly observation window must be explicitly tracked as outstanding until verified; do not claim achieved availability from a short test.

| Acceptance authority | Scope | Decision |
|---|---|---|
| COO / process owners | Operational workflows and readiness | Pending |
| CFO | Financial reconciliation and reporting | Pending |
| CIO / security | Technical readiness and security | Pending |
| Compliance / privacy | Controls and applicable obligations | Pending |
| Executive sponsor | Final go/no-go | Pending |

## 8. Evidence and defect templates

| Test ID | Build | Tester | Date | Actual result | Status | Evidence | Defect ID | Reviewer |
|---|---|---|---|---|---|---|---|---|
| UAT-01 | Pending | Pending | Pending | Pending | Not run | Pending | — | Pending |

| Defect ID | Test ID | Reproduction steps | Expected vs actual | Severity | Owner | Status | Retest evidence |
|---|---|---|---|---|---|---|---|
| Pending | Pending | Pending | Pending | Pending | Pending | Pending | Pending |

Update the RTM with execution evidence and approved decisions after testing. This document establishes a proposed verification baseline, not a completed test report.
