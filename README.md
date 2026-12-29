# SOC Homelab & Splunk SIEM Log Analysis

A practical distributed Security Operations Center (SOC) homelab implementing centralized log collection, Splunk SIEM security event analysis, controlled threat simulation, scheduled alerting, and infrastructure monitoring.

---

## Project Overview

This project demonstrates the design, deployment, and practical operation of a distributed SOC environment across isolated virtual systems. Telemetry from Linux and Windows endpoints is centrally collected and forwarded through a distributed Splunk architecture (Heavy Forwarder, Indexer, Search Head) for real-time security monitoring, detection engineering, and incident investigation.

---

## Architecture

![SOC Lab Architecture](Architecture/soc-architecture.png)

---

## What I Built

- **Distributed Splunk Architecture**: Deployed dedicated instances for Heavy Forwarder (Ubuntu01), Indexer (Ubuntu02), and Search Head (Windows Host).
- **Centralized Linux Log Collection & Forwarding**: Configured multi-tier log transport using rsyslog (TCP 5514) and Splunk forwarding (TCP 9997) into dedicated custom indexes.
- **Controlled SSH Brute-Force Simulation**: Simulated automated credential attacks from Kali Linux against the target server using THC-Hydra.
- **SPL-Based Event Analysis & Investigation**: Engineered Search Processing Language (SPL) queries for regex field extraction, event aggregation, and threat triage.
- **SOC Monitoring Dashboard**: Built the *SOC Lab - SSH Brute-Force Attack Monitoring* dashboard for real-time visualization of failed login volumes, attack trends over time, and attacking source IPs.
- **Scheduled Alerts & Email Notifications**: Configured an automated cron-scheduled alert with throttling suppression and verified email notification delivery to the analyst inbox.
- **Prometheus & Grafana Infrastructure Monitoring**: Monitored hardware and system resource metrics (CPU, memory, disk, network) across the lab environment.

---

## Investigation Results

Following alert detection, a structured security incident investigation was performed in Splunk Enterprise:

- **Failed Attempts**: **25 failed SSH password events** identified during the simulation cycles.
- **Attack Source**: Kali Linux (`192.168.56.104`).
- **Target System**: Ubuntu02 (`192.168.56.105`).
- **Target Account**: `soc_test`.
- **Compromise Status**: **No matching successful SSH authentication event identified** in the selected 24-hour investigation period.
- **Final Verdict**: Confirmed controlled SSH brute-force attack simulation — no matching successful SSH authentication event identified during the selected 24-hour investigation period.

---

## Documentation

Comprehensive step-by-step guides, configuration files, and implementation details are available in the repository documentation:

- **[Document 1 – SOC Lab Implementation & Investigation Guide](https://github.com/Hari2343004/SOC-Homelab-Splunk-SIEM/blob/main/Documentation/SOC-Lab-Implementation.pdf)**: Complete documentation covering the controlled attack simulation, authentication log verification, SPL search queries, dashboard creation, scheduled alert setup, and incident response findings.
- **[Document 2 – Splunk Installation & Configuration Guide](https://github.com/Hari2343004/SOC-Homelab-Splunk-SIEM/blob/main/Documentation/Splunk-Configuration.pdf)**: Complete documentation covering Oracle VirtualBox networking, multi-instance Splunk deployment, Heavy Forwarder inputs/outputs configuration, custom index creation, and distributed search verification.

---

## Video Walkthrough

A practical video walkthrough demonstrating the entire project lifecycle—from attack simulation and real-time SIEM log processing to alert dispatch, triage, and infrastructure metrics—is available here:

- **[SOC Homelab Project Walkthrough Video (Google Drive)](https://drive.google.com/file/d/1skZ_Gaz0cTB10CHIhB519Be2ywq2TXpl/view?usp=sharing)**

---

## Phase 2 – Multi-Layer SOC Monitoring and Threat Detection

While **Phase 1** establishes the core distributed Splunk SIEM pipeline (Heavy Forwarder, Indexer, Search Head), log forwarding, alerting, and infrastructure metrics, **Phase 2** extends the homelab into a multi-layer monitoring environment by adding network intrusion detection and endpoint security monitoring.

### Overview & Technologies

- **Splunk Enterprise**: Distributed log collection and analysis across Ubuntu01 (Heavy Forwarder), Ubuntu02 (Indexer), and Windows 11 (Search Head).
- **Snort 3**: Network Intrusion Detection System (NIDS) deployed on Ubuntu01 (`enp0s8`) to inspect Host-Only network traffic and generate JSON-formatted alerts (`alert_json.txt`) forwarded to Splunk.
- **Wazuh**: Endpoint security monitoring platform (Manager, Indexer, and Dashboard on Ubuntu01; Wazuh Agents on Ubuntu01, Ubuntu02, and Windows 11) for endpoint telemetry and authentication monitoring.

> **Architecture Note:** Splunk Enterprise and Wazuh operate as separate monitoring platforms in this setup; there is no direct Wazuh-to-Splunk integration.

### Phase 2 Documentation & Demonstrations

- **[Phase 2 Project Documentation (PDF)](Phase-2/Documentation/Multi-Layer%20SOC%20Monitoring%20and%20Threat%20Detection.pdf)**: Complete Phase 2 architecture, VM/IP specifications, tool configurations, monitoring workflows, and results.
- **[Phase 2 Demonstration Videos (README)](Phase-2/Video/README.md)**: Step-by-step workflows and Google Drive links for the two practical demonstrations:
  1. **Nmap Port Scan Detection Using Snort 3 and Splunk**: Simulates a TCP SYN scan from Kali Linux against Ubuntu01 (`192.168.56.103`), triggers Snort 3 custom rule `SID 1000002`, and verifies the forwarded JSON alert in the Splunk `snort` index.
  2. **SSH Failed Authentication Monitoring Using Splunk and Wazuh**: Simulates repeated failed SSH login attempts against Ubuntu01 (`192.168.56.103`), verifies `/var/log/auth.log` entries via Splunk SPL queries, and reviews corresponding endpoint findings from Wazuh Agent ID `003` in the Wazuh Dashboard.
