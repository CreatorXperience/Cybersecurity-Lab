# 09 — Validation and investigation

## Validation matrix

| Test | Action | Expected observation | Result |
|---|---|---|---|
| Dashboard access | Browse to `https://<server-ip>` | Wazuh login page loads | `TODO` |
| Agent enrolment | Start Windows agent | Endpoint appears active | `TODO` |
| System log collection | Generate benign Windows activity | System channel events arrive | `TODO` |
| Sysmon collection | Generate a benign process event | Sysmon event is visible in Wazuh | `TODO` |
| Custom process rule | In the disposable VM, run a harmless test executable whose process image is named `mimikatz.exe` | Custom rule description appears for the process-creation event | `TODO` |
| FIM create | Create a test file in Downloads | File-added event appears | `TODO` |
| FIM modify | Change the test file | File-modified event appears | `TODO` |
| FIM delete | Delete the test file | File-deleted event appears | `TODO` |

**Important distinction:** downloading or extracting an archive named `mimikatz.zip` is a file-system change. It does not generate the Sysmon process-creation event required by the custom execution rule. Validate FIM and process execution detection as two separate controls.

## Alert investigation workflow

For each relevant alert:

1. Record the timestamp and endpoint.
2. Identify the rule ID, rule description, and severity/level.
3. Inspect the event fields, including the process image path or file path where available.
4. Correlate with nearby endpoint events.
5. Decide whether the activity was expected lab activity or requires further investigation.
6. Record the evidence and conclusion.
7. Do not label an event as a confirmed compromise based on one alert alone.

## Investigation report

Use `findings/investigation-report-template.md` for each notable alert.

## Lessons learned — fill in after completing the lab

- What was the most useful telemetry source?
- What did the custom rule detect?
- What did FIM detect?
- Which events were expected test activity?
- What false positives or gaps did you observe?
- What would you improve in a production deployment?
