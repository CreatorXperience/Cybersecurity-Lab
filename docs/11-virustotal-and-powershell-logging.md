# 11 — VirusTotal integration and PowerShell logging

## Objectives

This module extends the Part 1 lab with two capabilities:

1. Enrich selected File Integrity Monitoring (FIM) alerts with VirusTotal hash reputation.
2. Collect Windows PowerShell event-channel logs and retain Wazuh archives for investigation and threat hunting.

The key distinction is **alerting versus event retention**: Wazuh rules generate alerts for events that match detection logic, while archive collection can retain events that do not trigger an alert. Retaining more telemetry improves investigation options but increases storage and indexing requirements.

## Prerequisites

- Complete the Wazuh server, Windows agent, and FIM setup from Parts 1.
- Confirm the Windows agent is active and the monitored Downloads directory exists.
- Create a VirusTotal account if you intend to use its API. Review the current VirusTotal API terms and rate limits for your account before enabling automated lookups.
- Use a disposable Windows VM and test files only. Do not upload confidential, proprietary, personal, or otherwise sensitive files to a third-party scanning service.

## 1. VirusTotal API key

In your VirusTotal account, open your profile and locate the API key section. Copy the key into a secure secret store or a protected local note.

**Never commit the API key to this repository, paste it into screenshots, or place it in a public issue.** The configuration below uses a placeholder. Replace it only in the Wazuh manager's local configuration.

VirusTotal's free API limits and permitted use can change. The source lesson cites a free allowance of four lookups per minute and 500 per day; treat those figures as source-era guidance, not a guaranteed current quota. Check your account's current limits.

## 2. Configure the Wazuh VirusTotal integration

On the Wazuh manager, back up the configuration before editing:

```bash
sudo cp -a /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak
sudo nano /var/ossec/etc/ossec.conf
```

Add the integration block inside the existing `<ossec_config>` root element:

```xml
<integration>
  <name>virustotal</name>
  <api_key>YOUR_VIRUSTOTAL_API_KEY</api_key>
  <group>syscheck</group>
  <alert_format>json</alert_format>
</integration>
```

Replace `YOUR_VIRUSTOTAL_API_KEY` locally. Do not put a real key in the example file or commit your edited server configuration.

This integration is associated with `syscheck` alerts. It uses file hashes reported by FIM to query VirusTotal; it is not equivalent to uploading every file's contents. Configure FIM to monitor only the directory or directories needed for this exercise to limit alert volume and API usage.

Restart the manager:

```bash
sudo systemctl restart wazuh-manager
sudo systemctl status wazuh-manager --no-pager
```

If the service fails, inspect manager logs and confirm the XML structure and integration configuration are valid for your installed Wazuh version.

## 3. Test the integration with the EICAR test file

EICAR is a standardized antivirus test string intended to test antivirus response without using live malware. It is not a real malware sample. Antivirus products may block or quarantine the download, which is expected behavior.

Only perform this test in the disposable Windows VM. If Microsoft Defender or another endpoint product blocks the test file, do not disable protection on a real machine to force the download.

Run PowerShell as Administrator:

```powershell
Invoke-WebRequest -Uri "https://secure.eicar.org/eicar.com" -OutFile "C:\Users\Public\Downloads\eicar.com"
```

Review the Wazuh dashboard for the related FIM alert and VirusTotal enrichment. The exact detection count and verdict can change over time and may differ by API response, file hash, and account access. Do not hard-code the source lesson's reported count of 58 engines as an expected result.

**Privacy warning:** VirusTotal is an external service. Hash lookups disclose the hash to the service, and submitting files can disclose their contents. Do not submit sensitive or internal files without authorization.

## 4. Enable Wazuh archives for broader event retention

By default, the Wazuh alert index is not a complete record of every event received. For threat hunting and retrospective investigations, the source lesson enables archive logging.

First, back up the manager configuration:

```bash
sudo cp -a /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.before-archives
sudo nano /var/ossec/etc/ossec.conf
```

Within the existing `<global>` section, set both options to `yes`:

```xml
<logall>yes</logall>
<logall_json>yes</logall_json>
```

Do not add duplicate `<global>` sections. Confirm the exact structure in your installed configuration before editing.

Restart the manager:

```bash
sudo systemctl restart wazuh-manager
sudo systemctl status wazuh-manager --no-pager
```

Enabling archive logging can substantially increase disk usage. Monitor free space, define a retention policy, and avoid enabling it on a small production manager without capacity planning.

## 5. Enable archive ingestion in Filebeat

The source lesson uses Filebeat to forward Wazuh archives to the indexer. On deployments that use this Filebeat configuration, back up the file:

```bash
sudo cp -a /etc/filebeat/filebeat.yml /etc/filebeat/filebeat.yml.bak
sudo nano /etc/filebeat/filebeat.yml
```

Find the Wazuh archives module and enable it. The relevant settings are typically structured like this:

```yaml
filebeat.modules:
  - module: wazuh
    alerts:
      enabled: true
    archives:
      enabled: true
```

**Important:** Do not replace your entire `filebeat.modules` configuration with this abbreviated example. Preserve other modules and settings already present. Verify the actual module structure for the Wazuh OVA release you installed.

Restart Filebeat and check its status:

```bash
sudo systemctl restart filebeat
sudo systemctl status filebeat --no-pager
```

If your Wazuh release uses a different forwarding architecture or configuration path, follow the matching version's Wazuh documentation rather than assuming this legacy Filebeat workflow applies unchanged.

## 6. Create an archive data view / index pattern

The original lesson uses the older Wazuh dashboard navigation:

1. Open the dashboard menu.
2. Navigate to **Dashboard Management → Index Patterns** (the menu label may differ by version).
3. Create an index pattern / data view matching:

   ```text
   wazuh-archives-*
   ```

4. If prompted for a time field, select `timestamp`.
5. Open **Discover** and select the archive data view.
6. Set a time range that includes the events you generated.

Newer Wazuh dashboard releases may use **Data views** or a different navigation layout. If no archive index appears, verify that archive logging is enabled, Filebeat is forwarding archives, and archive indices are being created before troubleshooting the UI.

## 7. Configure Windows PowerShell event collection

Windows exposes two useful event channels:

- **Windows PowerShell** — general PowerShell engine events, including startup and operational messages.
- **Microsoft-Windows-PowerShell/Operational** — detailed operational events. When the relevant policy is enabled, this channel can include script-block and module logging events.

On the Windows endpoint, edit the Wazuh agent configuration as Administrator:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Add the following entries inside the existing `<ossec_config>` root:

```xml
<localfile>
  <location>Windows PowerShell</location>
  <log_format>eventchannel</log_format>
</localfile>

<localfile>
  <location>Microsoft-Windows-PowerShell/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Do not create a second root element or duplicate existing channel entries. A reusable snippet is provided in `../configs/powershell-eventchannels.xml`.

Restart the Windows agent from an elevated PowerShell session:

```powershell
NET STOP WazuhSvc
NET START WazuhSvc
```

## 8. Enable PowerShell auditing policies (optional, recommended for this lab)

Collecting the Operational channel does not automatically guarantee that all script content is logged. Configure the relevant PowerShell logging policies through Local Group Policy or an authorized domain policy:

- **Turn on PowerShell Script Block Logging**
- **Turn on Module Logging** and specify the modules to audit

Transcription logging can also be enabled when there is a clear operational need, but it records session input and output and may capture secrets or sensitive data. Apply access controls and retention limits before enabling transcription.

For Script Block Logging, Windows commonly records events under the PowerShell Operational channel (including event ID 4104). Validate the actual events in Event Viewer rather than assuming policy application succeeded.

## 9. Validate PowerShell event collection

Run a harmless command in PowerShell:

```powershell
Write-Output "Wazuh PowerShell logging validation"
Get-Date
```

On Windows, open Event Viewer and inspect:

```text
Applications and Services Logs
  Microsoft
    Windows
      PowerShell
      PowerShell
        Operational
```

Confirm the expected events exist locally, then search the Wazuh archive data view for the endpoint and test time. Search for a distinctive benign string such as:

```text
Wazuh PowerShell logging validation
```

Do not use a live malware download as a logging test. The source lesson's Palo Alto WildFire test-file URL is not necessary to validate PowerShell event forwarding; benign commands provide a safer and more reproducible test.

## 10. Troubleshooting archive ingestion

On the Wazuh manager, check whether JSON archive records are being written:

```bash
sudo tail -n 50 /var/ossec/logs/archives/archives.json
```

To search for a known benign test string:

```bash
sudo grep -i "Wazuh PowerShell logging validation" /var/ossec/logs/archives/archives.json
```

Also check:

```bash
sudo systemctl status wazuh-manager --no-pager
sudo systemctl status filebeat --no-pager
sudo journalctl -u wazuh-manager -n 100 --no-pager
sudo journalctl -u filebeat -n 100 --no-pager
```

On the Windows endpoint, verify the event exists in Event Viewer and check the Wazuh agent log for collection or configuration errors.

## 11. Validation checklist

- [ ] VirusTotal API key stored securely and not committed
- [ ] Wazuh VirusTotal integration configured on the manager
- [ ] Manager restarted successfully
- [ ] FIM test event generated in the monitored directory
- [ ] VirusTotal enrichment reviewed (where available)
- [ ] Archive logging enabled in the Wazuh manager configuration
- [ ] Archive forwarding enabled in the applicable Filebeat configuration
- [ ] Archive index/data view created and events visible
- [ ] Windows PowerShell event channels configured in the agent
- [ ] Wazuh agent restarted successfully
- [ ] Harmless PowerShell test event visible locally and in Wazuh
- [ ] Disk usage and retention implications reviewed

## Key takeaways

- VirusTotal integration enriches selected FIM events with hash-reputation context; it does not prove that a file is malicious or benign.
- Archive logging provides broader event retention beyond alert-only workflows and is useful for investigations and threat hunting.
- PowerShell event-channel collection provides endpoint visibility, while Script Block Logging and Module Logging policies determine which additional details Windows records.
- More telemetry means more storage, indexing, privacy, and retention responsibilities.

## Source and version notes

This guide reorganizes the supplied **“Intro to Wazuh Part 2: VirusTotal Integration and PowerShell Logging”** lesson. Its UI paths and Filebeat archive workflow reflect the source material and may differ across Wazuh versions. Verify all settings against the exact Wazuh release deployed in your lab.

This is an educational lab guide, not a production hardening baseline.
