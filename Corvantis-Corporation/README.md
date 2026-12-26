# Corvantis Corporation — Enterprise Cybersecurity Governance & Risk Management

Corvantis Corporation is a fictional enterprise technology and IT services company created to demonstrate how an organization can structure and improve its cybersecurity program using NIST CSF 2.0, NIST SP 800-37 Rev. 2 (Risk Management Framework), NIST SP 800-53, and related risk-management practices.

The project brings together connected cybersecurity activities: security policies establish governance and protection requirements; the enterprise risk register identifies, assesses, and tracks risks; incident management supports detection, response, and recovery; and a focused third-party vendor assessment demonstrates how Corvantis evaluates external security controls before onboarding a provider. Together, these artifacts show how an organization can govern cybersecurity, understand its risk, establish safeguards, and manage security incidents.

The sections below organize the available artifacts by their primary alignment to the six NIST CSF 2.0 Core Functions. This is a navigation and alignment structure, not a claim that Corvantis has fully implemented every CSF outcome or completed every RMF activity. Operational effectiveness would require implementation evidence and control assessment.

## Completed Artifacts Organized by NIST CSF 2.0 Core Function

The following structure organizes completed Corvantis artifacts by their primary contribution to the six NIST CSF 2.0 Core Functions. Some artifacts support more than one Function; they are listed under their primary alignment to avoid unnecessary duplication.

### 1. Govern (GV)
Establishes cybersecurity strategy, policy direction, roles, responsibilities, and oversight.

- [Information Security Policy (CC-ISP-001)](CC-ISP-001-Information-Security-Policy.md) — Establishes enterprise information security governance, responsibilities, policy oversight, and baseline security expectations.
- [Acceptable Use Policy (CC-AUP-001)](CC-AUP-001-Acceptable-Use-Policy.md) — Defines expected and prohibited use of Corvantis technology and information resources. Also supports Protect through user security responsibilities.

### 2. Identify (ID)
Develops an understanding of Corvantis's assets, systems, information, and cybersecurity risks. The following documentation uses the relevant terminology from NIST SP 800-37 Rev. 2 for the RMF activities that most directly support this understanding:

- [Prepare](02-Enterprise-Risk-Register/01-Prepare.md) — Establishes organizational context, risk priorities, technology environment, and risk-management responsibilities. This page records selected preparation information and identifies additional RMF preparation work still needed.
- [Categorize](02-Enterprise-Risk-Register/02-Categorize.md) — Documents the six identified risk scenarios and explains the system and information categorization work required to determine potential impact to confidentiality, integrity, and availability.


**How this fits into the NIST RMF:** This Identify section includes **Prepare** and **Categorize** because those steps establish the organizational context and determine the potential impact to systems and information. The other five RMF steps—**Select, Implement, Assess, Authorize, and Monitor**—are covered across the remaining parts of the Corvantis security program. They address choosing security controls, putting them into operation, testing their effectiveness, deciding whether the remaining risk is acceptable, and continuously monitoring the system.

Together, the seven steps provide a structured process for managing security risk throughout a system's lifecycle.

The [Enterprise Cybersecurity Risk Register and POA&M](02-Enterprise-Risk-Register/README.md) consolidates Corvantis's six risk scenarios, risk ratings, treatment decisions, assigned owners, and corrective actions.
 
### 3. Cybersecurity Gap Analysis
Evaluates whether a prospective third-party vendor's security practices meet Corvantis's security requirements before onboarding.

- [Third-Party Vendor Security Assessment](03-Third-Party-Vendor-Assessment/README.md) — Demonstrates a focused gap assessment of a returned vendor security questionnaire against two Corvantis control areas: access control and authentication, and incident management and reporting. The review identifies gaps, considers business risk, and documents a proposed onboarding recommendation.

### 3. Protect (PR)
Establishes safeguards to manage cybersecurity risks and protect systems, identities, and information.

- [Access Control Policy (CC-ACP-001)](CC-ACP-001-Access-Control-Policy.md) — Establishes identity and account management, authentication, least privilege, access reviews, and privileged access requirements.
- [Data Classification Policy (CC-DCP-001)](CC-DCP-001-Data-Classification-Policy.md) — Establishes information classification levels and handling requirements for information at rest, in transit, and in use.
- [Password and Authentication Policy (CC-PAP-001)](CC-PAP-001-Password-and-Authentication-Policy.md) — Establishes password, credential protection, MFA, and authentication monitoring requirements.

### 4. Detect (DE)
Supports the discovery and analysis of potential cybersecurity events.

- [Incident Management Policy (CC-IMP-001)](CC-IMP-001-Incident-Management-Policy.md) — Establishes incident identification, reporting, initial assessment, and classification requirements.

### 5. Respond (RS)
Establishes how the organization manages and coordinates response to cybersecurity incidents.

- [Incident Management Policy (CC-IMP-001)](CC-IMP-001-Incident-Management-Policy.md) — Defines incident escalation, response coordination, containment, investigation, remediation, and communications.

### 6. Recover (RC)
Supports restoration of affected systems and services and improvement following incidents.

- [Incident Management Policy (CC-IMP-001)](CC-IMP-001-Incident-Management-Policy.md) — Establishes recovery activities, post-incident reviews, lessons learned, and corrective-action tracking.

---

*Note: Corvantis Corporation is fictional. The project is for educational and portfolio demonstration purposes. Policy status and effective dates are illustrative portfolio designations and do not represent approval by an actual organization.*
