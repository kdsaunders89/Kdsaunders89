# Corvantis Corporation
# Password and Authentication Policy

| Document Attribute | Details |
|---|---|
| Policy ID | CC-PAP-001 |
| Policy Owner | Chief Information Security Officer (CISO) |
| Approval Authority | CISO and Senior Management |
| Version | 1.0 |
| Status | Effective |
| Effective Date | December 26, 2026 |
| Review Frequency | Annually |

## 1. Purpose

The purpose of this policy is to establish requirements for passwords, authentication factors, and secure access to Corvantis Corporation systems and information. The policy is intended to reduce the risk of unauthorized access resulting from compromised, weak, reused, or improperly managed credentials.

## 2. Scope

This policy applies to all employees, contractors, vendors, and other authorized third parties who authenticate to Corvantis systems, applications, networks, cloud environments, or information resources.

It covers user accounts, privileged accounts, service accounts, remote access, Microsoft Azure resources, Microsoft Entra ID, and approved personal devices used to access company resources.

## 3. Policy Ownership and Responsibilities

**Chief Information Security Officer (CISO):** Owns and maintains this policy, establishes authentication security requirements, provides oversight, and reviews and approves exceptions.

**Senior Management:** Provides oversight and approves this policy with the CISO.

**GRC Team:** Supports policy reviews, maintains review and approval documentation, and monitors compliance activities.

**IT Support and Infrastructure Teams:** Configure and maintain approved authentication mechanisms, support account recovery, and implement credential security requirements.

**Security Operations:** Monitors authentication activity, investigates suspected credential compromise, and supports incident response.

**Department Managers:** Ensure personnel understand their authentication responsibilities and promptly notify IT when access should change or be removed.

**Employees, Contractors, and Vendors:** Protect credentials and authentication factors, use approved authentication methods, and promptly report suspected compromise or unauthorized access.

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

## 9. Password and Credential Requirements

### 9.1 Password Creation and Protection

Passwords must be unique to the Corvantis account for which they are created and must not be reused across company and personal services. Users must not share passwords or disclose them to other individuals.

Passwords must be sufficiently strong and resistant to common guessing and compromise techniques. Where supported, Corvantis systems should enforce minimum length, block commonly used or compromised passwords, and apply appropriate password creation controls.

### 9.2 Password Storage and Transmission

Passwords and other authentication secrets must not be stored in plaintext, embedded in scripts or source code, or transmitted through unapproved channels. Approved password management and secure secret-storage solutions must be used where available.

### 9.3 Password Changes and Recovery

Users must change credentials when compromise is suspected or confirmed, when directed by Security Operations or IT, or when required by applicable system or risk conditions. Password recovery and reset processes must verify the requester's identity and prevent unauthorized account recovery.

### 9.4 Service and Shared Account Credentials

Service account credentials and other non-human authentication secrets must be restricted to approved technical purposes, protected from unauthorized disclosure, and managed by authorized personnel. Shared or generic user accounts are subject to the authorization and safeguards established in the Access Control Policy (CC-ACP-001).

## 10. Authentication and Multi-Factor Authentication

### 10.1 Multi-Factor Authentication

Multi-factor authentication (MFA) is required for all users accessing Corvantis systems, cloud resources, applications, and remote access services. Authentication shall be centrally managed through Microsoft Entra ID where supported.

### 10.2 Approved Authentication Methods

Corvantis shall use approved authentication methods supported by its identity and technology environment. Authentication methods must be appropriate to the sensitivity of the resource and the risk of the access request. Stronger methods should be used for privileged access and sensitive resources where supported.

### 10.3 Privileged and Remote Authentication

Privileged and remote access must use MFA and be limited to authorized users with an approved business need. Privileged credentials must be protected separately from ordinary user credentials where supported, and privileged authentication activity must be monitored.

### 10.4 Authentication Failures and Suspicious Activity

Repeated failed sign-in attempts, unusual authentication patterns, suspected credential theft, and unexpected MFA prompts must be treated as potential security concerns. Security Operations and IT shall investigate suspicious authentication activity and take appropriate protective action, including account restriction or credential reset when warranted.

## 11. Authentication Monitoring and User Responsibilities

### 11.1 Monitoring and Logging

Authentication events, including successful and failed sign-ins, account changes, and privileged authentication activity, shall be logged and monitored where supported. Microsoft Entra ID, Microsoft Sentinel, and Microsoft Defender shall support identity and security monitoring within the Corvantis environment.

Authentication logs must be protected from unauthorized access or modification and retained in accordance with applicable organizational, legal, regulatory, and contractual requirements.

### 11.2 User Responsibilities

Users must:
- Keep passwords, authentication devices, tokens, and recovery information secure.
- Never approve an authentication request they did not initiate.
- Avoid sharing authentication factors or allowing others to use their accounts.
- Report suspected credential compromise, unexpected MFA prompts, or unauthorized account activity promptly to IT Support or Security Operations.
- Follow approved procedures for account recovery and credential reset.

### 11.3 Response to Suspected Compromise

Suspected or confirmed credential compromise must be reported and handled in accordance with the Incident Management Policy (CC-IMP-001). IT and Security Operations may disable accounts, revoke sessions, reset credentials, or take other actions necessary to protect Corvantis resources.

## NIST Cybersecurity Framework 2.0 Alignment

| Subcategory | NIST CSF Outcome | Policy Alignment |
|---|---|---|
| PR.AA-01 | Identities and credentials for authorized users, services, and hardware are managed by the organization. | Sections 9 and 11 establish credential lifecycle and protection responsibilities. |
| PR.AA-03 | Users, services, and hardware are authenticated. | Section 10 establishes MFA and approved authentication requirements. |
| PR.AA-05 | Access permissions, entitlements, and authorizations are defined in a policy, managed, enforced, and reviewed. | Sections 9 and 10 support controlled use of privileged and service credentials alongside access authorization requirements. |

## Document Control

| Attribute | Details |
|---|---|
| Document ID | CC-PAP-001 |
| Version | 1.0 |
| Policy Owner | CISO |
| Approval Authority | CISO and Senior Management |
| Effective Date | December 26, 2026 |
| Review Frequency | Annual |
| Status | Effective |
