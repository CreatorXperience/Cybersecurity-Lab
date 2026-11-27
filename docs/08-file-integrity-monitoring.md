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

Do not add this element at the top level of `ossec.conf`; it belongs within the existing Syscheck configuration. The source lesson describes:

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

### Optional: reproduce the source lesson's archive-download test

The source lesson downloads a Mimikatz ZIP archive to the monitored folder. If you are reproducing the file-change portion in an isolated lab, the corrected PowerShell syntax is:

```powershell
Invoke-WebRequest -Uri "https://github.com/ParrotSec/mimikatz/archive/refs/heads/master.zip" -OutFile "C:\Users\Public\Downloads\mimikatz.zip"
```

This tests detection of the **ZIP file being created**. FIM does not, by itself, prove that an executable inside the archive was executed. The process-creation rule in the previous section is a separate test. Prefer the harmless test-file procedure above for routine validation.
