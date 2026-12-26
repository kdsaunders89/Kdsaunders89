# Corvantis Enterprise Cybersecurity Risk Register

This workstream documents how Corvantis Corporation identifies, evaluates, prioritizes, assigns, and treats cybersecurity and operational risks. The register connects technical and business risks to accountable owners, treatment actions, target dates, and residual-risk decisions.

> **Scenario notice:** Corvantis Corporation and all associated personnel, systems, risks, and records are fictional and created for portfolio demonstration purposes.

## Risk Register Overview

The current register contains six documented risk scenarios across three categories. See [Risk Identification](01-Risk-Identification.md) for the individual scenarios and how they are defined:

<img width="2172" height="724" alt="Corvantis Cybersecurity Risk Register" src="https://github.com/user-attachments/assets/725baa70-6673-4be6-a9ec-1a87307e88ae" />


The register captures the risk description, category, root cause, likelihood, impact, inherent score and level, existing controls, response strategy, treatment plan, assigned owner, target date, status, residual likelihood and impact, residual score and level, and last review date. The [Prepare](01-Prepare.md) and [Categorize](02-Categorize.md) pages provide the related RMF context for organizational preparation and system/information categorization. The risk register's scenario ratings are enterprise risk assessments; they are not formal FIPS 199 security categorizations.

## Risk Assessment and Scoring

Each risk is evaluated using a 1–5 likelihood scale and a 1–5 impact scale. The inherent risk score is calculated before treatment:

<img width="1536" height="1024" alt="Risk Scoring Matrix Infographic" src="https://github.com/user-attachments/assets/487720b7-a6e0-4285-8b2c-f600056fe22d" />


The scoring matrix provides a consistent basis for comparing risks and prioritizing treatment. Likelihood represents the assessed chance of the event occurring; impact represents the potential severity to Corvantis's operations, systems, information, or business objectives. See [Risk Analysis and Scoring](02-Risk-Analysis-and-Scoring.md) for the scoring method, thresholds, and recorded inherent ratings.

## Current Risk Profile

Based on the six entries currently documented:

- **Inherent risk:** 4 High, 1 Medium, and 1 Low.
- **Residual risk:** 4 Medium and 2 Low.
- **Treatment status:** 4 risks are In Progress and 2 are Open.
- **Response strategies:** Five risks are assigned a Mitigate response; one is assigned Accept.

Residual scores are recorded after considering the planned or existing treatment measures. The register therefore provides visibility into both initial exposure and the risk expected to remain after treatment. The [Enterprise Risk Profile](06-Enterprise-Risk-Profile.md) summarizes the overall distribution and management priorities.

## Risk Treatment Examples

The register translates each risk into a practical response:

- **Internet-facing server vulnerability:** Accelerate the patching service-level target to 14 days for critical CVEs.
- **Third-party dependency:** Identify and assess a backup vendor and negotiate longer-term support.
- **Aging office router:** Plan replacement of the aging device; the current response is risk acceptance.
- **Database Server 02 exposure:** Apply security patches, validate remediation, and conduct follow-up vulnerability scans.
- **Outdated Windows application server:** Apply approved server configurations and strengthen endpoint monitoring.
- **Incomplete MFA coverage:** Enable MFA for users accessing business systems, both remotely and on site.

Each entry has an assigned owner and target date to support accountability and follow-through. See [Risk Treatment and Response](03-Risk-Treatment-and-Response.md) for treatment strategies and [Risk Ownership and Accountability](04-Risk-Ownership-and-Accountability.md) for the assigned risk owners and their responsibilities.

## Plan of Action & Milestones (POA&M)

The POA&M translates the six identified risks into assigned corrective actions and measurable milestones. Each POA&M item is linked to its corresponding risk ID so remediation can be traced back to the risk register. The [Risk Monitoring and Tracking](05-Risk-Monitoring-and-Tracking.md) page explains how status, target dates, review expectations, and remediation evidence are tracked.

<img width="1774" height="887" alt="Corvantis POA M Risk Action Dashboard" src="https://github.com/user-attachments/assets/5935a53f-f31d-4359-8810-ba22d20a44c9" />


### POA&M Status Summary

The six corrective actions currently have the following recorded statuses:

- **4 In Progress:** POA&M-001, POA&M-004, POA&M-005, and POA&M-006.
- **2 Open:** POA&M-002 and POA&M-003.
- **Revised target dates:** All six are listed as **To be confirmed**; no revised dates have been established in the current plan.

The status values align with the corresponding risk entries. The POA&M-003 router replacement is a planned improvement associated with a risk currently recorded as accepted; documenting the action does not change that risk response decision.

The POA&M supports accountability by identifying the responsible party, original target date, corrective action, and milestone for each item. Completion should be supported by appropriate evidence, such as patch reports, vulnerability scan results, vendor assessment records, connectivity test results, or MFA enrollment and enforcement reports. These are examples of evidence to collect; they are not represented as completed in the current plan.

## Governance and Ongoing Review

Risk ownership, treatment decisions, target dates, status, and last-reviewed dates support ongoing oversight. See [Risk Ownership and Accountability](04-Risk-Ownership-and-Accountability.md) for accountability expectations and [Risk Monitoring and Tracking](05-Risk-Monitoring-and-Tracking.md) for ongoing review and status tracking.

The workbook is organized into three worksheets:

1. **Risk Register** — risk identification, analysis, ownership, treatment, and residual-risk tracking.
2. **POA&M** — corrective-action planning, milestones, responsible parties, target dates, status, and evidence needed to verify completion.
3. **Scoring Matrix** — consistent likelihood, impact, and risk-level criteria.
