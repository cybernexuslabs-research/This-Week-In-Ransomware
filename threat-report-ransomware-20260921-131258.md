# Threat Intelligence Report: ransomware

**Generated:** 2026-09-21 17:12:58 UTC
**Search Term:** `ransomware`
**Date Range:** 2026-09-15 → 2026-09-21
**Articles Analyzed:** 5
**Sources:** Securelist, DataBreaches.Net, Cybersecurity Dive - Latest News, The Hacker News

---

## Executive Summary

This week's reporting shows ransomware tradecraft converging on a shared anti-forensics playbook — Windows Event Log clearing, Volume Shadow Copy/backup deletion, and BYOVD-based defense impairment — appearing independently across three unrelated operations (PAYLOAD, Settra, and Hacking Cat's Monkey ransomware), suggesting these techniques have become baseline rather than advanced tradecraft. Compromised VPN credentials remain the dominant initial access vector, used in three of the five reported incidents. Extortion-only tradecraft continues to mature: PAYLOAD achieved full operational disruption and dark-web data leverage purely through Active Directory Group Policy abuse without ever deploying a Windows encryptor, while one variant of Hacking Cat's Monkey ransomware doesn't even retain its own decryption key — both signal decreasing reliance on classic encryption-based leverage. Separately, the ransomware ecosystem is showing signs of internal conflict, with rival extortion gang ShinyHunters directly breaching Clop's own leak-site infrastructure, and hacktivist groups (Hacking Cat) increasingly adopting full ransomware/wiper capabilities historically associated with financially motivated crews. Defenders should treat GPO change monitoring, VSS/backup deletion alerts, and vulnerable-driver detection as high-priority telemetry given their recurrence across this week's incidents.

---

## Severity Distribution

| Severity | Count |
|---|---|
| 🔴 Critical | 2 |
| 🟠 High | 1 |
| 🟡 Medium | 2 |
| 🟢 Low | 0 |

---

## Cross-Article Connections

### Shared IOCs

_No shared IPs, domains, hashes, CVEs, or URLs identified across articles — each incident's indicators are distinct to that campaign this week._

### Shared Threat Actors

_No shared threat actors identified across articles — PAYLOAD (Article 1, unattributed), NightEagle/Hacking Cat/Toy Ghouls (Article 2), Settra (Article 3), and ShinyHunters/Clop (Article 4) are each distinct and do not overlap in this article set._

### Campaign Threads

#### Three Distinct Threat Clusters Targeting Russian Enterprises
- **Articles:** 2
- **Description:** Kaspersky's reporting covers three independently operating clusters — NightEagle (APT-Q-95, espionage-focused, deploying the GhostContainer Exchange backdoor and exploiting BlueKeep for AD lateral movement), Hacking Cat (a pro-Ukrainian hacktivist group that pivoted to deploying the multi-language Monkey ransomware family, the ClearWater RaaS strain, and Nemo Wiper), and Toy Ghouls — all targeting Russian enterprises in the same reporting window, illustrating a broader trend of both espionage and hacktivist-driven destructive operations converging on Russian targets.
- **Timeline:** _Not fully reconstructable from available content — Kaspersky's underlying research references prior campaign activity dating to 2023 (NightEagle) and February 2024 (Hacking Cat), with the consolidated report published September 16, 2026._

### Emerging Patterns

- **Anti-forensics triad becoming standard ransomware tradecraft:** Windows Event Log clearing, VSS/backup deletion, and BYOVD-based defense impairment each appear independently in three unrelated operations this week (PAYLOAD, Settra, and Hacking Cat's Monkey ransomware), indicating these are now baseline rather than advanced techniques.
- **Encryptionless and key-less extortion maturing as a category:** PAYLOAD achieved full extortion leverage via GPO abuse and data theft without deploying a Windows encryptor; separately, a Rust-based Monkey ransomware variant does not store its own encryption key, functionally operating as a wiper while still leaving a ransom note.
- **Ransomware ecosystem turning on itself:** ShinyHunters' breach of Clop's own dark-web leak site marks a shift from purely victim-facing extortion to direct intra-criminal conflict between rival extortion gangs.
- **Hacktivist groups adopting full ransomware/wiper capability:** Hacking Cat, historically limited to defacement and data breaches, has pivoted to deploying a multi-language ransomware family, a RaaS-distributed strain (ClearWater), and a dedicated wiper (Nemo Wiper) — blurring the line between hacktivism and financially motivated ransomware crews.
- **Compromised VPN credentials as the dominant initial access vector:** Three of five incidents this week (PAYLOAD via FortiGate SSL VPN, Settra, and NightEagle) began with compromised or valid VPN credentials rather than exploited vulnerabilities.

---

## Article Analysis

---

### [1] Group Policy hijacked: PAYLOAD ransomware weaponizes Active Directory GPO

| Field | Value |
|---|---|
| **Source** | Securelist |
| **Published** | Mon, 21 Sep 2026 10:00:40 +0000 |
| **Severity** | 🔴 Critical |
| **URL** | [securelist.com/tr/payload-ransomware-via-group-policy/121335/](https://securelist.com/tr/payload-ransomware-via-group-policy/121335/) |

**Summary:** Kaspersky GERT responded to an April 2026 incident at a Middle East manufacturing organization where an attacker with domain admin-equivalent Active Directory control authored a malicious GPO named "PAYLOAD," linked at the domain root, to deliver ransom notes, hijack desktop wallpaper/lock screens, and disable local admin accounts across every domain-joined Windows workstation — entirely without dropping a ransomware binary or encrypting Windows data. Data was exfiltrated from file servers and later published on the dark web, and a PAYLOAD ransomware sample was separately used to encrypt ESXi/Linux systems.

**Severity Rationale:** Domain-wide compromise of Active Directory/GPO infrastructure with confirmed data exfiltration, dark-web publication, and a novel encryptionless extortion technique deployed against a real victim meets the Critical bar.

**Threat Actors:** LockBit, BlackCat/ALPHV, Ryuk _(referenced as historical precedent for GPO-based ransomware abuse; the actor behind this specific incident was not attributed to a named group)_

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Initial Access |
| [T1133](https://attack.mitre.org/techniques/T1133/) | External Remote Services | Initial Access |
| [T1484.001](https://attack.mitre.org/techniques/T1484/001/) | Domain Policy Modification: Group Policy Modification | Defense Evasion |
| [T1562.004](https://attack.mitre.org/techniques/T1562/004/) | Impair Defenses: Disable or Modify System Firewall | Defense Evasion |
| [T1070.001](https://attack.mitre.org/techniques/T1070/001/) | Indicator Removal: Clear Windows Event Logs | Defense Evasion |
| [T1562.001](https://attack.mitre.org/techniques/T1562/001/) | Impair Defenses: Disable or Modify Tools (BYOVD) | Defense Evasion |
| [T1531](https://attack.mitre.org/techniques/T1531/) | Account Access Removal | Impact |
| [T1489](https://attack.mitre.org/techniques/T1489/) | Service Stop | Impact |
| [T1490](https://attack.mitre.org/techniques/T1490/) | Inhibit System Recovery | Impact |
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact |

**IOCs Extracted:**
- **IPs:** _none_
- **Domains:** _none_
- **Hashes:** _none_
- **CVEs:** _none_
- **URLs:** _none_

_No IOCs were extracted from the available article content; the source article's full "Indicators of Compromise" section was beyond the fetched excerpt._

---

### [2] Three Threat Groups Target Russian Enterprises With Backdoors, Ransomware, and Wipers

| Field | Value |
|---|---|
| **Source** | The Hacker News |
| **Published** | Wed, 16 Sep 2026 20:57:49 +0530 |
| **Severity** | 🔴 Critical |
| **URL** | [thehackernews.com/2026/09/three-threat-groups-target-russian.html](https://thehackernews.com/2026/09/three-threat-groups-target-russian.html) |

**Summary:** Kaspersky detailed three threat clusters targeting Russian enterprises: NightEagle (APT-Q-95), an espionage actor deploying the GhostContainer Exchange backdoor and exploiting BlueKeep (CVE-2019-0708) for AD lateral movement and DCSync attacks; Hacking Cat, a pro-Ukrainian hacktivist group that has pivoted to deploying the multi-language Monkey ransomware family (Rust, .NET, C++, Golang variants targeting Windows/Linux/ESXi), the RaaS-distributed ClearWater ransomware, and Nemo Wiper; and Toy Ghouls, whose activity was not fully detailed in available content.

**Severity Rationale:** Multiple active threat clusters deploying confirmed ransomware and wiper families across diverse platforms, exploiting several CVEs (including a 2026 Exchange vulnerability) with detailed, confirmed full-lifecycle TTPs, meets the Critical bar for both new malware campaign and confirmed ransomware/destructive deployment.

**Threat Actors:** NightEagle (APT-Q-95), Hacking Cat, Toy Ghouls, Cyber Anarchy Squad, Ukrainian Cyber Alliance

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Initial Access |
| [T1133](https://attack.mitre.org/techniques/T1133/) | External Remote Services | Initial Access |
| [T1210](https://attack.mitre.org/techniques/T1210/) | Exploitation of Remote Services | Lateral Movement |
| [T1003.006](https://attack.mitre.org/techniques/T1003/006/) | OS Credential Dumping: DCSync | Credential Access |
| [T1572](https://attack.mitre.org/techniques/T1572/) | Protocol Tunneling | Command and Control |
| [T1489](https://attack.mitre.org/techniques/T1489/) | Service Stop | Impact |
| [T1490](https://attack.mitre.org/techniques/T1490/) | Inhibit System Recovery | Impact |
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact |
| [T1485](https://attack.mitre.org/techniques/T1485/) | Data Destruction | Impact |

**IOCs Extracted:**
- **IPs:** _none_
- **Domains:** api.ipify[.]org, ipapi[.]co
- **Hashes:** _none_
- **CVEs:** CVE-2020-0688, CVE-2019-0708, CVE-2021-26855, CVE-2026-42897
- **URLs:** _none_

---

### [3] Settra ransomware variant deployed in recent attacks

| Field | Value |
|---|---|
| **Source** | Cybersecurity Dive - Latest News |
| **Published** | Fri, 18 Sep 2026 11:32:22 -0400 |
| **Severity** | 🟠 High |
| **URL** | [cybersecuritydive.com/news/settra-ransomware-variant-recent-attacks/830787/](https://www.cybersecuritydive.com/news/settra-ransomware-variant-recent-attacks/830787/) |

**Summary:** Researchers from Huntress and MoxFive detailed a newly discovered ransomware variant, Settra, observed in a July 2026 attack on a consumer services/retail organization and a September 2026 attack on a manufacturing firm. Settra uses compromised VPN credentials for initial access, deploys MeshAgent RMM (renamed mvtcs.exe) for persistence and C2, uses a vulnerable driver (BYOVD) to impair defenses, clears Windows Event Logs, disables Windows Recovery Environment, and removes the recovery partition before encrypting files with an executable named after the victim's own domain.

**Severity Rationale:** A newly identified, actively deployed ransomware variant with two confirmed real-world victim organizations and detailed, corroborated TTPs from two independent research firms meets the High bar for a new malware campaign.

**Threat Actors:** Settra

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Initial Access |
| [T1133](https://attack.mitre.org/techniques/T1133/) | External Remote Services | Initial Access |
| [T1219](https://attack.mitre.org/techniques/T1219/) | Remote Access Software | Command and Control |
| [T1036.005](https://attack.mitre.org/techniques/T1036/005/) | Masquerading: Match Legitimate Name or Location | Defense Evasion |
| [T1562.001](https://attack.mitre.org/techniques/T1562/001/) | Impair Defenses: Disable or Modify Tools (BYOVD) | Defense Evasion |
| [T1070.001](https://attack.mitre.org/techniques/T1070/001/) | Indicator Removal: Clear Windows Event Logs | Defense Evasion |
| [T1490](https://attack.mitre.org/techniques/T1490/) | Inhibit System Recovery | Impact |
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact |

**IOCs Extracted:**
- **IPs:** _none_
- **Domains:** _none_
- **Hashes:** _none_
- **CVEs:** _none_
- **URLs:** _none_

---

### [4] ShinyHunters hacks Clop leak site, threatens to extort ransomware gang (1)

| Field | Value |
|---|---|
| **Source** | DataBreaches.Net |
| **Published** | Sat, 19 Sep 2026 14:04:50 +0000 |
| **Severity** | 🟡 Medium |
| **URL** | [databreaches.net/2026/09/19/shinyhunters-hacks-clop-leak-site-threatens-to-extort-ransomware-gang/](https://databreaches.net/2026/09/19/shinyhunters-hacks-clop-leak-site-threatens-to-extort-ransomware-gang/) |

**Summary:** The ShinyHunters extortion gang breached the Clop (Cl0p) ransomware operation's own Tor data leak site, allegedly exploiting an unauthenticated file upload vulnerability in Grav CMS to deface the site and claim theft of server data and the onion service's private keys. The incident appears to be a continuation of a feud stemming from disputed ownership of the CVE-2025-61882 Oracle E-Business Suite zero-day used in Clop's 2025 campaign.

**Severity Rationale:** A notable inter-gang conflict and defacement of ransomware-operator infrastructure with threat-intelligence value, but not a new victim-facing ransomware attack or confirmed large-scale breach.

**Threat Actors:** ShinyHunters, Clop (Cl0p)

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application | Initial Access |
| [T1491.002](https://attack.mitre.org/techniques/T1491/002/) | Defacement: External Defacement | Impact |

**IOCs Extracted:**
- **IPs:** _none_
- **Domains:** _none_
- **Hashes:** _none_
- **CVEs:** CVE-2025-61882
- **URLs:** _none_

---

### [5] Ransomware attack on Kansas county will affect some services

| Field | Value |
|---|---|
| **Source** | DataBreaches.Net |
| **Published** | Fri, 18 Sep 2026 20:43:36 +0000 |
| **Severity** | 🟡 Medium |
| **URL** | [databreaches.net/2026/09/18/ransomware-attack-on-kansas-county-will-affect-some-services/](https://databreaches.net/2026/09/18/ransomware-attack-on-kansas-county-will-affect-some-services/) |

**Summary:** Ellis County, Kansas government disclosed a ransomware attack affecting parts of its IT systems, discovered the morning of September 17, 2026. Officials isolated affected systems and engaged outside cybersecurity experts; public safety services were reported unaffected.

**Severity Rationale:** A confirmed ransomware attack against a local government body, but reported with minimal technical detail, no threat actor attribution, and no confirmed data theft.

**Threat Actors:** _None identified_

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact |

**IOCs Extracted:**
- **IPs:** _none_
- **Domains:** _none_
- **Hashes:** _none_
- **CVEs:** _none_
- **URLs:** _none_

---

## Consolidated IOC Table

| IOC Type | Value | Source Articles |
|---|---|---|
| CVE | `CVE-2019-0708` | 2 |
| CVE | `CVE-2020-0688` | 2 |
| CVE | `CVE-2021-26855` | 2 |
| CVE | `CVE-2025-61882` | 4 |
| CVE | `CVE-2026-42897` | 2 |
| Domain | `api.ipify[.]org` | 2 |
| Domain | `ipapi[.]co` | 2 |

---

## MITRE ATT&CK Coverage

| ID | Technique | Tactic | Articles |
|---|---|---|---|
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Initial Access | 1, 2, 3 |
| [T1133](https://attack.mitre.org/techniques/T1133/) | External Remote Services | Initial Access | 1, 2, 3 |
| [T1190](https://attack.mitre.org/techniques/T1190/) | Exploit Public-Facing Application | Initial Access | 4 |
| [T1484.001](https://attack.mitre.org/techniques/T1484/001/) | Domain Policy Modification: Group Policy Modification | Defense Evasion | 1 |
| [T1036.005](https://attack.mitre.org/techniques/T1036/005/) | Masquerading: Match Legitimate Name or Location | Defense Evasion | 3 |
| [T1070.001](https://attack.mitre.org/techniques/T1070/001/) | Indicator Removal: Clear Windows Event Logs | Defense Evasion | 1, 3 |
| [T1562.001](https://attack.mitre.org/techniques/T1562/001/) | Impair Defenses: Disable or Modify Tools (BYOVD) | Defense Evasion | 1, 3 |
| [T1562.004](https://attack.mitre.org/techniques/T1562/004/) | Impair Defenses: Disable or Modify System Firewall | Defense Evasion | 1 |
| [T1003.006](https://attack.mitre.org/techniques/T1003/006/) | OS Credential Dumping: DCSync | Credential Access | 2 |
| [T1219](https://attack.mitre.org/techniques/T1219/) | Remote Access Software | Command and Control | 3 |
| [T1572](https://attack.mitre.org/techniques/T1572/) | Protocol Tunneling | Command and Control | 2 |
| [T1210](https://attack.mitre.org/techniques/T1210/) | Exploitation of Remote Services | Lateral Movement | 2 |
| [T1531](https://attack.mitre.org/techniques/T1531/) | Account Access Removal | Impact | 1 |
| [T1489](https://attack.mitre.org/techniques/T1489/) | Service Stop | Impact | 1, 2 |
| [T1490](https://attack.mitre.org/techniques/T1490/) | Inhibit System Recovery | Impact | 1, 2, 3 |
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact | 1, 2, 3, 5 |
| [T1485](https://attack.mitre.org/techniques/T1485/) | Data Destruction | Impact | 2 |
| [T1491.002](https://attack.mitre.org/techniques/T1491/002/) | Defacement: External Defacement | Impact | 4 |

---

## Report Metadata

| Field | Value |
|---|---|
| **Skill Version** | threat-analysis v1.0 |
| **Feeds Searched** | 26 |
| **Articles Retrieved** | 5 |
| **Articles Analyzed** | 5 |
| **Articles Skipped** | 0 |
| **Report Generated** | 2026-09-21 17:12:58 UTC |
