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

The POA&M worksheet supports remediation tracking by documenting security weaknesses, corrective actions, milestones, responsible parties, target dates, status, completion evidence, validation, and closure.

The POA&M complements the risk register: the register records and prioritizes risk, while the POA&M tracks the corrective work intended to address identified weaknesses. This provides a way to monitor remediation progress and verify whether actions have been completed.

## Governance and Ongoing Review

Risk ownership, treatment decisions, target dates, status, and last-reviewed dates support ongoing oversight. Risk owners are accountable for progressing assigned treatment activities, while review information helps maintain visibility into changes in risk exposure.

The workbook is organized into three worksheets:

1. **Risk Register** — risk identification, analysis, ownership, treatment, and residual-risk tracking.
2. **POA&M** — corrective-action planning, milestones, evidence, validation, and closure.
3. **Scoring Matrix** — consistent likelihood, impact, and risk-level criteria.

## Portfolio Context

This is Workstream 2 of the Corvantis Information Security Management Program. It demonstrates how an organization can turn identified cybersecurity and operational concerns into prioritized, owned, and trackable risk-treatment activities.

[**View or download the Corvantis Enterprise Risk Register workbook (.xlsx)**](./Corvantis-Enterprise-Risk-Register.xlsx)
