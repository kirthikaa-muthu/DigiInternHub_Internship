# Weekly Cybersecurity Activity Report

**Focus:** SIEM Monitoring, Malware Analysis, MITRE ATT&CK and Atomic Red Team Preparation  
**Reporting period:** Week ending 22 November 2026

> Status note: Atomic Red Team preparation is in progress. The three requested atomics are not reported as completed.

## Executive Summary

This week focused on SIEM monitoring, detection engineering, controlled attack validation, dynamic malware analysis and MITRE ATT&CK mapping. Splunk was used to centralise Windows Security, Sysmon and Ubuntu authentication telemetry.

Two Excel malware samples were analysed in ANY.RUN and identified as Dridex and IcedID. Atomic Red Team preparation began, but the three requested atomics have not yet been executed or validated.

## SIEM Monitoring and Detection Engineering

Splunk Enterprise was configured with the lab index and received Windows Security events, Sysmon Operational events and Ubuntu auth.log data.

Five SPL detections were developed and tested: Windows failed logons (4625), PowerShell process execution (Sysmon Event ID 1), new Windows user creation (4720), SSH authentication failures and uncommon parent-child process pairs.

Two scheduled alerts were configured: Windows Failed Logon Detection and SSH Brute Force Detection. A four-panel dashboard named Cybersecurity Monitoring Dashboard was created and verified.

## Attack-to-Alert Validation

Controlled SSH password-failure activity was generated from Kali (192.168.50.4) against Ubuntu (192.168.50.5). Splunk linux_secure data showed 23 failed attempts for the lab account.

A controlled Nmap SYN scan was captured on Ubuntu and ingested using the nmap_syn sourcetype. Five SYN packets to selected ports were visible in the evidence.

## Malware Analysis – Dridex

Sample: Reports 85567.xls. MD5: CAF3427EBDAB4585C25ADBE5C3701594. ANY.RUN identified Dridex on Windows 7 32-bit.

Observed process chain: EXCEL.EXE → wmlc.exe → rundll32.exe. wmlc.exe (PID 2068) and rundll32.exe (PID 3580) received malicious verdicts with scores of 100/100.

The rundll32 command loaded C:/Windows/Temp/fnb5b.dll using InitHelperDll. Observed behaviours included DLL loading, file creation or modification, WMI activity, registry access and certificate-related activity.

Network observations included requests involving pbotv.tv and www.download.windowsupdate.com, with sandbox network threat detections.

## Malware Analysis – IcedID

Sample: 2775038273_03162021.xls. MD5: 4CD507ABE0D01F83A133F7BD8E9F8915. ANY.RUN identified IcedID on Windows 7 64-bit.

EXCEL.EXE spawned multiple rundll32.exe processes. PIDs 1992 and 2928 received malicious verdicts with scores of 100/100; PID 1808 had no verdict and a score of 0/100.

Observed behaviours included loading dropped or rewritten executable content, registry access and certificate-related changes. Network monitoring recorded seven HTTP requests, nine connections and five DNS requests.

## MITRE ATT&CK Mapping

Techniques mapped from the practical evidence included T1046 (Network Service Scanning), T1110 / T1110.001 (Brute Force / Password Guessing), T1059.001 (PowerShell), T1136.001 (Create Account: Local Account), T1047 (Windows Management Instrumentation), T1012 (Query Registry), T1553.004 (Install Root Certificate), T1518 (Software Discovery) and T1218.011 (Rundll32).

Technique claims should be linked to the relevant week, log source and evidence. Do not claim a technique was observed without supporting telemetry.

## Atomic Red Team – Current Status

A Windows VM snapshot named Before_Atomic_RedTeam_Tests was created. An elevated PowerShell session was used to check for Invoke-AtomicTest, but the command was not found.

Framework installation is the next step. T1059.001, T1136.001 and T1053.005 have not yet been run or validated in the evidence available for this report.

## Key Findings and Lessons Learned

Process lineage is valuable for identifying suspicious execution chains, especially Office applications launching system utilities.

Sysmon, Windows Security, Linux authentication and network telemetry provide complementary evidence for detection and triage.

Sandbox verdicts and ATT&CK labels are investigative leads and should be supported by process, file and network evidence.

Network indicators should be validated before blocking because some destinations may use shared hosting or content delivery infrastructure.

## Outstanding Work and Next Steps

Install and verify Atomic Red Team in the Windows test VM.

Run the three authorised atomics individually: T1059.001, T1136.001 and T1053.005.

For each atomic, record Sysmon Event IDs and key fields, Splunk search and result count, and whether an existing alert fired.

Save screenshots, the ATT&CK Navigator screenshot and exported JSON, malware evidence and triage notes in the Findings folder.

## Conclusion

The week's work advanced practical capability in SIEM collection, SPL detection engineering, alerting, dashboarding, controlled attack validation, malware analysis and ATT&CK mapping. Dridex and IcedID were successfully analysed in a sandbox. Atomic Red Team execution remains the main outstanding practical activity.

## Evidence checklist
- [ ] Splunk detection searches and results
- [ ] Scheduled alert configurations
- [ ] Cybersecurity Monitoring Dashboard
- [ ] SSH failed-login and Nmap SYN evidence
- [ ] Dridex sample, process and network screenshots
- [ ] IcedID sample, process and network screenshots
- [ ] ATT&CK Navigator screenshot and exported JSON
- [ ] Atomic Red Team evidence for T1059.001, T1136.001 and T1053.005
- [ ] Triage notes saved in Findings

## Handling note
The malware samples were analysed in an isolated sandbox. This report does not claim that the analyst's personal computer was infected. Validate network indicators before operational blocking.
