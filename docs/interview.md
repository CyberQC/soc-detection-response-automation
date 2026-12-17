# Interview preparation

## Project summary
I built a tutorial-guided SOC lab using Sysmon, Wazuh and Shuffle. I configured a custom process-creation detection and automated file reputation enrichment through VirusTotal. I troubleshot JSON field paths, regex extraction and API input types, then verified a successful file report response. TheHive delivery was not verified.

## Resume bullets
- Configured Sysmon and Wazuh endpoint monitoring and custom detection for Mimikatz execution in an authorized lab.
- Integrated Wazuh with Shuffle through JSON webhooks and automated SHA-256 extraction and VirusTotal file reputation queries.
- Troubleshot API errors and validated the detection-to-enrichment workflow through successful test runs.

## Technical questions
- Why Sysmon Event ID 1? It provides process creation context, not proof of credential theft.
- Why OriginalFileName? It can identify renamed executables when metadata remains intact; altered metadata can evade the rule.
- What does HTTP 200 establish? Successful API response, not a malicious verdict.
- Why SOAR? Repeatable enrichment and reduced manual lookup; containment was not validated.
