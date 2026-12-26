# Corvantis Enterprise Cybersecurity Risk Register

This project documents how Corvantis Corporation identifies, evaluates, prioritizes, assigns, and treats cybersecurity and operational risks. It connects technical and business risks to accountable owners, treatment actions, target dates, and residual-risk decisions.

> **Scenario notice:** Corvantis Corporation and all associated personnel, systems, risks, and records are fictional and created for portfolio demonstration purposes.

## Risk Register Overview

The register contains six documented risk scenarios across three categories. The scenarios and their business context are detailed in [Risk Identification](01-Risk-Identification.md).

<img width="2172" height="724" alt="Corvantis Cybersecurity Risk Register" src="https://github.com/user-attachments/assets/725baa70-6673-4be6-a9ec-1a87307e88ae" />

The register records each risk's description, category, root cause, likelihood, impact, inherent rating, existing controls, treatment decision, assigned owner, target date, status, and residual rating. The organizational context and system/information categorization considerations are documented separately in [Prepare](01-Prepare.md) and [Categorize](02-Categorize.md). The 1–5 risk ratings in this register are enterprise risk scores, not formal FIPS 199 security categorizations.

## Risk Assessment and Scoring

Each risk is evaluated using a 1–5 likelihood scale and a 1–5 impact scale. The inherent risk score is calculated before treatment:

<img width="1536" height="1024" alt="Risk Scoring Matrix Infographic" src="https://github.com/user-attachments/assets/487720b7-a6e0-4285-8b2c-f600056fe22d" />

Likelihood represents the assessed chance of an event occurring; impact represents the potential severity to Corvantis's operations, systems, information, or business objectives. The [Risk Analysis and Scoring](02-Risk-Analysis-and-Scoring.md) page explains the scoring method, thresholds, and recorded inherent ratings.

## Current Risk Profile

Based on the six individual entries in the register:

- **Inherent risk:** 4 High, 1 Medium, and 1 Low.
- **Residual risk:** 4 Medium and 2 Low.
- **Treatment status:** 4 risks are In Progress and 2 are Open.
- **Response strategies:** 5 risks are assigned a Mitigate response and 1 is assigned Accept.

The [Enterprise Risk Profile](06-Enterprise-Risk-Profile.md) provides the consolidated view of risk distribution and management priorities. Residual ratings reflect the risk expected to remain after considering existing or planned treatment measures; they should be updated when controls or treatment progress are validated.

## Risk Treatment and Ownership

The register translates each risk into a response. Examples include accelerating patching for an internet-facing server, identifying a backup vendor, replacing an aging office router, patching Database Server 02, strengthening application-server configurations, and expanding MFA coverage.

Treatment decisions and planned responses are described in [Risk Treatment and Response](03-Risk-Treatment-and-Response.md). Each risk also has an assigned owner; the [Risk Ownership and Accountability](04-Risk-Ownership-and-Accountability.md) page explains the ownership responsibilities for progressing and reporting treatment activities.

## Plan of Action & Milestones (POA&M)

The POA&M translates the six identified risks into corrective actions and measurable milestones. Each POA&M item is linked to its corresponding risk ID so remediation can be traced back to the register.

<img width="1774" height="887" alt="Corvantis POA M Risk Action Dashboard" src="https://github.com/user-attachments/assets/5935a53f-f31d-4359-8810-ba22d20a44c9" />

The six corrective actions currently have the following recorded statuses:

- **4 In Progress:** POA&M-001, POA&M-004, POA&M-005, and POA&M-006.
- **2 Open:** POA&M-002 and POA&M-003.
- **Revised target dates:** All six are listed as **To be confirmed**; no revised dates have been established in the current plan.

The POA&M-003 router replacement is a planned improvement associated with a risk currently recorded as accepted; documenting the action does not change that risk response decision. Completion should be supported by appropriate evidence, such as patch reports, vulnerability scan results, vendor assessment records, connectivity test results, or MFA enrollment and enforcement reports. These are examples of evidence to collect, not evidence that the actions have been completed.

Risk status, target dates, review expectations, and remediation evidence are covered in [Risk Monitoring and Tracking](05-Risk-Monitoring-and-Tracking.md). This monitoring information helps Corvantis determine whether treatment is progressing as planned and whether risk exposure needs to be reassessed.

