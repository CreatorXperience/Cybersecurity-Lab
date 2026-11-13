# 02 — Lab environment

Fill this page with the actual values from your environment. The source lesson does not prescribe VM sizing or a specific virtual network mode.

## Environment inventory

| Item | Value |
|---|---|
| Hypervisor | `TODO: VirtualBox / VMware / other` |
| Host OS | `TODO` |
| Wazuh OVA version | `TODO: record downloaded appliance version` |
| Wazuh server VM name | `TODO` |
| Wazuh server OS | `TODO: identify from appliance` |
| Windows VM version | `TODO` |
| Windows VM name | `TODO` |
| Windows agent version | `TODO` |
| Sysmon installed? | `TODO: yes/no; version` |
| Network mode | `TODO: host-only / NAT / bridged / internal` |
| Wazuh server IP | `TODO` |
| Windows endpoint IP | `TODO` |
| Default gateway | `TODO` |

## Suggested topology

Use a private virtual network for the Wazuh server and Windows endpoint. Ensure the Windows endpoint can reach the Wazuh server on the required Wazuh agent communication ports. The exact network mode and firewall configuration depend on your hypervisor and deployment.

## Addressing worksheet

| Setting | Actual value |
|---|---|
| Interface name on Wazuh VM | `TODO` |
| IPv4 address | `TODO` |
| Netmask/prefix | `TODO` |
| Default gateway | `TODO` |
| DNS server | `TODO` |

Do not paste the tutorial's example IP addresses without checking your own network. The source contains inconsistent example subnets.
