# Phase 2 – Practical Demonstration Videos

This directory documents the two practical demonstrations for **Phase 2 – Multi-Layer SOC Monitoring and Threat Detection**. Together, these demonstrations validate network intrusion detection using **Snort 3** and **Splunk Enterprise**, as well as endpoint and authentication monitoring across **Splunk Enterprise** and **Wazuh** (operating as separate monitoring platforms).

---

## [Video 1 – Nmap Port Scan Detection Using Snort 3 and Splunk](https://drive.google.com/file/d/15Pzm1HVLKCacvZjjX7B2fnHkkydZv5rW/view?usp=sharing)

**Watch on Google Drive:** https://drive.google.com/file/d/15Pzm1HVLKCacvZjjX7B2fnHkkydZv5rW/view?usp=sharing

### Practical Workflow

1. Started Kali Linux and Ubuntu01.
2. Verified Host-Only network connectivity.
3. Identified Ubuntu01 IP address: `192.168.56.103`.
4. Opened Kali Linux terminal.
5. Executed the Nmap TCP SYN scan:
   ```bash
   sudo nmap -sS -p 1-1000 -T3 192.168.56.103
   ```
6. Monitored network traffic using Snort 3.
7. Detected suspicious port scanning using the custom detection rule.
8. Verified JSON alerts in `/var/log/snort/alert_json.txt`.
9. Confirmed the alert message `SOC LAB - Possible TCP Port Scan Detected`, SID `1000002`.
10. Collected alerts using Splunk Heavy Forwarder.
11. Forwarded events to the Splunk Indexer on Ubuntu02.
12. Searched the `snort` index through the Windows 11 Splunk Search Head.

---

## [Video 2 – SSH Failed Authentication Monitoring Using Splunk and Wazuh](https://drive.google.com/file/d/1Snw_FBXq8G_3Ua4y3Xn531a0ZC4i1sFw/view?usp=sharing)

**Watch on Google Drive:** https://drive.google.com/file/d/1Snw_FBXq8G_3Ua4y3Xn531a0ZC4i1sFw/view?usp=sharing

### Practical Workflow

1. Started Kali Linux and Ubuntu01.
2. Verified network connectivity.
3. Opened Kali Linux terminal.
4. Initiated SSH connection to Ubuntu01 at `192.168.56.103`.
5. Entered incorrect login credentials multiple times.
6. Verified failed authentication events in `/var/log/auth.log`.
7. Analysed authentication events using Splunk SPL queries.
8. Opened Wazuh Dashboard.
9. Selected the Ubuntu01 endpoint.
10. Verified failed authentication findings reported by Wazuh Agent ID `003`.
11. Reviewed the corresponding security events in Wazuh Dashboard.
