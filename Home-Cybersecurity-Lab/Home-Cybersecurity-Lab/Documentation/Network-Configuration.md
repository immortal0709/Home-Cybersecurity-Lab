# Network Configuration

## Current configuration

| Machine | Adapter mode | IPv4 | Gateway |
|---|---|---|---|
| Kali Linux | NAT (Intel PRO/1000 MT Desktop) | 10.0.2.15/24 | not captured |
| Windows 10 | NAT (inferred from addressing) | 10.0.2.15/24 | 10.0.2.2 |
| Metasploitable 2 | not captured | not captured | not captured |
| Wazuh | not captured | not captured | not captured |

Kali interface `eth0`: MAC `08:00:27:9f:c0:2a`, broadcast `10.0.2.255`, address assigned dynamically.

Evidence: [Kali `ip a`](../Screenshots/02-Kali-Linux/05-Kali-IP-Configuration.png) · [Windows `ipconfig`](../Screenshots/03-Windows/03-Windows-IP-Configuration.png) · [Windows network status](../Screenshots/03-Windows/04-Windows-Network-Settings.png)

## What this means

Kali and Windows both have 10.0.2.15. In VirtualBox NAT mode each VM sits behind its own private NAT, so they reach the internet but **cannot reach each other**. Attack and monitoring exercises between VMs need a shared network.

## Recommended configuration (not yet applied)

| Machine | Adapter 1 | Adapter 2 | Example lab IP |
|---|---|---|---|
| Kali | NAT | Host-only | 192.168.56.10 |
| Windows 10 | NAT | Host-only | 192.168.56.20 |
| Wazuh | NAT | Host-only | 192.168.56.30 |
| Metasploitable 2 | Host-only | none | 192.168.56.40 |

Steps:

1. In VirtualBox, open the Network Manager and create a Host-only network (usually 192.168.56.0/24).
2. Power off each VM and set its adapters as in the table.
3. Start the VMs and check the addresses with `ip a`, `ipconfig` or `ifconfig` (Metasploitable). DHCP may assign different addresses from the examples.
4. Ping between the VMs. Windows Firewall blocks incoming ping by default; allow the ICMPv4 echo rule if needed.

pfSense is not part of the current lab. It can be added later as a firewall and router between lab networks.

## Resource note

The VirtualBox memory slider tops out at 16384 MB, which suggests a host with about 16 GB. Kali, Windows and Metasploitable alone are set to 13,782 MB, so lower these values before running several VMs together. Metasploitable 2 runs comfortably with 512 MB to 1 GB.

The Wazuh settings window shows **Invalid settings detected**. Hover over that message to see the cause and fix it.
