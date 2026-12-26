# Executive Business Impact Analysis — RISK-005
## Outdated Security Patches on a Windows Application Server

| Document control | Details |
|---|---|
| Organization | Corvantis Corporation (fictional) |
| Risk ID | RISK-005 |
| Risk category | Security |
| Affected asset | Windows application server |
| Risk owner | IT Infrastructure Manager |
| Inherent likelihood | 4 — High |
| Inherent impact | 5 — Severe |
| Inherent risk score | 20 — High |
| Recorded treatment | Mitigate |
| Recorded status | In Progress |
| Original target date | November 12, 2026 — past due as of December 26, 2026 |
| Assessment purpose | Executive-level analysis of potential business consequences and recommended risk decisions |

> **Portfolio scenario notice:** Corvantis Corporation, its systems, risk records, personnel, and financial assumptions are fictional. This analysis evaluates a potential risk scenario. It does not assert that the server has been compromised, that a breach has occurred, or that any specific vulnerability is present or actively exploited.

## 1. Executive Summary

Corvantis Corporation has identified RISK-005: a Windows application server is operating with outdated security patches. The enterprise risk register assigns this scenario a likelihood of **4 (High)** and an impact of **5 (Severe)**, producing an inherent risk score of **20 (High)**. The assigned risk owner is the IT Infrastructure Manager. The recorded response is mitigation, with the treatment described as applying approved server configurations and endpoint monitoring.

The risk is significant because an application server is a business-supporting technology asset. If its operating system or installed software contains known, unremediated vulnerabilities, an attacker may be able to exploit those weaknesses to gain unauthorized access, execute malicious code, elevate privileges, disrupt the application, or use the server as a foothold to reach other systems. The actual exposure depends on the server's software versions, missing updates, network accessibility, enabled services, configuration, identity permissions, and existing safeguards. Those technical details have not been supplied in the current risk record and must be validated before a specific exploit path or probability can be asserted.

A successful compromise could extend beyond the server itself. Depending on the application's role and the information it processes, the incident could interrupt employee or customer-facing services, expose confidential or personal information, affect data integrity, create recovery costs, trigger contractual obligations, and damage customer confidence. If personal information is involved, state breach-notification laws may apply depending on the individuals affected, the data involved, and the relevant jurisdictions. Customer and vendor agreements may also impose security, incident-reporting, cooperation, or service-availability obligations. A SOC 2 commitment is an assurance and contractual consideration, not a law; a material security incident or weak patch-management evidence could nevertheless affect customer assurance, audit discussions, and trust.

This risk also connects directly to the other components of the Corvantis Information Security Management Program. The Information Security Policy establishes management oversight and security responsibilities. The Access Control and Password and Authentication policies establish safeguards intended to limit unauthorized access. The Incident Management Policy establishes reporting, escalation, response, documentation, and recovery expectations. The enterprise risk register and POA&M provide the mechanism for assigning remediation, tracking milestones, and escalating overdue actions. The third-party assessment demonstrates the importance of verifying supplier controls and contractual notification expectations where external providers handle Corvantis information or services.

**Executive conclusion:** RISK-005 should remain a High-priority mitigation item until the server's patch posture is confirmed, applicable updates or an approved alternative risk response are implemented, and remediation is independently verified through evidence such as patch-compliance records, vulnerability scans, configuration reviews, and security monitoring. Endpoint monitoring and secure configuration are valuable defense-in-depth measures, but they do not replace installing applicable security updates. The original November 12, 2026 target date has passed; the IT Infrastructure Manager should confirm the current status and establish an approved revised milestone if remediation is incomplete.

## 2. Risk Statement and Business Context

**Risk statement:** Because the Windows application server is running outdated security patches, known vulnerabilities may remain available for exploitation. If an attacker successfully exploits one or more weaknesses, Corvantis could experience unauthorized system access, malware or ransomware activity, data exposure or manipulation, service interruption, recovery expense, contractual or legal consequences, and reputational harm.

### What is known from the risk register

- RISK-005 is recorded as a Security risk involving a Windows application server running outdated patches.
- The recorded likelihood is 4, the impact is 5, and the calculated score is 20 (High).
- The selected response is Mitigate.
- The listed treatment is to apply approved server configurations and endpoint monitoring.
- The assigned owner is the IT Infrastructure Manager.
- The recorded status is In Progress, with an original target date of November 12, 2026.

### What still needs validation

The current record does not identify the Windows Server version, specific missing updates, CVE identifiers, vulnerability severity, server exposure, application function, connected systems, data classification, user population, or whether exploitation has been observed. It also does not provide a completed patch report, vulnerability scan, or other evidence demonstrating remediation.

These gaps do not invalidate the High rating already assigned in the register. They identify the technical and business information needed to refine the assessment. Corvantis should not describe the server as breached or claim that a specific vulnerability is being exploited unless investigation or reliable technical evidence supports that statement.

## 3. How the Risk Could Materialize

Outdated patches can leave known software weaknesses unresolved. Attackers routinely investigate exposed and reachable systems for weaknesses that can provide an initial foothold. Depending on the particular vulnerability and server configuration, a compromise could progress through several stages:

1. **Discovery and targeting:** An attacker identifies the application server, its operating system or software version, and potentially vulnerable services.
2. **Initial exploitation:** A vulnerable service or component is exploited to execute code, bypass a security boundary, or gain unauthorized access. This is a possible scenario, not a confirmed event at Corvantis.
3. **Privilege or credential abuse:** The attacker may attempt to obtain higher privileges, access service credentials, or misuse accounts available to the server.
4. **Lateral movement:** If network segmentation, identity permissions, or administrative controls are insufficient, the attacker may attempt to access other servers, databases, cloud resources, or management systems.
5. **Business impact:** The attacker may steal or alter information, deploy malware or ransomware, disrupt application services, or establish persistence for later activity.
6. **Response and recovery:** Corvantis may need to isolate affected systems, preserve evidence, investigate the scope, remove malicious access, rebuild or restore systems, validate data integrity, and communicate with affected stakeholders.

The extent of the impact depends on the server's business role and the effectiveness of safeguards such as least-privilege access, network segmentation, MFA, endpoint detection, centralized logging, tested backups, and incident response. No single safeguard guarantees prevention.

## 4. Qualitative Business Impact Assessment

### 4.1 Operational availability and service delivery

If the application server becomes unavailable, Corvantis may be unable to provide the business functions that depend on it. Employees may lose access to applications, workflows may stop or require manual workarounds, and customer-facing services may be delayed or unavailable if the application supports external users.

The operational impact could include:
- Delayed business transactions, service requests, development activities, or internal workflows.
- Reduced employee productivity while systems are unavailable or operating in a degraded state.
- Missed service-level commitments, delayed customer deliverables, or contractual service credits where applicable.
- Additional workload for IT, Security Operations, application support, and business teams.
- Recovery delays if the server must be rebuilt, restored, or validated before being returned to service.

The number of affected employees, customers, and business processes is not documented. Corvantis should identify the application owner, dependent business processes, recovery time objective (RTO), recovery point objective (RPO), and available alternate processing arrangements.

### 4.2 Confidentiality and customer information

If the server stores, processes, or provides access to Confidential or Restricted information, unauthorized access could expose customer records, employee information, business data, application data, credentials, or technical information. The Data Classification Policy (CC-DCP-001) establishes Public, Internal, Confidential, and Restricted classifications and requires protection appropriate to information sensitivity.

Potential consequences include:
- Exposure of personal information or confidential customer records.
- Unauthorized access to business contracts, internal records, or proprietary information.
- Increased risk of identity theft, fraud, phishing, or targeted attacks against affected individuals or business partners.
- Customer concerns about Corvantis's ability to protect information entrusted to it.
- Contractual disputes or additional oversight from customers whose information or services may be affected.

The current RISK-005 record does not identify the information hosted by the application server. Corvantis must confirm data ownership, classification, storage locations, data flows, and whether the server can access information held in other systems.

### 4.3 Integrity and trustworthiness of business information

A compromised server may allow unauthorized changes to application code, configuration, transactions, records, or data exchanged with connected systems. Data integrity issues can be difficult to identify because information may appear available while being inaccurate or manipulated.

Possible consequences include incorrect business records, unreliable reports, unauthorized changes to transactions, corrupted application data, and time-consuming reconciliation. Corvantis may need to validate records against trusted sources or restore data from a known-good backup. If application outputs inform customer decisions or internal management reporting, confidence in those outputs may be reduced until integrity is established.

### 4.4 Financial impact

The financial consequences may extend beyond the cost of applying a patch. A security incident can require emergency technical support, forensic investigation, system rebuilds, legal review, customer communications, business continuity measures, and additional monitoring. If customer or employee information is affected, notification and support costs may also arise. Contracts may create additional costs through service credits, remediation commitments, indemnification, or other negotiated obligations.

Potential cost categories include:
- Internal labor diverted from planned IT and business activities.
- External incident response, digital forensics, and specialist consulting.
- Emergency infrastructure, software, and recovery services.
- Business interruption and lost contribution margin.
- Legal advice, regulatory response, and contract review.
- Customer notification, call-center support, and identity-protection services when appropriate.
- Contractual service credits, claims, or litigation costs where applicable.
- Increased insurance premiums, deductibles, or uninsured losses, depending on policy terms and circumstances.

### 4.5 Legal, regulatory, and contractual exposure

A security incident does not automatically mean Corvantis has violated a law or will receive a fine. Legal and regulatory exposure depends on the information involved, the organization's activities, the affected individuals, the applicable jurisdiction, the facts of the incident, and the organization's obligations.

Relevant considerations include:

- **State data-breach notification laws:** All U.S. states have breach-notification statutes. If an incident involves personal information covered by a relevant statute, Corvantis may have duties to investigate and notify affected individuals, regulators, consumer reporting agencies, or other parties according to the applicable law's definitions, thresholds, and timelines. Legal counsel must determine which laws apply to the facts.
- **Federal consumer-protection considerations:** Depending on Corvantis's activities and the circumstances, inadequate or misleading security practices or incident communications could raise questions under applicable federal consumer-protection law, including the FTC Act. Applicability is fact-specific.
- **Customer and vendor contracts:** Customer agreements may require reasonable security safeguards, prompt incident reporting, cooperation with investigations, remediation, audit evidence, or service-level performance. Failure to meet contractual commitments can result in disputes, remediation obligations, service credits, indemnity claims, or termination rights, depending on contract terms.
- **SOC 2 and customer assurance:** SOC 2 is an attestation framework, not a general cybersecurity statute. A significant security event or inability to demonstrate effective patch management may affect control evidence, auditor inquiries, exceptions, customer assurance, and the organization's ability to support contractual security commitments.
- **Privacy and data-handling commitments:** If personal or customer information is involved, Corvantis may need to assess applicable privacy obligations, contractual data-processing terms, retention requirements, and notification responsibilities.

Corvantis should not assume that HIPAA, PCI DSS, or another sector-specific regime applies. Applicability must be established from the actual services, data types, customer commitments, and legal scope.

### 4.6 Reputational and customer-trust impact

Customers and business partners rely on Corvantis to maintain secure and dependable technology services. A publicly disclosed incident involving an unpatched server could lead stakeholders to question whether the organization maintains its systems, responds to known vulnerabilities, and protects information appropriately.

Possible consequences include:
- Reduced customer confidence and increased scrutiny during renewals or procurement.
- Delayed onboarding of new customers or vendors while additional security evidence is requested.
- Loss of current or prospective business if customers select a provider they perceive as having stronger controls.
- Negative media or industry attention if the incident becomes public.
- Increased due-diligence requirements, audits, and security questionnaires.
- Reduced employee confidence if internal services or employee information are affected.

Reputational harm may continue after systems are restored. Corvantis may need to demonstrate that the root cause was addressed, controls were improved, and affected parties received accurate and timely communications.

### 4.7 Governance and management impact

A High risk that remains unresolved beyond its original target date requires management visibility. If the risk is not supported by current evidence, leadership cannot reliably determine whether the organization is reducing exposure or merely reporting planned activity.

Failure to track the risk could weaken confidence in the risk register, POA&M, control oversight, and management reporting. The CISO and senior management should receive escalation when remediation is overdue, a material vulnerability remains unmitigated, or the business owner must make a decision about continued operation under elevated risk.

## 5. Quantitative Business Impact Model

The risk register provides a likelihood and impact score but does not provide Corvantis's revenue, application usage, number of affected users, server recovery costs, customer population, insurance terms, or contractual penalties. Therefore, an exact loss estimate cannot be calculated from the available information.

The following model is an **illustrative planning exercise**, not a forecast, valuation, actuarial estimate, or claim about Corvantis's actual costs. The assumptions are deliberately visible so management can replace them with company data.

### 5.1 Illustrative incident scenarios

For demonstration, the model uses an assumed loaded labor cost of **$50 per affected employee-hour**. This is a placeholder assumption, not a known Corvantis payroll figure. It estimates the value of employee capacity disrupted; it does not automatically equal lost revenue.

| Cost component | Limited disruption | Significant incident | Severe incident |
|---|---:|---:|---:|
| Illustrative affected employees | 100 | 250 | 500 |
| Illustrative unavailable time | 4 hours | 8 hours | 24 hours |
| Productivity impact calculation | 100 × 4 × $50 = **$20,000** | 250 × 8 × $50 = **$100,000** | 500 × 24 × $50 = **$600,000** |
| Incident response / forensics assumption | $25,000 | $100,000 | $300,000 |
| Restoration / rebuild assumption | $10,000 | $50,000 | $100,000 |
| Legal / compliance support assumption | $10,000 | $40,000 | $150,000 |
| **Illustrative subtotal** | **$65,000** | **$290,000** | **$1,150,000** |

These scenario subtotals are examples of selected direct and productivity-related costs. They exclude customer notification and support, identity-protection services, lost revenue or contribution margin, contractual service credits, litigation damages, regulatory penalties, ransom payments, insurance recoveries, and longer-term customer attrition. Those amounts could materially increase or decrease the total depending on the facts.

The scenarios are not probabilities. The table does not mean Corvantis is likely to lose any particular amount, and it does not establish a statistically expected loss. It illustrates how business impact can grow as the number of affected employees, duration of disruption, and response complexity increase.

### 5.2 Additional financial formulas for Corvantis to populate

Corvantis can refine the estimate using actual operational and financial data:

- **Employee productivity impact** = affected employees × unavailable hours × average loaded labor cost per hour.
- **Lost contribution margin** = business revenue or transaction contribution lost per hour × hours of service interruption. Use contribution margin rather than gross revenue where possible.
- **Customer notification cost** = number of individuals requiring notification × cost per notification.
- **Identity-protection or customer support cost** = number of eligible affected individuals × selected service cost per individual.
- **Contractual service credits** = credits calculated under the applicable service-level agreement.
- **Recovery cost** = internal recovery labor + external specialist support + infrastructure/software replacement + validation and restoration expenses.
- **Total incident cost** = direct response and recovery costs + operational impact + legal/contractual costs + customer impact + longer-term business impact − applicable insurance or third-party recoveries.

Avoid double counting employee labor and lost revenue. For example, if lost contribution margin already reflects the business impact of employee downtime, do not add the same lost output again as a separate productivity loss without explaining the distinction.

### 5.3 Financial interpretation for executives

Even the limited-disruption scenario demonstrates that a relatively short service interruption can create costs beyond the technical work required to patch a server. A significant or severe incident may combine workforce downtime, specialist response, restoration, legal review, customer support, and potential contractual consequences.

The most important financial decision is not whether a patching activity has a cost. Patching requires planning, testing, change approval, deployment, and validation. The decision is whether the controlled and planned cost of remediation is preferable to retaining an avoidable vulnerability and accepting potentially larger, less predictable incident costs. NIST describes enterprise patch management as preventive maintenance and recommends an organization-wide approach to identifying, prioritizing, deploying, and verifying updates.

## 6. Connection to the Corvantis Security Program

RISK-005 is not an isolated IT maintenance issue. It is an enterprise risk that should be managed through the governance, protection, detection, response, recovery, and assurance activities established in the other Corvantis projects.

| Existing project / artifact | Connection to RISK-005 | How it supports risk reduction or impact management |
|---|---|---|
| Information Security Policy — CC-ISP-001 | Establishes enterprise security responsibilities and management oversight. | Provides governance authority for maintaining systems, assigning responsibility, reviewing risk, and enforcing security expectations. |
| Access Control Policy — CC-ACP-001 | Controls who can access the application server and related resources. | Supports approved access, least privilege, account lifecycle management, and access reviews to limit the potential impact of compromise. |
| Password and Authentication Policy — CC-PAP-001 | Establishes MFA and authentication safeguards, including privileged and remote access. | Helps reduce the chance that stolen or misused credentials will provide unauthorized access. MFA does not remediate the underlying software vulnerability. |
| Data Classification Policy — CC-DCP-001 | Defines Public, Internal, Confidential, and Restricted information. | Helps identify the sensitivity of information accessible through the application server and determine appropriate safeguards and response priorities. |
| Incident Management Policy — CC-IMP-001 | Establishes incident reporting, classification, escalation, response, and recovery. | Requires suspected incidents to be reported within one hour of discovery, establishes High/Critical escalation to the CISO, and documents containment, investigation, recovery, and post-incident corrective action. |
| Enterprise Cybersecurity Risk Register and POA&M | Records the risk rating, mitigation decision, owner, action status, and milestones. | Provides management visibility, assigns accountability to the IT Infrastructure Manager, and tracks remediation evidence and overdue actions. |
| Third-Party Vendor Security Assessment | Evaluates vendor access controls and incident notification commitments. | Demonstrates how Corvantis should evaluate external providers that may host, support, access, or process information connected to business applications. Vendor findings should be considered where a provider is involved in this server's operation or support. |

### 6.1 NIST CSF 2.0 relationship

The risk aligns to multiple NIST CSF 2.0 Functions:

- **Govern:** Establish risk ownership, management oversight, risk tolerance, and remediation accountability.
- **Identify:** Maintain an accurate asset inventory, identify installed software and missing patches, determine business criticality, and assess vulnerability exposure.
- **Protect:** Apply security patches, secure configurations, least privilege, MFA, and appropriate network protections.
- **Detect:** Monitor endpoint, server, identity, and network activity for suspicious behavior and signs of exploitation.
- **Respond:** Validate suspected compromise, contain affected systems, investigate, preserve evidence, and coordinate communications.
- **Recover:** Restore trusted services, validate system and data integrity, and track lessons learned and corrective actions.

The NIST CSF Functions provide an organizing structure for cybersecurity outcomes. They do not establish that a control is effective merely because a policy or plan exists.

## 7. Recommended Risk Treatment and Corrective Actions

The risk register records mitigation as the selected response and lists approved server configurations and endpoint monitoring as treatment. Those actions are useful, but the treatment should explicitly address the missing patches that created the risk.

NIST SP 800-40 Rev. 4 describes enterprise patch management as identifying, prioritizing, acquiring, installing, and verifying patches, updates, and upgrades. It also recommends coordinating patching with business owners and technology teams. Where immediate patching is not viable, organizations should document the reason, choose temporary safeguards, and continue toward a durable remediation or replacement decision.

### Recommended POA&M actions

| Action ID | Corrective action | Responsible role | Evidence of completion |
|---|---|---|---|
| R5-01 | Confirm the server owner, business purpose, Windows Server version, installed application components, dependencies, network exposure, and data handled. | IT Infrastructure Manager with application owner | Validated asset record and system dependency/data-flow details. |
| R5-02 | Run an authenticated vulnerability and patch assessment; identify missing security updates, relevant CVEs, severity, exploit status, and vendor support status. | Infrastructure / Vulnerability Management | Dated vulnerability scan, patch inventory, and prioritized remediation list. |
| R5-03 | Prioritize remediation based on severity, exploitability, business criticality, exposure, and whether the vulnerability appears in CISA's Known Exploited Vulnerabilities (KEV) Catalog. | Security Operations and IT Infrastructure | Documented prioritization and remediation schedule. |
| R5-04 | Test and deploy applicable approved security updates through change management, including a maintenance window and rollback plan where appropriate. | IT Infrastructure Manager | Change record, deployment logs, patch-compliance report, and exception records if any. |
| R5-05 | Apply approved secure server configurations, remove or disable unnecessary services, restrict administrative access, and verify least-privilege permissions. | IT Infrastructure | Configuration baseline, review record, and validated exceptions. |
| R5-06 | Confirm endpoint detection and response coverage, centralized logging, alerting, and monitoring for the server and relevant privileged activity. | Security Operations | EDR coverage report, logging confirmation, and monitoring/alert test evidence. |
| R5-07 | Validate remediation with a follow-up authenticated vulnerability scan and confirm that the identified missing updates are no longer detected. | Vulnerability Management / Security Operations | Post-remediation scan and documented closure review. |
| R5-08 | Confirm backups, restoration procedures, and recovery objectives for the application; test restoration where appropriate. | IT Infrastructure and application owner | Backup status, restore-test evidence, and documented RTO/RPO. |
| R5-09 | Update the risk register and POA&M, reassess likelihood and impact, document residual risk, and obtain the required risk-owner and management review. | IT Infrastructure Manager with GRC and CISO | Updated risk record, residual-risk rationale, approvals, and closure evidence. |

### Temporary safeguards when patching cannot be completed immediately

If a patch cannot be safely applied at once, the IT Infrastructure Manager should document the technical or business reason, the affected vulnerability, the duration of the exception, and the approving risk authority. Depending on the specific exposure, temporary safeguards may include restricting network access, isolating the server, disabling vulnerable services or features, strengthening segmentation, increasing monitoring, or using a supported replacement platform.

Temporary safeguards reduce exposure but do not necessarily remove the vulnerability. The exception should have an expiration or review date and a defined path to patch, upgrade, replace, or decommission the affected component.

### Closure criteria

RISK-005 should not be marked complete solely because a patching change was scheduled or endpoint monitoring was enabled. Closure should require:

- A validated inventory of the affected server and relevant software.
- Evidence that applicable security updates were successfully installed, or an approved documented alternative risk response.
- A post-remediation vulnerability assessment showing the identified findings are resolved or formally dispositioned.
- Confirmation that approved secure configuration and endpoint monitoring are in place.
- Confirmation that backup and recovery arrangements are appropriate to the application's business importance.
- Updated risk scoring and a documented residual-risk decision by the appropriate authority.
- Updated POA&M status, target date, and retained evidence.

## 8. Governance, Ownership, and Executive Decisions

**Risk owner:** The IT Infrastructure Manager remains accountable for coordinating the mitigation plan, working with supporting teams, tracking milestones, and reporting changes in exposure.

**CISO:** Provides security oversight, reviews significant residual risk and exceptions, and escalates material concerns to senior management.

**Security Operations:** Supports vulnerability prioritization, endpoint and security monitoring, incident investigation, and validation of suspicious activity.

**GRC:** Maintains risk and POA&M documentation, tracks evidence and due dates, supports policy alignment, and reports overdue or unresolved actions.

**Application / business owner:** Confirms business criticality, user and customer dependencies, acceptable maintenance windows, recovery needs, and the operational impact of downtime.

**Senior management / designated risk authority:** Provides oversight and determines whether any remaining exposure may be accepted under the organization's risk-acceptance process.

### Decisions requested from management

1. Confirm the business criticality of the Windows application server and identify the applications, users, customers, and information dependent on it.
2. Require the IT Infrastructure Manager to validate the server's patch posture and provide a remediation plan with an approved revised target date if the original date has not been met.
3. Prioritize remediation of vulnerabilities that are critical, externally reachable, or listed in the CISA KEV Catalog.
4. Ensure temporary safeguards are documented and approved if patching cannot be completed immediately.
5. Require evidence-based closure and a residual-risk review before the risk is downgraded or closed.
6. Confirm whether any customer, vendor, insurance, privacy, or contractual obligations affect the server's operation or the response to a potential incident.

## 9. Legal and Communications Considerations if an Incident Occurs

If investigation indicates that the server was compromised, Corvantis should activate the Incident Management Policy and involve the CISO, Security Operations, IT Infrastructure, GRC, legal counsel, privacy representatives, and relevant business owners.

The response should establish:
- What happened, when it began, and whether unauthorized access is ongoing.
- Which systems, accounts, applications, and information were affected.
- Whether personal information, customer data, credentials, or confidential business information was accessed, altered, exfiltrated, or made unavailable.
- Whether other systems or third-party services may have been affected.
- Which customer, vendor, insurance, legal, regulatory, or law-enforcement notifications may be required.
- What evidence must be preserved and which communications are authorized.

Legal counsel should determine notification obligations and timing based on applicable law, the affected information and individuals, relevant jurisdictions, and contractual terms. Communications should be accurate, timely, coordinated, and limited to verified facts. Corvantis should avoid speculating publicly about the cause, scope, or number of affected individuals before the investigation establishes those facts.

The FTC's business guidance recommends mobilizing a cross-functional breach-response team, securing operations, investigating the scope, consulting legal counsel, and notifying appropriate parties when required. See the reference materials below.

## 10. Overall Executive Assessment

RISK-005 represents a High-rated technology risk with the potential to become an enterprise business incident. The primary concern is not simply that a Windows server needs routine maintenance. It is that outdated patches may leave known weaknesses available for exploitation on a system that supports business applications. A compromise could affect service availability, information confidentiality and integrity, customer relationships, contractual commitments, legal obligations, and the organization's reputation.

Corvantis has established a foundation for managing this risk through its security policies, risk register, POA&M, incident management process, and third-party assessment approach. The next step is to demonstrate that these governance and policy requirements are operating in practice. This requires verified patch remediation, validated technical safeguards, evidence of monitoring, tested recovery arrangements, and clear management accountability.

**Final recommendation:** Continue to treat RISK-005 as **High** until the IT Infrastructure Manager confirms the server's current patch state and completes evidence-based remediation. Update the overdue target date through the POA&M governance process. Do not reduce the risk rating based solely on planned work or the presence of endpoint monitoring. Reassess likelihood and impact only after technical validation and consideration of the business dependencies and residual exposure.

## References and Supporting Sources

### Corvantis project artifacts

- [Enterprise Cybersecurity Risk Register](../02-Enterprise-Risk-Register/README.md)
- [Risk Identification](../02-Enterprise-Risk-Register/01-Risk-Identification.md)
- [Risk Analysis and Scoring](../02-Enterprise-Risk-Register/02-Risk-Analysis-and-Scoring.md)
- [Risk Treatment and Response](../02-Enterprise-Risk-Register/03-Risk-Treatment-and-Response.md)
- [Risk Ownership and Accountability](../02-Enterprise-Risk-Register/04-Risk-Ownership-and-Accountability.md)
- [Risk Monitoring and Tracking](../02-Enterprise-Risk-Register/05-Risk-Monitoring-and-Tracking.md)
- [Information Security Policy — CC-ISP-001](../CC-ISP-001-Information-Security-Policy.md)
- [Access Control Policy — CC-ACP-001](../CC-ACP-001-Access-Control-Policy.md)
- [Password and Authentication Policy — CC-PAP-001](../CC-PAP-001-Password-and-Authentication-Policy.md)
- [Data Classification Policy — CC-DCP-001](../CC-DCP-001-Data-Classification-Policy.md)
- [Incident Management Policy — CC-IMP-001](../CC-IMP-001-Incident-Management-Policy.md)
- [Third-Party Vendor Security Assessment](../03-Third-Party-Vendor-Assessment/README.md)

### External guidance

- [NIST SP 800-40 Rev. 4 — Guide to Enterprise Patch Management Planning](https://csrc.nist.gov/pubs/sp/800/40/r4/final). NIST describes enterprise patch management as identifying, prioritizing, acquiring, installing, and verifying patches and recommends treating patching as preventive maintenance.
- [CISA Known Exploited Vulnerabilities (KEV) Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog). Use the catalog as one input when prioritizing vulnerabilities with evidence of exploitation in the wild.
- [Federal Trade Commission — Data Breach Response: A Guide for Business](https://www.ftc.gov/business-guidance/resources/data-breach-response-guide-business). Provides guidance on incident response coordination, legal consultation, investigation, communications, and notification considerations.
- [Federal Trade Commission — Start with Security: A Guide for Business](https://www.ftc.gov/business-guidance/resources/start-security-guide-business). Discusses maintaining software, applying security updates, and managing service-provider security expectations.

---

*This document is an educational executive impact analysis for a fictional organization. Quantitative scenarios are illustrative assumptions and should be replaced with validated business, workforce, customer, contract, and financial data before use in an actual organization.*
