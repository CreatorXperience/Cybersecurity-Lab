# 06 — Collect Windows and Sysmon events

The source lesson configures the Windows Wazuh agent to read the Windows System event channel, the active-response log, and the Sysmon Operational event channel.

## 1. Edit the agent configuration

On the Windows VM, open a text editor as Administrator and edit:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Add the following entries inside the existing `<ossec_config>` root element. Do not create a second root element or duplicate existing entries without checking the file.

```xml
<localfile>
  <location>System</location>
  <log_format>eventchannel</log_format>
</localfile>

<localfile>
  <location>active-response\active-responses.log</location>
  <log_format>syslog</log_format>
</localfile>

<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

A copy of this snippet is available in `configs/windows-ossec.conf-snippets.xml`.

## 2. Restart the Wazuh agent

Run PowerShell as Administrator:

```powershell
NET STOP WazuhSvc
NET START WazuhSvc
```

## 3. Confirm event collection

Generate ordinary, benign Windows activity and inspect the Wazuh dashboard for incoming events. Confirm that Sysmon is installed and writing to the `Microsoft-Windows-Sysmon/Operational` event channel; the source lesson assumes Sysmon events are available but does not include the Sysmon installation steps or configuration.

## 4. Server-side note

The source lesson next edits `/etc/ssh/sshd_config` to enable root SSH login from the Windows VM. That is not necessary as a general requirement for receiving agent events, and enabling root SSH login increases exposure. This documentation intentionally does not instruct you to enable it. Keep root SSH login disabled and administer the server using the sudo-capable `wazuh-user` account over a restricted lab network.
