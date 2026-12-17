# Evidence inventory (private review)

Source: recovered conversation `查看虚拟机位置`, especially September 26–28 and October 1–16, 2026. The branch repeats much of the same content.

| Screenshot number in recovery archive | Description |
|---|---|
| 09 | Elasticsearch startup error |
| 11 | Wazuh integration configuration |
| 12 | Shuffle workflow interface |
| 13 | Workflow error |
| 14 | Workflow runs |
| 15–16 | Regex configuration during troubleshooting |
| 17 | VirusTotal action configuration |
| 18 | Original architecture drawing |

The final successful API response is documented in the conversation text, not established by a dedicated final screenshot in this inventory. Screenshots 07 and 08 are duplicates; screenshots 01–06 include unrelated or preliminary VM work.

Before publishing: inspect and redact API keys, webhook URLs, passwords, account names, IP addresses, and other private identifiers. Do not publish raw chat transcripts. If any exposed credentials are still active, rotate them. The screenshot inventory is not a claim that each image has been fully redacted or verified at full resolution.


## V3 selected images

- Source screenshot 18: [image](../assets/planned-architecture.png). Original planned architecture; email, TheHive delivery and response actions are not verified.
- Source screenshot 14: [image](../assets/workflow-debug.png). Historical workflow debug view showing webhook, hash extraction and VirusTotal nodes; not proof of final success.
- Source screenshot 16: [image](../assets/regex-debug.png). Intermediate regex configuration; spaces around the equals sign differ from the final working expression documented in the recovered conversation.
- Source screenshot 13: [image](../assets/api-error.png). Historical HTTP 404 error during integration troubleshooting.

Other screenshots were excluded conservatively rather than claiming complete redaction. Images are re-encoded without original metadata.
