# Enterprise Risk Profile

## Purpose
This profile summarizes the six risk entries in the Corvantis Enterprise Cybersecurity Risk Register. It highlights the concentration of risk, the business areas represented, current treatment progress, and issues requiring management follow-up.

## Risk Level Distribution

The risk levels below are based on the likelihood and impact scores shown for each individual risk in the register.

| Risk level | Number of risks | Risk IDs |
|---|---:|---|
| High | 4 | RISK-001, RISK-004, RISK-005, RISK-006 |
| Medium | 1 | RISK-002 |
| Low | 1 | RISK-003 |
| **Total** | **6** | |

Four of the six scenarios are rated High. Their scores are 20, 20, 20, and 15. RISK-002 is rated Medium with a score of 8, and RISK-003 is rated Low with a score of 3.

## Risk Distribution by Category

| Category | Number of risks | Risk IDs |
|---|---:|---|
| Security | 4 | RISK-001, RISK-004, RISK-005, RISK-006 |
| Third-Party | 1 | RISK-002 |
| Operational | 1 | RISK-003 |
| **Total** | **6** | |

The register is primarily focused on security risks. These include an unpatched internet-facing server, outdated software on a database server containing customer data, outdated patches on a Windows application server, and incomplete MFA coverage. The other two scenarios address continuity of a critical software-support vendor and possible disruption from an aging office Wi-Fi router.

## Treatment Status

| Status | Number of risks | Risk IDs |
|---|---:|---|
| In Progress | 4 | RISK-001, RISK-004, RISK-005, RISK-006 |
| Open | 2 | RISK-002, RISK-003 |
| **Total** | **6** | |

The four In Progress items are the four High-rated security risks. The two Open items are the Medium third-party dependency and the Low operational router risk. Status indicates where the recorded treatment activity stands; it does not by itself demonstrate that a control is effective or that a risk has been reduced.

## Management Takeaway

The register shows that Corvantis's most significant documented exposure is concentrated in four security scenarios. The internet-facing server and the two servers with outdated software require attention because they may expose systems or customer information to compromise. Incomplete MFA coverage creates additional account-compromise exposure.

Management attention should therefore focus on confirming that the patching, server-hardening, vulnerability-validation, and MFA actions are progressing and supported by evidence. The vendor-continuity risk should also remain visible so that Corvantis can determine whether an alternative support provider or stronger contractual arrangements are needed. The router replacement can be coordinated as a planned operational improvement, while retaining awareness of the potential short-term connectivity disruption.

All six target dates displayed in the source register (March 1, April 1, May 15, November 12, and November 16, 2026) have passed as of December 26, 2026. The register still shows four items In Progress and two Open. Risk owners should confirm each item's actual state—completed, still outstanding, or assigned a formally revised target date—and update the register accordingly. A past target date should not be treated as proof of completion.

## Data Quality Note

The summary graphic embedded in the supplied register image displays four High, two Medium, and one Low, which totals seven risks. This conflicts with the six individual risk rows. The individual rows show:

- **High:** RISK-001, RISK-004, RISK-005, and RISK-006 (4 risks).
- **Medium:** RISK-002 (1 risk).
- **Low:** RISK-003 (1 risk).

This profile uses the six individual rows as the source of truth. The summary graphic should be corrected to show **4 High, 1 Medium, and 1 Low**.

## Scope and Interpretation

This profile summarizes only information visible in the supplied register: risk descriptions, categories, likelihood, impact, calculated risk scores and levels, treatment plans, owners, statuses, and target dates.

The source image does not identify the ratings as inherent or residual risk, and it does not show formal treatment-response decisions or residual-risk assessments. Those labels and conclusions are therefore not inferred here. The risk score is calculated as likelihood multiplied by impact using the register's 1–5 scales; it is an enterprise risk-rating method and should not be confused with a FIPS 199 security categorization.
