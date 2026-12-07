# Threat Intelligence Report: ransomware

**Generated:** 2026-12-07 13:47:57 UTC
**Search Term:** `ransomware`
**Date Range:** 2026-12-01 → 2026-12-07
**Articles Analyzed:** 5
**Sources:** SecurityWeek, DataBreaches.Net, The Hacker News, Cybersecurity Dive - Latest News, Unit 42

---

## Executive Summary

Ransomware leak-site volume rose sharply in the first week of December: 448 victims were posted, up 71% on the prior week, driven mainly by the N0n group (114 victims) and several newly active groups (m3rx, Alduin, Vortex, Booba Project, 2027 Dataleaks). The US (38%) and UK (13%) were the most affected countries. Healthcare, education and energy were hit prominently: LockBit claimed NRG's Direct Energy subsidiary, a German medical practice network lost data on up to 225,000 patients, and Interlock posted two US school districts. On the policy side, the UK announced a ransom-payment ban for public sector bodies and critical national infrastructure, plus mandatory attack reporting (72 hours) for medium and large businesses. Unit 42 also documented "Neural Override", a Python RAT that uses an LLM to choose its own attacks, including ransomware. Its SCADA module has not yet been found. Leak-site posts are unverified criminal claims, and several of the incidents above have no confirmed link to a specific group.

---

## Severity Distribution

| Severity | Count |
|---|---|
| 🔴 Critical | 0 |
| 🟠 High | 3 |
| 🟡 Medium | 2 |
| 🟢 Low | 0 |

---

## Leak-Site Activity

_Source: ransomware.live PRO API · victims first observed on leak sites 2026-12-01 → 2026-12-07 (local time) · compared with 2026-11-24 → 2026-11-30. Leak-site posts are criminal claims and are not independently verified._

**Victims posted:** 448 (+71% vs. previous period's 262)  
**Active groups:** 51

### Most Active Groups

| Group | Victims | Share | Prev. period | Change |
|---|---|---|---|---|
| N0n | 114 | 25% | 21 | +443% |
| thegentlemen | 44 | 10% | 40 | +10% |
| qilin | 35 | 8% | 21 | +67% |
| m3rx | 32 | 7% | 0 | new |
| Alduin | 29 | 6% | 0 | new |
| Vortex | 15 | 3% | 0 | new |
| Booba Project | 13 | 3% | 0 | new |
| 2027 Dataleaks | 10 | 2% | 0 | new |
| incransom | 10 | 2% | 16 | -38% |
| akira | 10 | 2% | 3 | +233% |

### Top Countries

| Country | Victims | Share |
|---|---|---|
| US | 170 | 38% |
| GB | 58 | 13% |
| Unknown | 39 | 9% |
| FR | 32 | 7% |
| DE | 16 | 4% |
| CA | 14 | 3% |
| BR | 12 | 3% |
| IT | 10 | 2% |
| AU | 8 | 2% |
| CH | 8 | 2% |

### Top Sectors

| Sector | Victims | Share |
|---|---|---|
| Professional Services | 57 | 13% |
| Healthcare | 55 | 12% |
| Manufacturing | 48 | 11% |
| Technology | 46 | 10% |
| Retail & E-Commerce | 45 | 10% |
| Financial Services | 19 | 4% |
| Transportation | 16 | 4% |
| Agriculture and Food Production | 10 | 2% |
| Hospitality | 9 | 2% |
| Government & Defense | 9 | 2% |

_116 victims (26%) have no sector classification._

### Notable Victims

_Victims with press coverage, plus those in healthcare, government, energy/utilities and education._

| Victim | Group | Country | Sector | Posted | Press |
|---|---|---|---|---|---|
| [cypress.com.tw](https://www.ransomware.live/id/Y3lwcmVzcy5jb20udHdAbG9ja2JpdDU) | lockbit5 | TW | Technology | 2026-12-07 | yes |
| [Cleveland Independent School District](https://www.ransomware.live/id/Q2xldmVsYW5kIEluZGVwZW5kZW50IFNjaG9vbCBEaXN0cmljdEBpbnRlcmxvY2s) | interlock | US | Education | 2026-12-05 | yes |
| [Bringhen Group](https://www.ransomware.live/id/QnJpbmdoZW4gR3JvdXBAdGhlZ2VudGxlbWVu) | thegentlemen | CH | Not Found | 2026-12-04 | yes |
| [Constructiv](https://www.ransomware.live/id/Q29uc3RydWN0aXZAdGhlZ2VudGxlbWVu) | thegentlemen | BE | Professional Services | 2026-12-04 | yes |
| [Mooney S.P.A. - MyMooney](https://www.ransomware.live/id/TW9vbmV5IFMuUC5BLiAtIE15TW9vbmV5QGg0eDByIExBYUI) | h4x0r LAaB | IT | Other | 2026-12-04 | yes |
| [Jackson-Madison County Schools](https://www.ransomware.live/id/SmFja3Nvbi1NYWRpc29uIENvdW50eSBTY2hvb2xzQGludGVybG9jaw) | interlock | US | Education | 2026-12-04 | yes |
| [LifeStance Health](https://www.ransomware.live/id/TGlmZVN0YW5jZSBIZWFsdGhAUmVkd2lyZQ) | Redwire | US | Healthcare | 2026-12-02 | yes |
| [Allied Media](https://www.ransomware.live/id/QWxsaWVkIE1lZGlhQHBsYXk) | play | NZ | Other | 2026-12-01 | yes |
| [homeinstead.co.uk](https://www.ransomware.live/id/aG9tZWluc3RlYWQuY28udWtAbG9ja2JpdDU) | lockbit5 | GB | Healthcare | 2026-12-07 |  |
| [Avery Healthcare](https://www.ransomware.live/id/QXZlcnkgSGVhbHRoY2FyZUAyMDI3IERhdGFsZWFrcw) | 2027 Dataleaks | GB | Healthcare | 2026-12-07 |  |
| [valneva.com](https://www.ransomware.live/id/dmFsbmV2YS5jb21AMjAyNyBEYXRhbGVha3M) | 2027 Dataleaks | FR | Healthcare | 2026-12-07 |  |
| [Lauderdale County](https://www.ransomware.live/id/TGF1ZGVyZGFsZSBDb3VudHlAU291bEdyb3Vw) | SoulGroup | US | Government & Defense | 2026-12-06 |  |
| [nycers.org](https://www.ransomware.live/id/bnljZXJzLm9yZ0BpbmNyYW5zb20) | incransom | US | Government & Defense | 2026-12-06 |  |
| [Learnboost](https://www.ransomware.live/id/TGVhcm5ib29zdEBtZWR1c2Fsb2NrZXI) | medusalocker | US | Education | 2026-12-06 |  |
| [Estia Health Pty Ltd](https://www.ransomware.live/id/RXN0aWEgSGVhbHRoIFB0eSBMdGRAMjAyNyBEYXRhbGVha3M) | 2027 Dataleaks | AU | Healthcare | 2026-12-06 |  |

_72 more notable victims not shown._

---

## Cross-Article Connections

### Shared IOCs
_No shared IOCs identified across articles._

### Shared Threat Actors
_No threat actor appears in more than one article. LockBit (Article 1) is also active on the leak sites (lockbit5 posts, see Leak-Site Activity)._

### Campaign Threads

#### UK ransomware payment ban and mandatory reporting
- **Articles:** 4, 5
- **Description:** Both articles cover the UK government's plan, to be set out in the National Cyber Action Plan later in December, to bar public sector bodies and CNI operators from paying ransoms and to require medium and large businesses to report attacks.
- **Timeline:** Announced 2026-12-03/04; Action Plan due later in December 2026.

### Emerging Patterns
- **Critical infrastructure, healthcare and education remain prime targets:** NRG/Direct Energy (Article 1), a Bavarian medical network (Article 2) and the Interlock school-district postings in the leak-site data fall in the sectors the UK ban is meant to cover.
- **Extortion before attribution:** In both Article 1 and Article 2 the victim or investigators have not confirmed who is behind the attack or whether the data was published. Leak-site claims and breach disclosures need to be treated separately until confirmed.
- **AI-assisted offensive tooling:** Neural Override (Article 3) uses an LLM to pick attacks, including ransomware, from host telemetry. It tracks the wider shift toward AI-assisted tooling, though much of its code is non-functional stubs.
- **Volume surge and group churn:** N0n alone accounts for 25% of posted victims, and five groups that were absent last week now appear in the top ten.

---

## Article Analysis

---

### [1] US Power Giant NRG Reveals Customer Data Theft

| Field | Value |
|---|---|
| **Source** | SecurityWeek |
| **Published** | Mon, 07 Dec 2026 12:49:10 +0000 |
| **Severity** | 🟠 High |
| **URL** | [securityweek.com/us-power-giant-nrg-reveals-customer-data-theft/](https://www.securityweek.com/us-power-giant-nrg-reveals-customer-data-theft/) |

**Summary:** NRG Energy told the SEC on December 4 that attackers stole company data, including customer and prospect names, addresses and dates of birth. NRG serves about 8 million customers. LockBit listed subsidiary Direct Energy on its leak site on November 30 and threatens to publish data on December 15. NRG's filing does not mention ransomware, and the link between the two is unconfirmed.

**Severity Rationale:** A large energy provider with PII exposure and an active leak-site extortion deadline, though generation operations were not affected.

**Threat Actors:** LockBit

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1657](https://attack.mitre.org/techniques/T1657/) | Financial Theft | Impact |
| [T1567](https://attack.mitre.org/techniques/T1567/) | Exfiltration Over Web Service | Exfiltration |

**IOCs Extracted:**
_No IOCs extracted._

---

### [2] Medical Practice Network Hit by Ransomware: Data of Up to 225,000 Patients Affected

| Field | Value |
|---|---|
| **Source** | DataBreaches.Net |
| **Published** | Sun, 06 Dec 2026 13:49:56 +0000 |
| **Severity** | 🟠 High |
| **URL** | [databreaches.net/2026/12/06/medical-practice-network-hit-by-ransomware-…](https://databreaches.net/2026/12/06/medical-practice-network-hit-by-ransomware-data-of-up-to-225000-patients-affected/) |

**Summary:** Bavarian cybercrime prosecutors said on December 4 that a ransomware attack on the Sonnen-Gesundheitszentrum network may affect data on up to 225,000 patients. Investigators report extortion attempts but have not identified the perpetrator or confirmed whether data has been published. (Based on the RSS summary only.)

**Severity Rationale:** Large volume of sensitive patient data and active extortion in the healthcare sector.

**Threat Actors:** _None identified_

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact |

**IOCs Extracted:**
_No IOCs extracted._

---

### [3] Neural Override: The Evolution of a Python RAT That Uses AI to Plan Its Own Attacks and Target SCADA Systems

| Field | Value |
|---|---|
| **Source** | Unit 42 |
| **Published** | Wed, 02 Dec 2026 15:00:42 +0000 |
| **Severity** | 🟠 High |
| **URL** | [unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/) |

**Summary:** Unit 42 analyzed Neural Override, a Python Windows RAT controlled over Telegram. Every 300 seconds an autopilot loop sends host state to an LLM via the OpenRouter API (with local DialoGPT-medium as a fallback) and executes the returned attack plan, which can include ransomware, DDoS, credential theft and SCADA commands. Five builds appeared over a month, growing from 8 to 61 capabilities. About two-thirds of the code is stubs or defers to the LLM, and the SCADA module (`scada_commander.py`) has not been found.

**Severity Rationale:** Novel autonomous tooling with destructive and ICS-targeting intent, but of limited maturity and with no confirmed in-the-wild victims.

**Threat Actors:** _None identified_ (single operator reusing one Telegram bot token and OpenRouter key across all builds)

**MITRE ATT&CK Techniques:**
| ID | Technique | Tactic |
|---|---|---|
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact |
| [T1498](https://attack.mitre.org/techniques/T1498/) | Network Denial of Service | Impact |
| [T1102](https://attack.mitre.org/techniques/T1102/) | Web Service | Command and Control |
| [T1555](https://attack.mitre.org/techniques/T1555/) | Credentials from Password Stores | Credential Access |
| [T1082](https://attack.mitre.org/techniques/T1082/) | System Information Discovery | Discovery |

**IOCs Extracted:**
- **IPs:** _none_
- **Domains:** _none_
- **Hashes:** _none_
- **CVEs:** _none_
- **URLs:** _none_

_Source lists file hashes in truncated form; full values are in the original article._

---

### [4] U.K. to Ban Hospitals, Schools, and Critical Infrastructure From Paying Ransomware Gangs

| Field | Value |
|---|---|
| **Source** | The Hacker News |
| **Published** | Fri, 04 Dec 2026 12:38:57 +0530 |
| **Severity** | 🟡 Medium |
| **URL** | [thehackernews.com/2026/12/uk-to-ban-hospitals-schools-and.html](https://thehackernews.com/2026/12/uk-to-ban-hospitals-schools-and.html) |

**Summary:** The UK will bar public sector bodies and CNI providers from paying ransoms. Medium and large businesses must report attacks within 72 hours and file a detailed report after 28 days; others should notify within 24 hours of paying. £90 million will support SME defence. The article cites more than 1,100 ransomware attacks in November 2026 (up from 1,040 in October), led by N0n (124), The Gentlemen (116), INC (82), Qilin (78) and PixelLeaks (43). The US had 543 attacks, ahead of Canada (60), Germany (49), the UK (35) and India (31).

**Severity Rationale:** A policy development, with no direct technical threat, but it may change extortion dynamics.

**Threat Actors:** N0n, The Gentlemen, INC, Qilin, PixelLeaks (named as prolific groups)

**MITRE ATT&CK Techniques:**
_No techniques mapped._

**IOCs Extracted:**
_No IOCs extracted._

---

### [5] UK to enact ransomware payments ban for public sector and critical infrastructure

| Field | Value |
|---|---|
| **Source** | Cybersecurity Dive - Latest News |
| **Published** | Thu, 03 Dec 2026 10:47:02 -0500 |
| **Severity** | 🟡 Medium |
| **URL** | [cybersecuritydive.com/news/uk-ransomware-payments-ban-…](https://www.cybersecuritydive.com/news/uk-ransomware-payments-ban-public-sector-critical-infrastructure/876283/) |

**Summary:** Reports the same UK plan to ban ransom payments by public sector and CNI organisations and to require mandatory attack reporting for large and medium-sized businesses. (Based on the RSS summary only.)

**Severity Rationale:** Policy news with indirect effect on ransomware economics.

**Threat Actors:** _None identified_

**MITRE ATT&CK Techniques:**
_No techniques mapped._

**IOCs Extracted:**
_No IOCs extracted._

---

## Consolidated IOC Table

_No IOCs were extracted from this article set._

---

## MITRE ATT&CK Coverage

| ID | Technique | Tactic | Articles |
|---|---|---|---|
| [T1555](https://attack.mitre.org/techniques/T1555/) | Credentials from Password Stores | Credential Access | 3 |
| [T1102](https://attack.mitre.org/techniques/T1102/) | Web Service | Command and Control | 3 |
| [T1082](https://attack.mitre.org/techniques/T1082/) | System Information Discovery | Discovery | 3 |
| [T1567](https://attack.mitre.org/techniques/T1567/) | Exfiltration Over Web Service | Exfiltration | 1 |
| [T1486](https://attack.mitre.org/techniques/T1486/) | Data Encrypted for Impact | Impact | 2, 3 |
| [T1498](https://attack.mitre.org/techniques/T1498/) | Network Denial of Service | Impact | 3 |
| [T1657](https://attack.mitre.org/techniques/T1657/) | Financial Theft | Impact | 1 |

---

## Report Metadata

| Field | Value |
|---|---|
| **Skill Version** | threat-analysis v1.0 |
| **Feeds Searched** | 27 |
| **Articles Retrieved** | 5 |
| **Articles Analyzed** | 5 |
| **Articles Skipped** | 0 |
| **Report Generated** | 2026-12-07 13:47:57 UTC |
