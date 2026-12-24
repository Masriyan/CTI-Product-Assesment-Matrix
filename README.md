<p align="center">
  <img src="images/CTI%20Product%20Assessment%20Matrix.png" alt="CTI Product Assessment Matrix: A Practical Framework to Evaluate Cyber Threat Intelligence (CTI) Products" width="100%">
</p>

# 🛡️ CTI Product Assessment Matrix

> **An independent assessment matrix of enterprise Cyber Threat Intelligence (CTI) platforms and threat intelligence products on the market.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)
[![Edition](https://img.shields.io/badge/Edition-2026-red)](2026/)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-December%202026-blue)](CHANGELOG.md)
[![Products](https://img.shields.io/badge/Products-64-green)](2026/)
[![Methodology](https://img.shields.io/badge/Methodology-v3.0-black)](METHODOLOGY.md)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)](CONTRIBUTING.md)

---

## ⚠️ Important Disclaimer

**NOTICE:** This assessment matrix is based on **independent research** and publicly available information. This repository is:

- ❌ **NOT sponsored** by any vendor
- ❌ **NOT endorsed** by any company
- ❌ **NOT affiliated** with any of the products listed
- ✅ **FOR informational and educational purposes ONLY**

**Do your own due diligence and evaluation before selecting a CTI platform. Nothing here is professional advice or a product recommendation.** Product names and logos belong to their respective owners. Logos are shown only to identify products.

---

## 🆕 What's New in the 2026 Edition

| | Change |
|---|--------|
| 📅 | **All 64 products re-reviewed** for 2026: ownership, M&A, rebrands, analyst placements, AI/agentic launches ([CHANGELOG](CHANGELOG.md)) |
| ⚖️ | **Methodology v3.0**: 10 **weighted** criteria, a **weighted score (0–5)**, evidence-confidence levels, and a Δ vs 2025 column ([METHODOLOGY](METHODOLOGY.md)) |
| 🤖 | New criterion: **Agentic AI & Automation**, reflecting the 2026 shift from AI assistants to AI agents |
| 🏛️ | New criterion: **Vendor Viability & Sovereignty**, covering consolidation, sanctions, and data residency |
| 🆕 | A **2026 Snapshot** in every assessment: corporate status, sourced key developments, and a verdict |
| 📊 | Auto-generated **[Comparison Matrix](2026/COMPARISON-MATRIX.md)** that ranks all products |
| 🌐 | **[Market Landscape 2026](2026/MARKET-LANDSCAPE.md)**: first Gartner CTI Magic Quadrant, M&A wave, agentic AI, sovereignty |
| 🧭 | **[Evaluation Guide](EVALUATION-GUIDE.md)**: PIRs, re-weighting, PoC scorecard, due-diligence checklist |
| 🖼️ | Product icons for every product ([`images/icon/`](images/icon/)) |

**Notable 2026 changes:** Mandiant → *Google Threat Intelligence* · ThreatConnect → *a Dataminr company* · ThreatQuotient → *Securonix ThreatQ* · Cyberint → *Check Point External Risk Management* · Cybersixgill → *Bitsight CTI* · Microsoft Defender TI → *included in Defender XDR/Sentinel* · Trend Micro enterprise → *TrendAI* · LookingGlass → *ZeroFox* · Prevalent → *Mitratech*.

---

## 📊 What's Inside

Each assessment includes:

| Component | Description |
|-----------|-------------|
| **🆕 2026 Snapshot** | Corporate status, sourced 2025→2026 developments, verdict |
| **⭐ Capability Matrix** | 10 weighted criteria + weighted score + Δ vs 2025 |
| **📋 Feature Tables** | Feature availability across product tiers |
| **💰 Pricing Breakdown** | Pricing information with tier comparisons |
| **🔗 Integration Matrix** | Integrations by category (SIEM, SOAR, EDR, etc.) |
| **📊 Competitive Analysis** | Head-to-head comparisons with similar products |
| **⚡ Quick Decision Matrix** | Scenario-based guidance |
| **📚 Sources** | Analyst research, vendor docs, reviews, trade press |

---

## 📁 Repository Structure

```
CTI-Product-Assessment-Matrix/
│
├── README.md                    # This file
├── METHODOLOGY.md               # Scoring criteria, weights, evidence rules (v3.0)
├── EVALUATION-GUIDE.md          # How to turn the matrix into a buying decision
├── GLOSSARY.md                  # CTI terms and acronyms
├── CHANGELOG.md                 # Edition history
├── CONTRIBUTING.md              # Contribution guidelines & template
├── LICENSE.md                   # MIT License
│
├── images/
│   ├── CTI Product Assessment Matrix.png   # Banner
│   └── icon/                    # 128×128 product icons (<slug>.png)
│
├── scripts/
│   └── build_comparison.py      # Regenerates <year>/COMPARISON-MATRIX.md
│
├── 2026/                        # ✅ Current edition (64 products)
│   ├── README.md                # 2026 edition index
│   ├── COMPARISON-MATRIX.md     # Auto-generated ranking
│   ├── MARKET-LANDSCAPE.md      # 2026 market analysis
│   ├── tier1/ … tier6/          # Product assessments by tier
│   └── regional/
│
└── 2025/                        # 📦 Previous edition (archived, unchanged)
    ├── tier1/ … tier6/
    └── regional/
```

---

## 🏆 Product Categories & Listings (2026 Edition)

> **2026 Score** = weighted score out of 5 ([how it's calculated](METHODOLOGY.md)). Compare products **within** a tier. See the full **[Comparison Matrix](2026/COMPARISON-MATRIX.md)**.

### 🥇 Tier 1 - Major Enterprise Platforms (14)
*Comprehensive platforms from major cybersecurity vendors with extensive capabilities*

| # | | Product | Vendor / Owner (2026) | Key Strength | 2026 Score |
|---|:-:|---------|--------|--------------|:-----:|
| 1 | <img src="images/icon/recorded-future.png" width="24" height="24" alt=""> | [Recorded Future Intelligence Cloud](2026/tier1/recorded-future.md) | Recorded Future (Mastercard) | ML/AI-powered predictive intelligence | 4.60 |
| 2 | <img src="images/icon/mandiant.png" width="24" height="24" alt=""> | [Google Threat Intelligence (Mandiant)](2026/tier1/mandiant.md) | Google Cloud | APT intelligence from frontline IR | 4.50 |
| 3 | <img src="images/icon/crowdstrike-falcon.png" width="24" height="24" alt=""> | [CrowdStrike Falcon Intelligence](2026/tier1/crowdstrike-falcon.md) | CrowdStrike | Endpoint-integrated threat intelligence | 4.68 |
| 4 | <img src="images/icon/microsoft-defender-ti.png" width="24" height="24" alt=""> | [Microsoft Threat Intelligence (formerly Defender TI)](2026/tier1/microsoft-defender-ti.md) | Microsoft | Microsoft ecosystem integration | 4.21 |
| 5 | <img src="images/icon/palo-alto-cortex.png" width="24" height="24" alt=""> | [Palo Alto Networks Cortex XSOAR Threat Intelligence Management](2026/tier1/palo-alto-cortex.md) | Palo Alto Networks | SOAR-integrated intelligence | 4.15 |
| 6 | <img src="images/icon/ibm-xforce.png" width="24" height="24" alt=""> | [IBM X-Force Threat Intelligence](2026/tier1/ibm-xforce.md) | IBM | Enterprise security integration | 3.83 |
| 7 | <img src="images/icon/cisco-talos.png" width="24" height="24" alt=""> | [Cisco Talos Intelligence](2026/tier1/cisco-talos.md) | Cisco | Network-level threat intelligence | 4.08 |
| 8 | <img src="images/icon/trellix.png" width="24" height="24" alt=""> | [Trellix Threat Intelligence](2026/tier1/trellix.md) | Trellix | McAfee + FireEye combined intelligence | 3.73 |
| 9 | <img src="images/icon/fortinet-fortiguard.png" width="24" height="24" alt=""> | [Fortinet FortiGuard Threat Intelligence](2026/tier1/fortinet-fortiguard.md) | Fortinet | Security Fabric integration | 4.26 |
| 10 | <img src="images/icon/checkpoint-threatcloud.png" width="24" height="24" alt=""> | [Check Point ThreatCloud](2026/tier1/checkpoint-threatcloud.md) | Check Point | Collaborative intelligence network | 4.34 |
| 11 | <img src="images/icon/trend-micro.png" width="24" height="24" alt=""> | [TrendAI (Trend Micro) Threat Intelligence](2026/tier1/trend-micro.md) | Trend Micro (TrendAI) | APAC threat coverage | 3.83 |
| 12 | <img src="images/icon/symantec-broadcom.png" width="24" height="24" alt=""> | [Symantec/Broadcom Threat Intelligence](2026/tier1/symantec-broadcom.md) | Broadcom | Enterprise endpoint intelligence | 3.15 |
| 13 | <img src="images/icon/kaspersky.png" width="24" height="24" alt=""> | [Kaspersky Threat Intelligence](2026/tier1/kaspersky.md) | Kaspersky | APT and ICS/SCADA intelligence | 3.68 |
| 14 | <img src="images/icon/sentinelone.png" width="24" height="24" alt=""> | [SentinelOne Singularity Threat Intelligence](2026/tier1/sentinelone.md) | SentinelOne | AI-powered XDR intelligence | 4.20 |

### 🥈 Tier 2 - Specialized CTI Platforms (15)
*Purpose-built threat intelligence platforms with deep CTI functionality*

| # | | Product | Vendor / Owner (2026) | Key Strength | 2026 Score |
|---|:-:|---------|--------|--------------|:-----:|
| 1 | <img src="images/icon/anomali-threatstream.png" width="24" height="24" alt=""> | [Anomali ThreatStream](2026/tier2/anomali-threatstream.md) | Anomali | TIP aggregation and normalization | 4.12 |
| 2 | <img src="images/icon/threatquotient.png" width="24" height="24" alt=""> | [Securonix ThreatQ (ThreatQuotient)](2026/tier2/threatquotient.md) | Securonix | Threat prioritization engine | 4.23 |
| 3 | <img src="images/icon/threatconnect.png" width="24" height="24" alt=""> | [ThreatConnect (a Dataminr company)](2026/tier2/threatconnect.md) | Dataminr | Intelligence-driven security operations | 4.07 |
| 4 | <img src="images/icon/intel471.png" width="24" height="24" alt=""> | [Intel 471 TITAN](2026/tier2/intel471.md) | Intel 471 | Deep/dark web cybercrime intelligence | 3.83 |
| 5 | <img src="images/icon/flashpoint.png" width="24" height="24" alt=""> | [Flashpoint](2026/tier2/flashpoint.md) | Flashpoint | Illicit community monitoring | 4.28 |
| 6 | <img src="images/icon/cyfirma.png" width="24" height="24" alt=""> | [CYFIRMA DeCYFIR](2026/tier2/cyfirma.md) | CYFIRMA | Predictive threat intelligence | 3.98 |
| 7 | <img src="images/icon/group-ib.png" width="24" height="24" alt=""> | [Group-IB Threat Intelligence & Attribution](2026/tier2/group-ib.md) | Group-IB | APT investigation and attribution | 4.06 |
| 8 | <img src="images/icon/kela.png" width="24" height="24" alt=""> | [KELA Cyber Intelligence Platform](2026/tier2/kela.md) | KELA | Ransomware ecosystem monitoring | 3.88 |
| 9 | <img src="images/icon/eclecticiq.png" width="24" height="24" alt=""> | [EclecticIQ Intelligence Center](2026/tier2/eclecticiq.md) | EclecticIQ | Analyst-centric intelligence platform | 3.57 |
| 10 | <img src="images/icon/cyware.png" width="24" height="24" alt=""> | [Cyware CTIX (Cyber Threat Intelligence eXchange)](2026/tier2/cyware.md) | Cyware | Intelligence sharing and collaboration | 4.22 |
| 11 | <img src="images/icon/analyst1.png" width="24" height="24" alt=""> | [Analyst1](2026/tier2/analyst1.md) | Analyst1 | Evidence-based threat actor profiling | 3.92 |
| 12 | <img src="images/icon/silobreaker.png" width="24" height="24" alt=""> | [Silobreaker](2026/tier2/silobreaker.md) | Silobreaker | OSINT aggregation and analysis | 4.00 |
| 13 | <img src="images/icon/sekoia.png" width="24" height="24" alt=""> | [SEKOIA.IO XDR & Threat Intelligence](2026/tier2/sekoia.md) | Sekoia.io | European XDR + CTI platform | 3.90 |
| 14 | <img src="images/icon/resecurity.png" width="24" height="24" alt=""> | [Resecurity Context](2026/tier2/resecurity.md) | Resecurity | Dark web and credential intelligence | 3.70 |
| 15 | <img src="images/icon/socradar.png" width="24" height="24" alt=""> | [SOCRadar Extended Threat Intelligence (XTI)](2026/tier2/socradar.md) | SOCRadar | External threat landscape management | 4.22 |

### 🥉 Tier 3 - Digital Risk Protection & CTI (9)
*External threat monitoring and digital risk protection platforms*

| # | | Product | Vendor / Owner (2026) | Key Strength | 2026 Score |
|---|:-:|---------|--------|--------------|:-----:|
| 1 | <img src="images/icon/zerofox.png" width="24" height="24" alt=""> | [ZeroFox Digital Risk Protection](2026/tier3/zerofox.md) | ZeroFox | Social media threat protection | 3.86 |
| 2 | <img src="images/icon/digital-shadows.png" width="24" height="24" alt=""> | [Digital Shadows (ReliaQuest GreyMatter DRP)](2026/tier3/digital-shadows.md) | ReliaQuest | Digital risk protection | 4.23 |
| 3 | <img src="images/icon/cyberint.png" width="24" height="24" alt=""> | [Check Point External Risk Management (formerly Cyberint Argos)](2026/tier3/cyberint.md) | Check Point | External threat intelligence | 4.10 |
| 4 | <img src="images/icon/cyble.png" width="24" height="24" alt=""> | [Cyble Vision](2026/tier3/cyble.md) | Cyble | Ransomware and data breach intelligence | 4.42 |
| 5 | <img src="images/icon/cloudsek.png" width="24" height="24" alt=""> | [CloudSEK XVigil](2026/tier3/cloudsek.md) | CloudSEK | AI-powered digital risk monitoring | 4.08 |
| 6 | <img src="images/icon/brandefense.png" width="24" height="24" alt=""> | [Brandefense Digital Asset Protection Platform (DAPP)](2026/tier3/brandefense.md) | Brandefense | Digital asset protection | 3.80 |
| 7 | <img src="images/icon/searchlight.png" width="24" height="24" alt=""> | [Searchlight Cyber DarkIQ™](2026/tier3/searchlight.md) | Searchlight | Dark web intelligence | 3.98 |
| 8 | <img src="images/icon/flare.png" width="24" height="24" alt=""> | [Flare Threat Exposure Management](2026/tier3/flare.md) | Flare | SMB-focused threat exposure | 4.00 |
| 9 | <img src="images/icon/cybersixgill.png" width="24" height="24" alt=""> | [Bitsight Cyber Threat Intelligence (formerly Cybersixgill)](2026/tier3/cybersixgill.md) | Bitsight | Autonomous cybercrime intelligence | 4.30 |

### 🆔 Tier 4 - Identity/Credential Intelligence (3)
*Specialized platforms for credential compromise and identity threats*

| # | | Product | Vendor / Owner (2026) | Key Strength | 2026 Score |
|---|:-:|---------|--------|--------------|:-----:|
| 1 | <img src="images/icon/spycloud.png" width="24" height="24" alt=""> | [SpyCloud Account Takeover Prevention](2026/tier4/spycloud.md) | SpyCloud | Account takeover prevention | 4.50 |
| 2 | <img src="images/icon/constella.png" width="24" height="24" alt=""> | [Constella Intelligence](2026/tier4/constella.md) | Constella | Credential exposure monitoring | 3.83 |
| 3 | <img src="images/icon/hudson-rock.png" width="24" height="24" alt=""> | [Hudson Rock Cavalier](2026/tier4/hudson-rock.md) | Hudson Rock | Infostealer malware intelligence | 4.00 |

### 🔍 Tier 5 - Attack Surface & Exposure (6)
*Attack surface management, security ratings and third-party risk platforms*

| # | | Product | Vendor / Owner (2026) | Key Strength | 2026 Score |
|---|:-:|---------|--------|--------------|:-----:|
| 1 | <img src="images/icon/bitsight.png" width="24" height="24" alt=""> | [BitSight Security Ratings](2026/tier5/bitsight.md) | Bitsight | Security ratings and TPRM | 4.10 |
| 2 | <img src="images/icon/securityscorecard.png" width="24" height="24" alt=""> | [SecurityScorecard](2026/tier5/securityscorecard.md) | SecurityScorecard | Continuous security ratings | 4.32 |
| 3 | <img src="images/icon/outpost24.png" width="24" height="24" alt=""> | [Outpost24 Cyber Threat Intelligence (formerly Blueliv)](2026/tier5/outpost24.md) | Outpost24 | Vulnerability + threat intelligence | 3.85 |
| 4 | <img src="images/icon/rapid7-threat-command.png" width="24" height="24" alt=""> | [Rapid7 Intelligence Hub & Threat Command](2026/tier5/rapid7-threat-command.md) | Rapid7 | External threat intelligence | 4.07 |
| 5 | <img src="images/icon/lookingglass.png" width="24" height="24" alt=""> | [LookingGlass (a ZeroFox company)](2026/tier5/lookingglass.md) | ZeroFox | ICS/SCADA threat intelligence | 3.33 |
| 6 | <img src="images/icon/prevalent.png" width="24" height="24" alt=""> | [Mitratech Prevalent TPRM](2026/tier5/prevalent.md) | Mitratech | Third-party risk management | 3.92 |

### ⚙️ Tier 6 - Specialized/Niche (12)
*Focused solutions for specific intelligence domains*

| # | | Product | Vendor / Owner (2026) | Key Strength | 2026 Score |
|---|:-:|---------|--------|--------------|:-----:|
| 1 | <img src="images/icon/cofense.png" width="24" height="24" alt=""> | [Cofense Intelligence](2026/tier6/cofense.md) | Cofense | Phishing intelligence | 4.15 |
| 2 | <img src="images/icon/proofpoint.png" width="24" height="24" alt=""> | [Proofpoint Emerging Threats Intelligence](2026/tier6/proofpoint.md) | Proofpoint | Network security rules | 4.12 |
| 3 | <img src="images/icon/domaintools.png" width="24" height="24" alt=""> | [DomainTools](2026/tier6/domaintools.md) | DomainTools | Domain and DNS intelligence | 4.10 |
| 4 | <img src="images/icon/reversinglabs.png" width="24" height="24" alt=""> | [ReversingLabs TitaniumCloud](2026/tier6/reversinglabs.md) | ReversingLabs | File reputation and malware analysis | 4.23 |
| 5 | <img src="images/icon/team-cymru.png" width="24" height="24" alt=""> | [Team Cymru](2026/tier6/team-cymru.md) | Team Cymru | Network flow intelligence | 3.71 |
| 6 | <img src="images/icon/farsight.png" width="24" height="24" alt=""> | [Farsight DNSDB (DomainTools)](2026/tier6/farsight.md) | DomainTools | Passive DNS database | 3.93 |
| 7 | <img src="images/icon/greynoise.png" width="24" height="24" alt=""> | [GreyNoise Intelligence](2026/tier6/greynoise.md) | GreyNoise | Internet noise filtering | 4.24 |
| 8 | <img src="images/icon/censys.png" width="24" height="24" alt=""> | [Censys Attack Surface Management](2026/tier6/censys.md) | Censys | Internet-wide asset discovery | 4.00 |
| 9 | <img src="images/icon/shodan.png" width="24" height="24" alt=""> | [Shodan Enterprise](2026/tier6/shodan.md) | Shodan | IoT and ICS device discovery | 3.44 |
| 10 | <img src="images/icon/polyswarm.png" width="24" height="24" alt=""> | [PolySwarm](2026/tier6/polyswarm.md) | PolySwarm | Multi-engine malware scanning | 3.65 |
| 11 | <img src="images/icon/dataminr.png" width="24" height="24" alt=""> | [Dataminr](2026/tier6/dataminr.md) | Dataminr | Real-time event detection | 4.00 |
| 12 | <img src="images/icon/nisos.png" width="24" height="24" alt=""> | [Nisos](2026/tier6/nisos.md) | Nisos | Managed intelligence services | 2.94 |

### 🌏 Regional Players (5)
*Leading regional CTI providers with local expertise*

| # | | Product | Region | Key Strength | 2026 Score |
|---|:-:|---------|--------|--------------|:-----:|
| 1 | <img src="images/icon/s2w-quaxar.png" width="24" height="24" alt=""> | [S2W QUAXAR (South Korea)](2026/regional/s2w-quaxar.md) | South Korea | North Korean threat actor expertise | 3.38 |
| 2 | <img src="images/icon/threatbook.png" width="24" height="24" alt=""> | [ThreatBook (微步在线) (China)](2026/regional/threatbook.md) | China | Chinese threat landscape | 4.02 |
| 3 | <img src="images/icon/qax.png" width="24" height="24" alt=""> | [Qi An Xin / QAX CTI (China)](2026/regional/qax.md) | China | Chinese government/SOE focus | 3.88 |
| 4 | <img src="images/icon/nsfocus.png" width="24" height="24" alt=""> | [NSFOCUS CTI (China)](2026/regional/nsfocus.md) | China | Network security intelligence | 3.33 |
| 5 | <img src="images/icon/gatewatcher.png" width="24" height="24" alt=""> | [Gatewatcher CTI (France)](2026/regional/gatewatcher.md) | France | European NDR + CTI | 3.68 |

> 📦 Looking for last year's assessments? See the **[2025 edition](2025/)**.

---

## 📖 How to Use This Repository

### For Security Teams
1. **Write your PIRs first** with the [Evaluation Guide](EVALUATION-GUIDE.md)
2. **Browse by tier**: Tier 1 for comprehensive platforms, specialized tiers for specific needs
3. **Check the 2026 Snapshot** in each file for ownership changes and the verdict
4. **Re-weight the [Comparison Matrix](2026/COMPARISON-MATRIX.md)** to your priorities
5. **Run a PoC** with the scorecard, and verify claims with the cited sources

### For Vendors
- Review your product assessment for accuracy
- Submit corrections with public sources via issues or pull requests
- See [CONTRIBUTING.md](CONTRIBUTING.md) for vendor participation guidelines

### For Researchers
- Year-over-year comparison (2025 → 2026) with per-criterion deltas
- Market consolidation and analyst-placement tracking ([Market Landscape](2026/MARKET-LANDSCAPE.md))

---

## 🎓 Assessment Methodology (summary)

| Criterion | Weight |
|-----------|-------:|
| Threat Intelligence Coverage | 20% |
| Integration Ecosystem | 12% |
| Agentic AI & Automation 🆕 | 10% |
| API Quality | 10% |
| Pricing (inverse, value) | 10% |
| Vendor Viability & Sovereignty 🆕 | 10% |
| Machine Learning/AI | 8% |
| Customer Support | 8% |
| User Interface | 7% |
| Deployment Speed | 5% |

Every rating change carries a cited reason. Vendor-reported claims are labeled. Each product has an **evidence-confidence** level (High/Medium/Low). Full details: **[METHODOLOGY.md](METHODOLOGY.md)**.

### Objectivity Standards
- No vendor sponsorship or payment
- Balanced presentation of strengths and limitations
- Multiple-source verification
- Clear citation of all claims

---

## 🤝 Contributing

We welcome contributions from the security community. See [CONTRIBUTING.md](CONTRIBUTING.md).

**Quick Contribution Checklist:**
- [ ] Based on verifiable, public information
- [ ] Rating changes include a cited `**2026:**` reason
- [ ] Maintains a neutral, objective tone
- [ ] Follows the 2026 template (Snapshot + 10-criterion matrix)
- [ ] Ran `python3 scripts/build_comparison.py` after changing ratings

---

## 📊 Repository Statistics

| Metric | 2026 | 2025 |
|--------|-----:|-----:|
| **Total Products Assessed** | 64 | 64 |
| **Tier 1 (Enterprise)** | 14 | 14 |
| **Tier 2 (Specialized)** | 15 | 15 |
| **Tier 3 (Digital Risk)** | 9 | 9 |
| **Tier 4 (Identity/Credential)** | 3 | 3 |
| **Tier 5 (Attack Surface)** | 6 | 6 |
| **Tier 6 (Specialized/Niche)** | 12 | 12 |
| **Regional Players** | 5 | 5 |
| **Scoring criteria** | 10 (weighted) | 8 |
| **Products with ownership/brand change since 2025 edition** | 11 | — |

---

## 📜 License

This project is licensed under the MIT License. See [LICENSE.md](LICENSE.md) for details.

### Additional Terms
- All product names, logos, and brands are property of their respective owners
- Icons are vendor favicons, used only to identify products (nominative use)
- No endorsement or affiliation with any vendor is implied
- Information is provided for educational purposes only

---

## 📞 Contact & Feedback

- **Issues**: Report inaccuracies or suggest improvements via [GitHub Issues](https://github.com/Masriyan/CTI-Product-Assesment-Matrix/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Masriyan/CTI-Product-Assesment-Matrix/discussions)
- **Pull Requests**: Submit updates via pull requests

---

## 📅 Update Schedule

- **Quarterly Reviews**: Major updates every quarter
- **Ad-hoc Updates**: Significant product changes, acquisitions, or rebrandings
- **Annual Edition**: A new `<year>/` folder each December. Previous editions are archived unchanged
- **Last Major Update**: December 2026 (2026 edition)

---

<p align="center">
  <strong>⭐ If you find this repository useful, please consider giving it a star! ⭐</strong>
</p>

<p align="center">
  Made with ❤️ by the Security Community | Last Updated: December 2026
</p>
