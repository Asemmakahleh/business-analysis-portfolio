# Requirements Traceability Matrix (RTM)
## Enterprise Digital Transformation & Business Process Optimization

| Document control | Value |
|---|---|
| ID | BA-RTM-010 |
| Portfolio | Asem Makahleh |
| Version | 1.0 |
| Status | Proposed baseline; verification pending |
| Sources | [BRD](BRD.md), [FRD](FRD.md), [SRS](SRS.md), [User Stories](User-Stories.md) |

> Independent simulated consulting case study. No client approval, implementation or executed tests are claimed. UAT identifiers below are reserved for the next deliverable.

## 1. Traceability approach

Each functional requirement is traced backward to its business objective and forward to its technical specification, user story and proposed acceptance test. M = Must; S = Should; C = Could. Coverage means documented linkage, not successful verification.

```mermaid
flowchart LR
 BO[Business objective] --> BR[Business requirement]
 BR --> FR[Functional requirement]
 FR --> SR[System requirement]
 FR --> US[User story]
 US --> UAT[Acceptance test]
 SR --> UAT
 UAT --> EV[Evidence and sign-off]
```

## 2. Functional traceability matrix

| Objective | BR | FR | SR | Story | Priority | Owner | Planned UAT | Expected outcome | Status |
|---|---|---|---|---|---|---|---|---|---|
| BO-03 | BR-01 | FR-01 | SR-01 | US-01 | M | Client services | UAT-01 | Missing mandatory fields prevent activation | Not run |
| BO-03 | BR-01 | FR-02 | SR-01 | US-02 | M | Client services | UAT-02 | Duplicate candidate remains pending until reviewed | Not run |
| BO-03, BO-08 | BR-02 | FR-03 | SR-02 | US-03 | M | Sales director | UAT-03 | Active opportunity without owner is rejected | Not run |
| BO-03, BO-08 | BR-02 | FR-04 | SR-02 | US-04 | M | Sales director | UAT-04 | Closed-lost opportunity requires reason; history remains visible | Not run |
| BO-01, BO-07 | BR-03 | FR-05 | SR-03 | US-05 | M | COO | UAT-05 | Incomplete engagement cannot be submitted | Not run |
| BO-01, BO-07 | BR-03 | FR-06 | SR-03 | US-06 | M | COO | UAT-06 | Pending or rejected engagement cannot activate project | Not run |
| BO-02, BO-05 | BR-04 | FR-07 | SR-04 | US-07 | M | PMO | UAT-07 | Authorized manager can update milestone and see history | Not run |
| BO-02, BO-05 | BR-04 | FR-08 | SR-04 | US-08 | M | PMO | UAT-08 | Results respect engagement permissions | Not run |
| BO-04 | BR-05 | FR-09 | SR-05 | US-09 | M | Resource director | UAT-09 | Available capacity reflects approved working hours and absences | Not run |
| BO-04 | BR-05 | FR-10 | SR-05 | US-10 | M | Resource director | UAT-10 | Conflicting allocation cannot be confirmed without authorized resolution | Not run |
| BO-04, BO-07 | BR-06 | FR-11 | SR-06 | US-11 | M | Resource director | UAT-11 | Invalid hours or unauthorized project rejected | Not run |
| BO-04, BO-07 | BR-06 | FR-12 | SR-06 | US-12 | M | Resource director | UAT-12 | Approved time cannot be silently overwritten | Not run |
| BO-03, BO-05 | BR-07 | FR-13 | SR-07 | US-13 | M | CFO | UAT-13 | Replaying identical source record does not duplicate totals | Not run |
| BO-03, BO-05 | BR-07 | FR-14 | SR-07 | US-14 | M | CFO | UAT-14 | Mismatch prevents publication of affected period | Not run |
| BO-05, BO-06 | BR-08 | FR-15 | SR-08 | US-15 | M | CFO | UAT-15 | Revenue minus cost matches reconciled source values | Not run |
| BO-05, BO-06 | BR-08 | FR-16 | SR-08 | US-16 | M | CFO | UAT-16 | Missing budget displays unavailable, not zero variance | Not run |
| BO-01, BO-07 | BR-09 | FR-17 | SR-09 | US-17 | M | COO | UAT-17 | Request with no matching rule enters exception queue | Not run |
| BO-01, BO-07 | BR-09 | FR-18 | SR-09 | US-18 | M | COO | UAT-18 | Requester cannot approve own critical request | Not run |
| BO-01 | BR-10 | FR-19 | SR-10 | US-19 | S | COO | UAT-19 | Overdue request is visible; notification outcome recorded | Not run |
| BO-05, BO-06 | BR-11 | FR-20 | SR-11 | US-20 | M | Executive sponsor | UAT-20 | KPI reconciles to approved inputs | Not run |
| BO-05, BO-06 | BR-11 | FR-21 | SR-11 | US-21 | M | Executive sponsor | UAT-21 | Export cannot expose unauthorized records | Not run |
| BO-07 | BR-12 | FR-22 | SR-12 | US-22 | M | CIO | UAT-22 | Direct unauthorized record access denied | Not run |
| BO-07 | BR-12 | FR-23 | SR-12 | US-23 | M | CIO | UAT-23 | Revoked permission prevents subsequent protected requests | Not run |
| BO-07 | BR-13 | FR-24 | SR-13 | US-24 | M | Compliance | UAT-24 | Ordinary users cannot edit audit history | Not run |
| BO-03 | BR-14 | FR-25 | SR-14 | US-25 | M | Data owner | UAT-25 | Invalid record cannot enter approved reporting dataset | Not run |
| BO-03 | BR-15 | FR-26 | SR-15 | US-26 | M | CIO | UAT-26 | Batch requires reconciliation and authorized sign-off before activation | Not run |
| BO-08 | BR-16 | FR-27 | SR-16 | US-27 | S | Client services | UAT-27 | Survey result is included once in agreed satisfaction measure | Not run |
| BO-02, BO-06 | BR-17 | FR-28 | SR-17 | US-28 | M | COO | UAT-28 | Release checklist identifies training and handover status | Not run |
| BO-02 | BR-18 | FR-29 | SR-18 | US-29 | C | CIO | UAT-29 | Disabled feature cannot transmit client information externally | Not run |

## 3. Non-functional traceability

| BRD expectation | SRS specification | Target | Proposed verification | Evidence ID | Status |
|---|---|---|---|---|---|
| NFR-01 | SN-01 | 99.5% monthly availability excluding agreed maintenance | Monitoring and agreed downtime calculation | NVT-01 | Not run |
| NFR-02 | SN-02 | p95 <=3 seconds for agreed common transactions at 100 concurrent users | Representative load test | NVT-02 | Not run |
| NFR-03 | SN-03 | Encryption in transit and at rest | Configuration and security review | NVT-03 | Not run |
| NFR-04 | SN-04 | RTO <=8 hours; RPO <=24 hours | Backup restoration exercise | NVT-04 | Not run |
| NFR-05 | SN-05 | Responsive, keyboard-accessible desktop workflows | Accessibility and usability review | NVT-05 | Not run |
| NFR-06 | SN-06 | Applicable privacy and cybersecurity controls | Legal and security approval | NVT-06 | Not run |
| NFR-07 | SN-07 | Monitored integrations with retry and exception handling | Failure injection and recovery test | NVT-07 | Not run |

## 4. Business requirement coverage

| BR | Functional requirements | Coverage |
|---|---|---|
| BR-01 | FR-01, FR-02 | Mapped |
| BR-02 | FR-03, FR-04 | Mapped |
| BR-03 | FR-05, FR-06 | Mapped |
| BR-04 | FR-07, FR-08 | Mapped |
| BR-05 | FR-09, FR-10 | Mapped |
| BR-06 | FR-11, FR-12 | Mapped |
| BR-07 | FR-13, FR-14 | Mapped |
| BR-08 | FR-15, FR-16 | Mapped |
| BR-09 | FR-17, FR-18 | Mapped |
| BR-10 | FR-19 | Mapped |
| BR-11 | FR-20, FR-21 | Mapped |
| BR-12 | FR-22, FR-23 | Mapped |
| BR-13 | FR-24 | Mapped |
| BR-14 | FR-25 | Mapped |
| BR-15 | FR-26 | Mapped |
| BR-16 | FR-27 | Mapped |
| BR-17 | FR-28 | Mapped |
| BR-18 | FR-29 | Mapped |

## 5. Coverage and readiness

| Measure | Result |
|---|---:|
| Business requirements with functional links | 18/18 (100%) |
| Functional requirements with system and story links | 29/29 (100%) |
| Non-functional expectations with technical links | 7/7 (100%) |
| Functional acceptance tests executed | 0/29 |
| Non-functional verifications executed | 0/7 |

The mapping was checked against the supplied document identifiers. Test coverage is planned; the UAT catalogue and evidence remain outstanding. No requirement is accepted merely because it appears in this matrix.

## 6. Cross-cutting verification

| Scenario | Linked requirements | Required evidence |
|---|---|---|
| Engagement approval to activation | FR-05, FR-06, FR-17, FR-18, FR-24 | Approved decision, owner assignment, audit event; denied self-approval |
| Financial import to dashboard | FR-13, FR-14, FR-15, FR-16, FR-20, FR-21 | Reconciled totals, replay check, variance and scoped export |
| Resource allocation to approved time | FR-09, FR-10, FR-11, FR-12 | Capacity conflict resolution and versioned approved time |
| Access revocation and audit | FR-22, FR-23, FR-24 | Denied subsequent request and protected audit record |
| AI disabled by default | FR-29 | No external client-data transmission while disabled |

## 7. Change control and release gates

Record changes with rationale, owner, affected IDs, impact and approval. Update BRD, FRD, SRS, stories and test catalogue together. Retire identifiers rather than reusing them. Maintain a versioned baseline.

Before release, obtain business owner acceptance for all Must requirements, resolve critical security defects, reconcile financial reports, and complete training and handover. Should/Could deferrals require documented agreement. Legal and critical security obligations cannot be waived by ordinary change approval.

## 8. Evidence register template

| Test ID | Build/version | Execution date | Actual result | Evidence link | Defect ID | Reviewer |
|---|---|---|---|---|---|---|
| UAT-01 | Pending | Pending | Not run | Pending | Pending | Pending |

Use one evidence record per execution, including retests. Record failed tests and remediation rather than overwriting historical outcomes.

Next deliverable: UAT.md, using the reserved UAT-01 through UAT-29 identifiers and separate non-functional verification references.
