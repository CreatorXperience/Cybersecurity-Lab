# Screenshot evidence

Add sanitized screenshots to these folders:

- `architecture/` — hypervisor topology or your own architecture diagram.
- `installation/` — OVA import and VM boot.
- `wazuh-dashboard/` — dashboard overview.
- `agent-monitoring/` — Windows agent connected/active.
- `malware-alerts/` — custom rule alert and FIM events.

Use descriptive filenames, for example:

```text
01-wazuh-ova-import.png
02-wazuh-dashboard.png
03-windows-agent-active.png
04-sysmon-event-ingestion.png
05-custom-process-alert.png
06-fim-file-created.png
07-fim-file-modified.png
08-fim-file-deleted.png
```

Before committing, blur or remove passwords, tokens, public IPs, personal usernames, hostnames, endpoint IDs, and unrelated sensitive information. Do not commit malware binaries or credential material.
