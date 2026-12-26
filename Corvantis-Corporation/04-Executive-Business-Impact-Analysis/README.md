# Executive Business Impact Analysis — RISK-005
## Outdated Security Patches on a Windows Application Server

| Document detail | Information |
|---|---|
| Organization | Corvantis Corporation (fictional) |
| Risk ID | RISK-005 |
| Risk category | Security |
| Affected asset | Windows application server |
| Risk owner | IT Infrastructure Manager |
| Likelihood | 4 — High |
| Business impact rating | 5 — Severe |
| Risk score | 20 — High |
| Risk response | Mitigate |
| Recorded status | In Progress |
| Original target date | November 12, 2026 — requires owner confirmation |

> **Portfolio notice:** Corvantis Corporation and this risk scenario are fictional. This analysis describes possible business consequences. It does not mean the server has been breached or that an incident has occurred.

## 1. Executive Summary

Corvantis has identified a high-priority risk involving a Windows application server that is running outdated security patches. These updates are important because they fix known weaknesses that attackers may otherwise use to access systems without permission.

If someone takes advantage of these weaknesses, the impact could go beyond the server. Corvantis could lose access to important business applications, experience delays in its services, expose customer or company information, and face unexpected recovery costs. A serious incident could also lead to legal obligations, contract disputes, lost customers, and damage to the company's reputation.

The risk register gives this issue a score of **20 — High**. The IT Infrastructure Manager is responsible for the risk, and the recorded response is to reduce it. The original target date was November 12, 2026, and the register still lists the item as In Progress. Because that date has passed, management should confirm whether the issue has been resolved or whether a new completion date is needed.

This risk matters to the wider Corvantis security program. The security policies set expectations for protecting systems and information. The risk register records the issue and assigns responsibility. The vendor assessment shows why outside providers must also meet security expectations. The incident management policy describes how Corvantis would respond if a security event occurred. Together, these efforts help the company prevent problems, limit their impact, and remain accountable.

**Executive takeaway:** Outdated patches may create an opening for an attacker and expose Corvantis to business disruption, financial loss, legal and contractual issues, and reputational damage. Management should ensure the issue is addressed, confirm the current status, and require evidence that the risk has been reduced before considering it resolved.

## 2. What Is the Risk and Why Does It Matter?

The risk is that the Windows application server has not received the security updates needed to address known software weaknesses. If an attacker takes advantage of one of those weaknesses, they may gain unauthorized access or disrupt the server.

The server supports business applications, so an issue with it could affect more than the IT department. Depending on what the application does and what information it handles, the impact could reach employees, customers, business partners, and other company systems.

The current risk record does not identify the exact missing updates, the application hosted on the server, or the information the server can access. Those details should be confirmed before Corvantis makes claims about a specific vulnerability or the amount of information that could be affected.

The key business concern is straightforward: **a weakness in one server could interrupt business services, expose information, and create costs and obligations for the wider organization.**

## 3. Potential Business Impact

### Operational impact

If the server becomes unavailable or cannot be trusted, employees may lose access to applications they need to do their jobs. Work may slow down or stop while IT investigates and restores service. If customers rely on the application, they may also experience delays or an interruption in service.

Possible effects include:
- Employees being unable to complete normal business activities.
- Delays in customer requests, transactions, or service delivery.
- Work having to be completed manually until systems are restored.
- Other departments being pulled away from their regular responsibilities to help manage the incident.
- Missed customer commitments or service-level requirements.

The actual level of disruption will depend on how important the application is, how many people rely on it, and how quickly service can be restored.

### Information and customer impact

If the server stores or provides access to customer, employee, or company information, an attacker may be able to view, copy, change, or delete that information.

This could lead to:
- Exposure of personal or confidential information.
- Loss of trust from customers who provided information to Corvantis.
- Additional work to determine what information was affected and whether it can be trusted.
- Customer complaints, disputes, or requests for further security assurances.
- Possible notification responsibilities if protected personal information is involved.

Corvantis has a Data Classification Policy that distinguishes Public, Internal, Confidential, and Restricted information. The company should confirm what type of information the application server handles so that the possible impact can be assessed accurately.

### Financial impact

A security incident could cost Corvantis money in several ways. The company may need to pay for outside specialists, restore systems, investigate what happened, support affected customers, and use employee time to manage the situation.

Potential costs include:
- Emergency IT support and system restoration.
- Outside security and investigation services.
- Employee time spent responding to the incident instead of regular work.
- Lost business or delayed customer services.
- Legal advice and review of contractual obligations.
- Customer notifications and support, if required.
- Contractual payments or service credits, where agreements require them.
- Possible claims, legal expenses, or other costs arising from the incident.

The final cost would depend on how serious the incident is, how long services are affected, what information is involved, and how many customers or employees are impacted.

### Legal and contractual impact

A security incident does not automatically mean Corvantis has broken the law or will receive a fine. However, if personal information or customer data is affected, the company may have legal or contractual responsibilities.

For example:

- **State privacy and breach-notification laws:** All U.S. states have laws that may require organizations to notify affected individuals or other parties when certain types of personal information are exposed. The specific requirements and deadlines depend on the information involved and the states connected to the affected individuals.
- **Customer contracts:** Agreements may require Corvantis to protect customer information, report certain incidents, cooperate with investigations, or meet service commitments. Failure to meet those terms could lead to disputes, additional costs, or loss of business.
- **Vendor agreements:** If an outside provider supports or hosts the affected application, its agreement with Corvantis may affect who must respond, provide information, or notify the other party.
- **SOC 2 and customer assurance:** SOC 2 is not a law, but customers may rely on SOC 2 reports when deciding whether to trust a service provider. A serious incident or weak security practices could lead to additional questions, closer review, and reduced customer confidence.
- **Other legal requirements:** Any additional requirements would depend on the actual services Corvantis provides and the type of information it handles. The company should not assume that regulations such as HIPAA or PCI DSS apply unless its business activities and data bring it within their scope.

If an incident occurs, Corvantis should involve legal counsel to determine which laws, contracts, and notification requirements apply. The company should not assume that every possible law or penalty applies to this scenario.

### Reputation and customer trust

Customers expect Corvantis to protect the information and services they rely on. If a security incident becomes public, customers and business partners may question whether the company is managing its systems responsibly.

Possible effects include:
- Customers losing confidence in Corvantis's ability to protect their information.
- Existing customers reconsidering or ending business relationships.
- Prospective customers choosing another provider.
- More detailed security reviews before customers agree to work with Corvantis.
- Negative public attention and damage to the company's reputation.

Even after systems are restored, Corvantis may need time and effort to rebuild customer confidence. The company may have to show that the problem was addressed and that steps were taken to prevent a similar incident.

## 4. Potential Financial Impact

The exact financial impact cannot be calculated from the current risk register because Corvantis has not provided actual revenue, employee costs, application usage, customer numbers, recovery expenses, or contract terms.

The following examples show how costs could grow depending on the scale of an incident. These are **illustrative assumptions for the portfolio**, not actual Corvantis financial figures or predictions.

For this example, employee downtime is estimated at $50 per employee per hour. This is an assumed cost used to demonstrate the calculation.

| Example cost | Limited disruption | Significant incident | Severe incident |
|---|---:|---:|---:|
| Employees affected | 100 | 250 | 500 |
| Time affected | 4 hours | 8 hours | 24 hours |
| Estimated employee downtime | $20,000 | $100,000 | $600,000 |
| Outside response and investigation | $25,000 | $100,000 | $300,000 |
| System restoration | $10,000 | $50,000 | $100,000 |
| Legal and compliance support | $10,000 | $40,000 | $150,000 |
| **Illustrative total** | **$65,000** | **$290,000** | **$1,150,000** |

These totals do not include every possible expense. They exclude potential lost sales, customer support, customer notification, contractual payments, lawsuits, regulatory penalties, or long-term customer loss. Depending on what happens, the final cost could be higher or lower.

### How to understand the numbers

- A **limited disruption** could involve a short interruption affecting a smaller group of employees, with relatively straightforward recovery.
- A **significant incident** could affect more employees, require outside assistance, and take longer to investigate and restore.
- A **severe incident** could involve a major service interruption, extensive recovery work, legal review, and a larger impact on customers and business operations.

The figures are not probabilities and do not mean Corvantis is expected to lose these amounts. They demonstrate that the cost of a security incident can include much more than fixing the server.

**Financial takeaway:** Addressing the patching issue requires planned time and resources. Leaving the risk unresolved could expose Corvantis to larger and less predictable costs if an incident occurs. Management should compare the cost of addressing the issue now with the potential business cost of dealing with a serious incident later.

## 5. What Management Needs to Understand and Decide

Management does not need to make the technical changes to the server. It does need to make sure the risk is being managed and that someone is accountable for resolving it.

The key points for management are:

1. **Recognize the business risk.** This is not just an IT maintenance issue. It could affect business services, customer information, finances, legal responsibilities, and the company's reputation.
2. **Confirm the current status.** The original November 12, 2026 target date has passed. The IT Infrastructure Manager should confirm whether the issue has been resolved or provide an updated completion date.
3. **Require accountability.** The assigned risk owner should report progress and explain any delay that leaves the business exposed.
4. **Understand the possible business impact.** Corvantis should confirm which business activities, customers, and information depend on the application server so that management understands what could be affected.
5. **Require proof before closing the risk.** The risk should not be considered resolved simply because work was planned or started. The company should receive confirmation that the problem has been addressed and reviewed.
6. **Make an informed decision about remaining risk.** If the issue cannot be resolved immediately, management should understand the reason, the possible consequences, and the temporary steps being taken to reduce exposure.

### Final Recommendation

RISK-005 should remain a **High** priority until Corvantis confirms that the outdated patches have been addressed and that the server is appropriately protected. The IT Infrastructure Manager should provide an updated status and completion date. Management should continue to oversee the issue until there is enough evidence to support closing or changing the risk rating.

The main message is that **the cost of preventing a security problem is more predictable than the cost of recovering from one.** Addressing this risk helps protect Corvantis's operations, customers, finances, legal position, and reputation.

---

*This executive analysis is an educational portfolio document for a fictional organization. Financial figures are illustrative assumptions only. Legal and contractual obligations depend on the actual facts, applicable laws, and agreements.*
