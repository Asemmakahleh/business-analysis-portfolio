# KPI Framework

**Enterprise Digital Transformation | Business Analysis Portfolio**  
**Prepared by:** Asem Makahleh  
**Status:** Proposed measurement framework — simulated case study

## 1. Purpose

Define how business owners will measure operational improvement, adoption, control effectiveness and financial benefits. Baselines and targets are scenario assumptions, not observed results. Validate definitions and baselines with the CFO and COO under DEC-01 before implementation.

## 2. Strategic KPI scorecard

| KPI | Objective | Measure | Baseline | Target | Accountable owner | Frequency |
|---|---|---|---:|---:|---|---|
| KPI-01 | BO-01 | Approval cycle | 5 business days | 3 business days | COO | Weekly |
| KPI-02 | BO-02 | Administrative effort | 1,000 h/month | 400 h/month | COO | Monthly |
| KPI-03 | BO-03 | Data accuracy | 82% | ≥95% | Data owner | Monthly |
| KPI-04 | BO-04 | Billable utilization | 65% | 75% | Resource director | Monthly |
| KPI-05 | BO-05 | Reporting cycle | 5 days | 1 day | CFO | Monthly |
| KPI-06 | BO-06 | Targeted process cost index | 100 | 70 | CFO | Monthly |
| KPI-07 | BO-07 | Audit coverage | 60% | 100% | Compliance lead | Monthly |
| KPI-08 | BO-08 | Client satisfaction | 78% | 90% | Client services director | Quarterly |

## 3. Measurement dictionary

| KPI | Proposed calculation | Source and controls |
|---|---|---|
| KPI-01 | Mean business days from valid submission to final decision | Approval event log; use approved business calendar; report open aging separately; include rejected decisions |
| KPI-02 | Sum of hours spent on defined administrative activities per month | Time records and validated time study; fixed activity taxonomy; reconcile missing records |
| KPI-03 | Correct audited data elements / audited elements × 100 | Stratified sample of client, project and finance records checked against authoritative sources; disclose sample size |
| KPI-04 | Approved billable hours / available productive hours × 100 | Approved timesheets and resource calendars; exclude approved leave from available hours; disclose denominator policy |
| KPI-05 | Elapsed days from reporting period close to approved report publication | Finance close calendar and report approval log; agree calendar convention before baseline validation |
| KPI-06 | Comparable targeted process cost / baseline targeted process cost × 100 | Finance cost ledger and approved allocation rules; normalize for volume and scope changes; report absolute cost alongside index |
| KPI-07 | In-scope auditable events with complete required evidence / all in-scope events × 100 | Independent event inventory reconciled to protected audit log; missing events count as failures |
| KPI-08 | Positive valid survey responses / all valid responses × 100 | Client survey; proposed positive rating is 4 or 5 on a five-point scale; report response rate and sample size |

Zero denominators produce N/A, not zero or 100%. Missing or unvalidated data must be visibly flagged. Do not change metric definitions without owner approval and documented historical restatement.

## 4. Target improvement

| KPI | Required change |
|---|---:|
| Approval cycle | 40% reduction |
| Administrative effort | 60% reduction; 600 hours/month |
| Data accuracy | At least 13 percentage points |
| Billable utilization | 10 percentage points |
| Reporting cycle | 80% reduction |
| Process cost index | 30% reduction |
| Audit coverage | 40 percentage points |
| Client satisfaction | 12 percentage points |

## 5. Requirements alignment

| KPI | Related business requirements | Measurement dependency |
|---|---|---|
| KPI-01 | BR-03, BR-09, BR-10 | Approval timestamps and escalation |
| KPI-02 | BR-01, BR-06, BR-09 | Standard workflows and time capture |
| KPI-03 | BR-01, BR-14, BR-15 | Data quality and migration reconciliation |
| KPI-04 | BR-05, BR-06 | Capacity and approved time |
| KPI-05 | BR-07, BR-08, BR-11 | Reconciled accounting actuals and reporting |
| KPI-06 | BR-08, BR-11 | Cost allocation and reporting |
| KPI-07 | BR-12, BR-13 | Access controls and audit evidence |
| KPI-08 | BR-16 | Feedback capture; interim survey if feature deferred |

BR-11 supports governed KPI dashboards. These are proposed business-level measurement relationships, not a replacement for the detailed RTM.

## 6. Leading indicators

| Indicator | Proposed threshold | Owner | Action if missed |
|---|---:|---|---|
| Active eligible users per week | ≥90% | COO | Investigate access and adoption barriers |
| Required training completion | 100% before go-live | Process owners | Complete training before release |
| On-time timesheet submissions | ≥95% | Resource director | Review reminders and manager follow-up |
| Integration reconciliation exceptions | 0 unresolved critical exceptions | CFO / CIO | Investigate and reconcile before publication |
| Critical security defects | 0 open at release | CIO | Block release |
| Overdue approvals | ≤10% of open approvals | COO | Review workload and delegation |

Thresholds are proposed for stakeholder validation; they do not represent measured performance.

## 7. Executive dashboard design

```mermaid
flowchart LR
    A[CRM and project records] --> E[Governed metric layer]
    B[Time and resource records] --> E
    C[Accounting actuals] --> D[Reconciliation]
    D --> E
    F[Audit and feedback records] --> E
    E --> G[Executive scorecard]
    E --> H[Operational drill-down]
    E --> I[Benefits register]
```

| Dashboard component | Visualization | Decision supported |
|---|---|---|
| Strategic scorecard | KPI cards with baseline, actual, target and status | Executive prioritization |
| Approval performance | Weekly trend and aging distribution | Identify bottlenecks |
| Utilization | Business-unit bar chart and capacity trend | Resource allocation |
| Data quality | Accuracy trend and exception breakdown | Remediation priorities |
| Finance | Actual vs target trend and variance waterfall | Cost and benefit review |
| Audit | Coverage trend and missing evidence count | Control remediation |
| Client experience | Satisfaction trend with response counts | Service improvement |

Apply role-based access, business-unit filters, reporting period, last refresh time and drill-down to authorized evidence. Suppress unnecessary personal information. No fabricated actuals should appear on dashboards.

## 8. Status rules

For each strategic KPI, calculate progress = (actual − baseline) / (target − baseline) × 100. This works for both increasing and decreasing targets. Use the validated target if the baseline changes. Proposed final-target status: Green ≥100%; Amber 75% to <100%; Red <75%; Grey if data unavailable or invalid. Before the final target date, assess against an approved interim trajectory rather than treating all below-target values as failure. Audit and security release gates override aggregate status.

## 9. Financial benefits realization

| Business case input | Scenario amount (SAR) |
|---|---:|
| Initial investment | 950,000 |
| Annual operating cost | 300,000 |
| Annual gross benefits at full realization | 1,200,000 |
| Annual net benefits | 900,000 |
| Three-year total cost | 1,850,000 |
| Three-year gross benefits | 3,600,000 |
| Three-year net value | 1,750,000 |
| Three-year undiscounted ROI | 94.59% |

ROI = (gross benefits − total costs) / total costs × 100. The scenario assumes full annual benefits for three years; it is not a forecast of actual cash flows. Simple payback under immediate full annual net benefits is approximately 12.67 months. Ramp-up, taxes, discounting and timing of cash flows are excluded.

| Gross benefit realization | Annual gross benefits | Three-year ROI |
|---|---:|---:|
| 50% | 600,000 | -2.70% |
| 75% | 900,000 | 45.95% |
| 100% | 1,200,000 | 94.59% |

Three-year break-even requires annual gross benefits of approximately SAR 616,667 (51.39% of planned gross benefits), assuming unchanged costs and equal annual realization.

### Benefit attribution controls

- Administrative time released is capacity improvement, not automatically cash savings. Monetize only verified cost reductions or incremental contribution.
- Billable utilization benefits require evidence of incremental billable work and contribution margin.
- Avoid double counting time savings, utilization gains and process cost reductions.
- CFO validates realized benefits against an approved baseline and records attribution, evidence and one-time versus recurring classification.
- Maintain a benefits register with benefit ID, owner, linked KPI, expected value, actual value, evidence, review date and approval status.

## 10. Governance and review cadence

| Milestone | Review | Accountable decision maker |
|---|---|---|
| Before implementation | Confirm definitions, baseline window, sources and targets | CFO and COO for their respective domains |
| Before go-live | Validate metric calculations, permissions and data reconciliation | Relevant KPI owners |
| 30 days after go-live | Adoption, data completeness and operational stability | COO |
| 90 days after go-live | KPI trends, corrective actions and early benefits | COO and CFO |
| 180 days after go-live | Benefits realization and target reassessment | Executive sponsor |

Data stewards investigate exceptions; KPI owners approve corrective actions; the executive sponsor resolves cross-functional trade-offs. Record each action, owner, due date and evidence of closure. Changes to targets require formal approval, not retrospective adjustment to conceal underperformance.

## 11. Measurement validation checklist

- [ ] Baseline period and metric definitions approved.
- [ ] Source records reconciled and completeness verified.
- [ ] Calculations tested against independently computed samples.
- [ ] Missing data and zero denominators handled correctly.
- [ ] Role-based dashboard access verified.
- [ ] Reporting refresh and audit evidence verified.
- [ ] Financial benefits reconciled without double counting.
- [ ] Business owners approve measurement readiness.

## 12. Portfolio context

Related documents: [Business Case](Business-Case.md), [BRD](BRD.md), [FRD](FRD.md), [RTM](RTM.md), [UAT](UAT.md), [Risk Register](Risk-Register.md).

This independent simulated case study demonstrates KPI design and benefits realization planning. No production data, dashboard deployment, stakeholder approval or executed validation is claimed.
