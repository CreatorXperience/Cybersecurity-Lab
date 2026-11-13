# 04 — Network and static IP

## Why a stable address matters

The source lesson recommends assigning a stable IP address to the Wazuh server. Agents need to know where to send their telemetry; an address change can interrupt communication until agent configuration is updated.

## 1. Identify current network settings

On the Wazuh VM:

```bash
ip a
```

Use this to identify the interface, current IPv4 address, and netmask/prefix.

Find the default route:

```bash
ip r
```

Record the actual interface, address, prefix, and gateway before changing anything.

## 2. Source tutorial's legacy examples

The lesson includes these commands:

```bash
sudo ifconfig eth0 192.168.0.125 netmask 255.255.255.0
sudo route add default gw 192.168.0.1 eth0
```

**Do not run these examples as-is.** They are illustrative values, use legacy networking commands, assume the interface is named `eth0`, and may not persist after reboot. The lesson also shows `192.168.1.1` as a gateway in an earlier example, so its sample addressing is inconsistent.

## 3. Configure using your appliance's network manager

The exact persistent method depends on the OS and network configuration shipped in the OVA. Inspect the active network manager and its configuration before editing. Use the appropriate supported method for that appliance version, then reboot or reconnect as appropriate and verify:

```bash
ip a
ip r
```

Confirm that:
- The intended static address is assigned.
- The default route is correct.
- The Windows VM can reach the Wazuh server.
- The dashboard remains reachable.
- The address matches the server address configured during agent enrolment.

## Record your final settings

Update `docs/02-lab-environment.md`. Do not publish a public IP or sensitive internal network details unless you intentionally want them public.
