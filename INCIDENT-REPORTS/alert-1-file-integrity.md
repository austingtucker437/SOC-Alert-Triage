# Incident Report

## Alert Name
File Integrity Monitoring – Integrity Checksum Changed

## Date / Time
2026-01-04 21:03:28

## Detection Source
Wazuh SIEM (Syscheck)

## Affected Host
macos-local-agent

## User Account
root

## Rule ID
550

## MITRE ATT&CK
T1565.001 – Stored Data Manipulation

## Summary
A file integrity monitoring alert was triggered indicating that a system binary file was modified on the monitored endpoint. The change was detected during a scheduled integrity check.

## Evidence
- File modified: `/usr/bin/filebyproc.d`
- Integrity checksum and inode value changed
- Modification detected by Wazuh Syscheck module
- File owned by root
- Permissions remained unchanged

## Analysis
The alert indicates a modification to a system-level file executed with root privileges. While integrity monitoring alerts can be triggered by legitimate system updates, unauthorized modification of binaries in system directories may indicate malicious tampering or persistence mechanisms. The scheduled detection suggests the change occurred prior to the scan and was not immediately observed.

## Verdict
Benign but Suspicious

## Severity
Medium

## Recommended Remediation
- Verify whether a legitimate system update or administrative action occurred at the time of modification
- Validate file integrity against a known-good baseline
- Monitor the host for additional integrity or anomaly alerts
- Restrict and audit privileged access where possible

