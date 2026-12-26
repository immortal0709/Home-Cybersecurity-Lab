# Project Overview

## Objective

Build a safe, isolated place on one computer to learn network architecture, practise security tools, monitor threats and prepare for a SOC Level 1 role.

## Host and virtualization

- Host: Windows laptop running Oracle VirtualBox
- Processor (as reported inside the Windows VM): AMD Ryzen 7 170 with Radeon Graphics

## Virtual machines

| VM name in VirtualBox | RAM | Video memory | Graphics | Firmware |
|---|---|---|---|---|
| kali linx | 5590 MB | 128 MB | VMSVGA | BIOS |
| windows 10 | 4096 MB | 128 MB | VBoxSVGA | UEFI |
| metasploitabal | 4096 MB | 16 MB | VMSVGA | BIOS |
| Wazuh v4.14.11 OVA | not captured | 16 MB | VBoxVGA | not captured |

Kali also has a 50.07 GB virtual disk and 2 processors.

![VirtualBox dashboard](../Screenshots/01-VirtualBox/01-VirtualBox-Dashboard.png)

Configuration screenshots: [Kali](../Screenshots/01-VirtualBox/02-Kali-VM-Configuration.png) · [Windows](../Screenshots/01-VirtualBox/03-Windows-VM-Configuration.png) · [Metasploitable](../Screenshots/01-VirtualBox/04-Metasploit-VM-Configuration.png) · [Wazuh](../Screenshots/01-VirtualBox/05-Wazuh-VM-Configuration.png)

## Kali Linux

![Kali desktop](../Screenshots/Kali-Linux.png)

- Desktop shortcuts for Burp Suite, Hydra, Metasploit Framework and Nmap
- The visible part of the installed package list includes aircrack-ng, amass, apache2 and arp-scan
- Screenshots: [login](../Screenshots/02-Kali-Linux/01-KaliLinux-Login.png), [terminal](../Screenshots/02-Kali-Linux/03-Kali-Terminal.png), [system information](../Screenshots/02-Kali-Linux/04-Kali-System-Information.png), [installed packages](../Screenshots/02-Kali-Linux/07-Kali-Installed-Tools.png)

## Windows 10

![Windows desktop](../Screenshots/Windows.png)

- [System information](../Screenshots/03-Windows/02-Windows-System-Information.png): 64-bit, 3.98 GB usable RAM
- [Event Viewer](../Screenshots/03-Windows/05-Windows-Event-Viewer.png): opened at the overview page
- [Defender Firewall](../Screenshots/03-Windows/06-Windows-Defender.png): on for the active public network
- [Services](../Screenshots/03-Windows/07-Windows-Services-Manager.png): service states and startup types

## Metasploit Framework (on Kali)

This is the attack framework installed on Kali. It is different from the Metasploitable 2 target VM.

- Version 6.4.135-dev
- Start-up banner: 2,654 exploits, 1,338 auxiliary, 2,141 payloads, 433 post modules
- Screenshots: [console](../Screenshots/05-Metasploit/01-Metasploit-Console.png), [version](../Screenshots/05-Metasploit/02-Metasploit-Version.png), [`info` help](../Screenshots/05-Metasploit/03-Metasploit-System-Information.png), [payload list](../Screenshots/05-Metasploit/04-Metasploit-Payloads.png)

## Wazuh SIEM

- [Server API](../Screenshots/04-Wazuh-SIEM/02-Wazuh-Server-Status.png): manager `wazuh-server`, port 55000, Online, v4.14.11
- [Threat Hunting dashboard](../Screenshots/04-Wazuh-SIEM/01-Wazuh-Dashboard.png): explored using **Wazuh sample data**. Its totals and agent names are demonstration data, not events from this lab.
- [Ruleset](../Screenshots/04-Wazuh-SIEM/03-Security-Alerts.png): studied rule 23504 (level 7, vulnerability detector, Medium or Untriaged severity)

## TryHackMe learning

| Evidence | What it shows |
|---|---|
| [Dashboard](../Screenshots/06-TryHackMe/01-TryHackMe-Dashboard.png) | SOC Level 2 path started (1%), 116 streak |
| [Learning page](../Screenshots/06-TryHackMe/02-Tryhackme-Path.png) | TryHackMe roadmap page |
| [Roadmap](../Screenshots/06-TryHackMe/03-Pre-101-Security-Progress.png) | Pre Security and Cyber Security 101 paths completed |
| [SOC Level 1](../Screenshots/06-TryHackMe/04-SOC-Level-1-Path.png) | Modules visible as completed, including Junior Security Analyst Intro and SOC L1 Alert Triage |
| [Pyramid of Pain](../Screenshots/06-TryHackMe/05-Pyramid-of-Pain.png) | Room 100% |
| [Phishing Analysis Fundamentals](../Screenshots/06-TryHackMe/06-Phishing-Analysis.png) | Room 100% |
| [Log Analysis with SIEM](../Screenshots/06-TryHackMe/08-SIEM-Investigation.png) | Room 100% |
| [Network Traffic Basics](../Screenshots/06-TryHackMe/09-Network-Traffic-Analysis.png) | Room 100% |
| [Investigating with Splunk](../Screenshots/06-TryHackMe/10-Incident-Investigation.png) | Room 100% |
| [Yearly activity](../Screenshots/06-TryHackMe/11-Yearly-activity.png) | 3,137 events in the last year |

TryHackMe rooms run on TryHackMe's platform, not inside this home lab.

## Next steps

1. Put the VMs on a shared lab network.
2. Scan Metasploitable 2 from Kali with Nmap.
3. Install a Wazuh agent on Windows and collect real alerts.
4. Write one incident report for an alert you generate yourself.
