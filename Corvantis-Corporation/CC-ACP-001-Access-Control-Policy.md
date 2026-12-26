# Corvantis Corporation
# Access Control Policy

| Document Attribute | Details |
|---|---|
| Policy ID | CC-ACP-001 |
| Policy Owner | Chief Information Security Officer (CISO) |
| Approval Authority | CISO and Senior Management |
| Version | 1.0 |
| Status | Effective |
| Effective Date | December 26, 2026 |
| Review Frequency | Annually |

## 1. Purpose

The purpose of this policy is to establish requirements for controlling access to Corvantis Corporation information, systems, applications, networks, and technology resources. This policy ensures access is authorized, appropriate to business responsibilities, limited to the minimum necessary privileges, and reviewed throughout the access lifecycle.

## 2. Scope

This policy applies to all employees, contractors, vendors, and other authorized third parties who access Corvantis information or technology resources.

It covers on-premises and cloud systems, Microsoft Azure resources, Microsoft Entra ID identities, applications, networks, company-managed devices, and approved personal devices used to access company resources.

## 3. Policy Ownership and Responsibilities

**Chief Information Security Officer (CISO):**
- Owns and maintains this policy and establishes enterprise access-control requirements.
- Reviews and approves exceptions, including authorized use of shared or generic accounts.
- Provides oversight of access-control compliance.

**Senior Management:** Provides oversight and approves this policy with the CISO.

**GRC Team:** Supports policy reviews, maintains review and approval records, and monitors completion of access reviews and related compliance activities.

**Department Managers and Access Sponsors:**
- Approve access based on job responsibilities and legitimate business need.
- Review user access and request changes or removal when responsibilities or business needs change.
- Promptly notify IT when personnel leave or no longer require access.

**IT Support and Infrastructure Teams:**
- Provision, modify, and revoke access based on documented approval.
- Implement approved access permissions and technical safeguards.
- Maintain relevant account and access records.

**Security Operations:** Monitors relevant authentication, account, and privileged activity and investigates suspicious access activity.

**Employees, Contractors, and Vendors:** Use only authorized accounts and access, protect authentication information, and promptly report suspected unauthorized access.

## 4. Policy Review

The CISO shall review this policy at least annually and when significant changes occur involving organizational operations, technology, cybersecurity risks, or applicable legal, regulatory, and contractual requirements.

The GRC team shall document review dates, reviewers, revisions, approvals, and the next scheduled review.

## 5. Enforcement

Failure to comply with this policy may result in corrective or disciplinary action based on the severity, frequency, and impact of the violation. Actions may include additional training, access restriction or removal, employee discipline up to termination, and appropriate contractual or business actions involving vendors and third parties.

## 6. Policy Exceptions

Exceptions must be submitted to the CISO for review and approval. Requests must document the business justification, affected requirements, associated risks, safeguards, approval decision, conditions, and expiration date. Approved exceptions must be periodically reviewed and renewed before expiration when continued approval is justified.

## 7. Approval and Effective Date

This policy requires approval from the CISO and Senior Management. It is designated Effective for the Corvantis Corporation portfolio as of December 26, 2026. The CISO is responsible for maintaining the policy and coordinating future reviews.

## 8. Distribution and Document Control

The official policy shall be maintained in a centralized, access-controlled repository designated by Corvantis. The GRC team shall maintain version history, revision records, review documentation, approval records, and distribution information.

## 9. Identity and Account Management

### 9.1 Account Provisioning and Changes

Access must be approved by the applicable Department Manager or authorized business sponsor before IT provisions or modifies an account. Access must be based on a documented business need and the user's assigned responsibilities.

Each user must be assigned a unique account. Account access must be modified when job duties, department, contract status, or business requirements change.

### 9.2 Account Termination and Removal

Access must be revoked promptly when an employee, contractor, or vendor relationship ends or when an individual no longer has an approved business need. Department Managers and third-party sponsors are responsible for notifying IT of departures and access changes without unnecessary delay.

### 9.3 Shared and Generic Accounts

Shared or generic accounts are prohibited unless the CISO authorizes their use for a legitimate technical or business purpose. Approved accounts must have a documented business owner, defined purpose, appropriate safeguards, and periodic review.

## 10. Authentication Requirements

### 10.1 Multi-Factor Authentication

Multi-factor authentication (MFA) is required for users accessing Corvantis systems, cloud resources, applications, and remote access services. Authentication shall be centrally managed through Microsoft Entra ID where supported.

### 10.2 Credential Protection

Users must protect passwords, authentication factors, recovery codes, and other authentication information from disclosure or unauthorized use. Credentials must not be shared or stored in unapproved locations. Suspected credential compromise must be reported promptly to IT Support or Security Operations.

### 10.3 Authentication Monitoring

Authentication activity, including failed attempts and suspicious sign-in behavior, shall be logged and monitored using available security capabilities, including Microsoft Sentinel and Microsoft Defender. Access to authentication logs must be restricted to authorized personnel.

## 11. Access Authorization and Privilege Management

### 11.1 Least Privilege

Access permissions must be limited to the minimum resources and privileges necessary to perform approved job responsibilities. Access must not be granted solely for convenience or potential future use.

### 11.2 Access Reviews

Department Managers shall review employee, contractor, and vendor access at least quarterly to confirm that permissions remain appropriate. Managers must identify unnecessary or excessive access and request changes or removal. IT shall implement approved changes, and GRC shall document and monitor review completion.

### 11.3 Privileged Access

Privileged access must be restricted to authorized personnel with a documented business justification and manager approval. IT shall provision approved privileged access, and Security Operations shall support enhanced monitoring of privileged activity. Privileged permissions must be reviewed as part of the access review process.

### 11.4 Remote Access and BYOD

Personal devices used to access Corvantis resources must meet applicable company security requirements. Remote and BYOD access must use required authentication and applicable device security controls. Access may be restricted or revoked when a device does not meet established requirements or presents unacceptable risk.

### 11.5 Access Logging and Monitoring

Relevant account changes, authentication events, privileged activity, and access to sensitive information shall be logged and monitored where supported. Logs must be protected from unauthorized access or modification and retained in accordance with applicable organizational, legal, regulatory, and contractual requirements.

## NIST Cybersecurity Framework 2.0 Alignment

| Subcategory | NIST CSF Outcome | Policy Alignment |
|---|---|---|
| PR.AA-01 | Identities and credentials for authorized users, services, and hardware are managed by the organization. | Section 9 establishes account lifecycle and identity management requirements. |
| PR.AA-03 | Users, services, and hardware are authenticated. | Section 10 establishes MFA and credential-protection requirements. |
| PR.AA-05 | Access permissions, entitlements, and authorizations are defined in a policy, managed, enforced, and reviewed. | Section 11 establishes authorization, least privilege, and periodic access reviews. |

## Document Control

| Attribute | Details |
|---|---|
| Document ID | CC-ACP-001 |
| Version | 1.0 |
| Policy Owner | CISO |
| Approval Authority | CISO and Senior Management |
| Effective Date | December 26, 2026 |
| Review Frequency | Annual |
| Status | Effective |
