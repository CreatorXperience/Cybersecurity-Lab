# 07 — Custom process detection rule

## Objective

Create a custom Wazuh manager rule that matches a Sysmon process-creation event where the image path ends in `mimikatz.exe`.

The source lesson identifies Mimikatz as a well-known credential-access tool. Treat it as potentially harmful dual-use software and keep testing inside a disposable, isolated VM.

## 1. Edit local rules

On the Wazuh server, open:

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

Add the rule from `configs/local_rules.xml.example` within the XML document's appropriate structure. The source lesson provides this rule:

```xml
<group name="windows,sysmon,sysmon_process-anomalies,">
  <rule id="100000" level="15">
    <if_group>sysmon_event1</if_group>
    <field name="win.eventdata.image" type="pcre2">(?i)\\mimikatz\.exe$</field>
    <description>Sysmon - Mimikatz Executed</description>
  </rule>
</group>
```

Check that the rule ID is not already used by another local rule. Preserve valid XML structure and ensure the Sysmon decoder/group name matches the events produced by your installed versions.

## 2. Restart the manager

The source lesson uses:

```bash
sudo service wazuh-manager restart
```

Check service status and manager logs if the service does not restart cleanly.

## 3. Validate safely

This rule matches a **process-creation event**, not simply the presence or download of a file. For a safe first validation, use a harmless test executable in the disposable Windows VM and arrange for its process image name to be `mimikatz.exe`. Do not use a real credential-dumping utility just to test a filename condition.

The original lesson runs Mimikatz commands, including credential-access operations. This repository intentionally does not reproduce those operational steps. Never run credential-dumping commands on a host containing real credentials or data.

## 4. Expected result

If the Sysmon event is collected and decoded as expected, the Wazuh alert should include the description:

```text
Sysmon - Mimikatz Executed
```

The source rule sets alert level `15`. Confirm the actual alert fields and rule match in your own Wazuh dashboard; do not assume a rule is working solely because the manager restarted.

## Evidence

Capture:
- The custom rule in `local_rules.xml` (remove unrelated local data).
- The corresponding alert in the dashboard.
- The event timestamp and endpoint name (redact identifiers if required).
