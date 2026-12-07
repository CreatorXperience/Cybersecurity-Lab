# 5. Analyzing Honeypot Data

This chapter follows the deployment walkthrough. It focuses on interpreting telemetry collected by T-Pot's individual honeypots, reviewing malware artifacts, exploring Cowrie sessions, and extracting useful observations from logs.

> **Evidence note:** The examples in this guide describe analysis workflows. The observations about SMB activity, geographic origin, VirusTotal results, and sample counts in the original lesson are illustrative observations from that lesson—not results from this repository's own cloud deployment. Add your own screenshots, hashes, timestamps, and findings only after collecting them.

## 1. Understand which honeypot produced the event

T-Pot combines several honeypot services. Each produces different evidence, so begin by identifying the sensor before interpreting an event.

| Honeypot | What to look for |
|---|---|
| Dionaea | Exploit attempts against emulated network services and captured binaries |
| Cowrie | SSH/Telnet authentication attempts, commands, interactive sessions, and transferred files |
| Conpot | Interaction with emulated industrial control system (ICS/SCADA) services |
| Elasticpot | Requests targeting an Elasticsearch-like service |
| Heralding | Authentication attempts and submitted credentials across supported protocols |
| Mailoney | SMTP-related probing and abuse |
| Suricata | Network intrusion detection alerts and protocol metadata |
| Cisco ASA honeypot (if included in the selected T-Pot edition) | Attempts to interact with an emulated Cisco ASA command-line interface |

The exact honeypot set depends on the T-Pot edition and release. Confirm what is running in your own deployment rather than assuming every component is enabled. The correct product name is **Suricata**.

## 2. Dionaea: inspect malware and exploit activity

Dionaea is a low-interaction honeypot that emulates network services to attract and record exploitation attempts. Depending on the configuration, it can capture binaries and record information about the service, source, time, and attempted exploit.

### Services and protocols

The original lesson describes Dionaea emulating services such as:

- SMB (Server Message Block)
- HTTP/HTTPS
- FTP and TFTP
- MySQL and Microsoft SQL Server
- SIP (Session Initiation Protocol)
- MQTT (Message Queuing Telemetry Transport)
- RDP (Remote Desktop Protocol)

The active protocol set depends on the installed Dionaea/T-Pot version and configuration.

### Review the dashboard

Open the Dionaea dashboard or its relevant Kibana view and examine:

1. Which destination services and ports receive the most activity.
2. Which source IPs appear most frequently.
3. Whether events cluster in time or appear as repeated scans.
4. Whether the honeypot recorded an exploit attempt or an actual captured file.
5. Whether multiple events share a file hash, session, or other correlation field.

The original lesson observed substantial SMB-targeted activity in its own dashboard. It also compared source IP addresses with VirusTotal. Treat geolocation and reputation lookups as context only: IP geolocation is approximate, and an IP reputation result does not prove who operated the system or that every event from it is malicious.

### Retrieve Dionaea binaries

The original walkthrough identifies this T-Pot data directory:

```text
/tpotce/data/dionaea/binaries
```

On your deployment, first confirm the path and permissions. T-Pot releases and installation layouts may change:

```bash
sudo find / -type d -path '*/data/dionaea/binaries' 2>/dev/null
```

Connect to the T-Pot host using the SSH port reported by your installer (commonly TCP 64295):

```bash
ssh -p 64295 YOUR_TPOT_USER@YOUR_SERVER_PUBLIC_IP
```

List the captured files without executing them:

```bash
sudo find /tpotce/data/dionaea/binaries -maxdepth 1 -type f -printf '%f\t%s bytes\n'
```

If the directory is not present, locate it using the `find` command above and verify that the Dionaea component is enabled.

### Triage samples safely

For each captured file, record basic metadata and cryptographic hashes:

```bash
file -- SAMPLE_PATH
sha256sum -- SAMPLE_PATH
stat -- SAMPLE_PATH
```

Do not run the file. A filename or extension is not a reliable indicator of file type.

You can search a sample's hash in VirusTotal or another threat-intelligence service. Prefer hash lookups first. Uploading a sample may disclose it to the service provider and potentially to its partners or other customers; do not upload confidential or sensitive artifacts without authorization.

The original lesson reports finding two unique samples in its observation window and says that its VirusTotal lookups identified both as malicious, including one associated with WannaCry. That is an example from the lesson, not a claim about this deployment. A family label from a multi-engine scanner is a lead for further analysis, not a complete malware verdict.

### Transfer samples to an analysis machine

Use an isolated malware-analysis VM with snapshots and no access to personal or production data. Prefer encrypted SSH transfer (SCP/SFTP) over an untrusted network.

From the analysis machine, copy a sample over SSH:

```bash
scp -P 64295 YOUR_TPOT_USER@YOUR_SERVER_PUBLIC_IP:/path/to/sample ./quarantine/
```

Replace the remote path with the actual file path. If file permissions require it, copy the sample to a restricted staging directory on the server first; do not change the permissions of the honeypot's data directories broadly.

SSH already encrypts SCP/SFTP transport. If you also want an encrypted archive at rest, use a modern archive tool with authenticated encryption (for example, 7-Zip AES-256) and a strong, separately communicated password. Do not rely on legacy ZipCrypto as a secure malware-storage format.

After transfer:

- Keep the sample in a quarantine directory.
- Calculate and compare its SHA-256 hash.
- Preserve the original filename, timestamp, source path, and related event identifiers.
- Never execute the sample on the T-Pot host or your everyday workstation.
- Perform static/dynamic analysis only in a purpose-built, isolated environment.

## 3. Cowrie: analyze SSH and Telnet sessions

Cowrie emulates SSH and Telnet services. It records authentication attempts, commands entered into the simulated shell, session activity, and files transferred to the honeypot.

### Review the dashboard

The Cowrie dashboard can provide a high-level view of:

- Connection and login activity.
- Source addresses and event times.
- Usernames and passwords submitted.
- Commands entered during interactive sessions.
- Files uploaded or downloaded, where supported.

A command recorded by Cowrie was entered into the emulated environment. Do not assume it executed on a real host. Likewise, a successful login in a honeypot is a successful interaction with the decoy, not proof that an external system was compromised.

### Explore Cowrie events in Kibana

Use the Discover view to filter for Cowrie events. Inspect the available fields in your version, especially:

- `eventid`
- `src_ip`
- `username`
- `password`
- `input`
- `timestamp`
- Session identifiers

Field names and index patterns can vary with the T-Pot release and data pipeline. Inspect a real event before writing a query or visualization.

### Parse Cowrie JSON logs from the command line

The original lesson demonstrates using `jq` to inspect Cowrie logs, extract commands, and count unique commands and login attempts. Its embedded screenshots/command snippets were not present in the supplied text, so the following are reproducible examples using the documented Cowrie JSON event fields.

Install `jq` if it is not already available:

```bash
sudo apt-get update
sudo apt-get install -y jq
```

Locate the Cowrie JSON log. In a standalone Cowrie installation, the documented default is `var/log/cowrie/cowrie.json`; T-Pot may store or mount it elsewhere:

```bash
sudo find /tpotce/data/cowrie -type f \\( -name '*.json' -o -name '*.json.*' \\) 2>/dev/null
```

Set `LOG` to the actual log file found on your system:

```bash
LOG="/path/to/cowrie.json"

tail -n 20 "$LOG" | jq .
```

Extract command input events:

```bash
jq -r 'select(.input != null) | .input' "$LOG"
```

Show the first 20 command inputs:

```bash
jq -r 'select(.input != null) | .input' "$LOG" | head -n 20
```

Count repeated command inputs:

```bash
jq -r 'select(.input != null) | .input' "$LOG" | sort | uniq -c | sort -nr
```

Count distinct command inputs:

```bash
jq -r 'select(.input != null) | .input' "$LOG" | sort -u | wc -l
```

Inspect authentication event types and usernames without printing passwords:

```bash
jq -r '
  select(.eventid == "cowrie.login.failed" or .eventid == "cowrie.login.success")
  | [.eventid, (.username // "unknown"), (.src_ip // "unknown")]
  | @tsv
' "$LOG" | head -n 20
```

Count attempted usernames:

```bash
jq -r '
  select(.eventid == "cowrie.login.failed" or .eventid == "cowrie.login.success")
  | .username // empty
' "$LOG" | sort | uniq -c | sort -nr
```

Count distinct attempted usernames:

```bash
jq -r '
  select(.eventid == "cowrie.login.failed" or .eventid == "cowrie.login.success")
  | .username // empty
' "$LOG" | sort -u | wc -l
```

Authentication events can include submitted passwords. Passwords captured by a honeypot are sensitive data: do not print them into shared terminals, screenshots, public reports, or Git commits. If you need password-pattern statistics, aggregate them locally without disclosing the raw values.

### Cowrie downloaded files

The original lesson identifies this path for Cowrie downloads:

```text
/tpotce/data/cowrie/downloads
```

Confirm the directory exists on your installed version:

```bash
sudo find /tpotce/data/cowrie -type d -name downloads 2>/dev/null
```

If files are present, treat them as untrusted malware artifacts and use the Dionaea sample-handling process above. If the directory is empty, that only means no files were retained there during the observation period; it does not mean no attack attempts occurred.

Cowrie's upstream documentation describes JSON and diagnostic logs under its state directory, session recordings, and transferred files under its downloads directory. T-Pot may mount these locations differently, so verify paths on the deployed host.

## 4. Heralding: understand credential-focused activity

Heralding is designed to record authentication attempts across supported protocols. The original lesson describes examples including SSH, Telnet, FTP, HTTP/HTTPS authentication, SMTP, POP3, IMAP, and VNC.

In the Heralding dashboard, review:

- Number and timing of login attempts.
- Protocol targeted.
- Submitted usernames.
- Source IP metadata.
- Repeated or patterned authentication activity.

Credential submissions are sensitive. Do not publish raw passwords, even if they were submitted by an unknown remote client. Summarize frequency and patterns instead.

## 5. Cisco ASA honeypot: inspect firewall-device targeting

Some T-Pot editions may include a Cisco ASA emulation component. The supplied lesson describes an emulated command-line interface that records commands, sessions, and attempted credentials.

If this component is enabled in your installation, use its dashboard to investigate:

- Connection and authentication attempts.
- Commands entered into the emulated CLI.
- Repeated command sequences.
- Source and time patterns.
- Attempts to inspect or alter simulated configuration.

Do not infer that a real Cisco firewall was accessed. The observed interaction occurred with the honeypot's emulation. Confirm component availability against your installed T-Pot edition.

## 6. Turn observations into useful findings

An attack map or top-IP chart is a useful starting point, but IP blocking alone is a weak long-term response. IP addresses can change, be shared, or belong to compromised infrastructure. Use honeypot data to understand behaviors and develop detections.

A useful investigation should distinguish:

| Evidence | What it can support | What it cannot prove alone |
|---|---|---|
| Repeated connections to SMB | SMB is being scanned or targeted | Successful exploitation |
| Cowrie command transcript | Commands were entered into the simulated shell | Commands ran on a real server |
| Login attempts | Credentials were submitted to the decoy | Credentials are valid elsewhere |
| VirusTotal hash result | The hash has a reputation/detection history | Complete behavior or attribution |
| Source-IP geolocation | Approximate network registration/geolocation context | Attacker's physical location or identity |
| Captured binary | A file was transferred or dropped into the honeypot | That it executed successfully |

### Suggested investigation workflow

1. Choose a time window with enough collected events to be meaningful.
2. Identify the honeypot component, service, and destination port.
3. Review source metadata, timestamps, and repeated event patterns.
4. Inspect session transcripts or event details.
5. Hash and classify captured files without executing them.
6. Correlate evidence across dashboards and log sources.
7. Separate direct observations from hypotheses and attribution.
8. Document defensive implications, limitations, and confidence.
9. Sanitize the report before committing it to GitHub.

A honeypot that has only been online for a few hours may not have enough activity for useful trend analysis. Record the observation period and avoid treating a short quiet period as evidence that a service is not targeted.

## 7. Investigation notes template

Use this template for each notable activity cluster:

```markdown
# Honeypot Investigation: [Short title]

## Summary
[What was observed, in two or three sentences.]

## Environment
- T-Pot version and edition:
- Cloud provider/region:
- Honeypot component:
- Observation window (UTC):
- Exposed service and port:

## Evidence
- Event IDs / session IDs:
- Timestamps:
- Source metadata (sanitized):
- Commands or request patterns:
- File names and SHA-256 hashes (if any):
- Relevant dashboard or log references:

## Analysis
### Direct observations
[Facts directly supported by the collected telemetry.]

### Interpretation
[Likely behavior and confidence level.]

### Limitations
[Short observation window, missing logs, emulation limits, geolocation uncertainty, etc.]

## Defensive relevance
[Detection ideas, hardening implications, or threat-hunting queries.]

## Data handling
[Where evidence is stored, who can access it, and what was redacted.]
```

## 8. What to add to the portfolio

After conducting your own deployment and analysis, add sanitized evidence such as:

- Dionaea dashboard showing service/port distribution.
- File metadata and SHA-256 hashes for captured samples (never commit binaries).
- Cowrie command-frequency table.
- Cowrie authentication-event summary with credentials redacted.
- Heralding protocol and attempt summary.
- Cisco ASA honeypot activity, if that component is enabled.
- A short investigation report with clear limitations.

Do not fabricate dashboard screenshots or present the original lesson's findings as your own. Keep raw logs, passwords, malware samples, and unredacted IP information out of the public repository.

## References

- [T-Pot Community Edition](https://github.com/telekom-security/tpotce)
- [Cowrie documentation: installation and logging](https://docs.cowrie.org/en/stable/INSTALL.html)
- [Cowrie documentation: log files and downloads](https://docs.cowrie.org/en/latest/README.html)
- [VirusTotal documentation](https://docs.virustotal.com/)
- [Suricata documentation](https://docs.suricata.io/)

