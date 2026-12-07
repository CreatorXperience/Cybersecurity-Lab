# 2. Provision a Linode Cloud Server

This walkthrough provisions a dedicated virtual machine for T-Pot using Linode, now part of Akamai Cloud. Provider menus, instance plans, regions, prices, and promotional offers change; use the current provider console and pricing pages.

**Cloud compatibility note:** The upstream T-Pot project documents Telekom Open Telekom Cloud as a tested cloud deployment and describes AWS as limited; other providers are community-reported and may need adjustments. Linode/Akamai Cloud is used here as the learning example, not as an officially validated T-Pot platform. Treat this deployment as an experiment, validate every service and port, and be prepared to troubleshoot cloud networking differences.

- [Linode / Akamai Cloud](https://www.linode.com/)
- [Akamai Cloud documentation](https://techdocs.akamai.com/cloud-computing/docs)

> Do not assume that an old free-trial or promotional offer is still available. Check eligibility, billing requirements, bandwidth allowances, and current prices before creating resources.

## Step 1: Create or access your cloud account

1. Open the Linode/Akamai Cloud website.
2. Create an account or sign in.
3. Complete any required identity, payment, and account verification steps.
4. Enable multi-factor authentication on the cloud account.
5. Review the provider's acceptable-use policy and billing controls.

## Step 2: Create a new compute instance

1. Open the cloud console.
2. Navigate to the compute/instances area.
3. Choose the option to create a new Linode instance.
4. Give the instance a descriptive label, for example `tpot-cloud-honeypot`.
5. Select a region based on latency, data-residency requirements, and your research scope.

## Step 3: Choose a supported operating system

Select a minimal server image from a Linux distribution and release currently supported by the T-Pot installer.

**Important:** Do not rely on an old screenshot or an older Ubuntu LTS recommendation. T-Pot checks supported distribution versions during installation. At the time this guide was prepared, the upstream installer source listed Ubuntu 26.04. Check the current [T-Pot README](https://github.com/telekom-security/tpotce) and [installer source](https://github.com/telekom-security/tpotce/blob/master/install.sh) before selecting an image.

Choose a minimal/server installation without a graphical desktop. Avoid pre-installing services that may conflict with honeypot ports.

## Step 4: Select an instance size

The current upstream T-Pot requirements provide these planning baselines:

| Deployment role | RAM | SSD storage |
|---|---:|---:|
| Sensor | 8 GB | 128 GB |
| Hive | 16 GB | 256 GB |

A standalone deployment's exact needs depend on the selected edition, enabled honeypots, and attack volume. If the provider does not offer a plan meeting the required memory and storage, do not force the deployment onto an undersized VM.

Also consider:

- vCPU count and sustained CPU performance.
- Included transfer/bandwidth and overage pricing.
- Snapshot and backup charges.
- Persistent storage and disk expansion options.
- Whether the provider permits the intended honeypot traffic under its acceptable-use policy.

## Step 5: Configure initial access

1. Prefer SSH public-key authentication over password-only access.
2. Use a strong unique password for the initial account if the provider requires one.
3. Do not reuse a personal SSH private key on the honeypot.
4. Record the instance's public IP address.
5. Enable multi-factor authentication on the cloud account.
6. Avoid adding personal files, source-code secrets, API keys, or production credentials to the VM.

## Step 6: Create a cloud firewall before exposing the VM

Create or attach a cloud firewall/network policy before opening the honeypot to the internet.

Use a default-deny inbound posture. Add only the rules needed for:

- SSH administration, restricted to your trusted public IP address.
- T-Pot dashboard access, restricted to your trusted public IP address.
- Any required sensor-management traffic, restricted to the relevant peer.
- The specific honeypot ports you intend to expose, based on the current T-Pot edition and upstream port table.

T-Pot commonly changes SSH to TCP 64295 and serves its web management interface on TCP 64297. Configure management access accordingly after installation. Do not leave these management ports open to all IPv4/IPv6 sources.

**Do not copy a generic “allow all ports” rule.** Some T-Pot deployments use a broad range of honeypot ports, but the correct exposure strategy depends on the edition and research objective. Start with a deliberately selected set and expand only after reviewing the architecture and risks.

See [T-Pot required ports](https://github.com/telekom-security/tpotce#required-ports).

## Step 7: Connect to the server

From macOS or Linux, use a terminal:

```bash
ssh root@YOUR_SERVER_PUBLIC_IP
```

Replace `YOUR_SERVER_PUBLIC_IP` with the address shown in your cloud console. If the provider provisions a non-root account, use that account instead.

On first connection, verify the host fingerprint using the provider's console or trusted instance information. Do not blindly accept an unexpected changed host key.

## Step 8: Update the operating system

For an Ubuntu server, review and apply available updates:

```bash
apt update
apt upgrade
```

Reboot if the package manager or kernel update requires it, then reconnect. Commands can differ for other supported distributions.

## Step 9: Create a dedicated non-root user

The T-Pot installer must be run as a non-root user. Create a dedicated account and grant sudo access:

```bash
adduser tpotadmin
usermod -aG sudo tpotadmin
```

Replace `tpotadmin` if you prefer a different username. Use a strong unique password and configure that user's SSH public key.

Switch to the account:

```bash
su - tpotadmin
```

Confirm that the account can run sudo commands before continuing:

```bash
sudo -v
```

## Step 10: Record the deployment details

Keep a private deployment record. Do not commit secrets or sensitive identifiers to GitHub.

| Field | Your value |
|---|---|
| Cloud provider | Linode / Akamai Cloud |
| Region | To be recorded |
| Instance label | To be recorded |
| Public IP | Store privately; redact in public screenshots |
| Linux distribution/version | To be recorded |
| vCPU / RAM / storage | To be recorded |
| T-Pot edition | To be recorded |
| Administrator source IP | Store privately |
| Creation date | To be recorded |

## Provisioning checklist

- [ ] Cloud account protected with MFA
- [ ] Current T-Pot OS support checked
- [ ] Instance meets resource requirements
- [ ] Minimal server image selected
- [ ] SSH key configured
- [ ] Cloud firewall attached
- [ ] SSH and dashboard restricted to trusted IPs
- [ ] No personal or production secrets stored on the VM
- [ ] Dedicated non-root sudo user created
- [ ] Billing and bandwidth alerts reviewed

Continue to [Install and validate T-Pot](03-install-and-validate.md).
