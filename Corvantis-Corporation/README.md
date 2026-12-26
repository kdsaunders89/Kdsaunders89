# Corvantis Corporation — Enterprise Cybersecurity Governance & Risk Management

A fictional enterprise technology and IT services company used to demonstrate the practical application of cybersecurity governance, risk management, compliance, and security operations.

This project explores how an organization can establish and improve its cybersecurity program using NIST CSF 2.0, NIST SP 800-53, and related risk management practices.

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

The [Enterprise Cybersecurity Risk Register and POA&M](02-Enterprise-Risk-Register/README.md) brings the risk information together in one place. It records the six risk scenarios, likelihood and impact assessments, treatment decisions, assigned owners, and corrective-action tracking. The Prepare and Categorize pages provide the background needed to understand Corvantis's environment, identify its risks, and consider the potential impact on its systems and information.

**How this connects to the full NIST RMF:** Only Prepare and Categorize are shown here because this section focuses on understanding Corvantis and its risks. The other five RMF steps are Select, Implement, Assess, Authorize, and Monitor. They are addressed in the corresponding parts of the Corvantis security program: selecting security controls, putting those controls into place, checking that they work, making decisions about whether systems can operate with the remaining risk, and continuously monitoring security.

Together, the seven RMF steps provide a complete process for managing security risk throughout a system's lifecycle. The Prepare and Categorize documents and the consolidated risk register establish the starting information; the remaining RMF activities use that information to select, implement, assess, authorize, and monitor protections.

**Scoring note:** The risk register's 1–5 scores measure the likelihood and potential impact of each risk. They are not FIPS 199 security categorizations, which use Low, Moderate, or High impact levels for confidentiality, integrity, and availability.
 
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

## Project Workstreams

### 1. Information Security Policy Development
**Status: Completed**

Developed an enterprise Information Security Policy and five supporting policies to establish security governance, organizational responsibilities, and baseline security expectations.

**Workstream deliverables and scope:**
- Established consistent policy ownership, approval, review, enforcement, exception, and document-control requirements.
- Defined security responsibilities across the organization.
- Established baseline requirements for acceptable technology use, identity and access management, incident management, information classification, and authentication.
- Mapped each policy to selected NIST CSF 2.0 outcomes to demonstrate framework alignment.

### 2. Enterprise Cybersecurity Risk Register
**Status: Completed**

Developed a risk register and supporting Plan of Action & Milestones (POA&M) to identify, assess, prioritize, assign, and track cybersecurity and operational risks affecting Corvantis.

**Workstream deliverables and scope:**
- Documented six risk scenarios across three risk categories.
- Assessed likelihood and impact using a 1–5 scoring scale and calculated inherent and residual risk.
- Recorded existing controls, response strategies, treatment plans, risk owners, target dates, and review information.
- Created a POA&M with six linked corrective actions, responsible parties, milestones, target dates, statuses, and evidence expectations.
- Documented risk scoring criteria and summarized the current risk profile.

**Current treatment position:** Four risks are recorded as In Progress and two as Open. Five have a Mitigate response and one has an Accept response. Completion of the risk-register workstream means the assessment and tracking artifacts have been developed; it does not mean all remediation actions are closed.

### 3. Cybersecurity Gap Analysis
**Status: Planned**

Evaluate Corvantis's cybersecurity posture against selected NIST CSF 2.0 outcomes and identify areas requiring improvement.

- Establish desired cybersecurity outcomes.
- Assess current practices and capabilities.
- Document gaps between current and target states.
- Prioritize recommendations and develop an improvement roadmap.

### 4. Executive Business Impact Analysis
**Status: Planned**

Translate a selected cybersecurity issue or risk into business terms to help executive leadership understand potential consequences and make informed risk decisions.

- Select a relevant cybersecurity risk or issue from the Corvantis environment.
- Evaluate potential operational, financial, reputational, and strategic impacts.
- Explain the business significance in clear, non-technical language.
- Identify practical recommendations and potential risk-reduction measures.
- Present findings and recommendations in an executive-focused summary.

## Project Approach

The workstreams are connected: policy establishes governance expectations, the risk register documents organizational risks and treatment activities, the gap analysis identifies weaknesses in the cybersecurity program, and the executive business impact analysis translates cybersecurity concerns into business implications for leadership.

The NIST CSF Core Function organization above is a portfolio navigation and alignment view. It does not by itself demonstrate that Corvantis has fully implemented or achieved every outcome within a Function. The policies and risk register represent documented governance and risk-management artifacts; implementation evidence and control testing would be needed to assess operational effectiveness.

---

*Note: Corvantis Corporation is fictional. The project is for educational and portfolio demonstration purposes. Policy status and effective dates are illustrative portfolio designations and do not represent approval by an actual organization.*
