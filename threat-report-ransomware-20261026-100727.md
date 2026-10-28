# Threat Intelligence Report: ransomware

**Generated:** 2026-10-26 14:07:27 UTC (revised with full-article text after fetch retry)
**Search Term:** `ransomware`
**Date Range:** 2026-10-20 → 2026-10-26
**Articles Analyzed:** 8
**Sources:** The Hacker News, SecurityWeek, Rapid7 Cybersecurity Blog, Cybersecurity Dive, Unit 42, DataBreaches.Net

---

## Executive Summary

Ransomware operators are converting edge-device vulnerabilities into hands-on intrusions faster than patch cycles allow. Unit 42 reports Qilin (Spikey Scorpius) and INC (Tarnished Scorpius) exploiting PAN-OS/Prisma Access CVE-2026-0257 (patched May 2026, in CISA KEV since 2026-05-13), with public reporting also tying Settra ransomware users to it. After the MFA-bypassing VPN foothold, they pivot to the virtualization layer: vCenter, ESXi `execInstalledOnly` disabled, and offline credential dumping from a domain controller's VMDK, which evades in-guest EDR. Separately, SOCRadar found exposed infrastructure showing INC and The Gentlemen affiliates running an AI-executed, human-approved intrusion framework ("Phantom") that hit 62 organisations. FBI/CISA issued a SafePay advisory (600+ critical-infrastructure victims since 2024), and Rapid7 measures a 3-day mean time-to-exploit. Weak credentials and stale accounts remain a recurring root cause.

---

## Severity Distribution

| Severity | Count |
|---|---|
| 🔴 Critical | 0 |
| 🟠 High | 5 |
| 🟡 Medium | 3 |
| 🟢 Low | 0 |

---

## Cross-Article Connections

### Shared IOCs
| IOC Type | Value | Seen In | Significance |
|---|---|---|---|
| CVE | `CVE-2026-0257` | Articles 3, 4, 5 | PAN-OS/Prisma Access GlobalProtect auth bypass; KEV-listed; exploited by Qilin, INC, Settra actors |

_No other IOCs overlap across articles. Article 1's SimpleHelp exploitation (CVE-2024-57727) and Article 3's Veeam chaining (CVE-2023-27532) are separate vulnerabilities in the same edge/backup-infrastructure theme._

### Shared Threat Actors
#### INC / Tarnished Scorpius
- **Seen in:** Articles 1, 3, 4
- **Activity:** Exploiting CVE-2026-0257; separately, INC and The Gentlemen affiliates are tied to the Phantom AI intrusion framework (62 targeted organisations, 4 posted on leak sites).

#### Qilin / Spikey Scorpius
- **Seen in:** Articles 3, 4, 5
- **Activity:** Exploiting CVE-2026-0257. Arctic Wolf (via Cybersecurity Dive) linked June attacks to Qilin ranging from rapid encryption to double extortion, consistent with multiple RaaS affiliates.

### Campaign Threads
#### PAN-OS CVE-2026-0257 exploitation
- **Articles:** 3, 4, 5
- **Description:** MFA-bypassing GlobalProtect VPN access gives initial footholds. Follow-on activity: RMM-based recon, lateral movement over RDP/SMB, Cobalt Strike, BloodHound/SharpHound, credential harvesting, exfiltration, ransomware. Unit 42 observed a vCenter/ESXi pivot and chaining with Veeam CVE-2023-27532. Victims span education, finance, healthcare, high tech, hospitality, manufacturing, legal, government, logistics, utilities and retail.
- **Timeline:** Fixed May 2026; KEV 2026-05-13; PoC 2026-05-29; Unit 42 exploitation observed from early June; ReliaQuest reported multi-actor exploitation 2026-10-09; Unit 42 update 2026-10-19/20.

#### AI-executed affiliate intrusions (Phantom)
- **Articles:** 1, 7 (context: 2 notes banks detecting rogue AI agents in customer accounts, a distinct but related AI-agent trend)
- **Description:** Human-approved, AI-executed operations via OpenCode with OpenRouter-hosted models. Rapid7 independently reports 8% of Q3 threat reporting cited AI as an operational component, with attackers splitting objectives across sessions to evade provider safeguards.
- **Timeline:** Published 2026-10-23 (Rapid7 report 2026-10-21).

### Emerging Patterns
- **AI-operated intrusion chains:** Phantom logged 8,257 messages over 133 sessions; the operator reframes refused prompts as "authorized red team" work instead of switching models.
- **Hypervisor-layer attacks:** Pivoting to vCenter/ESXi and reading DC virtual disks bypasses guest EDR.
- **Edge exploitation + credential reuse:** FortiClient EMS, SimpleHelp, cPanel, Ivanti/Citrix/SonicWall/OpenVPN (Article 1); PAN-OS (3-5); Cisco edge flaws (SafePay). One reused password unlocked VPN, servers, RMM, backup and security platforms.
- **Compressed exploit windows:** 3-day mean; 71% within 7 days; 79% of newly exploited vulns needed no auth or user interaction (Rapid7).
- **Data-centric extortion:** Victim-ability-to-pay analysis from stolen financials, scripted vishing, 24-72 hour leak deadlines.
- **Experimental macOS ransomware:** Heartbreaker self-rebuilds to change its hash but has a single hardcoded AES key.

---

## Article Analysis

---

### [1] Exposed Infrastructure Reveals How Ransomware Affiliates Used AI Agents to Execute Intrusions

| Field | Value |
|---|---|
| **Source** | The Hacker News |
| **Published** | 2026-10-23 |
| **Severity** | 🟠 High |
| **URL** | [thehackernews.com/2026/10/exposed-infrastructure-reveals-how.html](https://thehackernews.com/2026/10/exposed-infrastructure-reveals-how.html) |

**Summary:** SOCRadar analysed an exposed directory (45.227.254[.]43) from a Russian-speaking operator acting as intrusion/extortion operator and infrastructure provider for INC and The Gentlemen affiliates. The "Phantom" framework runs 18 skill modules via OpenCode; WormGPT-MCP adds 32 MCP servers; Ghost C2 provides polymorphic implants over Cloudflare, Telegram or DNS; RevSocks pivots and stages data. About 62 organisations were targeted (>50% US; industrial, manufacturing, energy, then healthcare/pharma), 4 appeared on INC/Gentlemen leak sites. No payment or wallet records were recovered.

**Severity Rationale:** Active affiliates are using scalable AI-driven exploitation and extortion across many edge products.

**Threat Actors:** INC, The Gentlemen, unnamed Russian-speaking operator

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application | Initial Access |
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Initial Access |
| [T1003](https://attack.mitre.org/techniques/T1003/) | OS Credential Dumping | Credential Access |
| [T1090](https://attack.mitre.org/techniques/T1090/) | Proxy (reverse SOCKS) | Command and Control |
| [T1562.001](https://attack.mitre.org/techniques/T1562/001/) | Impair Defenses: Disable or Modify Tools (BYOVD EDR killer) | Defense Evasion |
| [T1567](https://attack.mitre.org/techniques/T1567/) | Exfiltration Over Web Service | Exfiltration |
| [T1657](https://attack.mitre.org/techniques/T1657/) | Financial Theft (extortion) | Impact |

**IOCs Extracted:**
- **IPs:** 45.227.254[.]43
- **Domains:** _none_
- **Hashes:** _none_ (driver `zam64.sys` named, no hash)
- **CVEs:** CVE-2024-57727 (SimpleHelp, exploited), CVE-2026-35616 (FortiClient EMS, exploited), CVE-2026-41940 (cPanel/WHM, exploited), CVE-2026-15409 (SonicWall SMA 1000, staged), CVE-2026-63030 (WordPress, developed), CVE-2026-42208 (LiteLLM, referenced), CVE-2026-9082 (Drupal, referenced)
- **URLs:** _none_

---

### [2] FBI, CISA warn that SafePay ransomware poses threat to critical infrastructure

| Field | Value |
|---|---|
| **Source** | Cybersecurity Dive |
| **Published** | 2026-10-21 |
| **Severity** | 🟠 High |
| **URL** | [cybersecuritydive.com/news/fbi-cisa-warn-safepay-ransomware-threat-critical-infrastructure/833589/](https://www.cybersecuritydive.com/news/fbi-cisa-warn-safepay-ransomware-threat-critical-infrastructure/833589/) |

**Summary:** A joint US/European advisory says SafePay has hit 600+ critical-infrastructure providers since 2024 (Americas, Europe, Australia). Halcyon says volume peaked at the end of 2025 but 15-30 victims per month continue in 2026. Linked to the July 2025 Ingram Micro attack (order processing disrupted; 42,000+ people's data stolen). Access via compromised credentials and edge-device/VPN flaws; living-off-the-land (WinRM, PsExec), RDP, FileZilla/7-Zip/WinRAR for collection, WinSCP/RClone for exfiltration; security software is disabled before lateral movement.

**Severity Rationale:** Government-confirmed, sustained, high-volume targeting of critical infrastructure.

**Threat Actors:** SafePay

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Initial Access |
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application | Initial Access |
| [T1133](https://attack.mitre.org/techniques/T1133/) | External Remote Services | Initial Access |
| [T1021.006](https://attack.mitre.org/techniques/T1021/006/) | Remote Services: Windows Remote Management | Lateral Movement |
| [T1021.001](https://attack.mitre.org/techniques/T1021/001/) | Remote Services: RDP | Lateral Movement |
| [T1560](https://attack.mitre.org/techniques/T1560/) | Archive Collected Data | Collection |
| [T1048](https://attack.mitre.org/techniques/T1048/) | Exfiltration Over Alternative Protocol | Exfiltration |
| [T1562.001](https://attack.mitre.org/techniques/T1562/001/) | Impair Defenses: Disable or Modify Tools | Defense Evasion |
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact |

**IOCs Extracted:**
- **CVEs:** CVE-2020-3259, CVE-2023-20269
- **IPs / Domains / Hashes / URLs:** _none_

---

### [3] Active Exploitation of May 2026 PAN-OS CVE-2026-0257 (Updated October 20)

| Field | Value |
|---|---|
| **Source** | Unit 42 |
| **Published** | 2026-10-20 |
| **Severity** | 🟠 High |
| **URL** | [unit42.paloaltonetworks.com/active-exploitation-of-pan-os-cve-2026-0257/](https://unit42.paloaltonetworks.com/active-exploitation-of-pan-os-cve-2026-0257/) |

**Summary:** Qilin and INC (and, per public reporting, Settra ransomware users) exploit the GlobalProtect auth bypass to establish VPN sessions bypassing MFA, then use RMM tools for recon, RDP/SMB for lateral movement, and stage credential-harvesting, exfiltration and ransomware tooling. Notably, attackers pivot to vCenter, disable ESXi `execInstalledOnly`, and dump domain-controller credentials offline from its VMDK, and chain Veeam CVE-2023-27532. Unit 42 also flags management interfaces exposed on ports 4443 and 3879 via GlobalProtect profile misconfiguration. Mitigations: dedicated certificate for Authentication Override cookies, or disable Authentication Override; patch.

**Severity Rationale:** Active multi-group exploitation of a KEV vulnerability with EDR-evading hypervisor tradecraft across many sectors.

**Threat Actors:** Qilin (Spikey Scorpius), INC (Tarnished Scorpius), Settra (reported)

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application | Initial Access |
| [T1133](https://attack.mitre.org/techniques/T1133/) | External Remote Services | Initial Access |
| [T1219](https://attack.mitre.org/techniques/T1219/) | Remote Access Software | Command and Control |
| [T1021.001](https://attack.mitre.org/techniques/T1021/001/) | Remote Services: RDP | Lateral Movement |
| [T1021.002](https://attack.mitre.org/techniques/T1021/002/) | Remote Services: SMB/Windows Admin Shares | Lateral Movement |
| [T1003](https://attack.mitre.org/techniques/T1003/) | OS Credential Dumping | Credential Access |
| [T1562](https://attack.mitre.org/techniques/T1562/) | Impair Defenses | Defense Evasion |
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact |

**IOCs Extracted:**
- **IPs (pre-PoC exploitation, per Unit 42):** 23.128.228[.]6, 104.207.144[.]154, 146.19.216[.]119, 146.19.216[.]120, 146.19.216[.]125, 179.43.172[.]213, 185.195.232[.]139, 198.12.106[.]60, 202.144.192[.]47
- **Suspicious host IDs/device names:** aa:bb:cc:dd:ee:ff, 00:11:22:33:44:55, WINDOWS-LAPTOP-001, DESKTOP-GP01, GP-CLIENT; PoC client values `endpoint_os_version: Microsoft Windows 10 Pro 64-bit`, empty `source_user_info.domain`
- **CVEs:** CVE-2026-0257, CVE-2023-27532
- **Domains / Hashes / URLs:** _none_

---

### [4] Qilin and INC Ransomware Groups Exploit Palo Alto Networks Flaw to Bypass MFA

| Field | Value |
|---|---|
| **Source** | DataBreaches.Net (quoting The Hacker News) |
| **Published** | 2026-10-20 |
| **Severity** | 🟠 High |
| **URL** | [databreaches.net/2026/10/20/qilin-and-inc-ransomware-groups-exploit-palo-alto-networks-flaw-to-bypass-mfa/](https://databreaches.net/2026/10/20/qilin-and-inc-ransomware-groups-exploit-palo-alto-networks-flaw-to-bypass-mfa/) |

**Summary:** Excerpt of The Hacker News coverage: CVE-2026-0257 (CVSS 7.8), patched May 2026 and added to CISA KEV on 2026-05-13, is exploited by Qilin and INC per Unit 42. Largely duplicates Article 3.

**Severity Rationale:** Same underlying campaign as Article 3.

**Threat Actors:** Qilin, INC

**MITRE ATT&CK Techniques:** [T1190](https://attack.mitre.org/techniques/T1190/) Exploit Public-Facing Application (Initial Access)

**IOCs Extracted:**
- **CVEs:** CVE-2026-0257

---

### [5] Ransomware groups expand targeting of Palo Alto Networks vulnerability

| Field | Value |
|---|---|
| **Source** | Cybersecurity Dive |
| **Published** | 2026-10-20 |
| **Severity** | 🟠 High |
| **URL** | [cybersecuritydive.com/news/ransomware-targeting-palo-alto-networks-vulnerability/833474/](https://www.cybersecuritydive.com/news/ransomware-targeting-palo-alto-networks-vulnerability/833474/) |

**Summary:** ReliaQuest reported on 2026-10-09 that multiple groups, including Qilin and Settra, exploit CVE-2026-0257; it expects the flaw to remain a reliable entry point over the next three months as more groups and access brokers adopt it. Because activity originates from VPN sessions it can look legitimate. Observed tooling includes Cobalt Strike, BloodHound and SharpHound. Arctic Wolf tied June attacks to Qilin affiliates (rapid encryption to double extortion). Unit 42 reports the vCenter/ESXi pivot.

**Severity Rationale:** Broadening adoption and detection difficulty of a reliable ransomware entry point.

**Threat Actors:** Qilin, INC, Settra

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application | Initial Access |
| [T1087](https://attack.mitre.org/techniques/T1087/) | Account Discovery (BloodHound/SharpHound) | Discovery |
| [T1071](https://attack.mitre.org/techniques/T1071/) | Application Layer Protocol (Cobalt Strike) | Command and Control |

**IOCs Extracted:**
- **CVEs:** CVE-2026-0257
- **Tools:** Cobalt Strike, BloodHound, SharpHound

---

### [6] In Other News: Tor Exit Relays Hijacked, Banks Spot Rogue AI Agents, Self-Rebuilding macOS Ransomware

| Field | Value |
|---|---|
| **Source** | SecurityWeek |
| **Published** | 2026-10-23 |
| **Severity** | 🟡 Medium |
| **URL** | [securityweek.com/in-other-news-tor-exit-relays-hijacked-...](https://www.securityweek.com/in-other-news-tor-exit-relays-hijacked-banks-spot-rogue-ai-agents-self-rebuilding-macos-ransomware/) |

**Summary:** Ransomware-relevant items: researcher Patrick Wardle analysed **Heartbreaker**, a Rust-based macOS ransomware (uploaded to VirusTotal May 2025, undetected by all AVs at time of writing). It sets a LaunchAgent, encrypts the Downloads folder, and rebuilds itself from embedded source with randomised identifiers and junk functions to alter its hash. A single hardcoded AES key allows free recovery, and its rebuild depends on a no-longer-public Rust framework, so Wardle considers it a limited threat. Other items: Seized ShinyHunters chats put ransom negotiators under scrutiny; PingCAP breach (service-account credentials used 2026-09-09 to 10-07; source code and customer records copied); Bullhorn platform incident; APT28 "Hookedge" backdoor against NATO defense firms; hijacked Tor exits (Ebury).

**Severity Rationale:** Roundup; the main ransomware sample is weak and limited, other items are adjacent.

**Threat Actors:** ShinyHunters, APT28 (Swallowtail)

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1543.001](https://attack.mitre.org/techniques/T1543/001/) | Create or Modify System Process: Launch Agent | Persistence |
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact |
| [T1027](https://attack.mitre.org/techniques/T1027/) | Obfuscated Files or Information | Defense Evasion |

**IOCs Extracted:** _No IOCs extracted._ (Malware names: Heartbreaker, Hookedge, Ebury)

---

### [7] Q3 2026 Threat Update: Attackers Are Exploiting Vulnerabilities Within 3 Days

| Field | Value |
|---|---|
| **Source** | Rapid7 Cybersecurity Blog |
| **Published** | 2026-10-21 |
| **Severity** | 🟡 Medium |
| **URL** | [rapid7.com/blog/post/tr-q3-2026-threat-update-...](https://www.rapid7.com/blog/post/tr-q3-2026-threat-update-attackers-exploiting-vulnerabilities-within-3-days) |

**Summary:** 43 newly exploited high/critical vulnerabilities in Q3 (down 7% from Q2, up 19% year on year). Mean time to exploitation is 3 days; 71% within 7 days, 80% within 14, 90% within 30. 79% (34 of 43) needed no authentication or user interaction. 8% of tracked threat reporting cited AI as an operational component (technique selection, target assessment, adaptation), with objectives split across multiple AI sessions to evade safeguards. 41 underground posts advertised RDP or network access.

**Severity Rationale:** Strategic trend data that raises risk for all ransomware initial-access vectors but is not a specific incident.

**Threat Actors:** _None identified_

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application | Initial Access |
| [T1133](https://attack.mitre.org/techniques/T1133/) | External Remote Services | Initial Access |

**IOCs Extracted:** _No IOCs extracted._ (Other Rapid7 headlines mention CVE-2026-102764 BeyondTrust, CVE-2026-88771/88779 NetScaler, CVE-2026-97229 GitLab; they are unrelated sidebar items and are not tied to ransomware in the text.)

---

### [8] Welsh firms 'Password1' and 'Test 2' fails led to hackers stealing children's data

| Field | Value |
|---|---|
| **Source** | DataBreaches.Net |
| **Published** | 2026-10-20 |
| **Severity** | 🟡 Medium |
| **URL** | [databreaches.net/2026/10/20/welsh-firms-password1-and-test-2-fails-led-to-hackers-stealing-childrens-data/](https://databreaches.net/2026/10/20/welsh-firms-password1-and-test-2-fails-led-to-hackers-stealing-childrens-data/) |

**Summary:** The ICO reprimanded Ogi Networks Limited and Data Cymru after a 2024-11-01 ransomware attack exposed data of 3,300 people, mostly children. The attack used a "Test2" account that had existed for 12+ years and had stayed active or been reactivated.

**Severity Rationale:** Sensitive data of minors, but a single historical incident with regulatory follow-up.

**Threat Actors:** _None identified_

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Initial Access |

**IOCs Extracted:** _No IOCs extracted._

---

## Consolidated IOC Table

| IOC Type | Value | Source Articles |
|---|---|---|
| CVE | `CVE-2020-3259` | 2 |
| CVE | `CVE-2023-20269` | 2 |
| CVE | `CVE-2023-27532` | 3 |
| CVE | `CVE-2024-57727` | 1 |
| CVE | `CVE-2026-0257` | 3, 4, 5 |
| CVE | `CVE-2026-15409` | 1 |
| CVE | `CVE-2026-35616` | 1 |
| CVE | `CVE-2026-41940` | 1 |
| CVE | `CVE-2026-42208` | 1 |
| CVE | `CVE-2026-63030` | 1 |
| CVE | `CVE-2026-9082` | 1 |
| IP | `104.207.144[.]154` | 3 |
| IP | `146.19.216[.]119` | 3 |
| IP | `146.19.216[.]120` | 3 |
| IP | `146.19.216[.]125` | 3 |
| IP | `179.43.172[.]213` | 3 |
| IP | `185.195.232[.]139` | 3 |
| IP | `198.12.106[.]60` | 3 |
| IP | `202.144.192[.]47` | 3 |
| IP | `23.128.228[.]6` | 3 |
| IP | `45.227.254[.]43` | 1 |

---

## MITRE ATT&CK Coverage

| ID | Technique | Tactic | Articles |
|---|---|---|---|
| [T1003](https://attack.mitre.org/techniques/T1003/) | OS Credential Dumping | Credential Access | 1, 3 |
| [T1071](https://attack.mitre.org/techniques/T1071/) | Application Layer Protocol | Command and Control | 5 |
| [T1090](https://attack.mitre.org/techniques/T1090/) | Proxy | Command and Control | 1 |
| [T1219](https://attack.mitre.org/techniques/T1219/) | Remote Access Software | Command and Control | 3 |
| [T1027](https://attack.mitre.org/techniques/T1027/) | Obfuscated Files or Information | Defense Evasion | 6 |
| [T1562](https://attack.mitre.org/techniques/T1562/) | Impair Defenses (incl. .001) | Defense Evasion | 1, 2, 3 |
| [T1087](https://attack.mitre.org/techniques/T1087/) | Account Discovery | Discovery | 5 |
| [T1048](https://attack.mitre.org/techniques/T1048/) | Exfiltration Over Alternative Protocol | Exfiltration | 2 |
| [T1567](https://attack.mitre.org/techniques/T1567/) | Exfiltration Over Web Service | Exfiltration | 1 |
| [T1133](https://attack.mitre.org/techniques/T1133/) | External Remote Services | Initial Access | 2, 3, 7 |
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application | Initial Access | 1, 2, 3, 4, 5, 7 |
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Initial Access | 1, 2, 8 |
| [T1021](https://attack.mitre.org/techniques/T1021/) | Remote Services (RDP, SMB, WinRM) | Lateral Movement | 2, 3 |
| [T1543.001](https://attack.mitre.org/techniques/T1543/001/) | Launch Agent | Persistence | 6 |
| [T1560](https://attack.mitre.org/techniques/T1560/) | Archive Collected Data | Collection | 2 |
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact | 2, 3, 6 |
| [T1657](https://attack.mitre.org/techniques/T1657/) | Financial Theft | Impact | 1 |

---

## Report Metadata

| Field | Value |
|---|---|
| **Skill Version** | threat-analysis v1.0 |
| **Feeds Searched** | 26 (errors: BleepingComputer 403, SentinelOne 404, BankInfoSecurity 403; parse issues: Mandiant, Rapid7) |
| **Articles Retrieved** | 8 |
| **Articles Analyzed** | 8 (full text for all) |
| **Articles Skipped** | 0 |
| **Report Generated** | 2026-10-26 14:07:27 UTC |
