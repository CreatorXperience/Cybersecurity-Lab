# 02 — Lab environment

Fill this page with the actual values from your environment. The source lesson does not prescribe VM sizing or a specific virtual network mode.

## Environment inventory

| Item | Value |
|---|---|
| Hypervisor | `TODO: VirtualBox / VMware / other` |
| Host OS | Windows OS |
| Wazuh OVA version | 14.14.6 |
| Wazuh server VM name | kalifate |
| Wazuh server OS | ubuntu |
| Windows VM version | windows 11 |
| Sysmon installed? | yes| 
| Network mode | Internal |
| Wazuh server IP | 10.0.0.111 |
| Windows endpoint IP | 10.0.0.0.120 |
| Default gateway | 10.0.0.1 (pfsense) |

## Suggested topology

Use a private virtual network for the Wazuh server and Windows endpoint. Ensure the Windows endpoint can reach the Wazuh server on the required Wazuh agent communication ports. The exact network mode and firewall configuration depend on your hypervisor and deployment.

## Addressing worksheet

| Setting | Actual value |
|---|---|
| Interface name on Wazuh VM | `TODO` |
| IPv4 address | 10.0.0.111 |
| Netmask/prefix | 255.255.255.0 |
| Default gateway | 10.0.0.1 |
| DNS server | 10.0.0.1 |

Do not paste the tutorial's example IP addresses without checking your own network. The source contains inconsistent example subnets.
