# 4. Dashboard Access and Telemetry Analysis

## Access the T-Pot dashboard

Open the dashboard using the HTTPS URL and port reported by your installation. The common web management port is TCP 64297:

```text
https://YOUR_SERVER_PUBLIC_IP:64297
```

Replace the placeholder with your cloud VM's public IP. A browser certificate warning may occur depending on the installation's certificate configuration. Verify that you are connecting to your own VM and do not train yourself to ignore certificate warnings on unrelated services.

The dashboard is an administrative interface. Keep TCP 64297 restricted to a trusted source IP or private management network.

## Explore the interface

T-Pot provides an overview of the honeypot platform and links to supporting analysis tools. The exact menu layout and available dashboards vary by release and selected edition.

Typical areas include:

- **Attack map:** geographic visualization derived from observed source-IP metadata. Geolocation is approximate and does not identify an attacker's actual location or identity.
- **Kibana / Elastic dashboards:** searches, visualizations, and aggregations over collected events.
- **Honeypot-specific dashboards:** service-focused views for components such as Cowrie, Dionaea, Conpot, and others enabled in the installation.
- **CyberChef:** a browser-based utility for decoding and transforming data during analysis. Do not paste private credentials or sensitive data into public or untrusted services.

## What to investigate

### 1. Source and destination metadata

Review source IPs, destination ports, protocols, timestamps, and event frequency. Look for repeated sources, bursts of activity, and services that receive persistent attention.

Do not assume a source IP maps directly to an individual attacker. It may represent a proxy, VPN, compromised host, cloud VM, or shared network.

### 2. Authentication attempts

For SSH/Telnet and other authentication honeypots, review:

- Submitted usernames.
- Submitted passwords (handle as sensitive).
- Success/failure status within the honeypot's simulated environment.
- Repeated credential combinations.
- Time distribution and source metadata.

Do not reuse captured passwords or attempt to log in to the source systems.

### 3. Interactive sessions

Where supported, review session transcripts and commands entered by remote clients. Record the sequence, timestamps, and relevant command categories. Distinguish commands merely typed into the decoy from actions that actually executed on a real operating system.

### 4. Payloads and uploaded files

Some honeypots can record files or payloads. Treat every captured file as malicious until proven otherwise.

- Do not execute samples on the T-Pot host.
- Do not download samples to a normal workstation and double-click them.
- Store samples in a dedicated analysis environment with isolation and snapshots.
- Calculate hashes and record provenance before analysis.
- Follow your organization's malware-handling policy and applicable law.
- Do not upload potentially sensitive samples to public scanning services without authorization.

### 5. Network detection events

Suricata can provide network intrusion detection metadata and alerts. Review alert signatures, timestamps, protocol information, and supporting packet/log context where available. A signature match is not automatically proof of successful exploitation.

## Suggested investigation workflow

1. Select a time range and identify a cluster of events.
2. Identify the honeypot service and destination port involved.
3. Review source metadata and repeated connection patterns.
4. Inspect authentication attempts, session transcripts, payload metadata, or network alerts where available.
5. Correlate events by timestamp, source, destination, and session identifier.
6. Record what is directly observed separately from your interpretation.
7. Preserve only the evidence needed for the investigation.
8. Redact sensitive data before adding screenshots or notes to this repository.

## Investigation report template

Copy this structure into a new file under a private or sanitized findings directory:

```markdown
# Honeypot Investigation: [Short title]

## Summary
[Two or three sentences describing the observed activity.]

## Environment
- T-Pot version/edition:
- Honeypot component:
- Observation window:
- Cloud region:
- Relevant service/port:

## Evidence
- Event timestamps (UTC):
- Source metadata:
- Session or event identifiers:
- Observed commands/payload metadata:
- Relevant dashboard or log references:

## Analysis
### Direct observations
[Only facts visible in the records.]

### Interpretation
[Explain likely behavior and confidence level.]

### Limitations
[Missing telemetry, geolocation uncertainty, false-positive possibilities.]

## Defensive relevance
[Detection, hardening, or threat-hunting implications.]

## Data handling
[What was retained, redacted, or securely deleted.]
```

Do not include raw passwords, tokens, private IPs, personal information, or malware binaries in public reports.

## Connecting T-Pot observations to the Wazuh lab

This repository also contains Wazuh endpoint monitoring and detection exercises. T-Pot and Wazuh serve different roles:

- **T-Pot:** observes activity directed at decoy network services.
- **Wazuh:** monitors enrolled endpoints and analyzes host telemetry against configured rules.

A future integration can forward selected T-Pot logs or alerts to a separate SIEM pipeline. Do not assume that T-Pot automatically forwards all its events to Wazuh. Any integration should be designed deliberately, tested for parsing and timestamp correctness, and secured with least-privilege credentials.

## Evidence to add to the project

After completing your deployment, add sanitized screenshots to the repository's screenshots area or link them from a findings report:

- T-Pot service/container health.
- Dashboard landing page with sensitive information hidden.
- Attack map with identifying information redacted as appropriate.
- A honeypot-specific dashboard.
- A representative sanitized session or alert.
- Resource and disk usage during the observation window.

Use descriptive filenames and add a short caption explaining what each screenshot demonstrates. Do not fabricate screenshots or imply that a dashboard image proves an event occurred unless it was captured from your own deployment.

## Shutdown and cleanup

When the research period ends:

1. Export only the evidence you are authorized to retain.
2. Sanitize and protect investigation notes and artifacts.
3. Stop the instance if you need to preserve it temporarily and the provider supports that billing model.
4. Delete the VM, attached volumes, snapshots, reserved IPs, and firewall resources when no longer required.
5. Confirm that recurring charges have stopped.
6. Revoke temporary credentials and remove obsolete firewall rules.

## References

- [T-Pot official repository](https://github.com/telekom-security/tpotce)
- [T-Pot required ports and system requirements](https://github.com/telekom-security/tpotce#system-requirements)
- [T-Pot architecture](https://github.com/telekom-security/tpotce)
- [Suricata documentation](https://docs.suricata.io/)
- [Akamai Cloud documentation](https://techdocs.akamai.com/cloud-computing/docs)
