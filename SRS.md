# Software Requirements Specification (SRS)
## Enterprise Digital Transformation & Business Process Optimization

| Document control | Value |
|---|---|
| ID | BA-SRS-004 |
| Portfolio | Asem Makahleh |
| Version | 1.0 |
| Status | Proposed technical baseline |
| References | [Business Case](Business-Case.md) · [BRD](BRD.md) · [FRD](FRD.md) |

> Independent simulated consulting case study. Architecture and acceptance criteria are proposed, not deployed or validated. No affiliation with Deloitte or any other consulting firm is implied.

## 1. Purpose and scope

Specify a secure integrated platform for a hypothetical consulting organization with 250 employees, six business units, four offices, 180 active clients, 120 annual projects and approximately 3,000 monthly workflow transactions. Existing accounting and payroll remain authoritative. The solution supports CRM, engagements, projects, capacity, time capture, approvals, reconciliation, reporting and governance. Autonomous AI decisions are excluded.

## 2. Proposed architecture

A modular web application with a relational database and asynchronous integration workers is proposed to reduce operational complexity at the assumed scale. Technology selection remains subject to CIO approval.

```mermaid
flowchart TD
 U[Authorized users] --> W[Web application]
 W --> API[Application API]
 ID[Identity provider] --> API
 API --> DB[(Relational database)]
 API --> Q[Durable job queue]
 Q --> WK[Integration worker]
 HR[HR source] --> WK
 FIN[Accounting source] --> WK
 WK --> DB
 API --> AUD[Protected audit store]
 WK --> AUD
 DB --> R[Governed reporting views]
 R --> API
```

All application and worker access must use least privilege. Reporting views are not exposed directly to end users. Integration credentials are stored outside source code.

## 3. System requirements and traceability

| ID | FRD reference | Technical requirement | Planned verification |
|---|---|---|---|
| SR-01 | FR-01, FR-02 | Generate immutable client IDs; normalize legal names and route duplicate candidates to review before activation | Duplicate and concurrent creation tests |
| SR-02 | FR-03, FR-04 | Validate client, owner, stage, currency and value; retain stage history and closure reason | Invalid input and transition tests |
| SR-03 | FR-05, FR-06 | Enforce engagement approval and assigned project owner in an atomic activation transaction | Pending engagement and concurrent activation tests |
| SR-04 | FR-07, FR-08 | Persist milestone history and provide paginated, scope-filtered project queries | History and cross-scope tests |
| SR-05 | FR-09, FR-10 | Calculate capacity from approved HR hours, absences and allocations; lock or version capacity records during confirmation | Concurrent overbooking test |
| SR-06 | FR-11, FR-12 | Validate time records and enforce timesheet state transitions; preserve approved versions | Invalid hours and correction tests |
| SR-07 | FR-13, FR-14 | Stage financial imports; enforce source-reference uniqueness; reconcile control totals before publication | Replay and mismatch tests |
| SR-08 | FR-15, FR-16 | Calculate profitability and budget variance using reconciled data, decimal arithmetic and consistent currency/period | Known-value calculation tests |
| SR-09 | FR-17, FR-18 | Resolve versioned authority rules; enforce separation of duties and valid delegation at decision time | Self-approval and expired delegation tests |
| SR-10 | FR-19 | Schedule reminders using configured business calendars; deduplicate notification jobs and record delivery outcome | Overdue and retry tests |
| SR-11 | FR-20, FR-21 | Serve versioned KPI definitions, refresh timestamps and authorized drill-down/export | KPI reconciliation and export access tests |
| SR-12 | FR-22, FR-23 | Apply server-side role and object-scope checks to every protected operation; re-evaluate revoked access | Direct API and revocation tests |
| SR-13 | FR-24 | Append attributable audit events for critical actions; deny ordinary users update/delete privileges | Audit completeness and tampering tests |
| SR-14 | FR-25 | Validate incoming records and quarantine invalid entries in an assigned remediation queue | Invalid record and reassignment tests |
| SR-15 | FR-26 | Stage migration batches with source-to-target mapping, control totals and authorized release | Reconciliation and rollback rehearsal |
| SR-16 | FR-27 | Associate feedback with authorized engagements and enforce one response per defined survey invitation | Duplicate and scope tests |
| SR-17 | FR-28 | Maintain training completion and support ownership records for release readiness | Handover checklist review |
| SR-18 | FR-29 | Disable AI integration by default; require approved privacy controls and human review before enabling | Disabled-feature network and permission tests |

## 4. Logical data model

```mermaid
erDiagram
 CLIENT ||--o{ OPPORTUNITY : owns
 CLIENT ||--o{ ENGAGEMENT : contracts
 ENGAGEMENT ||--o{ PROJECT : authorizes
 PROJECT ||--o{ MILESTONE : contains
 PROJECT ||--o{ ALLOCATION : receives
 EMPLOYEE ||--o{ ALLOCATION : assigned
 EMPLOYEE ||--o{ TIME_ENTRY : records
 PROJECT ||--o{ TIME_ENTRY : tracks
 PROJECT ||--o{ FINANCIAL_ACTUAL : reconciles
 ENGAGEMENT ||--o{ APPROVAL : requires
 ENGAGEMENT ||--o{ FEEDBACK : receives
```

| Entity | Key and integrity constraints |
|---|---|
| Client | ClientID primary key; legal name, country, owner and status required |
| Opportunity | OpportunityID; valid ClientID; owner and stage required |
| Engagement | EngagementID; valid ClientID; approval status and scope required |
| Project | ProjectID; valid EngagementID; owner, office and unit required |
| Allocation | AllocationID; EmployeeID and ProjectID; positive hours and valid period |
| Time entry | TimeID; EmployeeID and ProjectID; date, hours, billable flag and version |
| Financial actual | Source system + AccountingReference unique; ProjectID, period, decimal amount, currency and type |
| Approval | ApprovalID; object reference, requester, approver, rule version and decision history |
| Audit event | EventID; actor, UTC timestamp, action, object, outcome and correlation ID |

Cardinalities are proposed; engagement-to-project multiplicity and source field lengths require validation. Retention and deletion policies remain subject to DEC-04.

## 5. Proposed interface contracts

| Method and route | Purpose | Required control |
|---|---|---|
| POST /clients | Create client | Client services permission; duplicate validation |
| POST /engagements/{id}/submit | Submit engagement | Object scope; mandatory fields |
| POST /approvals/{id}/decide | Approve, reject or return | Authority, state and separation of duties |
| POST /projects/{id}/activate | Activate project | Approved engagement and assigned owner |
| POST /allocations | Confirm allocation | Capacity and concurrency validation |
| POST /timesheets/{id}/submit | Submit timesheet | Ownership and valid state |
| POST /integrations/financial-batches | Stage accounting actuals | Service identity and idempotency key |
| GET /reports/kpis | Retrieve governed metrics | Role and scope filters |
| GET /audit-events | Review audit history | Compliance permission and scope |

Use JSON, HTTPS and versioned contracts. Return 400 for malformed requests, 401 for unauthenticated requests, 403 or scope-safe 404 for unauthorized access, 409 for state/version conflicts, 422 for business validation failures and 503 for temporary unavailability. Error responses contain a safe message, stable error code and correlation ID, never credentials or stack traces.

## 6. Integration and recovery behavior

- HR: import approved employee capacity and absence records; flag stale or missing capacity rather than assume availability.
- Finance: stage source records, validate mappings, reconcile totals by period and currency, and publish only approved batches. Corrections require authorized versioning.
- Retry transient failures with bounded backoff; quarantine permanent failures for owner review. Replays must not duplicate financial totals or notifications.
- Preserve source timestamps, batch IDs, reconciliation status and error history. Source schemas, cadence and credentials require DEC-03 approval.

## 7. Security and privacy

Authenticate through an approved identity provider; require MFA for privileged roles as a proposed control. Enforce deny-by-default authorization on API, exports and background jobs. Encrypt traffic and stored confidential data. Separate administrative configuration from business approval authority. Record access changes and critical decisions in protected audit storage. Mask sensitive data in operational logs and non-production environments. Validate applicable Saudi PDPL or other jurisdictional requirements before release; no compliance certification is claimed.

## 8. Non-functional requirements

| ID | BRD reference | Proposed target | Verification |
|---|---|---|---|
| SN-01 | NFR-01 | 99.5% monthly availability excluding agreed maintenance | Monitoring and agreed downtime calculation |
| SN-02 | NFR-02 | p95 <=3 seconds for agreed common transactions at 100 concurrent users | Representative load test |
| SN-03 | NFR-03 | Encryption in transit and at rest | Configuration and security review |
| SN-04 | NFR-04 | RTO <=8 hours; RPO <=24 hours | Backup restoration exercise |
| SN-05 | NFR-05 | Responsive, keyboard-accessible desktop workflows | Accessibility and usability review |
| SN-06 | NFR-06 | Applicable privacy and cybersecurity controls | Legal and security approval |
| SN-07 | NFR-07 | Monitored integrations with retry and exception handling | Failure injection and recovery test |

## 9. Reporting rules

Use approved data and versioned KPI definitions. Profitability equals approved revenue minus approved cost. Cost variance equals actual cost minus approved budget; absent budget is unavailable, not zero. Billable utilization equals billable hours divided by available working hours; zero denominator is unavailable. Financial values must not aggregate different currencies without an approved conversion policy. Dashboards expose refresh timestamp and reconciliation status. Business targets remain those in BRD section 2.

## 10. Deployment and release controls

Maintain isolated development, test and production environments; use synthetic test data. Version application, schema and configuration changes. Rehearse migration and restoration before release. Release only after Must requirements, critical UAT, security checks, financial reconciliation, training and support handover are accepted. Define rollback triggers and accountable owners before pilot rollout.

## 11. Open technical decisions

| Decision | Dependency | Owner |
|---|---|---|
| Hosting region, retention and data classification | DEC-04 | CIO / Compliance |
| Identity provider and role provisioning | DEC-04 | CIO |
| API schemas and integration schedules | DEC-03 | CIO / Finance |
| Authority rules and delegation | DEC-02 | COO |
| Capacity calculation and exception policy | DEC-05 | Resource director |
| KPI definitions and baseline validation | DEC-01 | CFO / COO |
| Pilot deployment and rollback authority | DEC-06 | Sponsor |

## 12. Verification status

All 29 FRD requirements are mapped to the 18 proposed system requirements above. Verification methods are planned only. No application build, security assessment, integration test, load test or UAT has been executed for this simulated case. The next traceability and test deliverables should retain the BR, FR and SR identifiers.
