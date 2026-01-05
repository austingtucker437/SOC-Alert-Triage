# SOC Alert Triage & Incident Reporting Lab

## Overview
This project simulates real-world Tier 1 SOC alert triage using the Wazuh SIEM platform. The objective was to analyze security alerts generated from endpoint monitoring, evaluate their impact, determine legitimacy, and document findings through structured incident reports.

The lab focuses on realistic analyst workflows rather than artificial alert generation, emphasizing investigation, evidence collection, and decision-making under limited context.

---

## Lab Environment
- **SIEM Platform:** Wazuh
- **Endpoints Monitored:**
  - Windows Endpoint (WIN-ENDPOINT)
  - macOS Endpoint (macos-local-agent)
- **Monitoring Capabilities:**
  - File Integrity Monitoring (Syscheck)
  - Host-Based Anomaly Detection (Rootcheck)
  - Agent Health & Availability Monitoring

---

## Alert Triage Methodology
Each alert was handled using a consistent SOC triage process:

1. **Alert Identification**
   - Reviewed alert description, severity, and source
2. **Evidence Review**
   - Examined log details and expanded event data
3. **Contextual Analysis**
   - Assessed whether activity aligned with expected system behavior
4. **Impact Assessment**
   - Determined potential security risk and loss of visibility
5. **Verdict Assignment**
   - Classified alerts as benign, suspicious, or requiring escalation
6. **Documentation**
   - Created structured incident reports with remediation guidance

---

## Incident Reports

###  Alert 1: File Integrity Monitoring
- **Type:** Integrity Checksum Changed
- **Source:** Wazuh Syscheck
- **Summary:**  
  A system binary file was modified with root privileges. While likely caused by legitimate system activity, unauthorized modification of system files represents a potential persistence or tampering risk.
- **Verdict:** Benign but Suspicious  
- **Severity:** Medium  
-  Report: `INCIDENT-REPORTS/alert-1-file-integrity.md`

### Alert Evidence

**Alert Overview**
![Alert 1 Overview](./screenshots/alert1-overview.png)

**Log Details**
![Alert 1 Log Details](./screenshots/alert1-log-details.png)


---

###  Alert 2: Host-Based Anomaly Detection
- **Type:** Rootcheck Anomaly
- **Source:** Wazuh Rootcheck
- **Summary:**  
  A host-based anomaly was detected indicating deviation from recommended security baselines. Such findings highlight potential hardening gaps that could be exploited if left unaddressed.
- **Verdict:** Benign but Suspicious  
- **Severity:** Low to Medium  
-  Report: `INCIDENT-REPORTS/alert-2-rootcheck-anomaly.md`

### Alert Evidence

**Alert Overview**  
![Alert 2 Overview](./screenshots/alert2-overview.png)

**Log Details**  
![Alert 2 Log Details](./screenshots/alert2-log-details.png)

---

###  Alert 3: Security Agent Availability
- **Type:** Wazuh Agent Stopped
- **Source:** Agent Monitoring
- **Summary:**  
  The endpoint security agent stopped unexpectedly, resulting in a temporary loss of telemetry and visibility. Agent interruptions require validation to rule out evasion attempts.
- **Verdict:** Benign but Suspicious  
- **Severity:** Medium  
- Report: `INCIDENT-REPORTS/alert-3-agent-stopped.md`

### Alert Evidence

**Alert Overview**  
![Alert 3 Overview](./screenshots/alert3-overview.png)

**Log Details**  
![Alert 3 Log Details](./screenshots/alert3-log-details.png)

---

## Key Skills Demonstrated
- SIEM alert triage and investigation
- File integrity monitoring analysis
- Host-based anomaly detection interpretation
- Endpoint security visibility assessment
- SOC-style incident documentation
- Risk classification and remediation planning

---

## Project Takeaways
This lab demonstrates how SOC analysts must often work with limited data, isolated alerts, and ambiguous context. Rather than forcing conclusions, the focus was placed on evidence-based reasoning, cautious classification, and clear documentation — mirroring real-world SOC operations.

---

## Screenshots
Supporting screenshots for each alert are included in the `screenshots/` directory to demonstrate alert visibility and evidence review within the Wazuh SIEM interface.

