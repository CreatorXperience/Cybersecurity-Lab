# Cybersecurity Detection & Threat Research Lab

A practical collection of defensive security labs, detection engineering exercises, honeypot deployments, and threat-investigation notes. The repository documents how to build controlled environments, generate or observe security telemetry, investigate activity, and turn findings into repeatable technical documentation.

> **Project status:** This repository contains documentation, configuration examples, and investigation templates for multiple lab tracks. A guide describes a workflow; it does not imply that the environment has been deployed or that example observations came from a live system. Add your own sanitized screenshots, configuration details, and findings as each lab is completed.

## What this repository covers

| Lab track | Focus | Main technologies |
|---|---|---|
| [Endpoint detection and monitoring](docs/01-overview-and-scope.md) | Collect Windows telemetry, write and validate detections, monitor file changes, and investigate alerts | Wazuh, Windows, Sysmon |
| [Sysmon tuning and adversary emulation](docs/12-sysmon-tuning-custom-rules-apt-simulator.md) | Tune endpoint telemetry, review detection rules, and investigate controlled adversary-simulation activity | Sysmon Modular, Wazuh, APT Simulator |
| [Cloud honeypot and threat observation](docs/13-cloud-tpot-honeypot/README.md) | Deploy T-Pot in a dedicated cloud environment and analyze exposed-service activity, sessions, and artifacts | T-Pot, Dionaea, Cowrie, Heralding, Suricata, Kibana |
| Investigation and reporting | Record evidence, document limitations, and communicate findings clearly | Markdown templates, logs, hashes, dashboards |

The Wazuh and T-Pot tracks are separate lab environments. They are not presented as an integrated deployment.

## Learning objectives

- Build and document isolated security lab environments.
- Collect and interpret endpoint and network security telemetry.
- Understand how SIEM rules and endpoint detections work.
- Tune logging to improve visibility while managing event noise.
- Observe attacker behavior through controlled adversary emulation and honeypots.
- Safely triage suspicious files and interpret session and authentication events.
- Distinguish observed evidence from assumptions and indicators that need further validation.
- Produce reproducible investigation notes and portfolio-ready technical reports.

## Repository map

```text
.
├── README.md
├── docs/
│   ├── 01-overview-and-scope.md
│   ├── 02-lab-environment.md
│   ├── 03-deploy-wazuh-ova.md
│   ├── 04-network-and-static-ip.md
│   ├── 05-enrol-windows-agent.md
│   ├── 06-collect-sysmon-events.md
│   ├── 07-custom-mimikatz-detection.md
│   ├── 08-file-integrity-monitoring.md
│   ├── 09-validation-and-investigation.md
│   ├── 10-troubleshooting-and-limitations.md
│   ├── 12-sysmon-tuning-custom-rules-apt-simulator.md
│   └── 13-cloud-tpot-honeypot/
│       ├── README.md
│       ├── 01-architecture-and-safety.md
│       ├── 02-linode-provisioning.md
│       ├── 03-install-and-validate.md
│       ├── 04-dashboard-and-analysis.md
│       └── 05-analyzing-honeypot-data.md
├── configs/
├── findings/
└── screenshots/
```

## Getting started

Choose a lab track based on what you want to practice.

### 1. Endpoint detection and monitoring

Start with the [endpoint lab overview](docs/01-overview-and-scope.md), then work through the Wazuh deployment and Windows endpoint guides.

The track covers:
- Deploying the Wazuh virtual appliance.
- Enrolling a Windows endpoint.
- Collecting Windows and Sysmon event-channel telemetry.
- Building a custom process-detection rule.
- Configuring File Integrity Monitoring.
- Validating alerts and documenting investigations.

Continue with [Sysmon tuning, custom rules, and APT Simulator](docs/12-sysmon-tuning-custom-rules-apt-simulator.md) for the next stage.

### 2. Cloud honeypot and threat observation

Start with the [T-Pot project overview](docs/13-cloud-tpot-honeypot/README.md).

The track covers:
- Planning a dedicated cloud honeypot and its network boundaries.
- Provisioning a cloud VM using Linode/Akamai Cloud as the example provider.
- Installing and validating T-Pot.
- Reviewing dashboards and honeypot telemetry.
- Analyzing Dionaea artifacts, Cowrie sessions, Heralding events, and other available honeypot data.

T-Pot is intended for a dedicated, disposable cloud host. Check the upstream project's current operating-system and resource requirements before provisioning.

## Safety and responsible use

- Only test systems and networks you own or are explicitly authorized to assess.
- Keep endpoint experiments isolated and use disposable VM snapshots.
- Deploy internet-facing honeypots on dedicated cloud infrastructure, not on a personal workstation or trusted home network.
- Restrict administrative access and management dashboards to trusted source addresses.
- Treat honeypot hosts and captured files as untrusted. Do not execute collected malware on your everyday machine.
- Do not use real credentials or sensitive personal data in lab environments.
- Avoid publishing API keys, passwords, private infrastructure details, endpoint identifiers, raw credentials, or sensitive session data.
- Sanitize logs, screenshots, IP addresses, and artifacts before sharing them.
- Follow the acceptable-use policies of cloud providers and the laws applicable to your environment.

## Evidence and documentation

For each lab, aim to record:
- Environment details, versions, and network boundaries.
- The exact configuration or detection change being tested.
- The event or behavior that was observed.
- Relevant timestamps, event IDs, hashes, and sanitized screenshots.
- What the evidence supports—and what it does not prove.
- Limitations, false positives, and possible next investigative steps.

Use the templates and examples in the relevant lab folders. Do not present example output from a lesson as evidence from your own deployment.

## Disclaimer

This is an educational cybersecurity lab repository, not a production security blueprint. Tools, commands, supported platforms, and default configurations change over time. Verify current upstream documentation before deploying, and treat all detections and indicators as leads for investigation rather than proof of compromise.
