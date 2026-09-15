# SOC Threat Detection in a Segmented Healthcare Network

## Project Overview

This SOC capstone project simulated a security investigation within a healthcare network environment, **MediCore Health Systems**, following the detection of suspicious internal network activity targeting a critical server.

The project focused on identifying an internal threat, investigating the attack path, analyzing network traffic, detecting malicious activity through a SIEM, and implementing security controls to contain and prevent further unauthorized access.

Read Full Report here
https://github.com/Beebee-24/SOC-Analysis-for-Medicore-Health-System/blob/main/SOC%20-%20Threat%20Detection%20Capstone%20Report.%20pdf.pdf

## Objectives

* Design and assess a segmented healthcare network.
* Identify weaknesses in network segmentation and access controls.
* Simulate reconnaissance and credential-based attacks.
* Capture and analyze malicious network traffic.
* Detect and investigate security events using a SIEM.
* Implement firewall and endpoint response controls.
* Recommend measures to strengthen the organization's security posture.

## Tools & Technologies

* **Draw.io** — Network architecture and segmentation
* **pfSense** — Firewall, routing, and network access control
* **Kali Linux** — Attack simulation and reconnaissance
* **Nmap** — Network and port scanning
* **Hydra** — SSH brute-force attack simulation
* **Wireshark** — Network traffic capture and analysis
* **Wazuh** — SIEM monitoring, detection, alerting, and active response
* **Ubuntu Server** — Critical server / attack target

## Methodology

The investigation was conducted in three phases:

### Phase 1 — Network Design & Segmentation

A simulated healthcare infrastructure was designed with separate **LAN and DMZ zones**. The DMZ contained the critical Ubuntu server, while Kali Linux and Wazuh were positioned within the LAN.

pfSense was configured to control communication between network zones. Initial testing revealed excessive communication between the LAN and DMZ, creating an opportunity for an internal attacker to reach a critical resource.

### Phase 2 — Attack Simulation & Traffic Analysis

An attack scenario was simulated from Kali Linux.

**Nmap** was used to identify accessible services and discovered that **SSH (port 22)** was exposed on the target server. An SSH brute-force simulation was then performed using **Hydra**, resulting in the discovery of weak credentials.

The compromised credentials allowed access to the Ubuntu server and sensitive information stored on the system.

**Wireshark** was used to capture and analyze the network traffic associated with the attack, confirming successful SSH communication between the internal attacker workstation and the DMZ server.

### Phase 3 — SIEM Detection & Incident Response

**Wazuh** was used to monitor and analyze the attack activity. The SIEM generated **42 alerts** associated with the brute-force activity originating from an internal workstation.

Analysis of the Wazuh alerts and Wireshark traffic confirmed that the attack originated internally.

The response included:

* Strengthening SSH authentication and credentials.
* Implementing firewall rules to block unauthorized LAN-to-DMZ communication.
* Deploying Wazuh Active Response to block SSH-related malicious activity.
* Blocking scanning attempts against the DMZ server.
* Disabling unnecessary SNMP functionality.
* Verifying that previously successful attack attempts were no longer possible.

## Key Findings

The investigation identified several security weaknesses:

* Insufficient network segmentation.
* Weak authentication credentials.
* Excessive LAN-to-DMZ access.
* Exposure of SSH to internal reconnaissance and brute-force attacks.
* Insufficient firewall restrictions.
* Unnecessary services increasing the attack surface.

These weaknesses created a pathway through which an internal workstation could compromise a critical server and access sensitive information.

## Security Improvements Implemented

Following the investigation, security controls were strengthened by:

1. Blocking unauthorized communication between LAN and DMZ networks.
2. Strengthening SSH authentication.
3. Implementing Wazuh Active Response.
4. Blocking malicious SSH activity.
5. Restricting reconnaissance attempts against the DMZ.
6. Disabling unnecessary SNMP services.
7. Validating the effectiveness of the new controls through repeat attack attempts.

Post-remediation testing demonstrated that the previously successful attack path was no longer available.

## Business Impact

The investigation demonstrated how inadequate segmentation and weak credentials can expose healthcare organizations to:

* Confidentiality breaches
* Unauthorized access to sensitive information
* Data integrity concerns
* Compliance and regulatory risks
* Financial and legal consequences
* Increased risk of external compromise following an internal breach

## Key Takeaways

This project demonstrates a practical SOC workflow:

**Network Design → Reconnaissance → Attack Simulation → Traffic Analysis → SIEM Detection → Investigation → Containment → Remediation → Validation**

It provided hands-on experience with network security, threat detection, SIEM analysis, incident response, firewall configuration, and security hardening within a simulated healthcare environment.

Full project Report: 

https://github.com/Beebee-24/Threat Detection Capstone Report for-Medicore-Health-System/blob/main/SOC%20ANALYSIS%20PROJECT%201.pdf

## Repository Contents

* Network architecture and segmentation diagrams
* pfSense firewall configurations
* Nmap reconnaissance results
* Attack simulation evidence
* Wireshark traffic analysis
* Wazuh alerts and investigation
* Active Response configuration
* Security remediation evidence
* Final SOC assessment report

## Skills Demonstrated

**SOC Operations | Network Security | SIEM | Threat Detection | Incident Response | Network Segmentation | Firewall Configuration | Log Analysis | Traffic Analysis | Vulnerability Identification | Security Hardening**

*This project was completed in a controlled lab environment for cybersecurity training and demonstration purposes.*
