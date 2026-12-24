# 🎓 Assessment Methodology (v3.0 · 2026)

This document defines how every product in the **2026 edition** is researched, rated, and scored. The 2025 edition used v2.0 (8 unweighted criteria), and its files are kept unchanged under [`2025/`](2025/).

---

## 1. Scope & Inclusion

A product is included if it meets **at least one** of these conditions:
- 50+ enterprise customers, **or**
- Inclusion in a major analyst evaluation (Gartner, Forrester, IDC, QKS, Frost & Sullivan, GigaOm), **or**
- Clear regional leadership (Regional Players tier)

It must also have enough **public information** for an evidence-based assessment.

When a product is acquired or rebranded, it **keeps its file and slug**. The 2026 title, corporate status, and website reflect the new owner (for example `tier3/cybersixgill.md` → *Bitsight Cyber Threat Intelligence*). This keeps links and year-over-year comparison stable.

### Tiers
| Tier | Definition |
|------|------------|
| **Tier 1** | Major enterprise security vendors with broad, platform-native intelligence |
| **Tier 2** | Purpose-built CTI platforms and TIPs |
| **Tier 3** | Digital risk protection (DRP) and external threat protection |
| **Tier 4** | Identity and credential exposure intelligence |
| **Tier 5** | Attack surface, exposure, ratings, and third-party risk |
| **Tier 6** | Specialized and niche data sources (DNS, NetFlow, files, phishing, scanning) |
| **Regional** | Leaders with strong regional collection and context |

A tier describes **what kind of problem a product solves**. It is not a quality ranking.

---

## 2. Scoring Criteria & Weights

Each criterion is rated **1–5 ⭐**. The weighted score is `Σ (weight × rating)` and ranges from 1.00 to 5.00.

| # | Criterion | Weight | What a ⭐⭐⭐⭐⭐ looks like |
|---|-----------|-------:|---------------------------|
| 1 | **Threat Intelligence Coverage** | 20% | Broad and deep collection (technical, underground, HUMINT, telemetry). Global, with strong regional depth |
| 2 | **Machine Learning/AI** | 8% | ML/AI that measurably improves enrichment, scoring, classification, and summarization |
| 3 | **Agentic AI & Automation** 🆕 | 10% | Production AI agents that investigate, hunt, or respond with configurable autonomy. MCP or agent APIs for customer-run agents |
| 4 | **Integration Ecosystem** | 12% | Native, maintained connectors across SIEM, SOAR, XDR, TIP, ITSM, and cloud |
| 5 | **User Interface** | 7% | Fast analyst workflows, executive views, low learning curve |
| 6 | **API Quality** | 10% | Complete, documented, versioned API. STIX/TAXII. SDKs. Sensible rate limits |
| 7 | **Pricing** *(inverse)* | 10% | High value for cost (more ⭐ = more affordable for the capability delivered) |
| 8 | **Customer Support** | 8% | Responsive, expert, analyst access, regional coverage |
| 9 | **Deployment Speed** | 5% | Time-to-value measured in days, not quarters |
| 10 | **Vendor Viability & Sovereignty** 🆕 | 10% | Financially durable owner, clear roadmap after M&A, low geopolitical, regulatory, and data-residency friction for the target buyer |

### Why the two new criteria?
- **Agentic AI & Automation:** In 2026 the market moved from AI chat assistants to AI agents. Examples include CrowdStrike Charlotte Agentic SOAR, SentinelOne Purple AI Agentic Investigation, Recorded Future Autonomous Threat Operations and its MCP server, and Securonix's Threat Research Agent. Adversaries moved the same way: Google GTIG reports agentic attack tooling crossing a significant threshold. Buyers now need to compare these capabilities directly.
- **Vendor Viability & Sovereignty:** 2024–2026 brought heavy consolidation. Recorded Future went to Mastercard, ThreatConnect to Dataminr, Cybersixgill to Bitsight, Cyberint to Check Point, ThreatQuotient to Securonix, LookingGlass to ZeroFox, and Wiz to Google. Sanctions and sovereignty also became procurement gates, for example the US Kaspersky ban and export-control exposure for China-based vendors. Who owns the product, and where it is legally based, now affects risk.

### 2025 → 2026 comparison
Each 2026 file shows a **Δ vs 2025** column for the original 8 criteria, plus a **2025 baseline** score. The baseline is the 2025 ratings averaged with the v3.0 weights of those 8 criteria. Many niche or regional products score *lower* in 2026 even when nothing in the product got worse. That is because the two new criteria reward agentic depth and vendor scale. Read the per-criterion Δ, not only the total.

---

## 3. Rating Rules

1. **Evidence first.** A rating changes from the previous edition only when there is a cited reason. The reason appears in the Notes cell as `**2026:** …`.
2. **No change without evidence.** If a 2026 review finds nothing material, the 2025 rating is carried forward and the snapshot says so explicitly.
3. **Vendor-reported vs. independent.** Vendor claims (customer counts, usage metrics, self-announced analyst placements) are labeled *vendor-reported*.
4. **Pricing** uses public list prices, marketplace listings, or clearly marked estimates. No confidential quotes are used.
5. **Analyst placements** cite the analyst abstract where possible. Paywalled full reports are not reproduced.

### Evidence Confidence (not scored)
| Level | Meaning |
|-------|---------|
| **High** | Several independent or primary sources (analyst abstracts, filings, primary press releases) confirm the 2026 picture |
| **Medium** | Primary vendor sources plus at least one secondary source. Some details not independently verified |
| **Low** | Little public 2026 information. Ratings mostly carried forward from 2025. Verify in a PoC |

---

## 4. Source Hierarchy

| Priority | Source Type |
|----------|-------------|
| **1** | Analyst research (Gartner, Forrester, IDC), regulatory and government filings (SEC 8-K/10-Q, BIS), vendor documentation |
| **2** | Primary press releases, peer-review platforms (Gartner Peer Insights, G2), reputable trade press (SecurityWeek, Dark Reading, Help Net Security, Infosecurity) |
| **3** | Aggregators (CB Insights, Tracxn), conference talks, blogs. Used to support other sources, never as the only source for a rating change |

Unconfirmed single-source claims are either excluded or flagged as unverified. Example: one aggregator reported a Microsoft acquisition of Cyware, and the Cyware file flags it rather than treating it as fact.

---

## 5. Document Structure (2026 template)

Every 2026 assessment contains:
1. Header with product icon, edition banner, score, confidence, and a link to the 2025 edition
2. 📋 Overview
3. **🆕 2026 Snapshot**: corporate status, key developments with sources, and a 2026 verdict
4. 🎯 Capability Matrix: 10 weighted criteria with a Δ vs 2025 column
5. The remaining sections of the full or condensed template (see [CONTRIBUTING.md](CONTRIBUTING.md))

[`2026/COMPARISON-MATRIX.md`](2026/COMPARISON-MATRIX.md) is generated from the capability matrices by `python3 scripts/build_comparison.py 2026`. The script holds a copy of the weights above, so keep the two in sync.

---

## 6. Limitations

- This is desk research from public information. It is **not** hands-on lab testing.
- Analyst placements are used as *one* input. Paywalled report content is not reproduced.
- Scores reflect a *generic* enterprise buyer. Re-weight the criteria for your own needs with the [Evaluation Guide](EVALUATION-GUIDE.md).
- Information dates from the review period ending **December 2026**.

**Independence:** No vendor sponsorship, payment, or review rights. See the disclaimer in [README.md](README.md).
