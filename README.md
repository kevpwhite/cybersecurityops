# 🛠️ Client Malware Triage & Incident Response Field Guide

**Purpose:**  
A unified, portable workflow for identifying, collecting, and analyzing potential malware, spyware, or zero-click compromises across Windows 11, ChromeOS, iOS, and routers.  
Use during on-site triage or remote response to ensure consistent evidence collection and documentation.

---

## 🚨 One-Page Quick Checklist
- [ ] Disconnect suspect device from all networks (Wi-Fi & LAN)
- [ ] Photograph screens, timestamps, usernames, visible messages
- [ ] Record user statements and any observed behavior
- [ ] Capture network traffic (Wireshark) or router logs
- [ ] Export Windows Event Logs and Autoruns snapshot
- [ ] Run PowerShell triage collector (see below)
- [ ] If nation-grade spyware or legal implications → stop, preserve, and escalate to DFIR

---

## 🧳 Field Kit Packing List
- Clean Windows 11 laptop (known-good)
- Multiple USB drives:  
  - **Tool drive** (Sysinternals, Wireshark, Malwarebytes, Defender Offline)  
  - **Evidence drive** (write-protected if possible)
- External SSD (for disk images)
- USB-C / Ethernet adapters
- Portable charger or battery pack
- Notebook or phone for photos
- Optional: hardware write-blocker

---

## 🕒 Initial Triage (First 10 Minutes)
1. **Isolate** – disable Wi-Fi & NICs; avoid rebooting if you’ll preserve memory.  
2. **Document** – photo evidence, timestamps, users, symptoms.  
3. **Capture logs / traffic** – Event Logs, Wireshark pcap, router logs.  
4. **Preserve evidence** – hash files; use read-only media.  
5. **Decide:** remediate vs preserve for forensics.

---

## 🪟 Windows 11 Triage Steps

### Tools
| Tool | Purpose | Download |
|------|----------|-----------|
| **Sysinternals Suite** | Autoruns, Process Explorer, TCPView, ProcMon, PsExec | [learn.microsoft.com/sysinternals](https://learn.microsoft.com/en-us/sysinternals/) |
| **Wireshark** | Network capture & analysis | [wireshark.org](https://www.wireshark.org/) |
| **Malwarebytes / ESET Online Scanner** | On-demand malware scans | [malwarebytes.com](https://www.malwarebytes.com/) / [eset.com/us/home/online-scanner](https://www.eset.com/us/home/online-scanner/) |
| **Microsoft Defender Offline** | Rootkit & offline scanning | Built into WinRE |

### Commands
```powershell
# Networking
netstat -ano > C:\Temp\netstat.txt
ipconfig /all > C:\Temp\ipconfig_all.txt
arp -a > C:\Temp\arp.txt

# Processes & services
tasklist /svc > C:\Temp\tasklist_svc.txt
Get-Service | Where {$_.Status -eq "Running"} | Out-File C:\Temp\running_services.txt

# Installed software
wmic product get name,version > C:\Temp\installed_programs.txt

# Event logs
wevtutil epl System C:\Temp\System.evtx
wevtutil epl Application C:\Temp\Application.evtx
wevtutil epl Security C:\Temp\Security.evtx
