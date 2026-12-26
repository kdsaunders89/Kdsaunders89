# Control Assessment and Gap Analysis

## Purpose
Compare the prospective vendor's questionnaire responses with Corvantis's established security requirements and identify issues that should be resolved before onboarding.

## Assessment Ratings
- **Meets requirement based on response:** The vendor's response appears consistent with the selected requirement, but has not been independently validated.
- **Partially meets / clarification required:** The response addresses part of the requirement, but a material detail or evidence is missing.
- **Gap identified:** The response indicates that a requirement is not met.
- **Not established:** The questionnaire does not provide enough information to determine whether the requirement is met.

## Control 1 — Access Control and Authentication

**Corvantis reference:** Access Control Policy (CC-ACP-001) and Password and Authentication Policy (CC-PAP-001).

**Vendor response summary:** The vendor reports individual accounts, role-based access, and MFA for remote access. It did not confirm that MFA is enforced for every privileged account and did not provide access-review or MFA configuration evidence.

**Assessment:** **Partially meets / clarification required.**

**Identified gap:** Corvantis cannot determine from the questionnaire whether all privileged accounts are protected by MFA or whether the vendor's access reviews are performed consistently.

**Potential business impact:** Insufficient control over privileged access could increase the risk of unauthorized access to systems or Corvantis information.

**Requested follow-up:** Obtain confirmation of MFA coverage for all privileged accounts and a sample or summary of the vendor's access review process.

## Control 2 — Incident Management and Reporting

**Corvantis reference:** Incident Management Policy (CC-IMP-001).

**Vendor response summary:** The vendor reports that it maintains incident response procedures and documents incidents. It says customers are notified when an incident is confirmed to affect them, but did not provide a specific notification timeframe or contractual commitment.

**Assessment:** **Partially meets / clarification required.**

**Identified gap:** The questionnaire does not establish how quickly Corvantis would be notified after a security incident that may affect its data or services, and no contractual notification timeframe was provided.

**Potential business impact:** Delayed notification could limit Corvantis's ability to investigate, contain impact, meet its own obligations, and communicate with affected stakeholders.

**Requested follow-up:** Obtain the vendor's incident response plan or relevant summary and confirm a defined notification timeframe in the contract or security addendum.

## Summary of Findings

| Control area | Assessment | Main issue |
|---|---|---|
| Access control and authentication | Partially meets / clarification required | Privileged MFA coverage and access-review evidence are not established. |
| Incident management and reporting | Partially meets / clarification required | Customer notification timeframe and contractual commitment are not established. |

## Assessment Conclusion
Based on the questionnaire alone, neither control area can be treated as fully verified. The vendor describes relevant security practices, but important details and supporting evidence remain outstanding. The findings should be considered during the vendor-risk decision and resolved through clarification, evidence review, or contractual conditions as appropriate.
