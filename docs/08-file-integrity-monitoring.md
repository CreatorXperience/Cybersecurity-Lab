# 08 — File Integrity Monitoring (FIM)

## Objective

Monitor the Windows Downloads directory for file changes in real time.

The source lesson configures this directory:

```text
C:/Users/Public/Downloads
```

## 1. Add the directory to the Windows agent configuration

Edit the Windows agent configuration as Administrator:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Add the directory entry inside the appropriate `<syscheck>` section of the existing configuration:

```xml
<!-- Directory Monitoring -->
<directories check_all="yes" realtime="yes">C:/Users/Public/Downloads</directories>
```

The source lesson describes:
- `check_all="yes"` as checking file attributes and hashes.
- `realtime="yes"` as enabling real-time monitoring and alerting.

See `configs/fim-directory-snippet.xml`.

## 2. Restart the agent

Run PowerShell as Administrator:

```powershell
NET STOP WazuhSvc
NET START WazuhSvc
```

## 3. Test file changes safely

Use a harmless test file in the monitored directory. For example:

```powershell
Set-Content -Path "C:\Users\Public\Downloads\fim-lab-test.txt" -Value "FIM validation"
```

Then modify it:

```powershell
Add-Content -Path "C:\Users\Public\Downloads\fim-lab-test.txt" -Value "Modified during test"
```

Finally, delete it:

```powershell
Remove-Item -Path "C:\Users\Public\Downloads\fim-lab-test.txt"
```

These benign operations validate file creation, modification, and deletion monitoring without requiring malware.

## 4. Review alerts

In the Wazuh dashboard, filter for events associated with the Windows endpoint and the monitored file path. Confirm whether the expected create, modify, and delete events appear.

The original lesson downloads a Mimikatz archive into the monitored directory. A benign test file is sufficient to validate FIM behavior and is safer for a public portfolio lab.
