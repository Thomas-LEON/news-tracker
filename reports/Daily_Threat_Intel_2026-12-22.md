# Daily Threat Intel Report
**Date:** December 22, 2026

🟠 **Threat Score:** 73/100
*(Auditable Metrics - Threat Capability: 6/10 | Event Frequency: 8/10 | Business Impact: 8/10)*

**Executive Summary - Incidents:**
1. Incident Title: Ivanti Cloud ITSM and ClickDimensions Platform Compromise via Credential Abuse (December 21-22, 2026)
2. Incident Title: Coinbase Vendor Data Breach via AU10TIX (December 21, 2026)

---

## Incident Title: Ivanti Cloud ITSM and ClickDimensions Platform Compromise via Credential Abuse (December 21-22, 2026)

**Incident Metadata:**
- **Primary Category:** SUPPLY CHAIN
- **News Nature:** New attack
- **Timeline:** [Incident Date: December 19-21, 2026 | Source Publication Date: December 22, 2026]
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** Unknown
- **List of Companies Impacted:** Ivanti, ClickDimensions

Ivanti and ClickDimensions have suspended their cloud-hosted services following the unauthorized use of stolen customer credentials to access Microsoft 365 environments and internal application secrets. The campaign, linked to the threat actor Storm-3429, utilized AI-assisted techniques to target service principals and application integrations.

**Overview**
The incident involves a coordinated campaign where attackers leveraged harvested credentials to gain unauthorized access to customer environments. Ivanti suspended its cloud-hosted IT Service Management (ITSM) service after confirming that stolen credentials were used to access Microsoft 365 tenants. Simultaneously, ClickDimensions took its platform offline after detecting the abuse of customer application secrets across 18 tenants.

**The Breach Mechanism**
- **Credential Harvesting:** Attackers accessed a database containing credentials that customers had shared with the Ivanti platform.
- **AI-Assisted Targeting:** Microsoft identified the campaign as Storm-3429, noting the use of AI to facilitate the abuse of service principals and application integrations within Entra ID tenants.
- **Unauthorized Integration Access:** By abusing these secrets, the threat actors gained the ability to interact with customer Microsoft 365 environments, potentially leading to data exfiltration or further lateral movement.

**Impact and Consequences**
- **Service Disruption:** Both Ivanti and ClickDimensions were forced to take their platforms offline, causing significant operational downtime for enterprise clients.
- **Data Exposure:** The compromise of service principals and application secrets poses a high risk of unauthorized access to sensitive corporate data stored within integrated Microsoft 365 environments.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Immediately rotate all service principal secrets and API keys associated with third-party SaaS integrations.
- **II. Identity & Access Management (Containment):** Enforce strict Conditional Access policies in Entra ID, requiring phishing-resistant MFA for all service accounts and application integrations.
- **III. Infrastructure Intelligence (Detection):** Implement continuous monitoring for anomalous sign-in patterns and unauthorized modifications to Entra ID application permissions.
- **IV. Operational Resilience:** Conduct a comprehensive audit of all third-party vendor access rights to ensure the principle of least privilege is strictly applied.
- **V. Simulation environment:** Perform tabletop exercises simulating a supply chain compromise to test the speed of incident response and secret rotation procedures.

**Conclusion**
This incident highlights the critical risk posed by third-party SaaS integrations. Organizations must treat service principals and application secrets with the same security rigor as human user credentials.

**Further Reading**
[Microsoft Security Blog - Storm-3429 Analysis]

**Footnotes**
[1. https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html]
[2. https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html]
[3. https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html]

---

## Incident Title: Coinbase Vendor Data Breach via AU10TIX (December 21, 2026)

**Incident Metadata:**
- **Primary Category:** DATA LEAK
- **News Nature:** New attack
- **Timeline:** [Incident Date: December 2026 | Source Publication Date: December 21, 2026]
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** Unknown
- **List of Companies Impacted:** Coinbase, AU10TIX

Coinbase, a major cryptocurrency exchange, disclosed that a breach at its identity verification vendor, AU10TIX, resulted in the theft of customer KYC (Know Your Customer) verification information.

**Overview**
The breach occurred at AU10TIX, a third-party service provider responsible for identity verification. Attackers successfully compromised the vendor's systems, leading to the unauthorized access and exfiltration of sensitive KYC data belonging to Coinbase customers.

**The Breach Mechanism**
- **Third-Party Compromise:** The attack targeted the supply chain by breaching a vendor (AU10TIX) rather than the primary institution (Coinbase) directly.
- **Data Exfiltration:** Once inside the vendor's environment, attackers accessed databases containing identity verification documents and personal information submitted by users for regulatory compliance.

**Impact and Consequences**
- **Regulatory Exposure:** The loss of KYC data triggers significant GDPR and DORA compliance risks, as this information is highly sensitive and regulated.
- **Customer Risk:** Exposed KYC data increases the risk of identity theft and targeted phishing attacks against the affected Coinbase user base.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Review and tighten vendor security assessment protocols, specifically focusing on the data handling practices of identity verification partners.
- **II. Identity & Access Management (Containment):** Ensure that all vendor-shared data is encrypted at rest and in transit, with access restricted to the minimum necessary personnel.
- **III. Infrastructure Intelligence (Detection):** Establish real-time monitoring for data egress from vendor environments that handle sensitive bank data.
- **IV. Operational Resilience:** Develop a robust communication plan for customers in the event of a vendor-side breach to mitigate reputational damage.
- **V. Simulation environment:** Conduct supply chain risk assessments to identify and mitigate single points of failure in the identity verification pipeline.

**Conclusion**
This breach underscores the necessity of extending security oversight to all third-party vendors, as their vulnerabilities directly impact the security posture of the financial institution.

**Further Reading**
[BleepingComputer - Coinbase Vendor Breach Report]

**Footnotes**
[1. https://www.bleepingcomputer.com/news/security/coinbase-discloses-vendor-data-breach-exposing-kyc-verification-info/]