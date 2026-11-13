# 10 — Troubleshooting and limitations

## Dashboard is unreachable

- Confirm the Wazuh VM is powered on.
- Run `ip a` and verify the current address.
- Confirm the browser can reach that address from the analyst workstation.
- Confirm the Windows and server VMs are on a network that permits the required traffic.
- Check the VM firewall and hypervisor network configuration.

## Agent does not appear active

- Confirm the server IP entered during deployment is correct and stable.
- Confirm the Wazuh agent service is running on Windows.
- Review the agent log and Wazuh manager logs for connection or enrolment errors.
- Confirm that network controls permit agent-to-server communication.

## Sysmon events do not appear

- Confirm Sysmon is installed and running on the Windows endpoint.
- Confirm events exist in Event Viewer under `Microsoft-Windows-Sysmon/Operational`.
- Check the spelling and nesting of the `<localfile>` configuration entries.
- Restart the agent after configuration changes.
- Check agent logs for configuration errors.

The supplied tutorial does not explain how to install or configure Sysmon, so that part must be documented separately for the version you use.

## Custom rule does not fire

- Confirm the event reached the Wazuh manager.
- Confirm it is decoded into the expected Sysmon process-creation group.
- Confirm the event field name and image path match the rule.
- Check XML validity and rule ID uniqueness.
- Check manager logs after restart.
- Use the Wazuh ruleset testing tools appropriate to your installed version.

## FIM event does not appear

- Confirm the directory entry is inside the correct `<syscheck>` section.
- Confirm the monitored path exists and is accessible.
- Confirm the agent was restarted.
- Check agent logs and dashboard filters.
- Allow for version- and configuration-specific FIM behavior.

## Source limitations and cautions

The source lesson:
- Does not state the exact Wazuh OVA release.
- Does not specify VM sizing or virtual network mode.
- Does not show the complete Sysmon installation/configuration process.
- Uses example network values that are inconsistent with one another.
- Suggests enabling root SSH login; this repository advises against it.
- Describes VirusTotal and YARA capabilities but defers hands-on integration to later material.
- Describes a Mimikatz execution test; this repository recommends benign filename-rule validation instead.
