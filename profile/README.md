<div align="center">

<img src="https://raw.githubusercontent.com/urldate/.github/main/profile/banner.svg" alt="urldate — open domain intelligence" width="100%">

<br>

<a href="https://github.com/urldate/active-blocklists"><img src="https://img.shields.io/badge/ACTIVE%20DOMAINS-4%2C394%2C157-22d3ee?style=flat-square&labelColor=0b1226" alt="4,394,157 active domains"></a>
<img src="https://img.shields.io/badge/CATEGORIES-20-a855f7?style=flat-square&labelColor=0b1226" alt="20 categories">
<img src="https://img.shields.io/badge/FORMAT-txt%20%C2%B7%20one%20per%20line-67e8f9?style=flat-square&labelColor=0b1226" alt="txt format">
<img src="https://img.shields.io/badge/USE-research%20%26%20education-818cf8?style=flat-square&labelColor=0b1226" alt="research and education">

<br>

### Finding URLs on the internet — and sharing them clean.
**Curated, de-duplicated, DNS-verified domain lists for research, filtering and education.**

</div>

---

## What we do

| | |
|---|---|
| **Collect** | Aggregate open, public blocklists from universities, security projects and community maintainers. |
| **Clean** | Lowercase every domain, drop duplicates globally, strip hosts prefixes and comments. |
| **Verify** | Query each domain against public DNS and keep only the ones that still resolve. |
| **Publish** | Ship plain text files — one domain per line — free to download, audit and reuse. |

No paywalls, no tracking, no dead-list padding. If a domain no longer resolves, it does not get published.

---

## Featured repository

<div align="center">

<a href="https://github.com/urldate/active-blocklists">
<img src="https://img.shields.io/badge/urldate%20%2F%20active--blocklists-22d3ee?style=flat-square&logo=github&labelColor=0b1226" alt="active-blocklists">
</a>

</div>

> **Active domain blocklists by category.** Only domains that still respond in DNS are included, so every list is a live snapshot rather than a historical archive.

```text
https://raw.githubusercontent.com/urldate/active-blocklists/main/active/malware.txt
https://raw.githubusercontent.com/urldate/active-blocklists/main/active/phishing.txt
https://raw.githubusercontent.com/urldate/active-blocklists/main/active/piracy.txt
```

---

## Everything we publish

<div align="center">

| Category | Active domains | Category | Active domains |
|---|---:|:---|--:|
| [Ads & Adware](https://github.com/urldate/active-blocklists/blob/main/active/ads.txt) | 426,019 | [Malware & Botnets](https://github.com/urldate/active-blocklists/blob/main/active/malware.txt) | 1,243,609 |
| [Adult Content](https://github.com/urldate/active-blocklists/blob/main/active/adult.txt) | 908,032 | [Movie & Streaming Piracy](https://github.com/urldate/active-blocklists/blob/main/active/movies.txt) | 3,586 |
| [Crypto Mining](https://github.com/urldate/active-blocklists/blob/main/active/crypto-mining.txt) | 149 | [Music Piracy](https://github.com/urldate/active-blocklists/blob/main/active/music.txt) | 54 |
| [Direct Download](https://github.com/urldate/active-blocklists/blob/main/active/downloads.txt) | 3,114 | [Phishing](https://github.com/urldate/active-blocklists/blob/main/active/phishing.txt) | 141,393 |
| [Drugs & Narcotics](https://github.com/urldate/active-blocklists/blob/main/active/drugs.txt) | 5,608 | [Piracy & Torrents](https://github.com/urldate/active-blocklists/blob/main/active/piracy.txt) | 4,875 |
| [File Hosting](https://github.com/urldate/active-blocklists/blob/main/active/file-hosting.txt) | 689 | [Ransomware](https://github.com/urldate/active-blocklists/blob/main/active/ransomware.txt) | 49 |
| [Forums & Boards](https://github.com/urldate/active-blocklists/blob/main/active/forums.txt) | 142 | [Scams & Fraud](https://github.com/urldate/active-blocklists/blob/main/active/scam.txt) | 6,345 |
| [Gambling](https://github.com/urldate/active-blocklists/blob/main/active/gambling.txt) | 342,237 | [Social Media](https://github.com/urldate/active-blocklists/blob/main/active/social.txt) | 68,223 |
| [Government Censorship](https://github.com/urldate/active-blocklists/blob/main/active/government-censorship.txt) | 1,115,112 | [Software / Warez](https://github.com/urldate/active-blocklists/blob/main/active/software.txt) | 959 |
| [Leaks & Hacking](https://github.com/urldate/active-blocklists/blob/main/active/leaks.txt) | 101 | [Tracking & Telemetry](https://github.com/urldate/active-blocklists/blob/main/active/tracking.txt) | 123,861 |

</div>

---

## How "active" is decided

```
domain ──► DNS query ──► A record? ──► published
                      └─ NXDOMAIN / no data / timeout ──► dropped
```

Every entry in every file answered a real DNS query at scan time. That makes the lists
useful for filtering today, and useful for research tomorrow — the difference between a
published file and the next scan shows how fast domains appear and vanish.

---

## Sources we build on

We stand on the work of open blocklist maintainers:

[UT1 / Université Toulouse 1 Capitole](https://dsi.ut-capitole.fr/blacklists/) ·
[The Block List Project](https://github.com/blocklistproject/Lists) ·
[StevenBlack/hosts](https://github.com/StevenBlack/hosts) ·
[AdGuard](https://github.com/AdguardTeam/AdguardFilters) ·
[EasyList](https://easylist.to/) ·
[OISD](https://oisd.nl/) ·
[Peter Lowe](https://pgl.yoyo.org/adservers/) ·
[URLhaus](https://urlhaus.abuse.ch/) ·
[Phishing Army](https://phishing.army/) ·
[hagezi/dns-blocklists](https://github.com/hagezi/dns-blocklists) ·
[NextDNS piracy mirror](https://github.com/emtee40/piracy-blocklists-NextDNS) ·
[ezoblocker](https://github.com/ezoblocker/ezoblocker.app)

---

<div align="center">

**Educational and research use only.** These lists document publicly reported blocked,
malicious and censored domains. Nothing here links to illegal content, and nothing here
is a recommendation to visit it.

<sub>Maintained as an open reference · last data refresh 2026-12-09</sub>

</div>
