# Troubleshooting notes

## Elasticsearch and TheHive — September 26, 2026

- Observed Elasticsearch startup failure after configuration changes. Used `systemctl status` and `journalctl` to inspect the service. Later output showed Elasticsearch active and the single-node cluster health green.
- Observed TheHive initially reporting active but subsequently exiting, with no listener on port 9000. Checked `ss`, service journal, and application logs. Investigated Elasticsearch connectivity and cluster initialization. Final TheHive alert delivery is unverified.
- HTTP to the local Elasticsearch endpoint initially returned an empty reply; HTTPS returned an authentication-required response. This identified a protocol/authentication mismatch. Lab changes later allowed HTTP access; this is not a production hardening recommendation. Use authenticated TLS and restricted network access in production.

## Wazuh agent — September 27

The Windows service was initially missing and the expected MSI file did not exist. Subsequent Wazuh alerts demonstrate telemetry reached the manager; the precise successful installation command is not asserted here.

## Shuffle and VirusTotal — September 28

**Symptoms:** regex output `found: false`; VirusTotal HTTP 404. One recorded URL contained a serialized result object rather than a hash.

**Investigation:** inspected the webhook JSON, compared alternative paths to the hashes field, tested regex extraction using fixed input, then restored dynamic input. The stricter regex failed in the observed test; the exact reason was not established. The working capture expression was `SHA256=([^,]+)`.

**Resolution:** used `$exec.all_fields.full_log.win.eventdata.hashes` as input and `$sha256-hash.group_0.#0` as the VirusTotal ID, selecting a single value rather than the full object or array. Validated the complete workflow, not only an isolated action. The real run at 21:35 UTC returned successful extraction and HTTP 200.

**Production improvements (proposed, not implemented):** validate hash format, handle missing values and 404/429 responses, store credentials securely, use TLS, and add explicit case-delivery verification.
