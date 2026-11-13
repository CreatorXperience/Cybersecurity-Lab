# 05 — Enrol the Windows agent

## 1. Generate the agent deployment command

In the Wazuh dashboard:

1. Open the agent deployment/enrolment workflow.
2. Select **Windows** as the endpoint operating system.
3. Enter the Wazuh server IP address.
4. Select **Default** for the existing agent group, as shown in the source lesson.
5. Copy the generated PowerShell installation command.

The precise UI labels can differ between Wazuh versions.

## 2. Install on the Windows VM

On the Windows endpoint, open PowerShell with the permissions required by the generated installer command. Paste and execute the command copied from your own Wazuh dashboard.

Do not copy an enrolment command from another environment; it may contain a different server address or registration details.

## 3. Start the agent service

The source lesson starts the service with:

```powershell
NET START WazuhSvc
```

If the service is already running, use the Windows Services console or the appropriate service-control command to inspect its state.

## 4. Verify in the dashboard

Return to the Wazuh dashboard and confirm that the Windows endpoint appears in the agent list. Record:
- Agent name/ID (use a redacted value in public screenshots if needed)
- Agent status
- Last keep-alive/connection state, if shown
- Agent version

## Evidence

Capture a screenshot showing the agent as connected/active. Avoid exposing registration secrets or unrelated endpoint information.
