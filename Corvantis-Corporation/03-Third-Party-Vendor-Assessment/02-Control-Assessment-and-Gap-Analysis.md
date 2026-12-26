# Control Assessment and Gap Analysis

## 1. Purpose and Scope

This assessment compares Northstar Cloud Services' completed security questionnaire with selected Corvantis security requirements. Northstar is a fictional prospective provider of a hosted business application and data-processing services.

The review is intentionally limited to two control areas:

1. Access Control and Authentication
2. Incident Management and Reporting

The assessment uses Corvantis policies as the organization's internal requirements and the NIST Cybersecurity Framework (CSF) 2.0 as a framework reference. The mapping identifies relevant outcomes; it does not represent a certification, audit, or complete assessment of the vendor's security program.

## 2. Assessment Methodology

The review follows five steps:

1. **Questionnaire review:** Identify the vendor's stated security practices and any unanswered or unclear details.
2. **Control mapping:** Connect the selected Corvantis policy requirements to relevant NIST CSF 2.0 outcomes.
3. **Gap identification:** Compare the vendor's statements with the mapped requirements and identify missing details or evidence.
4. **Risk consideration:** Describe the potential business impact to Corvantis if the gap remains unresolved.
5. **Recommendation:** Identify the follow-up needed before the vendor receives access to Corvantis systems or information.

### Assessment Ratings

- **Meets requirement based on response:** The vendor's response appears consistent with the selected requirement, but has not been independently validated.
- **Partially meets / clarification required:** The response addresses part of the requirement, but a material detail or supporting evidence is missing.
- **Gap identified:** The response indicates that a requirement is not met.
- **Not established:** The questionnaire does not provide enough information to determine whether the requirement is met.

A questionnaire response is a vendor assertion, not proof that a control is designed or operating effectively. No supporting evidence was provided for the practices described in this assessment.

## 3. Control Mapping

The table below connects Corvantis's internal policy requirements to relevant NIST CSF 2.0 outcomes and the vendor's questionnaire responses.

| Assessment area | Corvantis requirement | NIST CSF 2.0 reference | Mapping rationale |
|---|---|---|---|
| Access permissions and reviews | Access Control Policy (CC-ACP-001) | **PR.AA-05** — Access permissions, entitlements, and authorizations are defined in a policy, managed, enforced, and reviewed, and incorporate the principles of least privilege and separation of duties. | Relevant to role-based access and periodic management access reviews. |
| Authentication and MFA | Password and Authentication Policy (CC-PAP-001) | **PR.AA-03** — Users, services, and hardware are authenticated. | Relevant to the vendor's authentication practices and whether MFA is applied to privileged accounts. |
| Incident notification | Incident Management Policy (CC-IMP-001) | **RS.CO-02** — Internal and external stakeholders are notified of incidents. | Relevant to notifying Corvantis when a security incident affects its data or services and to defining notification expectations. |

**Mapping note:** The NIST CSF references describe outcomes, not a prescribed technical solution or a standalone pass/fail test. Corvantis policy references represent the internal requirements selected for this fictional assessment. The mapping does not imply that NIST has endorsed the vendor or that the vendor has demonstrated conformance.

## 4. Control 1 — Access Control and Authentication

**Corvantis policy references:** Access Control Policy (CC-ACP-001) and Password and Authentication Policy (CC-PAP-001).

**NIST CSF 2.0 references:**
- **PR.AA-03:** Users, services, and hardware are authenticated.
- **PR.AA-05:** Access permissions, entitlements, and authorizations are defined in a policy, managed, enforced, and reviewed, and incorporate the principles of least privilege and separation of duties.

### Vendor response

Northstar reports that it:
- Assigns unique accounts to users.
- Uses role-based access.
- Requires MFA for remote access.

The questionnaire did not confirm whether MFA is enforced for every privileged account. The vendor also did not provide access-review records, an access-review procedure, or MFA configuration evidence.

### Assessment

**Partially meets / clarification required.**

The reported use of unique accounts and role-based access is relevant to Corvantis's access-control expectations. However, the questionnaire does not establish whether privileged accounts are consistently protected by MFA or whether access permissions are reviewed as described.

### Identified gaps

1. **Privileged MFA coverage is not established.** MFA is reported for remote access, but the response does not confirm coverage for all privileged accounts.
2. **Access-review operation is not established.** The vendor reports role-based access and management reviews, but no process description or evidence was provided to show that permissions are periodically reviewed and unnecessary access is removed.

### Potential business impact

If privileged access is not adequately protected or permissions are not reviewed, unauthorized users could gain access to the hosted application or information processed for Corvantis. Excessive or outdated permissions could increase the potential scope and impact of an account compromise.

### Requested follow-up

- Obtain written confirmation of MFA enforcement for all privileged accounts, including any documented exceptions.
- Request a summary of the access-review process, including review frequency, responsible role, and how access changes or removals are tracked.
- Request appropriate supporting evidence, such as a redacted access-review record or MFA policy/configuration summary.

## 5. Control 2 — Incident Management and Reporting

**Corvantis policy reference:** Incident Management Policy (CC-IMP-001).

**NIST CSF 2.0 reference:**
- **RS.CO-02:** Internal and external stakeholders are notified of incidents.

### Vendor response

Northstar reports that it:
- Maintains documented incident response procedures.
- Documents and reviews incidents.
- Notifies customers when an incident is confirmed to affect them.

The vendor did not provide a specific customer notification timeframe or a contractual commitment defining when Corvantis would be notified.

### Assessment

**Partially meets / clarification required.**

The vendor's reported incident response process and customer notification practice are relevant to the selected requirement. However, the questionnaire does not establish when notification would occur, what notification threshold applies, or whether the commitment is included in the contract.

### Identified gap

**Customer notification expectations are not defined.** Without a stated timeframe and contractual commitment, Corvantis cannot determine how promptly it would be informed of an incident affecting its data or services.

### Potential business impact

Delayed notification could limit Corvantis's ability to investigate, coordinate response activities, contain impact, meet applicable obligations, and communicate with affected stakeholders.

### Requested follow-up

- Obtain the vendor's incident response plan or a relevant summary describing customer notification procedures.
- Confirm the events that trigger customer notification, including incidents that may affect Corvantis data or service availability.
- Establish a defined notification timeframe and communication obligations in the contract or a security addendum.
- Request appropriate supporting evidence, such as a redacted incident procedure or the proposed contractual language.

## 6. Gap Analysis Summary

| Control area | Corvantis policy / NIST CSF 2.0 mapping | Assessment | Outstanding issue |
|---|---|---|---|
| Access control and authentication | CC-ACP-001 / CC-PAP-001; PR.AA-03 and PR.AA-05 | Partially meets / clarification required | Privileged MFA coverage and operation of access reviews are not established. |
| Incident management and reporting | CC-IMP-001; RS.CO-02 | Partially meets / clarification required | Customer notification trigger, timeframe, and contractual commitment are not established. |

### Overall assessment

Both reviewed control areas have relevant practices reported by the vendor, but neither can be treated as fully verified based on the questionnaire. The principal concern is not that the vendor has confirmed an absence of controls; it is that the available responses do not provide enough detail or evidence to establish whether the selected requirements are consistently met.

## 7. Assessment Conclusion

**Assessment outcome: Follow-up required before onboarding approval.**

The current questionnaire supports a conditional recommendation only. Corvantis should obtain and review the requested MFA, access-review, and incident-notification information before granting Northstar access to Corvantis systems or information.

If the vendor provides satisfactory clarification and evidence, Corvantis can reassess the findings and document whether the gaps are resolved. If the vendor cannot meet the requirements, Corvantis should evaluate additional safeguards, contractual conditions, or an alternative provider before proceeding.

This assessment does not constitute final vendor approval. The vendor-risk decision remains with the authorized Corvantis decision-makers.

## 8. Assessment Limitations

- Northstar Cloud Services and its questionnaire responses are fictional and created for this portfolio exercise.
- The assessment is based on questionnaire responses only; no independent testing, audit, configuration review, or validation was performed.
- No supporting evidence was supplied for the practices described by the vendor.
- Only the two control areas listed in the scope were reviewed. No conclusion is made about the vendor's overall security posture or controls outside this limited review.
- NIST CSF 2.0 references are used to organize and describe relevant cybersecurity outcomes. They are not treated as a certification or as proof of compliance.
