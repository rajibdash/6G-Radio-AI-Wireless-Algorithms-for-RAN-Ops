# Cyber Security Group: Multi-Unit R&D Project Proposals (Expanded Edition)

This document organizes strategic research and development (R&D) project proposals across specialized **Cyber Security Research Groups**. Each group focuses on distinct architectural layers—spanning 5G/6G Core Networks, Radio Access Networks (RAN), Post-Quantum Cryptography, AI Security, Cloud/Edge Infrastructure, Cyber-Physical Systems, IoT/Hardware Security, and Threat Intelligence/Deception.

---

## Group 1: Telecom Core & Next-Gen Network Security Group (5G/6G Core)

### 1.1 Zero-Trust Service-Based Architecture (SBA) for 5G/6G Core
* **Objective:** Design and validate a fine-grained Zero-Trust Architecture (ZTA) framework for 5G Service-Based Architecture (SBA) and emerging 6G core control planes.
* **Problem Statement:** Current 5G Core (5GC) deployments rely heavily on perimeter-based mutual TLS (mTLS) and OAuth 2.0 tokens at the Network Repository Function (NRF) level, leaving internal Network Functions (NFs) vulnerable to lateral movement and compromised APIs.
* **Proposed Methodology:**
  * Implement continuous, context-aware authentication and authorization for every NF-to-NF API call over HTTP/2 and HTTP/3.
  * Integrate behavioral anomaly detection within the Service Communication Proxy (SCP) to flag abnormal signaling spikes or unauthorized SBI requests.
  * Prototype an automated policy enforcement engine using eBPF/XDP for low-latency micro-segmentation.
* **Expected Deliverables:** ZTA reference architecture, eBPF-based SCP security prototype, and latency vs. security benchmark report.

### 1.2 Autonomous Signaling Storm & Network Slice Isolation Defense
* **Objective:** Develop autonomous mitigation mechanisms against signaling DoS/DDoS attacks and cross-slice side-channel leaks in multi-tenant 5G/6G networks.
* **Problem Statement:** Malicious User Equipment (UE) or compromised IoT botnets can exhaust AMF/SMF resources via registration/PDU session floods, while shared physical compute/transport infrastructure risks cross-slice data leakage.
* **Proposed Methodology:**
  * Build a federated telemetry collector aggregating control-plane metrics across AMF, SMF, and UPF.
  * Train lightweight Graph Neural Networks (GNNs) to distinguish legitimate mobility surges from coordinated signaling storms in real time.
  * Formalize cryptographic and hardware-assisted isolation guarantees for Ultra-Reliable Low-Latency Communication (URLLC) slices.
* **Expected Deliverables:** Real-time signaling anomaly detector, slice isolation verification toolkit, and open-source simulation datasets.

### 1.3 Security & Privacy for 6G Integrated Sensing and Communication (ISAC)
* **Objective:** Safeguard 6G Joint Communication and Sensing (JCAS/ISAC) capabilities against unauthorized environmental surveillance, spoofing, and spatial tracking.
* **Problem Statement:** 6G networks utilize millimeter-wave and sub-THz signals to sense physical objects and human movement, introducing severe privacy risks if sensing data is intercepted or spoofed by malicious actors.
* **Proposed Methodology:**
  * Develop physical-layer beamforming obfuscation techniques to prevent unauthorized passive radar eavesdropping.
  * Design privacy-preserving sensing APIs in the 6G Core that anonymize spatial telemetry before exposing it to third-party applications.
* **Expected Deliverables:** ISAC threat taxonomy, beamforming privacy prototype, and 6G sensing privacy framework.

---

## Group 2: Wireless, Radio Access & Open RAN Security Group (RAN / O-RAN)

### 2.1 Adversarial Resilience for AI-Native Open RAN (O-RAN) xApps and rApps
* **Objective:** Harden Near-Real-Time and Non-Real-Time RAN Intelligent Controllers (RIC) against data poisoning, evasion attacks, and conflicting xApp policies.
* **Problem Statement:** Open RAN disaggregates RAN components and introduces third-party AI/ML applications (xApps/rApps). Attackers can manipulate RF telemetry (KPMs) to trick AI models into degrading handover performance or causing cell outages.
* **Proposed Methodology:**
  * Conduct red-team adversarial attacks (e.g., over-the-air RF jamming/spoofing) against open-source O-RAN testbeds (srsRAN / OpenAirInterface + OSC RIC).
  * Develop adversarial training pipelines and runtime input sanitization filters for E2 interface telemetry.
  * Create a formal verification layer to resolve security policy conflicts between multiple concurrent xApps.
* **Expected Deliverables:** O-RAN adversarial threat matrix, hardened xApp SDK, and automated conflict-resolution middleware.

### 2.2 Physical-Layer Security & Rogue Base Station (gNB) Detection
* **Objective:** Enhance 5G NR / 6G physical and MAC layer resilience against false base stations (IMSI/SUCI catchers) and over-the-air protocol downgrade attacks.
* **Problem Statement:** Pre-authentication broadcast messages (MIB/SIB) remain unauthenticated in standard 5G NR, enabling rogue gNBs to execute bidding-down attacks or track devices via radio frequency characteristics.
* **Proposed Methodology:**
  * Evaluate lightweight TESLA-based broadcast authentication schemes suitable for resource-constrained 5G/6G air interfaces.
  * Develop RF fingerprinting algorithms using IQ sample analysis to detect rogue transmitters at the physical layer.
* **Expected Deliverables:** Broadcast authentication proof-of-concept, RF fingerprinting classifier, and 3GPP SA3 standardization contribution drafts.

### 2.3 Open Fronthaul (7.2x Split) Integrity & Precision Time Protocol (PTP) Hardening
* **Objective:** Protect the high-speed Open Fronthaul interface between O-DU and O-RU against synchronization spoofing and unencrypted C/U-plane tampering.
* **Problem Statement:** Strict microsecond-level timing requirements in the 7.2x split often preclude traditional IPsec encryption, leaving C-plane control messages and IEEE 1588v2 PTP synchronization vulnerable to spoofing and denial-of-service.
* **Proposed Methodology:**
  * Benchmark hardware-offloaded MACsec and lightweight authenticated encryption for high-throughput fronthaul links.
  * Develop multi-source PTP anomaly detection to identify time-synchronization delay attacks before they cause cell desynchronization.
* **Expected Deliverables:** Hardware-accelerated MACsec reference design, PTP spoofing detector, and fronthaul security guidelines.

---

## Group 3: Applied Cryptography & Post-Quantum Security Group

### 3.1 Crypto-Agile PQC Migration for Telecom Control & User Planes
* **Objective:** Evaluate and optimize Post-Quantum Cryptography (NIST ML-KEM, ML-DSA) for bandwidth- and latency-sensitive telecom protocols (SUCI concealment, IPsec, TLS 1.3, and AKA).
* **Problem Statement:** Quantum-resistant algorithms introduce significantly larger key sizes and computational overhead, which can break strict latency budgets in 5G/6G handover and authentication procedures.
* **Proposed Methodology:**
  * Benchmark hybrid classical/PQC key exchange mechanisms (e.g., X25519 + ML-KEM-768) in 5G Subscription Concealed Identifier (SUCI) calculation and N2/N3 IPsec tunnels.
  * Design a crypto-agility orchestration layer allowing dynamic algorithm rotation across SIM/eSIM, gNB, and Core NFs without service disruption.
* **Expected Deliverables:** PQC performance characterization report, hybrid SUCI library, and crypto-agility migration blueprint.

### 3.2 Privacy-Preserving Telemetry via Homomorphic Encryption & Zero-Knowledge Proofs
* **Objective:** Enable regulatory-compliant auditing and billing verification on encrypted network telemetry without exposing subscriber identities or payload metadata.
* **Problem Statement:** Telecom operators and cloud providers must verify SLA compliance and detect fraud while adhering to strict privacy mandates (e.g., GDPR).
* **Proposed Methodology:**
  * Prototype Zero-Knowledge Succinct Non-Interactive Arguments of Knowledge (zk-SNARKs) for verifiable SLA and slice-isolation compliance proofs.
  * Benchmark partial homomorphic encryption for privacy-preserving aggregate traffic analytics.
* **Expected Deliverables:** ZK-compliance verifier prototype and cryptographic overhead benchmark suite.

### 3.3 Quantum Key Distribution (QKD) & PQC Hybrid Backbone Architecture
* **Objective:** Integrate terrestrial Quantum Key Distribution (QKD) with Post-Quantum Cryptography to establish information-theoretically secure core transport links.
* **Problem Statement:** QKD suffers from distance limitations and hardware cost, while PQC relies on computational hardness assumptions. Combining both provides defense-in-depth for sovereign and critical backbone networks.
* **Proposed Methodology:**
  * Build a ETSI GS QKD 014/020 compliant Key Management System (KMS) capable of blending QKD-derived keys with ML-KEM session keys.
  * Test automated failover mechanisms when optical QKD channels experience environmental disruption or eavesdropping.
* **Expected Deliverables:** Hybrid QKD-PQC KMS software stack and optical testbed validation report.

---

## Group 4: AI Security & Autonomous Cyber Defense Group

### 4.1 LLM-Assisted Autonomous Threat Hunting & SOAR Playbook Generation
* **Objective:** Leverage domain-fine-tuned Large Language Models (LLMs) and agentic workflows to automate threat hunting, root-cause analysis, and incident response in SOC operations.
* **Problem Statement:** Security Operations Centers (SOCs) face severe alert fatigue and slow mean-time-to-respond (MTTR) due to complex, multi-domain telemetry across IT, OT, and telecom networks.
* **Proposed Methodology:**
  * Fine-tune open-weights LLMs on STIX/TAXII threat intelligence, MITRE ATT&CK / FiGHT frameworks, and network logs using Retrieval-Augmented Generation (RAG).
  * Implement guardrails and deterministic verification sandboxes to ensure AI-generated SOAR playbooks cannot cause unintended service outages.
* **Expected Deliverables:** Domain-specific Cyber-LLM prototype, hallucination-mitigated SOAR generator, and SOC productivity evaluation metrics.

### 4.2 Privacy-Preserving Collaborative Threat Intelligence via Federated Learning
* **Objective:** Enable multiple telecom operators or enterprise SOCs to collaboratively train intrusion detection models without exposing raw, sensitive network traffic or subscriber metadata.
* **Problem Statement:** Regulatory constraints and competitive sensitivity prevent organizations from sharing raw packet captures or logs needed to detect novel zero-day campaigns.
* **Proposed Methodology:**
  * Combine Federated Learning (FL) with Differential Privacy (DP) and Secure Multi-Party Computation (SMPC) for cross-organizational model updates.
  * Defend the FL aggregation server against Byzantine poisoning attacks from compromised participants.
* **Expected Deliverables:** Privacy-preserving FL framework, differential privacy budget analyzer, and multi-party testbed demonstration.

### 4.3 Red-Teaming & Guardrail Verification for Autonomous AI Agents
* **Objective:** Establish systematic adversarial testing and formal safety boundaries for autonomous AI agents deployed in enterprise and telecom operations.
* **Problem Statement:** Agentic AI systems with tool-calling privileges (API execution, database queries, configuration changes) are vulnerable to indirect prompt injection and privilege escalation.
* **Proposed Methodology:**
  * Develop an automated red-teaming harness simulating multi-turn indirect prompt injections across RAG pipelines and tool outputs.
  * Implement capability-based access control and cryptographic intent verification between the LLM planner and execution tools.
* **Expected Deliverables:** Agentic AI vulnerability benchmark, runtime policy enforcement proxy, and red-team evaluation report.

---

## Group 5: Cloud-Native, Edge & Software Supply Chain Security Group

### 5.1 Confidential Computing for Multi-Access Edge Computing (MEC)
* **Objective:** Protect sensitive workloads, AI models, and subscriber data processed at untrusted or semi-trusted edge nodes using hardware-based Trusted Execution Environments (TEEs).
* **Problem Statement:** Edge computing places servers physically closer to users in less secure environments, exposing memory and workloads to malicious hypervisors or physical host compromise.
* **Proposed Methodology:**
  * Deploy containerized 5G UPF and edge AI inference workloads inside confidential VMs (AMD SEV-SNP, Intel TDX, ARM CCA).
  * Build a remote attestation service integrated with Kubernetes admission controllers to verify hardware integrity before workload scheduling.
* **Expected Deliverables:** Confidential MEC deployment framework, remote attestation controller, and throughput/latency overhead analysis.

### 5.2 Automated SBOM Verification & eBPF Runtime Integrity for Cloud-Native NFs
* **Objective:** Secure the CI/CD pipeline and runtime environment of Cloud-Native Network Functions (CNFs) against software supply chain compromises.
* **Problem Statement:** Modern telecom and enterprise infrastructures rely on hundreds of third-party container images and open-source dependencies, making them vulnerable to poisoned builds and zero-day exploits.
* **Proposed Methodology:**
  * Enforce cryptographic provenance (SLSA framework, Sigstore/Cosign) and automated Software Bill of Materials (SBOM) vulnerability gating in CI/CD pipelines.
  * Use eBPF kernel probes to enforce behavioral allow-listing (syscalls, file access, network sockets) for running containers, blocking zero-day exploits in real time.
* **Expected Deliverables:** Automated CNF supply-chain security pipeline, eBPF runtime policy generator, and compliance dashboard.

### 5.3 Policy-as-Code & Intent-Based Security Orchestration in Multi-Cloud Telco
* **Objective:** Eliminate misconfigurations across hybrid multi-cloud telecom deployments through formal verification of infrastructure-as-code (IaC) and network policies.
* **Problem Statement:** Dynamic scaling of CNFs across Kubernetes clusters and public/private clouds creates configuration drift and unintended firewall exposures.
* **Proposed Methodology:**
  * Translate high-level security intent into verifiable Open Policy Agent (OPA) / Rego and Cilium network policies.
  * Use SMT solvers (e.g., Z3) to mathematically verify reachability and isolation properties prior to deployment.
* **Expected Deliverables:** Intent-to-policy compiler, formal configuration verifier, and CI/CD drift-remediation plugin.

---

## Group 6: Cyber-Physical Systems (CPS), OT & Non-Terrestrial Networks (NTN) Group

### 6.1 End-to-End Security for 5G/6G Satellite & Non-Terrestrial Networks (NTN)
* **Objective:** Address unique latency, intermittent connectivity, and physical exposure challenges in LEO/MEO satellite-integrated 5G/6G networks.
* **Problem Statement:** Traditional terrestrial key-exchange and handover authentication protocols experience high failure rates or vulnerability windows over long-delay, dynamic satellite links.
* **Proposed Methodology:**
  * Model orbital handover attack vectors (spoofing, replay, and inter-satellite link hijacking) in simulated NTN environments.
  * Design delay-tolerant, predictive group-handover authentication protocols for regenerative satellite payloads.
* **Expected Deliverables:** NTN threat model, delay-tolerant authentication protocol specification, and simulation validation results.

### 6.2 Deterministic Anomaly Detection for 5G-Enabled Industrial OT/ICS
* **Objective:** Detect protocol manipulation and covert command injection in private 5G industrial automation networks (smart grids, manufacturing).
* **Problem Statement:** Integrating IT/5G networks with legacy Operational Technology (OT) protocols (PROFINET, Modbus, OPC UA) exposes physical machinery to remote cyber-physical sabotage.
* **Proposed Methodology:**
  * Develop deep packet inspection (DPI) and physical-process digital twin correlation to detect anomalous control commands that violate physical safety invariants.
* **Expected Deliverables:** OT/5G protocol-aware IDS prototype and cyber-physical testbed validation report.

### 6.3 V2X (Vehicle-to-Everything) Misbehavior Detection & Pseudonym Management
* **Objective:** Secure Cellular-V2X (C-V2X) communications in autonomous and connected mobility ecosystems against false safety message injection and tracking.
* **Problem Statement:** Compromised vehicles broadcasting falsified Basic Safety Messages (BSM/CAM) can trigger phantom traffic jams or collisions, while static certificates enable driver tracking.
* **Proposed Methodology:**
  * Design low-latency kinematic plausibility checks using multi-sensor fusion (GNSS, radar, V2X) to detect misbehaving nodes locally.
  * Optimize edge-assisted Security Credential Management System (SCMS) pseudonym rotation over 5G sidelink (PC5).
* **Expected Deliverables:** V2X misbehavior detection engine, edge SCMS prototype, and simulated traffic safety evaluation.

---

## Group 7: Hardware, Firmware & Massive IoT Security Group

### 7.1 Lightweight Hardware Root-of-Trust (RoT) & eSIM/iSIM Security for Massive IoT
* **Objective:** Establish tamper-resistant device identity and secure firmware updates for constrained 5G RedCap and 6G Zero-Energy IoT devices.
* **Problem Statement:** Billions of low-cost IoT endpoints lack secure elements, making them susceptible to firmware extraction, SIM cloning, and enrollment into large-scale DDoS botnets.
* **Proposed Methodology:**
  * Prototype RISC-V open-source Hardware Root-of-Trust extensions and Physical Unclonable Functions (PUFs) for device authentication.
  * Standardize lightweight Remote SIM Provisioning (RSP) and SUIT-compliant over-the-air firmware attestation for constrained devices.
* **Expected Deliverables:** RISC-V RoT FPGA prototype, lightweight iSIM attestation protocol, and power/memory footprint benchmarks.

### 7.2 Automated Firmware Vulnerability Discovery & Binary Fuzzing for Embedded Devices
* **Objective:** Scale automated zero-day vulnerability discovery in proprietary baseband modems, routers, and industrial IoT firmware.
* **Problem Statement:** Embedded firmware often lacks source code and relies on custom RTOS/hardware peripherals, hindering standard dynamic analysis and fuzz testing.
* **Proposed Methodology:**
  * Combine LLM-assisted static reverse engineering with peripheral-modeling emulation (e.g., QEMU/Unicorn) to enable coverage-guided fuzzing of bare-metal binaries.
  * Automate patch diffing across vendor firmware releases to rapidly identify silent security fixes.
* **Expected Deliverables:** Peripheral-aware firmware fuzzing pipeline, automated binary patch-diffing tool, and vulnerability advisory reports.

---

## Group 8: Cyber Deception, Digital Twins & Active Defense Group

### 8.1 High-Interaction 5G/6G Cyber Range & Digital Twin for Active Defense
* **Objective:** Create a high-fidelity, real-time Cyber Digital Twin of a 5G/6G network to safely rehearse incident response, validate patches, and deploy active deception.
* **Problem Statement:** Live telecom networks cannot be taken offline for penetration testing, and static lab environments fail to capture dynamic subscriber traffic and control-plane state.
* **Proposed Methodology:**
  * Synchronize real-time control-plane state from a production/staging core into an isolated digital twin environment.
  * Deploy decoy Network Functions (honeypot NFs) and synthetic slice decoys to divert attackers, capture TTPs, and test automated containment policies before live rollout.
* **Expected Deliverables:** 5G/6G Cyber Digital Twin architecture, decoy NF deception suite, and automated purple-team validation scenarios.

### 8.2 Attribution & Automated Threat Intelligence Extraction from Deception Environments
* **Objective:** Transform raw attacker telemetry from distributed honeynets into actionable, machine-readable threat intelligence and early-warning signatures.
* **Problem Statement:** Traditional honeypots generate massive volumes of noisy logs that require manual analyst effort to convert into usable detection rules.
* **Proposed Methodology:**
  * Deploy adaptive, LLM-driven interactive decoys that dynamically tailor responses to keep sophisticated adversaries engaged longer.
  * Automatically synthesize YARA, Suricata, and Sigma rules from captured exploit payloads and command-and-control (C2) patterns.
* **Expected Deliverables:** Adaptive deception engine, automated signature-generation pipeline, and STIX 2.1 threat feed connector.

---

## Summary Matrix by Research Group

| Research Group | Project ID & Title | Primary Focus | Target TRL |
| :--- | :--- | :--- | :--- |
| **1. 5G/6G Core Security** | **1.1** Zero-Trust SBA for 5G/6G Core | Micro-segmentation, API Security, eBPF | TRL 3–4 |
| **1. 5G/6G Core Security** | **1.2** Signaling Storm & Slice Isolation | GNN Anomaly Detection, Slice Security | TRL 4–5 |
| **1. 5G/6G Core Security** | **1.3** Security & Privacy for 6G ISAC | Beamforming Privacy, Sensing API Anonymization | TRL 2–3 |
| **2. RAN / O-RAN Security** | **2.1** Adversarial Resilience for AI-Native O-RAN | xApp/rApp Security, E2 Telemetry Hardening | TRL 3–4 |
| **2. RAN / O-RAN Security** | **2.2** Physical-Layer Security & Rogue gNB Detection | Broadcast Auth, RF Fingerprinting | TRL 2–3 |
| **2. RAN / O-RAN Security** | **2.3** Open Fronthaul & PTP Hardening | Hardware MACsec, IEEE 1588v2 Spoofing Detection | TRL 4–5 |
| **3. Applied Cryptography** | **3.1** Crypto-Agile PQC Migration for Telecom | ML-KEM/ML-DSA, Hybrid SUCI, IPsec | TRL 4–5 |
| **3. Applied Cryptography** | **3.2** Privacy-Preserving Telemetry (ZK & HE) | zk-SNARK SLA Proofs, Encrypted Analytics | TRL 2–3 |
| **3. Applied Cryptography** | **3.3** Hybrid QKD & PQC Backbone Architecture | ETSI QKD KMS, Quantum-Safe Transport | TRL 3–4 |
| **4. AI & Autonomous Defense** | **4.1** LLM-Assisted Threat Hunting & SOAR | Agentic SOC, MITRE FiGHT/ATT&CK RAG | TRL 4–5 |
| **4. AI & Autonomous Defense** | **4.2** Collaborative Threat Intel via Federated Learning | Federated Learning, Differential Privacy | TRL 3–4 |
| **4. AI & Autonomous Defense** | **4.3** Red-Teaming & Guardrails for AI Agents | Prompt Injection Defense, Capability Access Control | TRL 3–4 |
| **5. Cloud & Supply Chain** | **5.1** Confidential Computing for MEC | TEEs (SEV-SNP/TDX), Remote Attestation | TRL 4–5 |
| **5. Cloud & Supply Chain** | **5.2** SBOM Verification & eBPF Runtime Integrity | SLSA/Sigstore, Kernel Runtime Enforcement | TRL 5–6 |
| **5. Cloud & Supply Chain** | **5.3** Policy-as-Code & Intent-Based Orchestration | OPA/Rego, SMT Formal Verification | TRL 4–5 |
| **6. CPS, OT & NTN Security** | **6.1** End-to-End Security for 5G/6G NTN | Satellite Handover Auth, Orbital Threat Models | TRL 2–3 |
| **6. CPS, OT & NTN Security** | **6.2** Deterministic Anomaly Detection for 5G OT/ICS | OT/5G DPI, Digital Twin Process Correlation | TRL 4–5 |
| **6. CPS, OT & NTN Security** | **6.3** V2X Misbehavior & Pseudonym Management | C-V2X Kinematic Plausibility, Edge SCMS | TRL 3–4 |
| **7. Hardware & Massive IoT** | **7.1** Lightweight RoT & iSIM for Massive IoT | RISC-V RoT, PUF, SUIT Firmware Attestation | TRL 3–4 |
| **7. Hardware & Massive IoT** | **7.2** Automated Firmware Fuzzing & Binary Analysis | Peripheral Emulation, LLM Reverse Engineering | TRL 4–5 |
| **8. Deception & Digital Twins** | **8.1** High-Interaction 5G/6G Cyber Digital Twin | Live State Sync, Decoy NFs, Purple Teaming | TRL 3–4 |
| **8. Deception & Digital Twins** | **8.2** Automated Threat Intel from Deception | Adaptive LLM Honeynets, Auto-Rule Synthesis | TRL 4–5 |
