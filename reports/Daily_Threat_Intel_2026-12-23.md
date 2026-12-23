# Daily Threat Intel Report
**Date:** December 23, 2026

🟠 **Threat Score:** 73/100
*(Auditable Metrics - Threat Capability: 6/10 | Event Frequency: 8/10 | Business Impact: 8/10)*

**Executive Summary - Incidents:**
1. ServiceNow AI Platform Zero-Day Exploited in Active Cyberattacks (December 23, 2026)
2. Voya Financial Discloses Data Breach Exposing Financial Advisors' Sensitive Information (October - December 2026)
3. Sompo Japan Insurance Vendor Compromise Exposes 27.57 Million Customer Records (December 2026)
4. Dicker Data Microsoft Cloud Solution Provider Environments Breached (December 22, 2026)
5. DigiCert Web Supply Chain Compromised to Skim Payment Card Data (December 23, 2026)
6. Critical Flaw in MongoDB Ops Manager Enables Unauthenticated Admin Password Resets (CVE-2026-155101) (December 23, 2026)

---

*(Auditable Metrics - Threat Capability: 6/10 | Event Frequency: 8/10 | Business Impact: 8/10)*

## ServiceNow AI Platform Zero-Day Exploited in Active Cyberattacks (December 23, 2026)

**Incident Metadata:**
- **Primary Category:** AI
- **News Nature:** Zero-Day Exploitation / Vulnerability Disclosure
- **Timeline:** Incident Date: December 2026 | Source Publication Date: December 23, 2026
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** Global Cloud & On-Premises Instances
- **List of Companies Impacted:** ServiceNow, Enterprise Customers

On December 23, 2026, ServiceNow and cybersecurity authorities issued urgent advisories regarding an actively exploited zero-day vulnerability in the ServiceNow AI Platform. Threat actors are actively leveraging this vulnerability to execute remote code on vulnerable enterprise instances.¹

**Overview**
ServiceNow disclosed a critical-severity zero-day vulnerability in its AI Platform component that is being actively targeted by adversaries in wild attack campaigns.¹ ² The flaw allows remote, unauthenticated attackers to escape the application sandbox and execute arbitrary code on affected instances. Due to the high risk to enterprise infrastructure, the Cybersecurity and Infrastructure Security Agency (CISA) added the flaw to its Known Exploited Vulnerabilities (KEV) catalog, mandating federal agencies and enterprise defenders to apply vendor-provided patches by December 25, 2026.² ³

**The Breach Mechanism**
- **Unauthenticated Sandbox Escape:** The flaw resides in the execution environment of the ServiceNow AI Platform, allowing an unauthenticated remote user to bypass security boundaries.¹ ²
- **Remote Code Execution (RCE):** By exploiting the sandbox breakout, attackers can execute arbitrary commands on the underlying server with the privileges of the ServiceNow application process.²
- **Automated AI Exploitation:** Threat intelligence reports indicate that adversaries are deploying automated tools and AI agents to scan for and exploit vulnerable endpoints globally.³

**Impact and Consequences**
- **Enterprise Infrastructure Exposure:** Compromise of ServiceNow instances grants attackers access to highly sensitive IT service management (ITSM) operational data, internal workflows, and integration secrets.
- **Regulatory and Operational Risk:** Uncontained RCE on corporate ITSM platforms creates significant risk under regulatory frameworks like DORA and GDPR due to potential exposure of internal systems and customer data.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Emergency patching of all ServiceNow AI Platform instances prior to the December 25 deadline, prioritizing internet-facing portals.
- **II. Identity & Access Management (Containment):** Restrict access to ServiceNow administrative interfaces to authorized corporate IP ranges via secure VPN/ZTNA controls.
- **III. Infrastructure Intelligence (Detection):** Deploy behavioral detection signatures to monitor for unauthorized process spawning or sandbox escaping activity originating from ServiceNow application instances.
- **IV. Operational Resilience:** Prepare isolated fallback workflows for critical IT service ticketing and access request procedures in case ServiceNow nodes require emergency offline quarantine.
- **V. Simulation environment:** Replicate the ServiceNow AI sandbox environment within a segregated lab to test vendor patches against RCE exploits.

**Conclusion**
The active exploitation of ServiceNow's AI Platform highlights the growing threat surface introduced by integrated enterprise AI tools. Financial institutions must accelerate emergency patch management cycles for core management applications.

**Further Reading**
- CISA Known Exploited Vulnerabilities Catalog Updates

**Footnotes**
[1] https://www.bleepingcomputer.com/news/security/servicenow-warns-of-ai-platform-zero-day-exploited-in-attacks/
[2] https://www.securityweek.com/cisa-calls-for-urgent-patching-of-servicenow-flaw-exploited-as-zero-day/
[3] https://www.infosecurity-magazine.com/news/cisa-christmas-deadline-servicenow/

---

## Voya Financial Discloses Data Breach Exposing Financial Advisors' Sensitive Information (October - December 2026)

**Incident Metadata:**
- **Primary Category:** DATA LEAK
- **News Nature:** Data Breach Disclosure
- **Timeline:** Incident Date: October 2026 | Source Publication Date: December 23, 2026
- **Impacted Country:** United States
- **Geolocation / Cloud Region:** North America
- **List of Companies Impacted:** Voya Financial

American financial services giant Voya Financial disclosed on December 23, 2026, that unauthorized threat actors breached two online portals in October 2026, accessing personal information of thousands of financial advisors.¹

**Overview**
Voya Financial, a major U.S. financial services firm managing retirement and investment products, confirmed a data breach resulting from unauthorized access to two corporate online portals in October 2026.¹ ² Attackers exfiltrated highly sensitive personal data associated with thousands of financial advisors working with the firm. The exposed records include full names and Social Security numbers (SSNs), creating high risks of identity theft and targeted phishing attacks.²

**The Breach Mechanism**
- **Portal Credential Abuse / Intrusion:** Attackers gained unauthorized entry to two online portals maintained by Voya Financial dedicated to financial advisor communications and administration.¹
- **Data Exfiltration:** Threat actors extracted databases containing personal identifying information (PII) of thousands of registered financial advisors.²

**Impact and Consequences**
- **Exposure of Sensitive PII:** Theft of Social Security numbers and advisor details exposes personnel to targeted social engineering, spear-phishing, and financial fraud.
- **Regulatory Compliance Exposure:** Breach of financial advisor records triggers mandatory disclosure requirements under state privacy laws and financial industry regulations (SEC/FINRA).

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Enforce strict multi-factor authentication (MFA) and device compliance requirements across all external partner and advisor portals.
- **II. Identity & Access Management (Containment):** Implement continuous session monitoring and adaptive risk scoring for all third-party broker and advisor portal logins.
- **III. Infrastructure Intelligence (Detection):** Enable anomaly detection on web application firewalls (WAF) to flag volumetric database queries or bulk file exports from internal portals.
- **IV. Operational Resilience:** Conduct targeted dark web monitoring for stolen advisor credentials and provide credit monitoring services to impacted individuals.
- **V. Simulation environment:** Execute simulated adversary attacks against web application portals to test credential stuffing and session hijacking defenses.

**Conclusion**
Targeting partner and advisor portals remains a primary vector for threat actors seeking high-value PII within financial institutions. Robust identity security controls are critical to securing enterprise perimeters.

**Further Reading**
- Voya Financial Data Breach Disclosure Notice

**Footnotes**
[1] https://www.bleepingcomputer.com/news/security/voya-financial-discloses-data-breach-exposing-financial-advisors-info/
[2] https://www.securityweek.com/voya-financial-discloses-data-breach-impacting-thousands/

---

## Sompo Japan Insurance Vendor Compromise Exposes 27.57 Million Customer Records (December 2026)

**Incident Metadata:**
- **Primary Category:** SUPPLY CHAIN
- **News Nature:** Data Breach Disclosure / Vendor Compromise
- **Timeline:** Incident Date: December 2026 | Source Publication Date: December 22–23, 2026
- **Impacted Country:** Japan / Global
- **Geolocation / Cloud Region:** Asia-Pacific
- **List of Companies Impacted:** Sompo Japan Insurance, Scala Communications

In late December 2026, insurance giant Sompo Japan Insurance disclosed that a supply chain breach at a third-party service provider compromised up to 27.57 million customer records.¹

**Overview**
Sompo Japan Insurance updated its assessment of a cybersecurity incident disclosed earlier in December 2026, confirming that up to 27.57 million customer records were exposed.¹ ² The breach occurred through third-party service provider Scala Communications, which operates "i-entry", a customer survey platform utilized by Sompo.² Unidentified attackers compromised the vendor system and gained unauthorized access to databases containing customer information.

**The Breach Mechanism**
- **Third-Party Vendor Intrusion:** Attackers compromised the "i-entry" customer survey platform managed by Scala Communications.¹ ²
- **Downstream Data Access:** Leveraging access within the third-party platform, threat actors queried and exfiltrated Sompo Japan customer survey databases containing millions of records.²

**Impact and Consequences**
- **Massive Data Exfiltration:** Exposure of 27.57 million insurance records creates extensive operational and reputational damage across the Asia-Pacific market.
- **Third-Party Supply Chain Risk:** Highlights the critical risk stemming from auxiliary vendor services (survey platforms, marketing tools) possessing direct or indirect access to corporate client data.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Perform rigorous third-party risk management (TPRM) audits and enforce data minimization requirements for marketing and survey vendors.
- **II. Identity & Access Management (Containment):** Mandate API key rotation and strict token scoping for third-party tools integrated with corporate data repositories.
- **III. Infrastructure Intelligence (Detection):** Deploy Data Loss Prevention (DLP) controls to monitor and restrict bulk customer data uploads to third-party SaaS platforms.
- **IV. Operational Resilience:** Establish contractual incident notification SLAs requiring vendors to report unauthorized data access within 24 hours.
- **V. Simulation environment:** Perform data flow mapping simulations to audit all third-party data ingress and egress points across marketing platforms.

**Conclusion**
Third-party vendor ecosystems continue to represent a major vector for regulatory and data leakage events in the financial and insurance sectors.

**Further Reading**
- Sompo Japan Insurance Cybersecurity Advisory

**Footnotes**
[1] https://www.bleepingcomputer.com/news/security/insurance-giant-sompo-warns-of-breach-exposing-276-million-records/
[2] https://www.securityweek.com/vendor-breach-puts-up-to-27-57-million-sompo-records-at-risk/

---

## Dicker Data Microsoft Cloud Solution Provider Environments Breached (December 22, 2026)

**Incident Metadata:**
- **Primary Category:** CLOUD
- **News Nature:** Supply Chain Compromise / Unauthorized Access
- **Timeline:** Incident Date: December 2026 | Source Publication Date: December 22, 2026
- **Impacted Country:** Australia
- **Geolocation / Cloud Region:** Asia-Pacific / Microsoft Cloud
- **List of Companies Impacted:** Dicker Data, Microsoft Cloud Partners

On December 22, 2026, technology distributor Dicker Data confirmed that threat actors compromised its Microsoft Cloud Solution Provider (CSP) management platform, accessing customer cloud tenancies.¹

**Overview**
Dicker Data, one of Australia's largest technology distributors and a major Microsoft Cloud Solution Provider (CSP), reported a significant breach of its cloud management environment on December 22, 2026.¹ Attackers breached administrative systems used to manage downstream Microsoft Cloud environments, enabling unauthorized access into multiple partner and customer Microsoft 365 / Azure tenancies.

**The Breach Mechanism**
- **CSP Partner Portal Compromise:** Attackers compromised internal administrative credentials or partner portal privileges at Dicker Data.¹
- **Downstream Partner Tenant Access:** Using Delegated Admin Privileges (DAP/GDAP), the threat actors pivoted from Dicker Data's CSP environment into connected customer Microsoft tenants.¹

**Impact and Consequences**
- **Delegated Trust Exploitation:** Pivoting through CSP partner access bypasses traditional perimeter defenses of downstream client organizations.
- **Tenant Compromise Risk:** Exposure of customer Microsoft tenancies allows potential access to corporate emails, cloud storage, and identity management configurations.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Audit all Cloud Solution Provider (CSP) relationships and transition legacy DAP permissions to Granular Delegated Admin Privileges (GDAP) with time-bound access limits.
- **II. Identity & Access Management (Containment):** Enforce strict conditional access policies requiring MFA and compliant corporate devices for all partner tenant access.
- **III. Infrastructure Intelligence (Detection):** Enable Microsoft Entra ID cross-tenant access logging and alert on anomalous administrative sign-ins originating from external CSP IP pools.
- **IV. Operational Resilience:** Formulate rapid tenant isolation protocols to sever administrative partner relationships immediately upon notification of a CSP breach.
- **V. Simulation environment:** Conduct red team exercises simulating delegated admin credential abuse across multi-tenant cloud environments.

**Conclusion**
Cloud supply chain attacks targeting distributors demonstrate the risk of delegated administrative access models. Organizations must enforce strict tenant-level controls over cloud service providers.

**Further Reading**
- Dicker Data Security Statement

**Footnotes**
[1] https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/

---

## DigiCert Web Supply Chain Compromised to Skim Payment Card Data (December 23, 2026)

**Incident Metadata:**
- **Primary Category:** SUPPLY CHAIN
- **News Nature:** Web Supply Chain Attack / Financial Theft
- **Timeline:** Incident Date: December 2026 | Source Publication Date: December 23, 2026
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** Global Web Infrastructure
- **List of Companies Impacted:** DigiCert, Barnes & Noble

On December 23, 2026, reports revealed that hackers compromised third-party web scripts deployed on major websites, including digital trust provider DigiCert, to skim customer payment card information.¹

**Overview**
Threat actors targeted third-party JavaScript scripts integrated into high-profile commercial sites, including DigiCert and Barnes & Noble.¹ By injecting malicious code into these scripts, attackers executed a digital payment skimming campaign (Magecart-style attack). Malicious code embedded on DigiCert's checkout portal actively captured payment card details submitted by purchasing customers before being detected.¹

**The Breach Mechanism**
- **Script Supply Chain Injection:** Attackers breached a shared third-party web script provider utilized by target sites.¹
- **Client-Side Payment Skimming:** The compromised script executed within the client browser on DigiCert's checkout page, harvesting credit card numbers, expiration dates, and CVVs in real time.¹

**Impact and Consequences**
- **Direct Financial Data Theft:** Exfiltration of customer payment credentials from a leading cybersecurity certification authority causes reputational damage and PCI-DSS compliance violations.
- **Client-Side Web Surface Risk:** Demonstrates vulnerabilities in relying on unmonitored third-party JavaScript within sensitive e-commerce and checkout environments.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Enforce Content Security Policy (CSP) headers and Subresource Integrity (SRI) hashes for all third-party scripts loaded on transactional web portals.
- **II. Identity & Access Management (Containment):** Restrict script access to sensitive form fields using DOM isolation and modern web framework boundary protections.
- **III. Infrastructure Intelligence (Detection):** Implement real-time client-side script integrity monitoring tools to detect unauthorized DOM modifications and unauthorized outbound data transmission.
- **IV. Operational Resilience:** Maintain incident response playbook procedures to immediately drop compromised third-party CDN integrations during active skimming events.
- **V. Simulation environment:** Test client-side web security configurations in staging environments to verify CSP blocking of unauthorized external data exfiltration endpoints.

**Conclusion**
Web supply chain attacks against high-trust organizations like DigiCert underline the necessity of securing client-side script execution on all customer-facing financial web interfaces.

**Further Reading**
- BleepingComputer Incident Analysis on DigiCert Script Compromise

**Footnotes**
[1] https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/

---

## Critical Flaw in MongoDB Ops Manager Enables Unauthenticated Admin Password Resets (CVE-2026-155101) (December 23, 2026)

**Incident Metadata:**
- **Primary Category:** VULNERABILITY
- **News Nature:** Vulnerability Disclosure
- **Timeline:** Incident Date: December 2026 | Source Publication Date: December 23, 2026
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** Global Enterprise Networks
- **List of Companies Impacted:** MongoDB, Enterprise Database Operators

MongoDB disclosed CVE-2026-155101 on December 23, 2026, a critical vulnerability in MongoDB Ops Manager allowing unauthenticated remote attackers to take over Global Owner accounts.¹

**Overview**
MongoDB released a security advisory disclosing CVE-2026-155101, a critical flaw in MongoDB Ops Manager, the primary management console for enterprise MongoDB deployments.¹ The vulnerability allows an unauthenticated remote attacker to reset the password of any local account, including the top-tier "Global Owner" administrative account. The issue affects installations where user self-registration is enabled (which MongoDB noted as a default configuration setting in impacted versions).¹

**The Breach Mechanism**
- **Unauthenticated Logic Flaw:** A flaw in the account management endpoint of Ops Manager allows unauthenticated HTTP requests to trigger password resets for existing local accounts.¹
- **Privilege Escalation to Global Owner:** Attackers can specifically target the Global Owner administrative identity, gaining full control over the database management console and connected database clusters.¹

**Impact and Consequences**
- **Total Database Infrastructure Takeover:** Compromise of Global Owner accounts enables unauthorized database access, data modification, exfiltration, or complete database destruction.
- **Widespread Default Exposure:** Because self-registration is enabled by default in affected versions, unpatched internet-facing deployments are highly vulnerable to immediate automated exploitation.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Apply MongoDB Ops Manager vendor patches immediately and disable the user self-registration setting across all management instances.
- **II. Identity & Access Management (Containment):** Enforce single sign-on (SSO) integration with SAML/OIDC and disable local account authentication where feasible.
- **III. Infrastructure Intelligence (Detection):** Audit Ops Manager audit logs for anomalous password reset events or unauthorized administrative account modifications.
- **IV. Operational Resilience:** Isolate MongoDB Ops Manager web interfaces to secure internal management VLANs inaccessible from the public internet.
- **V. Simulation environment:** Conduct local vulnerability validation scans in an isolated test environment to confirm patch efficacy against CVE-2026-155101.

**Conclusion**
Critical management interface flaws pose acute risks to enterprise database security. Rapid patching and network isolation of database management platforms must be prioritized.

**Further Reading**
- MongoDB Security Advisory CVE-2026-155101

**Footnotes**
[1] https://thehackernews.com/2026/12/critical-mongodb-ops-manager-flaw-lets.html