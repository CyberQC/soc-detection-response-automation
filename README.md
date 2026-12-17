# SOC Detection & Response Automation Lab

A hands-on, tutorial-guided security operations lab implementing Windows process monitoring, custom SIEM detection, automated alert processing, and file reputation enrichment. Completed and validated through VirusTotal enrichment in September 2026.

## Architecture

![Original SOC lab architecture](assets/planned-architecture.png)

*Original architecture diagram designed during the lab. TheHive alert delivery, email notifications, and active response are planned capabilities, not verified outcomes.*

### Validated detection-to-enrichment workflow

```mermaid
flowchart TD
    A[Windows 11 / Sysmon Event ID 1] --> B[Wazuh Agent]
    B --> C[Wazuh Manager / Rule 100002]
    C -->|JSON webhook| D[Shuffle SOAR]
    D --> E[Extract SHA-256]
    E -->|File hash report| F[VirusTotal API]
    F -.-> G[TheHive case management integration: final delivery unverified]
```

## Implementation and validation

1. Collected Windows process creation telemetry with Sysmon and Wazuh.
2. Configured custom Wazuh rule 100002, `Mimikatz Usage Detected`, to identify execution of the test executable in a lab environment.
3. Integrated Wazuh with Shuffle using a JSON webhook.
4. Parsed the event payload and extracted SHA-256 dynamically using a regex capture group.
5. Passed the extracted scalar hash to VirusTotal's file report action and validated HTTP 200 in a real workflow run on September 28, 2026.
6. Worked on TheHive deployment and its Elasticsearch/Cassandra dependencies. Final automated alert or case creation is not independently established by the recovered evidence.

## Workflow configuration

| Setting | Value |
|---|---|
| Wazuh rule ID | `100002` |
| Shuffle input | `$exec.all_fields.full_log.win.eventdata.hashes` |
| Regex | `SHA256=([^,]+)` |
| VirusTotal action | Get a hash report |
| VirusTotal ID | `$sha256-hash.group_0.#0` |

The regex is the recovered working configuration. A production workflow should additionally validate that the extracted value contains exactly 64 hexadecimal characters before calling the API.

## Results

The September 28 live run returned the expected Wazuh alert, successful SHA-256 extraction (`success: true`, `found: true`), and VirusTotal HTTP 200 with a file report. This confirms the detection-to-enrichment path for the tested event, not universal detection coverage or successful credential dumping. No automated containment is claimed.

## Analyst investigation

Process creation establishes execution, not credential compromise. An analyst should correlate process ancestry, command line, identity and logon context, file reputation, related events, and any available process-access telemetry. Authorized lab execution can be a true-positive detection without a malicious incident. The subsequent investigation exercises in October were training scenarios, not evidence of a real enterprise breach.

## Original lab screenshots

### Workflow Debug

![workflow-debug](assets/workflow-debug.png)

*Historical workflow debug view showing webhook, hash extraction and VirusTotal nodes; not proof of final success.*

### Regex Debug

![regex-debug](assets/regex-debug.png)

*Intermediate regex configuration; spaces around the equals sign differ from the final working expression documented in the recovered conversation.*

### Api Error

![api-error](assets/api-error.png)

*Historical HTTP 404 error during integration troubleshooting.*

## Documentation

- [SOC alert investigation report](docs/incident-investigation.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Evidence and publication checklist](docs/evidence.md)

## Scope and limitations

This was a personal, tutorial-guided lab, not a production deployment. The recovered records establish successful detection and enrichment, but not final TheHive case creation, response latency, detection accuracy, or production security hardening. Selected screenshots are included after visual review; raw conversations and screenshots with potentially sensitive configuration are excluded. Review again before public release.

## Recovered configuration artifacts

See [configuration evidence and limitations](configs/README.md), [detection rule](configs/local_rules.xml), [Shuffle integration](configs/shuffle-integration.xml), and [workflow settings](configs/shuffle-workflow.md). These are historical fragments, not a complete deployable configuration.

## Further reading

- [TheHive status and future validation](docs/thehive-status.md)
- [Interview preparation and resume bullets](docs/interview.md)
