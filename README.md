# 🛠️ Client Malware Triage & Incident Response Field Guide

**Purpose:**  
Complete workflow for identifying, collecting, and analyzing potential malware, spyware, or zero-click exploits across **Windows 11**, **ChromeOS**, **iOS**, **Android**, and **network hardware**.  
Use this to standardize triage, documentation, and evidence handling during on-site or remote incidents.

---

## 🚨 One-Page Quick Checklist
- [ ] Disconnect device from all networks (Wi-Fi / LAN / cellular)
- [ ] Photograph screens, timestamps, and visible symptoms
- [ ] Record user statements and observed behavior
- [ ] Capture router logs or Wireshark pcaps
- [ ] Export Windows Event Logs and Autoruns snapshot
- [ ] Run PowerShell triage collector (below)
- [ ] If nation-grade spyware or legal case → **stop**, preserve, and escalate to DFIR

---

## 🧳 Field Kit Packing List
- Clean Windows 11 laptop (known-good)
- USB drives  
  - **Tool drive:** Sysinternals + Wireshark + Malwarebytes + Defender Offline  
  - **Evidence drive:** write-protected if possible
- External SSD (for disk images)
- USB-C / Ethernet adapters
- Portable charger / battery pack
- Notebook or phone camera
- Optional hardware write-blocker

---

## 🕒 Initial Triage (First 10 Minutes)
1. **Isolate** — disable NICs / Wi-Fi; avoid rebooting if you need volatile data.  
2. **Document** — photos, timestamps, usernames, symptoms.  
3. **Capture logs / traffic** — Event Logs, Wireshark pcap, router logs.  
4. **Preserve evidence** — hash files; use read-only media.  
5. **Decide**: remediate vs preserve for forensics.

---

## 🪟 Windows 11 Triage

### Tools
| Tool | Purpose | Download |
|------|----------|-----------|
| **Sysinternals Suite** | Autoruns, Process Explorer, TCPView, ProcMon | [learn.microsoft.com/sysinternals](https://learn.microsoft.com/en-us/sysinternals/) |
| **Wireshark** | Network capture & analysis | [wireshark.org](https://www.wireshark.org/) |
| **Malwarebytes / ESET Online Scanner** | On-demand malware scans | [malwarebytes.com](https://www.malwarebytes.com/) / [eset.com](https://www.eset.com/us/home/online-scanner) |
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
```

### Sysinternals Workflow
- **Autoruns** → uncheck “Hide Microsoft Entries”; export CSV; inspect unsigned entries.  
- **Process Explorer** → verify parent/child chains, signatures, “Check VirusTotal”.  
- **TCPView** → watch live connections for unknown IPs.  
- **ProcMon** → filter to suspicious PIDs for real-time file / registry activity.

### Scanning
Run full Microsoft Defender scan, then Malwarebytes or ESET.  
If a rootkit is suspected, use **Defender Offline**.

---

## 💻 ChromeOS Triage
1. Confirm if enterprise-enrolled (Admin Console → Devices).  
2. Visit `chrome://extensions` → remove unknown extensions.  
3. Visit `chrome://system` → click **Expand All** → save report.  
4. Check whether Developer Mode is enabled — major red flag.  
5. **Powerwash** if uncertain, then update to the latest ChromeOS build.

---

## 📱 iPhone / iOS Triage
1. Update iOS to latest.  
2. Settings → General → VPN & Device Management → remove unknown profiles / MDMs.  
3. Check Battery & Cellular usage for anomalies.  
4. Look for jailbreak indicators (Cydia, inability to update).  
5. If high-risk / Pegasus-type threat:  
   - Create encrypted iTunes / Finder backup  
   - Factory reset → restore from known-clean backup  
   - Preserve backup for DFIR analysis

---

## 🤖 Android Triage
1. **Disconnect network** — enable Airplane Mode but leave device on.  
2. **Document** — photograph screen and notifications.  
3. **Verify integrity:** Settings → About Phone → Android Version & patch level.  
4. **Check installed apps:** Settings → Apps → See All → sort by Install Date → review unknowns.  
5. **Permissions audit:** Settings → Privacy → Permission Manager → check Camera, Mic, Location.  
6. **Developer options:** ensure USB Debugging / Unknown Apps = disabled; OEM unlock = off.  
7. **Play Protect:** Play Store → Profile → Play Protect → Run Full Scan.  
8. **Network usage:** Settings → Network & Internet → Data Usage → check background usage.  
9. **Advanced:** ADB → `adb shell pm list packages -f` to list APKs; scan pulled APKs via VirusTotal.  
10. **Remediation:** Backup → Factory Reset → restore only Google account + essential apps.  
11. **If state-level spyware:** Preserve device; send to mobile forensics (Cellebrite / Oxygen).

---

## 🛜 Router / Gateway Checks
1. Log in via LAN only.  
2. Export configuration and system logs.  
3. Verify firmware → update to latest stable.  
4. Disable remote admin, UPnP, WPS.  
5. Review open ports and user accounts.  
6. If persistence remains → factory reset and reconfigure.

---

## 🌐 Network & Cloud Checks
- Capture pcap at gateway (Wireshark).  
- Review DNS logs for rare domains.  
- Run safe nmap scan from clean host.  
- Review Microsoft 365 / Google sign-ins for suspicious IPs.  
- Reset passwords + enforce MFA.  
- Revoke suspicious OAuth tokens.

---

## 🧩 Escalate to DFIR When
- Unknown kernel drivers or persistent rootkits  
- Jailbreak / root + hidden MDMs on mobile devices  
- Router firmware tampered or rogue admins  
- Confirmed data exfiltration / nation-grade spyware

---

## ⚙️ PowerShell Triage Collector
Save as `client_triage_collect.ps1` and run with Admin rights.

```powershell
New-Item -ItemType Directory -Path C:\Temp -ErrorAction SilentlyContinue | Out-Null

netstat -ano | Out-File C:\Temp\netstat.txt
ipconfig /all | Out-File C:\Temp\ipconfig_all.txt
arp -a | Out-File C:\Temp\arp.txt
tasklist /svc | Out-File C:\Temp\tasklist_svc.txt
Get-Service | Where {$_.Status -eq "Running"} | Out-File C:\Temp\running_services.txt
schtasks /query /v /fo LIST | Out-File C:\Temp\scheduled_tasks.txt
wmic product get name,version | Out-File C:\Temp\installed_programs.txt
wevtutil epl System C:\Temp\System.evtx
wevtutil epl Application C:\Temp\Application.evtx
wevtutil epl Security C:\Temp\Security.evtx

Write-Output "Triage collection complete. Files saved in C:\Temp"
```

---

## 🧰 Evidence Handling Best Practices
- Use clean, dedicated USBs (per case).  
- Label drives and keep chain-of-custody log.  
- Hash files (MD5 / SHA256) and store checksums separately.  
- Use write-blockers when imaging disks.  
- Never modify original evidence.

---

## 🗒️ VS Code Notes Template
```markdown
# Client Malware Triage Notes
- Device Name:
- User:
- Date / Time:
- Observed Symptoms:
- Immediate Actions:
- Tools Used:
- Logs Captured:
- Findings:
- Next Steps:
```

---

## 🔗 Reference Links
- [National Vulnerability Database (NVD)](https://nvd.nist.gov)  
- [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide)  
- [Apple Security Updates](https://support.apple.com/en-us/HT201222)  
- [ChromeOS Security Bulletins](https://chromereleases.googleblog.com/)  
- [Android Security Bulletins](https://source.android.com/security/bulletin)  
- [Sysinternals Suite](https://learn.microsoft.com/en-us/sysinternals/)  
- [Wireshark](https://www.wireshark.org/)  
- [Exploit Database](https://www.exploit-db.com/)  
- [VirusTotal](https://www.virustotal.com/)  
- [MITRE ATT&CK Framework](https://attack.mitre.org/)

---

## 📘 Attribution
© 2025 Kevin White — for internal and educational use.  
Sysinternals © Microsoft Corp.  Wireshark © Gerald Combs.  Android © Google LLC.
