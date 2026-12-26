# Categorize

## NIST RMF Step
**Categorize** — Determine the potential adverse impact to organizational operations and assets, individuals, other organizations, and the Nation resulting from the loss of confidentiality, integrity, or availability of systems and information.

## Corvantis Application
The existing enterprise risk register identifies information and technology-related risk scenarios. These scenarios provide inputs to further system and information categorization, but they do not constitute formal FIPS 199 security categorization.

### Identified Risk Scenarios

| Risk ID | Scenario | Category |
|---|---|---|
| RISK-001 | Unpatched vulnerability on an internet-facing server could be exploited. | Security |
| RISK-002 | A key vendor providing critical software support could go out of business or discontinue service. | Third-Party |
| RISK-003 | An aging office Wi-Fi router could fail and disrupt work. | Operational |
| RISK-004 | Outdated software on Database Server 02 exposes customer data to potential compromise. | Security |
| RISK-005 | A Windows application server is running outdated patches. | Security |
| RISK-006 | MFA is not fully incorporated into business systems and applications. | Security |

### Information and System Considerations
Categorization should identify the information types processed, stored, and transmitted by each system and determine potential impact to:
- **Confidentiality** — unauthorized disclosure of information.
- **Integrity** — unauthorized modification or destruction of information.
- **Availability** — disruption of access to or use of information and systems.

### Required Follow-on Work
To complete this RMF step for a defined information system, Corvantis would need to:
1. Document the system description and authorization boundary.
2. Identify the information types processed, stored, and transmitted.
3. Determine impact levels for confidentiality, integrity, and availability using the applicable categorization methodology.
4. Document the resulting security categorization.
5. Obtain the required senior-level review and approval.

## Important Distinction
The 1–5 likelihood and impact scores in the enterprise risk register are enterprise risk-scoring values. They are not FIPS 199 Low, Moderate, or High security impact categorizations. The existing risk register is therefore supporting input, not a completed RMF Categorize decision.

## NIST Reference
NIST SP 800-37 Rev. 2, Chapter 3, Section 3.2 — Categorize, including Tasks C-1 (System Description), C-2 (Security Categorization), and C-3 (Security Categorization Review and Approval).
