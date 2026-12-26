# Testing Results

Screenshots dated 24 to 26 December 2026.

## Completed checks

| # | Test | Method | Result | Status |
|---|---|---|---|---|
| 1 | Kali boot and login | Login screen, desktop | Desktop loaded | Pass |
| 2 | Kali system information | `uname -a` | 6.19.14+kali-amd64, x86_64 | Pass |
| 3 | Kali IP address | `ip a` | eth0 UP, 10.0.2.15/24 | Pass |
| 4 | Kali internet access | `ping 8.8.8.8` | Replies 1 to 19 with no gaps, about 49 to 66 ms | Pass |
| 5 | Windows IP address | `ipconfig` | 10.0.2.15, mask 255.255.255.0 | Pass |
| 6 | Windows internet access | Network status page | Connected to the Internet | Pass |
| 7 | Windows firewall | Defender Firewall | On for public network | Pass |
| 8 | Metasploit start-up | msfconsole, `version` | 6.4.135-dev | Pass |
| 9 | Metasploit modules | `show payloads` | Payload list displayed | Pass |
| 10 | Wazuh server API | Server APIs page | Online | Pass |

![Connectivity test](../Evidence/Connectivity-Test.png)

## Observations

- `msfconsole --version` fails inside msfconsole. Use `version` there.
- The Wazuh dashboard figures come from sample data.
- VirtualBox showed the Metasploitable VM as **Aborted** in the dashboard screenshot.

## Pending tests

| # | Test | Expected result | Actual result |
|---|---|---|---|
| 11 | Ping from Kali to Windows | Replies received | |
| 12 | Ping from Kali to Metasploitable | Replies received | |
| 13 | `nmap -sV <metasploitable-ip>` | Open services listed | |
| 14 | Wazuh agent on Windows | Agent shows Active | |
| 15 | Failed Windows logins | Alert appears in Wazuh | |

For tests 14 and 15, remove the sample data first, then use **Deploy new agent** in the Wazuh dashboard.
