# 3. Install and Validate T-Pot

## Before you install

Confirm all of the following:

- The VM uses a distribution and release supported by the current T-Pot installer.
- The VM meets the requirements for the selected T-Pot role/edition.
- The server has a working, non-proxied outbound internet connection for installation and updates.
- You are logged in as the dedicated non-root user.
- The cloud firewall is active and management access is restricted.
- You have reviewed port conflicts and the T-Pot installation notes.

T-Pot changes host configuration. The upstream installer notes that, depending on the distribution, it can change the SSH port to TCP 64295, adjust DNS stub-listener behavior, install Docker and dependencies, and change firewall behavior. Review the current upstream instructions and installer output before proceeding.

Official references:
- [T-Pot README](https://github.com/telekom-security/tpotce)
- [T-Pot installer](https://github.com/telekom-security/tpotce/blob/master/install.sh)

## Step 1: Confirm your current user

```bash
whoami
id
```

Do not run the T-Pot installer as `root`. Use the non-root account created in the provisioning guide.

## Step 2: Run the official installer

The upstream project documents this installation command:

```bash
env bash -c "$(curl -sL https://github.com/telekom-security/tpotce/raw/master/install.sh)"
```

This downloads and executes a remote installer. Before running it on a real cloud VM, inspect the current script and repository, confirm the source URL, and understand the host changes it makes. For a more reviewable workflow, clone the official repository and inspect the installer before executing it:

```bash
git clone https://github.com/telekom-security/tpotce
cd tpotce
less install.sh
./install.sh
```

Run the installer using the method recommended by the current upstream documentation. Do not run both methods one after another.

Follow the interactive prompts. Select the deployment edition that matches your intended role and available resources. The installer options and supported distributions can change between releases.

## Step 3: Review installer output

Read the installer's messages carefully. In particular:

- Confirm the selected T-Pot edition.
- Note the SSH port change.
- Review reported port conflicts.
- Review any firewall-related changes.
- Check for failed package downloads or dependency installation.
- Do not proceed if the installer reports an unsupported OS release or unresolved errors.

Take a private copy of the install log if needed, then redact public IPs, hostnames, usernames, and other sensitive details before sharing it.

## Step 4: Reboot

When the installer requests a reboot, follow its instructions:

```bash
sudo reboot
```

Wait for the VM to restart. Reconnect using the SSH port reported by the installer. The common default documented by T-Pot is TCP 64295:

```bash
ssh -p 64295 tpotadmin@YOUR_SERVER_PUBLIC_IP
```

Replace the username and IP address with your actual values. If your installer reports a different port, use the value shown by your installation.

If SSH is unavailable, use the cloud provider's console access to inspect the VM and firewall. Do not solve a connectivity problem by opening SSH to the entire internet.

## Step 5: Check the T-Pot service

After reconnecting, inspect the T-Pot service and containers using the commands documented for your installed release. Common checks include:

```bash
sudo systemctl status tpot
docker ps
```

If the service name or Docker command differs in your release, follow the current T-Pot maintenance documentation. Investigate containers that repeatedly restart or exit.

## Step 6: Confirm dashboard access

The T-Pot web interface commonly uses HTTPS on TCP 64297:

```text
https://YOUR_SERVER_PUBLIC_IP:64297
```

Use the address and port shown by your installation. Restrict TCP 64297 to your trusted administrator IP in the cloud firewall. Do not publish dashboard credentials or leave the management interface exposed to everyone.

Use the credentials configured during installation. Do not assume a default password unless the current installation documentation explicitly states one.

## Step 7: Validate honeypot exposure

From a trusted external test host, verify only the services you intentionally exposed. Confirm that:

- The management interface is not reachable from an untrusted source.
- SSH is reachable only from the administrator allowlist.
- Selected honeypot ports are reachable as intended.
- Unselected services are not unintentionally exposed.
- The VM can still reach the update and operational services required by T-Pot.

Do not run aggressive scans against third-party systems. Test only your own cloud instance.

## Step 8: Monitor resource use

Check resource consumption after deployment:

```bash
free -h
df -h
uptime
docker stats --no-stream
```

Monitor:

- RAM and CPU usage.
- Free disk space and log growth.
- Container health.
- Network ingress and egress.
- Cloud bandwidth and billing.
- Unexpected outbound connections.

Attack volume can change quickly. Configure provider billing alerts and define a shutdown/decommissioning plan.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Installer rejects the OS | Verify the exact distribution/version against the current installer source |
| Package downloads fail | Check DNS, outbound internet access, provider network policy, and system time |
| Installer reports port conflicts | Identify the process using the port; do not blindly kill services |
| SSH fails after reboot | Confirm the installer-reported SSH port and cloud firewall allowlist; use provider console if needed |
| Dashboard does not load | Check T-Pot service/container health, TCP 64297 firewall rule, and the installed release's dashboard URL |
| Containers repeatedly restart | Inspect container logs and disk/RAM pressure; compare with the upstream issue tracker |
| Disk fills quickly | Review retained logs and artifacts, storage capacity, and the configured retention policy |

## Installation completion checklist

- [ ] Installer completed without unresolved errors
- [ ] VM rebooted successfully
- [ ] SSH reachable on the configured port from trusted source only
- [ ] T-Pot service is active
- [ ] Expected containers are running
- [ ] Dashboard reachable from trusted source only
- [ ] Selected honeypot ports tested
- [ ] Unintended management exposure ruled out
- [ ] CPU, RAM, disk, network, and billing monitored

Continue to [Dashboard and analysis](04-dashboard-and-analysis.md).
