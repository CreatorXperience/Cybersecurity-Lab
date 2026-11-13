# 01 — Lab overview and scope

## Summary

This lab introduces Wazuh deployment and basic endpoint threat monitoring. The workflow uses a pre-built Wazuh OVA and a Windows virtual machine running the Wazuh agent.

## Learning objectives

By the end of the lab, you should be able to:

1. Import and start the Wazuh virtual appliance.
2. Locate the Wazuh server IP and access the dashboard.
3. Explain why a stable server IP matters to enrolled agents.
4. Enrol a Windows endpoint.
5. Configure collection of Windows System and Sysmon event channels.
6. Explain how a custom rule can match a Sysmon process-creation event.
7. Configure FIM to monitor a directory in real time.
8. Review and document generated alerts.

## Components

| Component | Purpose |
|---|---|
| Wazuh OVA | Central Wazuh server appliance |
| Windows VM | Endpoint under monitoring |
| Wazuh agent | Sends endpoint telemetry to the server |
| Sysmon event channel | Provides Windows process and system telemetry |
| Wazuh manager rules | Evaluate events and generate alerts |
| Wazuh dashboard | Analyst interface for reviewing agents and alerts |

## Scope and exclusions

The supplied lesson covers OVA deployment, dashboard access, a Windows agent, Sysmon log collection, one custom process rule, and FIM on the Downloads folder. It mentions Rootcheck, VirusTotal, and YARA as Wazuh malware-detection capabilities, but the hands-on configuration of those integrations is not part of Part 1.

Windows Defender log integration and VirusTotal integration are identified as future work in the source lesson.

## Safety boundary

Use a disposable Windows VM with no real credentials or sensitive data. Keep the environment isolated. Mimikatz is a credential-access utility; do not use its credential-dumping functions outside a specifically authorized, disposable lab. For a filename-rule test, a benign file with the same filename is safer and tests the rule's matching logic without performing credential access.
