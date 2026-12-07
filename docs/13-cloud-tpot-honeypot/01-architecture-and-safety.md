# 1. Architecture, Objectives, and Safety

## Project objective

The goal is to deploy T-Pot in a cloud environment so that the honeypot can receive unsolicited internet traffic without deliberately exposing a home network or personal computer.

A honeypot is a decoy system or service designed to attract and record activity that may indicate reconnaissance, exploitation, credential guessing, malware delivery, or other suspicious behavior. It is a research and detection resource, not a replacement for production security controls.

## Why deploy a honeypot?

### Threat intelligence

A honeypot can reveal which services are being scanned, which protocols are targeted, and how attack patterns change over time. Repeated observations can help build a local picture of the threat landscape.

### Malware and artifact research

Some honeypots record files or payloads submitted by remote clients. These artifacts can support later static or dynamic analysis in a separate, isolated malware-analysis environment. Never execute collected samples on the honeypot host or an everyday workstation.

### Attacker behavior

Interactive honeypots such as Cowrie can record commands entered during simulated SSH or Telnet sessions. Authentication attempts and session transcripts can help researchers understand common attacker workflows. Treat captured credentials as sensitive data even when they appear to be attacker-supplied.

### Defensive engineering

Observed behavior can inform detection rules, SIEM searches, firewall policy, threat hunting, and incident-response exercises. A honeypot event is an investigative lead, not proof that a real production system was compromised.

### Training and forensics

The platform provides realistic telemetry for practicing event triage, timeline building, log analysis, and reporting. Preserve timestamps and relevant metadata when documenting an investigation.

## Why cloud hosting?

A separate cloud VM creates a boundary between the honeypot and a home network. It also provides a public IP address and a cloud firewall that can be managed independently of local equipment.

Cloud hosting does **not** make a honeypot automatically safe. A compromised instance can still be used for outbound scanning, abuse, or unexpected bandwidth consumption. The cloud account, VM, and egress policy must be monitored.

## High-level architecture

```mermaid
flowchart TB
    Internet[Public Internet]
    FW[Cloud Firewall / Network ACL]
    VM[Dedicated Cloud VM<br/>Minimal supported Linux]
    TP[T-Pot platform<br/>Selected honeypots + sensors]
    DATA[Local T-Pot logs and artifacts]
    ADMIN[Trusted analyst IP]
    DASH[HTTPS management dashboard<br/>TCP 64297]
    SSH[SSH administration<br/>TCP 64295 after installer]

    Internet -->|Selected honeypot ports| FW
    FW --> VM
    VM --> TP
    TP --> DATA
    ADMIN -->|Allowlisted only| FW
    FW --> DASH
    FW --> SSH
```

The diagram is conceptual. Actual services and ports depend on the T-Pot edition and the services enabled in its configuration.

## T-Pot components and example telemetry

T-Pot bundles multiple honeypots and supporting tools. The exact set depends on the selected edition and current release. Examples include:

| Component | Typical research focus |
|---|---|
| Cowrie | SSH/Telnet login attempts, commands, and interactive sessions |
| Dionaea | Network-service exploitation attempts and captured malware artifacts |
| Conpot | Industrial control system (ICS/SCADA) service interaction |
| Elasticpot | Activity targeting exposed Elasticsearch-like services |
| Heralding | Authentication attempts across supported network services |
| Mailoney | SMTP-related probing and abuse |
| Suricata | Network intrusion detection events and protocol metadata |

The list above is illustrative, not a guarantee that every component is enabled in every T-Pot edition. Confirm the active containers and dashboards on your own deployment. The correct spelling is **Suricata**.

## Data that may be collected

Depending on the enabled honeypots and configuration, records may include:

- Source IP addresses, destination ports, and protocol metadata.
- Connection attempts, scans, and authentication attempts.
- Usernames and passwords submitted to decoy services.
- Commands entered into interactive honeypot sessions.
- HTTP requests, exploit strings, and other submitted payloads.
- Files uploaded or downloaded through honeypot interactions.
- Network detection events and timestamps.

This data can contain personal information, credentials, or malicious content. Apply access controls, retention limits, and sanitization before sharing it.

## Network security model

Use two logical categories of access:

1. **Research-facing honeypot services:** selected ports exposed to the internet to attract activity.
2. **Management services:** SSH, dashboard, and any sensor-management interfaces restricted to trusted source IPs or a private administrative path.

At minimum:

- Restrict TCP 64295 (SSH after installation) to your administrator IP.
- Restrict TCP 64297 (web management interface) to your administrator IP.
- Do not expose TCP 64294 (sensor-to-hive management) unless your architecture requires it; restrict it to the relevant trusted peer.
- Allow only the inbound honeypot ports needed for the chosen edition.
- Preserve necessary outbound connectivity for operating-system updates and T-Pot operation, while monitoring egress.
- Apply rules in the cloud firewall/security group. Do not rely solely on the guest firewall.

The upstream port table is authoritative: [T-Pot required ports](https://github.com/telekom-security/tpotce#required-ports).

## Threat model and operational controls

| Risk | Control |
|---|---|
| Honeypot host compromise | Dedicated disposable VM; no sensitive files or credentials |
| Management interface exposed | Cloud firewall allowlist for SSH and dashboard |
| Outbound abuse after compromise | Egress monitoring and restrictive policy where compatible |
| Excessive attack traffic or cost | Billing alerts, bandwidth monitoring, storage monitoring |
| Malicious file collection | Store samples separately; analyze only in an isolated sandbox |
| Sensitive log publication | Redact credentials, personal data, and identifying details |
| Misleading conclusions | Correlate events; distinguish scans, attempts, and confirmed exploitation |

## Research boundaries

Only observe and analyze traffic directed at the honeypot. Do not attempt to access, scan, exploit, retaliate against, or disrupt the source systems. Obtain appropriate authorization for any activity beyond passive collection and analysis.
