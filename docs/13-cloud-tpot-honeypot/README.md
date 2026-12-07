# Cloud-Based Honeypot with T-Pot

Deploy a dedicated T-Pot honeypot on a cloud virtual machine to observe internet-facing attack activity without placing a deliberately exposed system on a home or personal network.

This guide uses **Linode (Akamai Cloud)** as the example provider and **T-Pot** as the honeypot platform. It is written as a companion project to the Wazuh endpoint-detection labs in this repository.

> **Project status:** Documentation and deployment plan. Replace the example values with your own environment details and add sanitized screenshots and investigation findings after completing the deployment. This repository does not claim that a cloud instance has already been provisioned.

## What you will build

- A minimal supported Linux server hosted in the cloud.
- T-Pot, a multi-honeypot platform that combines several deception services with centralized logging and dashboards.
- A cloud firewall policy that exposes selected honeypot services while restricting administrative access.
- A repeatable process for reviewing attack activity, sessions, attempted credentials, network events, and captured artifacts.

## Documentation

1. [Architecture, objectives, and safety](01-architecture-and-safety.md)
2. [Provision a Linode cloud server](02-linode-provisioning.md)
3. [Install and validate T-Pot](03-install-and-validate.md)
4. [Access the dashboard and analyze telemetry](04-dashboard-and-analysis.md)
5. [Analyze honeypot data, sessions, and malware artifacts](05-analyzing-honeypot-data.md)

## Deployment at a glance

| Component | Example choice |
|---|---|
| Cloud provider | Linode (Akamai Cloud) |
| Operating system | Minimal server image from a distribution/version currently supported by T-Pot |
| Honeypot platform | T-Pot Community Edition |
| Deployment role | Standalone cloud honeypot |
| Administration | SSH on the port configured by the T-Pot installer; restrict by source IP |
| Web dashboard | HTTPS on TCP 64297; restrict by source IP or private access path |
| Data review | T-Pot dashboards, Kibana, and individual honeypot views |

## Important: check current requirements before creating the VM

T-Pot's requirements depend on its edition and deployment role. The upstream project currently documents these planning baselines:

| T-Pot role | RAM | Storage |
|---|---:|---:|
| Sensor | 8 GB | 128 GB SSD |
| Hive | 16 GB | 256 GB SSD |

A standalone deployment may have different resource needs depending on the selected edition and data volume. Attack traffic and retained logs can increase storage use. Do not select a small instance based only on normal application-server sizing.

T-Pot's supported operating-system list changes. The current upstream installer checks the distribution version before proceeding. At the time this guide was prepared, the installer source identified Ubuntu 26.04 as its supported Ubuntu release. **Re-check the official README and installer immediately before deployment** rather than assuming an older Ubuntu LTS image will work.

Sources:
- [Official T-Pot repository and system requirements](https://github.com/telekom-security/tpotce)
- [Official T-Pot installer](https://github.com/telekom-security/tpotce/blob/master/install.sh)
- [Official installation guidance](https://github.com/telekom-security/tpotce#installation)

## Safety principles

- Use a dedicated cloud VM. Do not install an internet-facing honeypot on your everyday workstation or home LAN.
- Treat the honeypot as potentially compromisable. Do not store personal files, credentials, SSH keys, production data, or cloud API tokens on it.
- Restrict SSH and the T-Pot management dashboard to a trusted administrator IP range. Do not expose management ports to the entire internet.
- Expose only the honeypot ports required by your selected T-Pot edition and research objective. The required port list differs by edition and may change.
- Keep cloud-provider firewall controls in place even if the installer changes the guest operating system firewall.
- Monitor outbound traffic and cloud bandwidth costs. Some honeypot workflows need outbound access to retrieve attacker-supplied files; that also creates risk.
- Do not interact with attacking systems beyond passive observation and authorized research.
- Follow the cloud provider's acceptable-use policy and applicable laws. Avoid collecting or publishing unnecessary personal data.
- Sanitize IP addresses, credentials, session logs, malware metadata, and screenshots before publishing findings.

## Repository layout

```text
docs/
└── 13-cloud-tpot-honeypot/
    ├── README.md
    ├── 01-architecture-and-safety.md
    ├── 02-linode-provisioning.md
    ├── 03-install-and-validate.md
    └── 04-dashboard-and-analysis.md
```

## Completion checklist

- [ ] Confirmed current T-Pot system requirements and supported OS version
- [ ] Created a dedicated cloud VM with sufficient RAM and SSD storage
- [ ] Configured a strong administrator account and SSH key
- [ ] Applied cloud firewall rules before exposing honeypot services
- [ ] Installed T-Pot using the upstream installer as a non-root user
- [ ] Confirmed the SSH port change and dashboard access restrictions
- [ ] Verified T-Pot containers and services are healthy
- [ ] Captured sanitized dashboard and event screenshots
- [ ] Reviewed honeypot activity and documented notable observations
- [ ] Checked storage, bandwidth, and cloud billing
- [ ] Removed temporary access rules and securely decommissioned the VM when finished

## Disclaimer

This is an educational defensive-research project. Honeypots intentionally attract hostile activity, and compromise cannot be ruled out. Use a disposable, isolated cloud instance and accept responsibility for its operation. Refer to the upstream T-Pot project for the authoritative and most current installation instructions.
