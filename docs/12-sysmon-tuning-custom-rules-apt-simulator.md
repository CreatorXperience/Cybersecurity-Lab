# Wazuh Part 3: Sysmon Tuning, Custom Rules, and APT Simulator

## Summary

This module builds on Parts 1 and 2. It covers:

- Reviewing Sysmon telemetry and event IDs.
- Applying and tuning the community Sysmon Modular configuration.
- Using PSGumshoe to summarize observed Sysmon activity and identify noisy sources.
- Adding third-party Wazuh detection rules safely.
- Running Nextron Systems APT Simulator in an isolated Windows lab and investigating the resulting telemetry in Wazuh.

The goal is not simply to reduce event volume. Tuning must preserve useful security visibility while removing known benign noise.

## Lab safety and prerequisites

Before starting:

1. Use a disposable Windows VM on an isolated host-only or otherwise controlled virtual network.
2. Take a powered-off VM snapshot and confirm you can restore it.
3. Confirm the Wazuh agent is active and Sysmon events are arriving.
4. Record the Sysmon version, Windows version, Wazuh version, and current configuration.
5. Do not use production endpoints or systems containing real credentials.
6. Do not disable Microsoft Defender or other endpoint protections just to make the simulator run. If security software blocks a test, treat that as a useful control outcome; do not bypass the protection.

APT Simulator creates artifacts and simulates attacker-like activity. It is not a malware sample, but it can make system changes. Run only in the disposable lab and restore the snapshot after testing.

## 1. Review Sysmon

Sysmon is a Microsoft Sysinternals system service and driver that records detailed endpoint activity in the Windows Event Log. Its telemetry can include process creation, network connections, image loads, file operations, registry changes, and other behaviors.

The primary event channel is:

`Microsoft-Windows-Sysmon/Operational`

Confirm that the Wazuh agent is collecting this channel as described in Part 1. In Event Viewer, inspect **Applications and Services Logs → Microsoft → Windows → Sysmon → Operational**.

### Common Sysmon event IDs

| Event ID | Event | Investigation value |
|---:|---|---|
| 1 | Process creation | Image, command line, parent process, hashes, ProcessGuid |
| 2 | File creation time changed | Possible timestomping; also legitimate software behavior |
| 3 | Network connection | Process-linked outbound/inbound TCP or UDP connection; disabled unless configured |
| 4 | Sysmon service state changed | Service start/stop |
| 5 | Process terminated | Process end and duration context |
| 6 | Driver loaded | Driver path, hashes, signature details |
| 7 | Image loaded | DLL/module loads; can be very high volume |
| 8 | CreateRemoteThread | Possible process injection behavior |
| 9 | RawAccessRead | Raw disk access |
| 10 | ProcessAccess | Process handle access; useful for investigating LSASS access, but potentially noisy |
| 11 | FileCreate | File creation or overwrite |
| 12 | Registry object create/delete | Registry key/value creation or deletion |
| 13 | Registry value set | Registry value modification |
| 14 | Registry key/value rename | Registry rename |
| 15 | FileCreateStreamHash | Named stream creation, including Mark-of-the-Web context |
| 16 | ServiceConfigurationChange | Sysmon configuration changes |
| 17 | PipeEvent (Pipe Created) | Named pipe creation |
| 18 | PipeEvent (Pipe Connected) | Named pipe connection |
| 19 | WmiEvent (Filter) | WMI event filter registration |
| 20 | WmiEvent (Consumer) | WMI event consumer registration |
| 21 | WmiEvent (ConsumerToFilter) | WMI consumer binding |
| 22 | DNS query | Process-associated DNS query |
| 23 | FileDelete (archived) | File deletion; deleted file may be archived |
| 24 | ClipboardChange | Clipboard content changed |
| 25 | ProcessTampering | Process image tampering indicators |
| 26 | FileDeleteDetected | File deletion event without archiving the deleted file |
| 27 | FileBlockExecutable | Executable creation blocked by configured Sysmon behavior |
| 28 | FileBlockShredding | File shredding detected/blocked |
| 29 | FileExecutableDetected | New executable file detected |

Event availability and configuration options depend on the Sysmon version. Consult the Microsoft Sysmon documentation for the version deployed. Do not assume every event type is enabled by default.

## 2. Apply Sysmon Modular

[Sysmon Modular](https://github.com/olafhartong/sysmon-modular), maintained by Olaf Hartong and contributors, provides modular configuration content that can be assembled for a particular monitoring use case.

A modular configuration can help establish a baseline, but it is not automatically optimal for every endpoint. Review included rules, exclusions, and event coverage before deploying it.

### Update an existing Sysmon configuration

1. Download or generate the desired configuration from the official Sysmon Modular repository.
2. Review the XML and save a copy of the currently deployed configuration for rollback.
3. Place the new XML file in a controlled folder on the Windows VM.
4. Open an elevated PowerShell or Command Prompt.
5. Apply the configuration using the actual path to your file:

```powershell
sysmon64.exe -c C:\Lab\sysmonconfig-with-filedelete.xml
```

Use `sysmon.exe` instead if that is the executable installed on your system. The `-c` switch updates the configuration of an existing Sysmon installation.

For a first-time installation, use the official installation instructions and the `-i` switch with a reviewed configuration file. Do not reinstall an existing service unnecessarily.

Verify the update by checking Sysmon Event ID 16 (configuration change) and confirming that expected events continue to arrive.

## 3. Tune Sysmon to reduce noise responsibly

Sysmon tuning is an iterative process:

1. Collect a representative baseline from the endpoint under normal use.
2. Identify high-volume event IDs and recurring benign processes.
3. Inspect the full event context: image path, command line, parent image, user, signer, destination, and related events.
4. Confirm the activity is expected before adding an exclusion.
5. Make a narrow exclusion scoped to the relevant event type and field.
6. Apply the updated configuration and compare event volume and detection coverage.
7. Document the reason, owner, date, and rollback procedure for each exclusion.

### Example: noisy FileCreate activity

The source lesson describes repeated Event ID 11 events associated with `cleanmgr.exe`. Before excluding anything, verify the executable's path and signature and confirm that the activity is expected in your lab.

Do not exclude a process solely because its filename looks familiar. Attackers can use names that resemble legitimate Windows utilities. Prefer narrow conditions and preserve events that could reveal suspicious paths, command lines, or parent processes.

Save edited configurations under a new filename and retain the previous known-good file.

## 4. Use PSGumshoe to inspect Sysmon telemetry

[PSGumshoe](https://github.com/PSGumshoe/PSGumshoe) is a community PowerShell module with helpers for examining Sysmon events and generating candidate configuration filters.

Install it in an elevated PowerShell session if the module is appropriate for your lab and current PowerShell environment:

```powershell
Install-Module PSGumshoe -Scope CurrentUser
```

Review the module commands:

```powershell
Get-Command -Module PSGumshoe
```

Examples from the lesson:

```powershell
# Review process creation events
Get-SysmonProcessCreateEvent

# List unique process image values
Get-SysmonProcessCreateEvent | Select-Object -ExpandProperty Image -Unique

# Generate candidate Sysmon filter XML for review
Get-SysmonProcessCreateEvent |
  Select-Object Image -Unique |
  ConvertTo-SysmonRule |
  Out-File .\EventID1_Process_Create.txt
```

Other event-focused examples:

```powershell
Get-SysmonNetworkConnect |
  Select-Object Image -Unique |
  ConvertTo-SysmonRule |
  Out-File .\EventID3_Network_Connect.txt

Get-SysmonFileCreateEvent |
  Select-Object Image -Unique |
  ConvertTo-SysmonRule |
  Out-File .\EventID11_File_Create.txt

Get-SysmonRegistrySetValue |
  Select-Object Image -Unique |
  ConvertTo-SysmonRule |
  Out-File .\EventID13_Registry_Value.txt

Get-SysmonFileDeleteDetectedEvent |
  Select-Object Image -Unique |
  ConvertTo-SysmonRule |
  Out-File .\EventID26_File_Delete_Detected.txt
```

Cmdlet availability and output can vary by PSGumshoe release. Check `Get-Command -Module PSGumshoe` and the project's current documentation if a command is unavailable.

Treat generated XML as a starting point, not a ready-to-deploy allowlist. Review every condition before adding it to the production configuration.

## 5. Review Sysmon event volume in Wazuh

Use Wazuh Discover or the relevant dashboard to compare event volume before and after a configuration change.

For a meaningful comparison:

- Use equal time windows where possible.
- Compare the same endpoint and event types.
- Note any changes in endpoint activity during each window.
- Check that high-value events (for example, process creation, network connections, and relevant registry changes) remain visible.
- Record both the reduction in noise and any visibility trade-offs.

A lower event count is not automatically an improvement. A configuration that suppresses useful telemetry can make investigations harder.

## 6. Add third-party Wazuh rules

The source lesson references [SOCFortress Wazuh Rules](https://github.com/socfortress/Wazuh-Rules), a community collection intended to extend Wazuh's built-in detections.

Third-party rules can improve coverage, but they may overlap with built-in rules, depend on particular log fields, or be incompatible with your Wazuh version.

### Safer review and deployment workflow

1. Read the repository's README and installation instructions.
2. Inspect the rule files and any installation scripts before running them.
3. Check rule IDs for collisions with local rules and other imported content.
4. Confirm that referenced decoder names and event fields exist in your environment.
5. Back up `/var/ossec/etc/rules/` and relevant configuration files.
6. Import only the rules you understand and need.
7. Validate the XML and test representative events before relying on the rules.
8. Monitor manager logs for load errors and false positives.

Avoid blindly piping a remote shell script directly into Bash. Download it first, inspect it, and verify the source and revision:

```bash
curl -L \
  https://raw.githubusercontent.com/socfortress/Wazuh-Rules/main/wazuh_socfortress_rules.sh \
  -o ~/wazuh_socfortress_rules.sh

less ~/wazuh_socfortress_rules.sh
```

Only run an installation script after reviewing its actions and confirming it is appropriate for your Wazuh release. Prefer a pinned release or commit over an unpinned moving branch when the project provides one.

After installing rules, validate the manager configuration using the Wazuh-supported ruleset testing procedure for your installed version, then restart the manager during a suitable maintenance window:

```bash
sudo systemctl restart wazuh-manager
sudo systemctl status wazuh-manager --no-pager
```

Check manager logs for XML parsing errors, duplicate IDs, or rule-loading failures. A successful service restart alone does not prove that every custom rule works.

## 7. APT Simulator: controlled adversary emulation

[APT Simulator](https://github.com/NextronSystems/APTSimulator) by Nextron Systems is a Windows batch-based adversary-emulation tool. It creates artifacts that resemble selected attacker techniques so defenders can practice detection and investigation. It is not intended to be a real malware payload, but it can still alter the test system.

### Prepare the endpoint

- Use a disposable Windows VM with no production connectivity or real credentials.
- Take a snapshot and verify the restore point.
- Confirm Wazuh agent and Sysmon telemetry are healthy before testing.
- Record the current time and baseline alert volume.
- Keep Microsoft Defender and other security controls enabled. Do not disable protection as a routine prerequisite.
- Obtain APT Simulator only from the official Nextron Systems repository or its official release page. Review the release notes and archive contents before execution.

The original lesson references release archive `APTSimulator_pw_apt.zip` and an archive password. Release assets and packaging may change; follow the instructions published with the version you actually download rather than relying on an old password or asset URL.

### Execute a controlled test

1. Extract the archive inside the disposable Windows VM.
2. Inspect the included README and batch files.
3. Start an elevated Command Prompt only if the specific test requires it.
4. Launch the simulator according to the official release instructions.
5. Select a limited, understood simulation category. The original lesson demonstrates the **Collection** category.
6. Observe Defender notifications, Windows Event Viewer, Sysmon events, and Wazuh alerts.
7. Stop the test if unexpected behavior occurs, then restore the VM snapshot when finished.

Do not run every simulator category at once. Test one behavior group at a time so that you can attribute the resulting telemetry accurately.

## 8. Investigate the results in Wazuh

After the simulation, investigate both alerts and archived events. Not every simulated action will generate a high-severity alert. An absence of a level 12+ alert does not mean that no telemetry was collected or that the activity was harmless.

For each interesting event, record:

- Timestamp and endpoint/agent name.
- Sysmon Event ID and Wazuh rule ID.
- Process image, command line, parent process, and ProcessGuid where available.
- User/account context.
- File path, registry path, or network destination where relevant.
- Related events before and after the activity.
- Whether the event was expected simulator behavior, a security-control response, or an unexplained observation.
- What additional evidence would be needed to confirm or rule out malicious activity.

Correlate related events using timestamps, ProcessGuid, process IDs, image paths, and endpoint identity. Treat individual alerts as investigation leads rather than proof of compromise.

## 9. Troubleshooting

| Symptom | Checks |
|---|---|
| Sysmon events stop after tuning | Confirm Sysmon service state, configuration path, XML validity, and Event ID 16 |
| Event volume does not change | Confirm the new configuration was applied and compare equivalent time windows |
| PSGumshoe cmdlet is missing | Check module installation, PowerShell version, module import, and available commands |
| Wazuh manager fails after rule import | Review manager logs, XML syntax, duplicate IDs, decoder dependencies, and rule compatibility |
| Simulator activity is not visible | Check the Sysmon channel locally, Wazuh agent status, event-channel collection, time filters, and archive ingestion |
| Events appear but no high-level alert is raised | Review matching rules and fields; not every event has a corresponding high-severity detection |

## 10. Evidence checklist

- [ ] Baseline Sysmon configuration backed up
- [ ] Sysmon Modular configuration reviewed and applied
- [ ] Sysmon Event ID 16 confirms configuration change
- [ ] PSGumshoe commands and generated candidate filters reviewed
- [ ] Exclusions documented with justification and rollback
- [ ] Event volume compared before and after tuning
- [ ] SOCFortress rules reviewed before import
- [ ] Wazuh manager restarted and rule-loading errors checked
- [ ] Windows VM snapshot taken before APT Simulator
- [ ] One controlled APT Simulator category executed
- [ ] Relevant Sysmon events and Wazuh alerts investigated
- [ ] Findings and sanitized screenshots added to the repository
- [ ] Windows VM restored to its clean snapshot

## References

- [Microsoft Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Olaf Hartong — Sysmon Modular](https://github.com/olafhartong/sysmon-modular)
- [PSGumshoe](https://github.com/PSGumshoe/PSGumshoe)
- [SOCFortress Wazuh Rules](https://github.com/socfortress/Wazuh-Rules)
- [Nextron Systems — APT Simulator](https://github.com/NextronSystems/APTSimulator)
- [Wazuh documentation](https://documentation.wazuh.com/)

## Disclaimer

This is an educational defensive-security lab. Run simulations only on systems you own or are explicitly authorized to test. Detection results depend on endpoint configuration, Sysmon version, Wazuh rules, event collection, and the selected simulation. An alert is an investigative signal, not proof by itself that a system is compromised.
