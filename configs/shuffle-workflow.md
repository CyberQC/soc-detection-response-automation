# Recovered Shuffle workflow settings

| Setting | Value |
|---|---|
| Dynamic input | `$exec.all_fields.full_log.win.eventdata.hashes` |
| Regex | `SHA256=([^,]+)` |
| VirusTotal hash input | `$sha256-hash.group_0.#0` |

These are recovered field settings, not an exported Shuffle workflow. Historical execution records document successful HTTP 200 enrichment. A successful HTTP response alone does not establish maliciousness. Use a secret store for API credentials and keep TLS verification enabled in a new deployment.
