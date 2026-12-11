# 🛡️ Introduction to Cybersecurity

- **Provider:** Cisco Networking Academy
- **Duration:** ~6 Hours
- **Status:** ✅ Completed
- **Badge:** [View Official Credly Badge](https://www.credly.com/badges/80d45764-bf56-47b8-9352-1d4c2caeba59/public_url) 
- **Phase:** Phase 1: Threat Context & Foundation

---

## 📖 Executive Summary
This foundational course provided a comprehensive overview of the modern cybersecurity landscape. It moved beyond basic definitions to establish a strong understanding of the CIA triad, common threat vectors, and the critical importance of a layered "Defense in Depth" strategy. This course served as the baseline for my transition from general IT awareness to structured, professional security operations and cloud engineering.

---

## 🧠 Core Concepts & Key Takeaways
- **The CIA Triad:** The foundational pillar of information security. 
  - *Confidentiality:* Ensuring data is accessible only to authorized entities (e.g., Encryption, MFA).
  - *Integrity:* Guaranteeing data remains accurate and unaltered (e.g., Hashing, Digital Signatures).
  - *Availability:* Ensuring systems and data are accessible when needed (e.g., Redundancy, DDoS mitigation).
- **Threat Vectors & Actors:** Understanding the distinction between malware (viruses, ransomware, worms), social engineering (phishing, pretexting), and network-based attacks (MitM, SQL Injection).
- **Defense in Depth:** Security is never a single product. It requires layered controls across Physical (locks, biometrics), Technical (firewalls, EDR, encryption), and Administrative (policies, training) domains.
- **Cryptography Basics:** The difference between symmetric encryption (speed, shared key), asymmetric encryption (public/private key pairs, used in TLS/SSL), and hashing (one-way verification of data integrity).

---

## 💻 Practical Application & Tools
- **Concept:** Identity and Access Management (IAM) Hygiene
- **Application:** Implementing Multi-Factor Authentication (MFA) and strong password policies as the first line of defense against credential stuffing and phishing.
- **SOC Connection:** Understanding that every malware infection or phishing click generates telemetry. This foundational knowledge is what allows a SOC analyst to effectively triage alerts in a SIEM like Splunk.

---

## 🌉 The DevSecOps / Cloud Security Bridge
*(Connecting traditional fundamentals to modern cloud engineering)*
- **Traditional Concept:** Defense in Depth and Basic Access Control.
- **Cloud/DevSecOps Equivalent:** Zero Trust Architecture and Cloud IAM Least Privilege.
- **Automation Angle:** In traditional IT, access controls might be applied manually. In DevSecOps, security is "shifted left." We define IAM policies, encryption-at-rest defaults, and network boundaries directly within Infrastructure as Code (e.g., Terraform). Tools like `checkov` or `tfsec` then scan this code *before* deployment to ensure the "Defense in Depth" layers are programmatically enforced.

---

## 📊 Architecture / Workflow Diagram
```mermaid
graph TD
    subgraph Defense in Depth Layers
    A[Physical Security: Biometrics, Locks]
    B[Administrative: Policies, Training, Compliance]
    C[Technical: Firewalls, EDR, Encryption, MFA]
    end
    
    Threat[Threat Actor] -->|Attempts Breach| A
    A -->|If Bypassed| B
    B -->|If Bypassed| C
    C -->|Protects| D((Critical Data & Assets))
    
    style D fill:#d4edda,stroke:#28a745,stroke-width:2px
