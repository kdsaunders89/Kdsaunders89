# Corvantis Enterprise Cybersecurity Risk Register

This workstream documents how Corvantis Corporation identifies, evaluates, prioritizes, assigns, and treats cybersecurity and operational risks. The register connects technical and business risks to accountable owners, treatment actions, target dates, and residual-risk decisions.

> **Scenario notice:** Corvantis Corporation and all associated personnel, systems, risks, and records are fictional and created for portfolio demonstration purposes.

## Risk Register Overview

The current register contains six documented risk scenarios across three categories:

| Risk ID | Risk scenario | Category | Inherent score | Inherent level | Treatment owner |
|---|---|---|---:|---|---|
| RISK-001 | Unpatched vulnerability on an internet-facing server | Security | 20 | High | J. Smith |
| RISK-002 | Critical software support depends on a financially vulnerable vendor | Third-Party | 8 | Medium | M. Torres |
| RISK-003 | Aging office Wi-Fi router could fail and disrupt work | Operational | 3 | Low | Facilities |
| RISK-004 | Outdated Database Server 02 software could expose customer data | Security | 20 | High | IT Infrastructure Manager |
| RISK-005 | Windows application server is running outdated patches | Security | 20 | High | IT Infrastructure Manager |
| RISK-006 | MFA is not fully implemented across business systems and applications | Security | 15 | High | IT Department |

The register captures the risk description, category, root cause, likelihood, impact, inherent score and level, existing controls, response strategy, treatment plan, assigned owner, target date, status, residual likelihood and impact, residual score and level, and last review date.

## Risk Assessment and Scoring

Each risk is evaluated using a 1–5 likelihood scale and a 1–5 impact scale. The inherent risk score is calculated before treatment:

**Risk Score = Likelihood × Impact**

| Score | Risk level |
|---:|---|
| 1–7 | Low |
| 8–14 | Medium |
| 15–25 | High |

The scoring matrix provides a consistent basis for comparing risks and prioritizing treatment. Likelihood represents the assessed chance of the event occurring; impact represents the potential severity to Corvantis's operations, systems, information, or business objectives.

## Current Risk Profile

Based on the six entries currently documented:

- **Inherent risk:** 4 High, 1 Medium, and 1 Low.
- **Residual risk:** 4 Medium and 2 Low.
- **Treatment status:** 4 risks are In Progress and 2 are Open.
- **Response strategies:** Five risks are assigned a Mitigate response; one is assigned Accept.

Residual scores are recorded after considering the planned or existing treatment measures. The register therefore provides visibility into both initial exposure and the risk expected to remain after treatment.

## Risk Treatment Examples

The register translates each risk into a practical response:

- **Internet-facing server vulnerability:** Accelerate the patching service-level target to 14 days for critical CVEs.
- **Third-party dependency:** Identify and assess a backup vendor and negotiate longer-term support.
- **Aging office router:** Plan replacement of the aging device; the current response is risk acceptance.
- **Database Server 02 exposure:** Apply security patches, validate remediation, and conduct follow-up vulnerability scans.
- **Outdated Windows application server:** Apply approved server configurations and strengthen endpoint monitoring.
- **Incomplete MFA coverage:** Enable MFA for users accessing business systems, both remotely and on site.

Each entry has an assigned owner and target date to support accountability and follow-through.

## Plan of Action & Milestones (POA&M)

The POA&M translates the six identified risks into assigned corrective actions and measurable milestones. Each POA&M item is linked to its corresponding risk ID so remediation can be traced back to the risk register.

| POA&M ID | Related risk | Corrective action | Milestone | Responsible party | Original target date | Revised target date | Status |
|---|---|---|---|---|---|---|---|
| POA&M-001 | RISK-001 | Apply security patches and reduce exposure to known vulnerabilities. | Identify and verify outstanding critical vulnerabilities. | J. Smith | 2026-03-01 | To be confirmed | In Progress |
| POA&M-002 | RISK-002 | Identify and evaluate backup vendors and establish an alternative support agreement. | Complete vendor assessment and identify an approved backup vendor. | M. Torres | 2026-05-15 | To be confirmed | Open |
| POA&M-003 | RISK-003 | Replace the aging Wi-Fi router with a supported device and verify network connectivity. | Approve replacement and complete installation and connectivity testing. | Facilities | 2026-04-01 | To be confirmed | Open |
| POA&M-004 | RISK-004 | Apply security patches to Database Server 02 and validate remediation through vulnerability scanning. | Identify outdated software, apply patches, and complete follow-up vulnerability scans. | IT Infrastructure Manager | 2026-11-12 | To be confirmed | In Progress |
| POA&M-005 | RISK-005 | Apply approved Windows server patches and strengthen endpoint security monitoring. | Complete patch installation and verify server security configurations. | IT Infrastructure Manager | 2026-11-12 | To be confirmed | In Progress |
| POA&M-006 | RISK-006 | Implement MFA across business systems and applications for remote and on-site users. | Identify systems without MFA, enable enforcement, and verify user enrollment. | IT Department | 2026-11-16 | To be confirmed | In Progress |

### POA&M Status Summary

The six corrective actions currently have the following recorded statuses:

- **4 In Progress:** POA&M-001, POA&M-004, POA&M-005, and POA&M-006.
- **2 Open:** POA&M-002 and POA&M-003.
- **Revised target dates:** All six are listed as **To be confirmed**; no revised dates have been established in the current plan.

The status values align with the corresponding risk entries. The POA&M-003 router replacement is a planned improvement associated with a risk currently recorded as accepted; documenting the action does not change that risk response decision.

The POA&M supports accountability by identifying the responsible party, original target date, corrective action, and milestone for each item. Completion should be supported by appropriate evidence, such as patch reports, vulnerability scan results, vendor assessment records, connectivity test results, or MFA enrollment and enforcement reports. These are examples of evidence to collect; they are not represented as completed in the current plan.

## Governance and Ongoing Review

Risk ownership, treatment decisions, target dates, status, and last-reviewed dates support ongoing oversight. Risk owners are accountable for progressing assigned treatment activities, while review information helps maintain visibility into changes in risk exposure.

The workbook is organized into three worksheets:

1. **Risk Register** — risk identification, analysis, ownership, treatment, and residual-risk tracking.
2. **POA&M** — corrective-action planning, milestones, responsible parties, target dates, status, and evidence needed to verify completion.
3. **Scoring Matrix** — consistent likelihood, impact, and risk-level criteria.

## Portfolio Context

This is Workstream 2 of the Corvantis Information Security Management Program. It demonstrates how an organization can turn identified cybersecurity and operational concerns into prioritized, owned, and trackable risk-treatment activities.

[**View or download the Corvantis Enterprise Risk Register workbook (.xlsx)**](./Corvantis-Enterprise-Risk-Register.xlsx)
