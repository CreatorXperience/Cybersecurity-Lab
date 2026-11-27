# 03 — Deploy the Wazuh OVA

## 1. Download the appliance

The lesson specifies Wazuh OVA version **4.14.6**:

- [Download Wazuh 4.14.6 OVA](https://packages.wazuh.com/4.x/vm/wazuh-4.14.6.ova)

If you use a different release, record its version and check the matching Wazuh documentation. Do not assume every UI label or configuration detail is identical across releases.

## 2. Import the OVA

1. Open your hypervisor.
2. Choose the option to import an appliance.
3. Select the downloaded `.ova` file.
4. Review the virtual machine settings.
5. Complete the import.

The source lesson is targeted at VirtualBox but notes that another OVA-compatible hypervisor can be used.

## 3. VirtualBox display setting

For VirtualBox, the source lesson recommends the `VMSVGA` graphics controller to avoid the VM window freezing:

1. Select the imported Wazuh VM.
2. Open **Settings → Display**.
3. Set **Graphics Controller** to `VMSVGA`.
4. Save the setting.

## 4. Boot and log in

Start the virtual machine. The supplied lesson lists these appliance login credentials:

| Field | Value |
|---|---|
| Username | `wazuh-user` |
| Password | `wazuh` |

These are default lab credentials from the source. Change them where supported and never expose the appliance to an untrusted network with defaults unchanged.

The source says direct root SSH login is disabled and that `wazuh-user` has sudo privileges. To obtain an administrative shell locally or over an appropriately restricted SSH session:

```bash
sudo -i
```

## 5. Find the server IP

Run:

```bash
ip a
```

Identify the active interface and its IPv4 address. Record it in `docs/02-lab-environment.md`.

## 6. Open the dashboard

From a browser that can reach the Wazuh VM, visit:

```text
https://<wazuh_server_ip>
```

The source lesson lists:

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `admin` |

Expect a browser certificate warning if the appliance uses a self-signed certificate. Confirm that you are connecting to your own lab appliance. Change default credentials before exposing the service beyond the isolated lab network.

## Evidence to capture

- OVA imported in the hypervisor
- VM booted successfully
- `ip a` output (redact anything you do not want public)
- Wazuh dashboard login page and overview (hide usernames or sensitive details)
