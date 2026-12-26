# Home Cybersecurity Lab

A virtual lab built with Oracle VirtualBox to practise Linux, Windows administration, security tools and SOC Level 1 skills.

**Author:** Ganesh · **TryHackMe:** immortal09

![Network diagram](Screenshots/Network-Diagram.png)

*The diagram shows the lab design. See [Current status](#current-status) for what has been verified.*

## Lab components

| Machine | Role | Notes |
|---|---|---|
| Kali Linux | Security testing | Kernel 6.19.14+kali-amd64, 5590 MB RAM, 2 CPUs |
| Windows 10 | Client / endpoint | Version 10.0.19044, 4096 MB RAM |
| Metasploitable 2 | Intentionally vulnerable target | 4096 MB RAM |
| Wazuh 4.14.11 (OVA) | SIEM | Dashboard and server API working |

## Current status

| Item | Status |
|---|---|
| Four VMs created in VirtualBox | Done |
| Kali: boot, login, IP address, internet ping | Verified |
| Windows: boot, IP address, internet status, firewall | Verified |
| Metasploit Framework 6.4.135-dev on Kali | Starts and lists payloads |
| Wazuh server API | Online |
| Wazuh monitoring of lab machines | Not yet shown (dashboard uses sample data) |
| Communication between VMs | Not yet tested |
| Metasploitable 2 running and tested | Not yet shown |

## Skills practised

- Creating and configuring virtual machines
- Linux commands: `uname -a`, `ip a`, `ping`, `apt list --installed`
- Windows tools: `ipconfig`, Event Viewer, Defender Firewall, Services
- Exploring Metasploit and the Wazuh ruleset
- TryHackMe rooms on phishing analysis, SIEM log analysis, Splunk, network traffic and the Pyramid of Pain

## Documentation

- [Project Overview](Documentation/Project-Overview.md)
- [Network Configuration](Documentation/Network-Configuration.md)
- [Testing Results](Documentation/Testing-Results.md)

## Folder structure

```
Home-Cybersecurity-Lab/
├── README.md
├── Documentation/
│   ├── Project-Overview.md
│   ├── Network-Configuration.md
│   └── Testing-Results.md
├── Screenshots/
│   ├── Kali-Linux.png
│   ├── Windows.png
│   ├── Network-Diagram.png
│   ├── 01-VirtualBox/
│   ├── 02-Kali-Linux/
│   ├── 03-Windows/
│   ├── 04-Wazuh-SIEM/
│   ├── 05-Metasploit/
│   ├── 06-TryHackMe/
│   └── 07-Network-Diagram/
└── Evidence/
    └── Connectivity-Test.png
```

## Safety

Use this lab only against machines you own or are authorised to test. Metasploitable 2 is deliberately vulnerable, so never connect it with a Bridged adapter or expose it to the internet.
