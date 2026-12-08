# Project Risk Register & Management Framework
## Enterprise Digital Transformation & Business Process Optimization

| Document control | Value |
|---|---|
| Reference | BA-RISK-012 |
| Portfolio | Asem Makahleh |
| Version | 1.0 |
| Status | Proposed baseline; pending validation |
| Related documents | [Business Case](Business-Case.md), [BRD](BRD.md), [Gap Analysis](Gap-Analysis.md), [Stakeholder Analysis](Stakeholder-Analysis.md), [SRS](SRS.md), [RTM](RTM.md), [UAT](UAT.md) |

> Independent simulated consulting case. Risk scores, owners, thresholds and residual estimates are proposed planning assumptions, not observed incidents or approved assessments.

## 1. Risk assessment methodology

Probability (P) and impact (I) are scored from 1 to 5. Score = P × I. Impact is the highest credible consequence across cost, schedule, operations, security, compliance and benefits. Scores are ordinal prioritization aids, not statistical probabilities.

| Rating | Probability | Impact |
|---|---|---|
| 1 | Rare | Negligible; routine correction |
| 2 | Unlikely | Minor; localized disruption |
| 3 | Possible | Moderate; milestone or KPI at risk |
| 4 | Likely | Major; significant rework or business disruption |
| 5 | Almost certain | Severe; release, legal compliance or business continuity threatened |

| Score | Classification | Treatment |
|---|---|---|
| 1–4 | Low | Monitor |
| 5–9 | Medium | Named owner and scheduled review |
| 10–15 | High | Active treatment and weekly review |
| 16–25 | Critical | Immediate escalation and treatment before affected gate |

## 2. Risk register

All risks are initially Open. Residual scores are targets conditional on successful mitigation and verification. Owners are proposed accountable roles, not named individuals.

| ID | Cause, event and consequence | Category | P | I | Score | Owner | Response and preventive action | Residual P×I | Traceability |
|---|---|---|---:|---:|---:|---|---|---|---|
| R-01 | Unclear authority delays approval decisions and baseline sign-off | Governance | 4 | 4 | 16 | COO | Mitigate: confirm delegation, decision calendar and escalation | 2×4=8 | BR-03, BR-09; DEC-02 |
| R-02 | Uncontrolled scope changes increase cost and delay delivery | Scope | 4 | 4 | 16 | Sponsor | Mitigate: baseline requirements, assess impacts and approve changes | 2×4=8 | BR-01–18; RTM |
| R-03 | Duplicate or incomplete client data undermines reporting accuracy | Data | 4 | 4 | 16 | Data owner | Mitigate: profiling, unique IDs, remediation and quality gates | 2×4=8 | G-01, G-11; UAT-01, UAT-02, UAT-25 |
| R-04 | Incorrect legacy migration causes missing or corrupted records | Migration | 3 | 5 | 15 | CIO | Mitigate: trial migration, reconciliation, backups and rollback rehearsal | 1×5=5 | BR-15; UAT-26 |
| R-05 | Ledger integration failure produces inaccurate project financials | Integration | 4 | 5 | 20 | CFO | Mitigate: source mapping, idempotent imports, exception queue and reconciliation | 2×5=10 | BR-07, BR-08; UAT-13–16; NVT-07 |
| R-06 | Weak access controls expose confidential client or employee data | Security | 3 | 5 | 15 | CIO | Mitigate: deny by default, scoped access, encryption and negative tests | 1×5=5 | BR-12; UAT-22, UAT-23; NVT-03 |
| R-07 | Incomplete audit records prevent evidence of decisions and changes | Compliance | 3 | 5 | 15 | Compliance lead | Mitigate: protected logs, event coverage review and retention approval | 1×5=5 | BR-13; UAT-24 |
| R-08 | Staff resist standardized time capture, reducing adoption and utilization benefits | Change | 4 | 4 | 16 | Resource director | Mitigate: prototype involvement, champions, training and adoption monitoring | 2×4=8 | G-06, G-13; BR-06, BR-17 |
| R-09 | Office-specific process exceptions fragment the target operating model | Operations | 4 | 3 | 12 | COO | Mitigate: standard core workflows and governed exception approval | 2×3=6 | BR-03, BR-09 |
| R-10 | Incorrect capacity data causes over-allocation and delivery delays | Operations | 3 | 4 | 12 | Resource director | Mitigate: validate availability and record approved conflicts | 2×3=6 | BR-05; UAT-09, UAT-10 |
| R-11 | Slow response or outages disrupt core workflows | Technology | 3 | 4 | 12 | CIO | Mitigate: representative load tests, monitoring and recovery exercises | 2×4=8 | NVT-01, NVT-02, NVT-04 |
| R-12 | Unavailable integration specialists delay interface delivery | Resources | 3 | 4 | 12 | CIO | Mitigate: secure access and named backups before development | 2×3=6 | DEC-03; NVT-07 |
| R-13 | Unapproved hosting or retention conflicts with applicable privacy obligations | Regulatory | 3 | 5 | 15 | Compliance lead | Avoid: prohibit production data until legal and security clearance | 1×5=5 | DEC-04; NVT-06 |
| R-14 | AI pilot transmits confidential information or generates unreliable outputs | AI | 3 | 5 | 15 | CIO | Avoid exposure: disable by default; require privacy approval and human review | 1×5=5 | BR-18; UAT-29 |
| R-15 | Benefits are overstated or double counted, weakening investment justification | Financial | 4 | 4 | 16 | CFO | Mitigate: validate baselines, benefit attribution and actual realization | 2×4=8 | BO-01–08; DEC-01 |
| R-16 | Critical defects remain unresolved at release | Delivery | 3 | 5 | 15 | COO | Avoid premature release: enforce UAT and security gates | 1×5=5 | RTM; UAT |
| R-17 | Insufficient training or support handover disrupts operations | Readiness | 3 | 4 | 12 | COO | Mitigate: role-based training, support runbooks and handover sign-off | 2×3=6 | BR-17; UAT-28 |
| R-18 | Inaccessible workflows exclude users or create manual workarounds | Usability | 3 | 3 | 9 | CIO | Mitigate: keyboard and responsive workflow reviews with users | 1×3=3 | NVT-05 |

## 3. Inherent risk heat map

Rows represent probability; columns represent impact. Cells contain risk IDs rather than counts.

| P / I | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| 5 | — | — | — | — | — |
| 4 | — | — | R-09 | R-01, R-02, R-03, R-08, R-15 | R-05 |
| 3 | — | — | R-18 | R-10, R-11, R-12, R-17 | R-04, R-06, R-07, R-13, R-14, R-16 |
| 2 | — | — | — | — | — |
| 1 | — | — | — | — | — |

## 4. Trigger and contingency plan

| Risk | Proposed trigger | Contingency | Decision authority |
|---|---|---|---|
| R-01 | Critical decision overdue by two business days | Convene delegated decision maker; replan affected work | Sponsor |
| R-02 | Unapproved change affects baseline | Freeze affected work; submit change request | Sponsor |
| R-03/R-04 | Migration reconciliation fails agreed tolerance | Stop cutover; restore validated baseline and remediate | CIO / data owner |
| R-05 | Unexplained financial discrepancy or failed import | Quarantine batch; reconcile against ledger; retain approved reporting | CFO |
| R-06/R-13/R-14 | Suspected unauthorized disclosure | Contain access, preserve evidence and invoke incident response | CIO / Compliance lead |
| R-08 | Adoption falls below agreed pilot threshold | Extend pilot and targeted coaching; investigate barriers | Resource director |
| R-11 | Availability, performance or recovery test fails | Remediate and repeat verification before release | CIO |
| R-15 | Forecast benefits fall below approved business case | Reforecast costs and benefits; reconsider scope or investment | Sponsor / CFO |
| R-16/R-17 | Mandatory release criterion fails | No-go; assign remediation and repeat readiness review | Sponsor |

## 5. Financial sensitivity

Baseline assumptions: initial investment SAR 950,000; annual operating cost SAR 300,000; annual gross benefits SAR 1,200,000. Three-year undiscounted ROI = (three-year gross benefits − three-year total costs) / three-year total costs. No ramp-up, tax, discounting or terminal value is modeled here.

| Scenario | Initial cost | Annual gross benefit | Three-year net benefit | ROI |
|---|---:|---:|---:|---:|
| Baseline | 950,000 | 1,200,000 | 1,750,000 | 94.59% |
| Benefits 25% lower | 950,000 | 900,000 | 850,000 | 45.95% |
| Initial cost 20% higher | 1,140,000 | 1,200,000 | 1,560,000 | 76.47% |
| Combined downside | 1,140,000 | 900,000 | 660,000 | 32.35% |

These scenarios illustrate exposure; they are not forecasts. Annual operating cost is held constant. CFO must validate the benefit model and prevent double counting of labor savings and utilization improvements.

## 6. Risk governance and escalation

```mermaid
flowchart TD
 A[Identify risk] --> B[Assess probability and impact]
 B --> C[Assign owner and response]
 C --> D{Critical or gate blocker?}
 D -->|Yes| E[Escalate to sponsor and relevant control owner]
 D -->|No| F[Track in scheduled review]
 E --> G[Implement treatment]
 F --> G
 G --> H[Verify evidence and reassess residual risk]
 H --> I{Acceptable and authorized?}
 I -->|No| C
 I -->|Yes| J[Accept or close with evidence]
```

- Project manager maintains the register and follows up on overdue actions; business analyst assesses requirement and test impacts.
- Critical risks are escalated immediately; high risks are reviewed weekly; medium and low risks at least monthly and at phase gates.
- The sponsor approves material business risk acceptance with relevant control-owner concurrence. Legal and critical security obligations cannot be waived through risk acceptance.
- A realized risk becomes an issue with an incident/issue identifier, owner, impact and corrective action; the original risk remains traceable.
- Changes to risk treatment affecting scope, cost or requirements follow the BRD change-control process.

## 7. Release and benefits assurance

Release requires acceptance of all Must requirements, critical UAT scenarios passed, no unresolved critical security defects, approved financial reconciliation, and completed training and support handover. A low residual score does not replace evidence or mandatory gates.

Review benefits at 30, 90 and 180 days after release against BO-01 through BO-08. Reopen risks when adoption, data quality, financial reconciliation or benefit trends deteriorate. Risk R-05 retains a proposed High residual score and requires explicit finance review and continuing controls.

## 8. Risk monitoring template

| Risk ID | Review date | Action owner | Due date | Evidence | Actual residual P/I | Status | Acceptance authority |
|---|---|---|---|---|---|---|---|
| R-01 | Pending | COO | TBD | Pending | Not assessed | Open | Pending |

Proposed dashboard metrics: open Critical/High risks, overdue mitigation actions, unassigned risks, unresolved gate blockers, and residual exposure trend. No actual execution data is available in this simulated case.

## 9. Next deliverable

The KPI Framework will define measurement methods, data sources, accountability and benefits realization for the eight business objectives.
