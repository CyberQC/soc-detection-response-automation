# SOC Alert Investigation Report — Mimikatz Execution

**Report ID:** SOC-LAB-001 (retrospectively assigned)  
**Environment:** Authorized personal SOC lab  
**Event date:** September 28, 2026 (UTC)  
**Disposition:** True-positive detection of authorized test activity; no confirmed compromise.

## Executive summary

Wazuh detected execution of Mimikatz on a Windows endpoint monitored by Sysmon. Shuffle received the alert, extracted the SHA-256 hash and retrieved a VirusTotal file report. Initial extraction and API errors were resolved and the workflow was validated again. Process execution is established; successful credential dumping is not. This retrospective report is based on recovered lab records, not a live enterprise investigation.

## Alert and evidence

| Field | Observed value |
|---|---|
| Alert | Mimikatz Usage Detected |
| Wazuh rule | 100002 |
| Rule level | 15 (later alert at 18:55:27 UTC; distinct from webhook severity 3) |
| Data source | Sysmon process creation |
| Process | mimikatz.exe |
| Original filename | mimikatz.exe |
| File version | 2.2.0.0 |
| PID / parent PID | 1100 / 9000 (02:33 event) |
| Parent | powershell.exe |
| Integrity | Medium |
| Directory | User Downloads directory (redacted) |
| SHA-256 | `61c0810a23580cf492a6ba4f7654566108331e7a4134c968c2d6a05261b2d8a1` |
| Relevant ATT&CK technique | T1003 — OS Credential Dumping (analytical mapping, not proof of credential access) |

## Timeline (UTC)

| Time | Evidence |
|---|---|
| 02:33:28.128 | Sysmon process creation timestamp |
| 02:33:29.414 | Wazuh alert timestamp |
| 02:37–03:06 | User-reported extraction failures and HTTP 404 responses; object and array passed in place of scalar hash |
| 18:44:33.910 | Subsequent Wazuh alert |
| 18:52 | User pasted HTTP 200 response containing a file report |
| 18:55:27.708 | Later alert includes Wazuh rule level 15 |
| 19:58 | Another HTTP 200 response reported |
| 21:35:57.644 | Repeated Wazuh alert |
| 21:36 | User pasted combined alert, successful regex extraction and HTTP 200 file report |

These are separate runs, not a single uninterrupted incident. Chat submission times indicate when results were reported, not necessarily when the API executed.

## Analysis and disposition

The executable metadata and process creation event support the detection. The PowerShell parent and Downloads path provide context but cannot establish intent by themselves. The lab context establishes authorized testing. The file hash lookup succeeded, but the recovered API response collapses the attributes object; vendor detection counts are unavailable. No evidence in the recovered records establishes successful credential access, lateral movement, exfiltration or automated containment. TheHive case delivery remains unverified. Close the lab exercise as a true-positive authorized test, not a confirmed security incident.

## Proposed enterprise triage playbook (not performed in this lab)

1. Validate alert fields, endpoint identity, process ancestry, command line and user context; preserve raw event IDs and timestamps.
2. Verify authorization against an approved testing ticket, scope and time window independently of the user's explanation.
3. Review related endpoint and authentication events around the alert; expand the window if needed. Look for available Sysmon Event ID 10 process-access telemetry involving LSASS, suspicious logons and related network activity. Process access alone does not prove successful dumping.
4. Review file reputation and other available indicators, then scope related activity across endpoints. Do not equate HTTP success with a malicious verdict.
5. If authorization is absent or evidence suggests compromise, escalate to incident response and request containment through the approved procedure. Preserve evidence and coordinate credential protection with the identity team. If authorization is confirmed and scope matches, document the rationale for closure.

## Detection improvement recommendations (not implemented)

- Add strict 64-character hexadecimal hash validation and explicit API error handling.
- Correlate process metadata with process-access and authentication telemetry rather than relying on filename alone.
- Validate TheHive alert delivery, deduplication and case ownership.
- Test benign controls and alternative authorized test cases before making claims about detection coverage.

## Evidence provenance

Recovered conversation: `查看虚拟机位置`, user messages on 2026-09-28 at 02:39:19, 02:40:17, 02:43:48, 03:06:00, 18:52:15, 18:52:58, 18:58:29, 19:58:58 and 21:36:27 UTC. The October 6 analyst exercises are hypothetical and excluded from the observed timeline. Raw transcripts and screenshots are withheld from the public draft pending redaction. Personal identifiers and webhook URLs are intentionally omitted.
