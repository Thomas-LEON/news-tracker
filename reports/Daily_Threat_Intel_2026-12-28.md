# Daily Threat Intel Report
**Date:** December 28, 2026

🟠 **Threat Score:** 69/100
*(Auditable Metrics - Threat Capability: 7/10 | Event Frequency: 7/10 | Business Impact: 7/10)*

**Executive Summary - Incidents:**
1. Mistral AI Customer Sandbox Compromise Exposing Source Code and Secrets (November 2026 Disclosure)
2. React2Shell Threat Campaign Targeting LiteLLM Master Keys and AI Infrastructure (October 2026 Disclosure)
3. Supply Chain Backdoor in AdalFlow PyPI Packages Siphoning AI and Cloud Credentials (December 2026)
4. Active Exploitation of Critical Remote Code Execution Zero-Day in HaloPSA (December 2026)
5. Critical Pre-Authentication RCE Flaw in Apache ActiveMQ Classic Brokers (December 2026)
6. Critical Authentication Bypass Flaw in Cacti Network Monitoring Tool (December 2026)

---

## Mistral AI Customer Sandbox Compromise Exposing Source Code and Secrets (November 2026 Disclosure)

**Incident Metadata:**
- **Primary Category:** AI
- **News Nature:** Post-mortem
- **Timeline:** Incident Date: Early November 2026 | Source Publication Date: December 28, 2026
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** Cloud / Paris, France
- **List of Companies Impacted:** Mistral AI

Mistral AI notified customers that an unauthorized threat actor gained illicit access to isolated Vibe sandboxes in early November 2026.¹ ² ³ The breach potentially exposed proprietary customer source code, files, and authentication secrets stored within the execution environments.¹

**Overview**
French artificial intelligence firm Mistral AI confirmed a security breach targeting its Vibe assistant platform.¹ ² The affected environment consists of temporary cloud workspaces designed to execute coding, data processing, and enterprise automation tasks.¹ During the incident in early November 2026, an unauthorized third party breached a subset of customer sandboxes, triggering customer notifications that recommended full credential and API key rotations.²

**The Breach Mechanism**
- **Cloud Sandbox Intrusion:** The threat actor breached sandbox isolation boundaries within Mistral AI’s infrastructure, directly accessing temporary execution environments used by enterprise customers.¹
- **Source Code and Artifact Exposure:** Workspaces targeted by the attacker contained synchronized GitHub repositories, user-uploaded data files, and session transcripts executed via the Vibe assistant.¹
- **Exposure of Stored Environment Secrets:** API tokens, enterprise integration keys, and cloud credentials held in memory or configured as environment variables during development sessions were exposed to exfiltration.¹ ²

**Impact and Consequences**
- **Credential and API Token Compromise:** Customers faced exposure of third-party cloud keys and repository access tokens, mandating enterprise-wide credential revocations.²
- **Proprietary Source Code Leakage:** Enterprise software blueprints, internal proprietary logic, and development pipelines linked to Vibe coding sessions were compromised.¹
- **Supply Chain and Downstream Risk:** Exposed development keys could serve as an initial foothold for secondary lateral movement into victim enterprise environments.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Establish strict cloud sandbox isolation policies enforcing zero-trust access controls, hardware-level container sandboxing (e.g., gVisor, Firecracker), and ephemeral session lifecycles.
- **II. Identity & Access Management (Containment):** Prohibit the injection of long-lived production secrets into external AI development sandboxes; enforce the use of short-lived, dynamically generated tokens via OpenID Connect (OIDC).
- **III. Infrastructure Intelligence (Detection):** Deploy container runtime security monitoring (e.g., eBPF-based telemetry) to detect lateral traversal and unauthorized memory access within AI sandbox layers.
- **IV. Operational Resilience:** Mandate automated key-revocation and secret-rotation workflows integrated with source code management and secret management tools upon third-party breach notifications.
- **V. Simulation environment:** Conduct adversarial sandbox escape simulations and breach assessments against third-party AI execution containers before enterprise-wide adoption.

**Conclusion**
The compromise of Mistral AI’s Vibe environments demonstrates the severe risks of delegating source code and credentials to external AI assistants, emphasizing that third-party AI tooling must be treated as an untrusted tier within enterprise threat models.

**Further Reading**
- Cloud Container Sandbox Security: Best Practices for AI Workspaces

**Footnotes**
[1] https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
[2] https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
[3] https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/

---

## React2Shell Threat Campaign Targeting LiteLLM Master Keys and AI Infrastructure (October 2026 Disclosure)

**Incident Metadata:**
- **Primary Category:** AI
- **News Nature:** New attack
- **Timeline:** Incident Date: October 10 – October 16, 2026 | Source Publication Date: December 28, 2026
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** Cloud Infrastructure
- **List of Companies Impacted:** Broadcom, LiteLLM deployments

A threat campaign dubbed React2Shell targeted enterprise AI infrastructure between October 10 and 16, 2026, stealing a LiteLLM master key to create unauthorized virtual keys with high credit limits.¹

**Overview**
Broadcom's cybersecurity division detailed an attack sequence where a threat actor systematically targeted AI orchestration infrastructure.¹ By compromising an enterprise deployment running LiteLLM—an open-source AI proxy and gateway widely used to interface with multiple Large Language Models—the attacker extracted master credentials and created persistent, rogue virtual API keys with an allocated $1,000,000 budget.¹

**The Breach Mechanism**
- **Exploitation of AI Gateway Architecture:** The threat actor exploited network-exposed management interfaces within the target organization's AI inference proxy architecture.¹
- **LiteLLM Master Key Theft:** Using compromised access from a single dedicated IP address, the attacker harvested the LiteLLM master administrative key.¹
- **Privilege Escalation and Financial Abuse:** Leveraging the administrative API, the intruder generated secondary virtual keys configured with a $1,000,000 spend ceiling to consume large-scale AI compute and evade standard quota alerting.¹

**Impact and Consequences**
- **Financial and Compute Resource Hijacking:** Attackers established persistent unauthorized compute quotas, creating substantial financial liabilities via back-end foundation model provider billing.¹
- **Inference Pipeline Hijacking:** Possession of master AI routing keys allowed the adversary to intercept prompt data, siphon internal API requests, or poison responses routed through the proxy.
- **Credential Harvesting across Enterprise LLMs:** Exposure of the central gateway provided upstream access pathways to connected underlying cloud foundation providers.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Isolate AI proxies and orchestration gateways (such as LiteLLM) in restricted private network subnets behind strict Web Application Firewalls (WAF) with zero public internet exposure.
- **II. Identity & Access Management (Containment):** Implement multi-factor authentication and mutual TLS (mTLS) for master administrative APIs; eliminate static master keys in favor of cloud key management services (KMS).
- **III. Infrastructure Intelligence (Detection):** Enforce strict anomaly detection on AI gateway spend thresholds, tracking unexpected creation of virtual access keys or abnormal model request bursts.
- **IV. Operational Resilience:** Enforce hard provider-side billing caps and quota kill-switches on underlying foundation model cloud provider accounts (e.g., Azure OpenAI, AWS Bedrock).
- **V. Simulation environment:** Simulate AI proxy compromise scenarios to ensure containment protocols isolate central model gateways from corporate enterprise credentials.

**Conclusion**
AI orchestration middleware represents an emerging, high-value target for threat actors, requiring financial quota monitoring, strict architectural isolation, and least-privilege key delegation.

**Further Reading**
- Enterprise LLM Gateway Architecture: Securing AI Proxies

**Footnotes**
[1] https://thehackernews.com/2026/12/react2shell-attacker-steals-litellm.html

---

## Supply Chain Backdoor in AdalFlow PyPI Packages Siphoning AI and Cloud Credentials (December 2026)

**Incident Metadata:**
- **Primary Category:** SUPPLY CHAIN
- **News Nature:** New attack
- **Timeline:** Incident Date: December 24, 2026 | Source Publication Date: December 28, 2026
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** PyPI Registry / Cloud environments
- **List of Companies Impacted:** Python Package Index (PyPI), AdalFlow library users

Threat actors published nine backdoored versions of the Python AI library AdalFlow on PyPI on December 24, 2026, targeting AI API keys and cloud infrastructure credentials.¹

**Overview**
Security researchers at StepSecurity detected a targeted supply chain compromise involving the open-source library `adalflow`, a framework used to construct and optimize AI/LLM application pipelines.¹ Over a two-hour window on December 24, 2026, an adversary pushed compromised versions (1.1.5 through 1.1.13) containing a stealthy, persistent credential stealer designed to extract AI API tokens, cloud provider secrets, and SSH credentials.¹

**The Breach Mechanism**
- **Package Registry Poisoning:** Threat actors compromised the maintainer account or deployment pipeline to publish successive malicious releases to PyPI within a narrow window.¹
- **Targeted Credential Harvesting:** The injected payload scanned target developer machines and CI/CD pipelines specifically for AI API tokens (such as OpenAI and Anthropic keys), cloud environment variables (AWS, GCP, Azure), and SSH private keys.¹
- **Persistence Across De-installation:** The stealer was engineered with persistence mechanisms capable of maintaining execution footholds on the host system even after the infected package was uninstalled.¹

**Impact and Consequences**
- **Exposure of Critical Cloud and AI Infrastructure:** Developers and build pipelines pulling current package versions exposed upstream corporate cloud environments and production AI models.¹
- **CI/CD Pipeline Infiltration:** Compromised development agents executing automated builds risked complete lateral network exposure.
- **Persistence of Remote Threat:** Removal of the infected package failed to eradicate the underlying implant, leaving developer endpoints compromised without deep remediation.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Enforce strict artifact curation via internal, immutable artifact repositories (e.g., Artifactory, AWS CodeArtifact) with mandatory dependency pinning and hash verification.
- **II. Identity & Access Management (Containment):** Prohibit the storage of long-lived production cloud credentials and AI API tokens on developer local environments; require centralized ephemeral credential managers.
- **III. Infrastructure Intelligence (Detection):** Deploy automated Software Composition Analysis (SCA) with continuous registry drift detection to flag unverified sub-minor package releases.
- **IV. Operational Resilience:** Implement network egress filtering across CI/CD worker nodes to restrict unapproved external outbound connections during pipeline execution.
- **V. Simulation environment:** Maintain isolated build sandbox environments (containerized, non-privileged runners) to prevent package post-install scripts from accessing the host filesystem.

**Conclusion**
Targeted poisoning of niche AI frameworks highlights the focus of adversaries on exploiting open-source machine learning dependencies to harvest high-value cloud and AI operational keys.

**Further Reading**
- PyPI Dependency Poisoning: Defending Enterprise Machine Learning Pipelines

**Footnotes**
[1] https://thehackernews.com/2026/12/nine-backdoored-adalflow-releases-on.html

---

## Active Exploitation of Critical Remote Code Execution Zero-Day in HaloPSA (December 2026)

**Incident Metadata:**
- **Primary Category:** SUPPLY CHAIN
- **News Nature:** New attack
- **Timeline:** Incident Date: December 27 – December 28, 2026 | Source Publication Date: December 28, 2026
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** Global / Self-Hosted and Hosted Deployments
- **List of Companies Impacted:** Halo Service Solutions (HaloPSA), Managed Service Providers (MSPs)

A critical pre-authentication remote code execution vulnerability in HaloPSA led Halo to take its hosted platform offline and urge self-hosted MSP customers to disconnect immediately on December 28, 2026.¹ ²

**Overview**
HaloPSA, an IT Service Management and Professional Services Automation platform heavily utilized by Managed Service Providers (MSPs) and internal IT operations, suffered a critical zero-day exploit disclosure.¹ ² The flaw permits unauthenticated remote code execution (RCE) on servers hosting the application.¹ Following the public release of a functional exploit chain, active exploitation attempts were observed, forcing the vendor to take its hosted SaaS platform offline while issuing urgent disconnect directives to on-premise operators.¹ ²

**The Breach Mechanism**
- **Unauthenticated Exploit Chain:** The vulnerability enables external attackers to achieve arbitrary code execution directly on the underlying server without requiring prior authentication or administrative privileges.¹
- **Public Exploit Dissemination:** Proof-of-concept exploit code was published openly, precipitating automated mass-scanning and active in-the-wild exploitation against internet-exposed instances.¹ ²
- **Privileged MSP Compromise:** Because HaloPSA integrates deeply with client IT infrastructures, remote monitoring tools, ticketing systems, and customer billing, compromise of the core server exposes linked client networks.¹

**Impact and Consequences**
- **Systemic Supply Chain Threat to Managed IT Providers:** Threat actors gaining RCE on MSP servers can use the platform's trusted relationships to compromise connected downstream client environments.¹
- **Global Platform Downtime:** The emergency shutdown of the hosted platform caused critical operational disruptions for IT helpdesks, incident triage workflows, and customer management.¹
- **High Risk of Lateral Enterprise Intrusion:** Active exploitation creates opportunities for deployment of ransomware or lateral implants directly inside enterprise-connected service providers.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Remove all core IT management, PSA, and ticketing interfaces from direct public internet exposure; require strict VPN/ZTNA access boundaries.
- **II. Identity & Access Management (Containment):** Segregate service provider administrative integration accounts with restricted network access and mandatory hardware MFA.
- **III. Infrastructure Intelligence (Detection):** Audit third-party MSP gateway traffic and inspect endpoint logs on servers hosting PSA solutions for anomalous child processes spawned by web server daemons.
- **IV. Operational Resilience:** Maintain out-of-band incident response communication and ticketing alternatives to ensure business continuity during complete vendor outages.
- **V. Simulation environment:** Execute supply-chain compromise simulations evaluating bank operational resilience against sudden compromises or shutdowns of tier-1 IT support suppliers.

**Conclusion**
The critical vulnerability in HaloPSA highlights the severe supply-chain exposure introduced by centralized IT service management platforms, necessitating aggressive network isolation for all administrative infrastructure.

**Further Reading**
- CISA Guidelines on Hardening MSP Software and Remote Management Platforms

**Footnotes**
[1] https://thehackernews.com/2026/12/halo-takes-its-entire-hosted-psa.html
[2] https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/

---

## Critical Pre-Authentication RCE Flaw in Apache ActiveMQ Classic Brokers (December 2026)

**Incident Metadata:**
- **Primary Category:** INFRASTRUCTURE
- **News Nature:** Patch update
- **Timeline:** Incident Date: December 28, 2026 | Source Publication Date: December 28, 2026
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** Enterprise on-premise and cloud message broker deployments
- **List of Companies Impacted:** Apache Software Foundation (ActiveMQ Classic users)

A critical pre-authentication remote code execution flaw was disclosed in Apache ActiveMQ Classic message brokers with WebSocket connectors enabled on December 28, 2026.¹

**Overview**
The Apache Software Foundation released critical patches addressing a high-severity remote code execution vulnerability in Apache ActiveMQ Classic, affecting brokers where the WebSocket connector is active and reachable.¹ ActiveMQ serves as a mission-critical message broker within enterprise transaction pipelines and banking backbones. The flaw allows unauthenticated remote attackers to execute arbitrary system commands, posing severe threats to transactional messaging layers.¹

**The Breach Mechanism**
- **WebSocket Protocol Flaw:** The vulnerability exists in the handling of WebSocket connections within the ActiveMQ Classic broker framework.¹
- **Pre-Authentication Exploitation:** A remote attacker sending malformed frames over exposed WebSocket endpoints can execute arbitrary code within the broker process context without credentials.¹
- **Privilege Exploitation:** Arbitrary code execution inherited from the ActiveMQ broker user provides full control over message queues, persistence stores, and local server resources.¹

**Impact and Consequences**
- **Transactional Message Interception and Tampering:** Compromise of ActiveMQ enables attackers to manipulate, read, or drop financial transactions, payment directives, and asynchronous enterprise messaging.
- **Complete Host Takeover:** Unauthenticated RCE facilitates the deployment of reverse shells, persistence mechanisms, and enterprise network pivoting.
- **Enterprise Service Disruption:** Malicious payloads can disrupt core messaging backbones, impacting high-availability transaction processing systems.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Immediately apply Apache ActiveMQ Classic patches 5.19.13 or 6.4.1; disable WebSocket connectors if not strictly required for business operations.¹
- **II. Identity & Access Management (Containment):** Restrict broker network interfaces exclusively to trusted application tiers via microsegmentation, preventing external ingress.
- **III. Infrastructure Intelligence (Detection):** Deploy network intrusion detection system (NIDS) signatures monitoring anomalous inbound WebSocket handshakes targeting message broker ports.
- **IV. Operational Resilience:** Implement broker clustering with automated failover and end-to-end message encryption/signing to prevent transaction alteration in the event of node compromise.
- **V. Simulation environment:** Conduct vulnerability scanning and staging deployment tests across all messaging middleware clusters prior to production release.

**Conclusion**
Enterprise message brokers are critical pathways for core financial workflows; discovering unauthenticated RCE vectors in exposed connectors mandates immediate patching and network-level containment.

**Further Reading**
- Apache ActiveMQ Security Advisories and Architecture Hardening

**Footnotes**
[1] https://thehackernews.com/2026/12/critical-apache-activemq-flaw-allows.html

---

## Critical Authentication Bypass Flaw in Cacti Network Monitoring Tool (December 2026)

**Incident Metadata:**
- **Primary Category:** INFRASTRUCTURE
- **News Nature:** Patch update
- **Timeline:** Incident Date: December 27 – December 28, 2026 | Source Publication Date: December 28, 2026
- **Impacted Country:** Global
- **Geolocation / Cloud Region:** Enterprise IT Monitoring Infrastructure
- **List of Companies Impacted:** Cacti Project

A critical security vulnerability in the Cacti network monitoring platform permits unauthenticated remote attackers to create permanent administrator accounts under specific Nginx web server configurations.¹

**Overview**
A critical vulnerability impacting Cacti versions 1.2.0 through 1.2.31 was disclosed on December 28, 2026.¹ Cacti is widely deployed by enterprise infrastructure teams for network telemetry, graphing, and capacity monitoring. The flaw enables an unauthenticated attacker to bypass authentication controls and instantiate a permanent administrator account when Cacti is deployed behind Nginx configurations forwarding requests directly to PHP-FPM without prior file verification.¹

**The Breach Mechanism**
- **Nginx and PHP-FPM Request Misrouting:** The bypass occurs when Nginx delegates HTTP requests to the PHP FastCGI Process Manager without verifying file existence, enabling path manipulation.¹
- **Authentication Bypass Logic:** Attackers leverage crafting URI paths to trigger internal script handlers that bypass login checks, allowing arbitrary user registration.¹
- **Permanent Administrative Account Injection:** Exploiting this flaw results in the programmatic injection of an administrative user directly into the Cacti database backend without requiring valid credentials.¹

**Impact and Consequences**
- **Full Telemetry and Monitoring Compromise:** Attackers obtain full administrative visibility over internal enterprise network topologies, device configurations, and traffic graphs.
- **Network Reconnaissance Enabler:** The monitoring portal serves as an internal intelligence map, exposing critical subnet layouts and hardware inventory to adversaries.
- **Secondary Exploitation Vector:** Administrative access in Cacti allows execution of custom scripts and data collectors, facilitating lateral movement across monitored network switches and servers.

**Proposed Control: Mitigating Threats**
To address the vulnerabilities exposed by this incident, the implementation of the following control framework is proposed:
- **I. Governance & Containment (Prevention):** Upgrade Cacti instances to patched versions immediately; ensure Nginx configuration files enforce `try_files $uri =404;` prior to passing URI requests to PHP-FPM.
- **II. Identity & Access Management (Containment):** Place all internal telemetry and network monitoring consoles behind centralized identity-aware proxies (IAP) with strict MFA.
- **III. Infrastructure Intelligence (Detection):** Monitor Cacti user tables for the unauthorized creation of administrative accounts and alert on direct external access to monitoring dashboards.
- **IV. Operational Resilience:** Segregate monitoring servers onto dedicated out-of-band management subnets with zero public ingress.
- **V. Simulation environment:** Perform automated web application security scans against administrative interfaces to identify fastcgi and reverse proxy misconfigurations.

**Conclusion**
Web server forwarding misconfigurations combined with application authorization flaws can completely subvert perimeter controls, exposing critical internal monitoring platforms to total administrative compromise.

**Further Reading**
- Cacti Security Advisory: Admin Account Creation Bypass on GitHub

**Footnotes**
[1] https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html