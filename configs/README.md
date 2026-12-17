# Configuration evidence

- `local_rules.xml`: recovered rule fragment, transcribed in the September 28, 2026 01:45 UTC conversation. Not a complete rules file; place inside an appropriate Wazuh rule group after checking for ID conflicts.
- `shuffle-integration.xml`: corrected integration fragment from the September 28 02:19 UTC exchange. Webhook replaced with a placeholder. Merge into the manager configuration rather than replacing the full file.
- `shuffle-workflow.md`: recovered workflow field settings, not a runnable export.

## Sysmon evidence gap
The two recovered SOC conversation transcripts do not contain the original Sysmon XML policy or Wazuh localfile block. Process creation telemetry is documented, but the exact collection policy is not recoverable from these transcripts. No reconstructed policy is presented as original.

## Validation
Both XML fragments were parsed for well-formedness offline. No live Wazuh deployment or Shuffle execution was performed during portfolio recovery. The rule matches executable metadata, not credential dumping behavior; renamed files with unchanged metadata may still match. Altered metadata can evade it. TheHive delivery remains unverified.

## Publication safety
Do not commit live webhook URLs, API keys, or raw private transcripts. Rotate previously exposed credentials if still active. Review screenshots before publication.
