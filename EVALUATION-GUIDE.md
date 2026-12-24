# 🧭 CTI Evaluation Guide: From Shortlist to Contract

The matrix ranks products against a *generic* buyer. This guide helps you turn it into a decision for **your** organization.

---

## 1. Define Intelligence Requirements First (PIRs)

Write 5–10 **Priority Intelligence Requirements** before you look at vendors. For example:

| # | Example PIR | Typical product type |
|---|-------------|----------------------|
| 1 | Which threat actors target our sector and region, and with what TTPs? | Tier 1 / Tier 2 |
| 2 | Are our credentials, sessions, or data being sold or leaked? | Tier 3 / Tier 4 |
| 3 | Is our brand, are our executives, or are our domains being impersonated (including deepfakes)? | Tier 3 |
| 4 | Which of our exposed vulnerabilities are being actively exploited? | Tier 1 / Tier 5 |
| 5 | What is the cyber risk of our critical suppliers? | Tier 5 |
| 6 | Is this IP, domain, or file malicious, or just background noise? | Tier 6 |

> Most mature programs combine one **core platform** (Tier 1/2), one **exposure/DRP** source (Tier 3/4/5), and 1–3 **niche enrichment** sources (Tier 6).

---

## 2. Re-weight the Matrix

Copy the weights from [METHODOLOGY.md](METHODOLOGY.md) and adjust them to your context:

| Buyer profile | Increase | Decrease |
|---------------|----------|----------|
| Lean SOC / mid-market | Deployment Speed, Pricing, UI | API Quality |
| Mature CTI team / MSSP | Coverage, API Quality, Integration | UI |
| Highly automated SOC | Agentic AI & Automation, Integration, API | Support |
| Government / regulated / sovereign | Vendor Viability & Sovereignty, Support | Pricing |
| APAC-headquartered | Coverage (regional), Support (time zone) | — |

Rescore with `Σ (your_weight × rating)` using the ratings in [`2026/COMPARISON-MATRIX.md`](2026/COMPARISON-MATRIX.md).

---

## 3. Proof-of-Concept (PoC) Scorecard

Run a **30-day PoC with 2–3 finalists**, all against the **same** scope.

| Test | Metric | Target |
|------|--------|--------|
| **Relevance** | % of alerts mapped to your PIRs | > 60% |
| **Signal-to-noise** | True-positive rate of top-100 alerts | > 70% |
| **Timeliness** | Median lead time vs. your internal detection or public disclosure | Positive lead time |
| **Unique value** | % of findings not seen by your existing sources | > 25% |
| **Coverage of your region** | Findings in local languages and markets | Qualitative |
| **Integration** | Time to working SIEM/SOAR connector | < 5 days |
| **API** | Rate limits, bulk export, STIX 2.1, docs quality | Pass/Fail |
| **Agentic AI** | Agent accuracy on 10 scripted analyst questions. Hallucination rate | ≥ 8/10, 0 fabricated IOCs |
| **Takedowns** (DRP) | Median time to takedown | < 48 h |
| **Support** | Time to analyst response | < 1 business day |

Use the same seed data with every vendor: your domains, brands, executive names, IP ranges, and 10 historical incidents.

---

## 4. Due-Diligence Checklist

### Commercial & Viability
- [ ] Who owns the vendor today? Is a deal pending? (Check the 🆕 2026 Snapshot.)
- [ ] Is there a written roadmap commitment for the product after an acquisition?
- [ ] Price protection on renewal (cap at X%). Rights to exit on change of control.

### Legal, Sovereignty & Compliance
- [ ] Legal jurisdiction of the vendor and its parent. Any sanctions or export-control exposure?
- [ ] Data residency for your data (seed lists, logs, queries).
- [ ] Sector rules that apply to you (for example GDPR/NIS2, DORA, local banking and telecom regulators, government cloud rules).
- [ ] Collection ethics: how the vendor accesses underground sources (no purchasing of stolen data, legal review).

### Technical
- [ ] STIX/TAXII 2.1, MISP, and OpenCTI interoperability
- [ ] SSO/SAML, RBAC, audit logs
- [ ] AI governance: is your data used for training? Can you opt out? Are AI outputs grounded in source citations?
- [ ] MCP or agent API access, if you run your own AI agents

### Operational
- [ ] Analyst access hours and time zones
- [ ] Customer success plan for the first 90 days
- [ ] Reference customers in your sector and region

---

## 5. Common Stacks (2026)

| Need | Core | Add-ons |
|------|------|---------|
| Enterprise CTI program | Recorded Future / Google TI / CrowdStrike | Intel 471 or Flashpoint (cybercrime), SpyCloud (identity), GreyNoise (noise) |
| Microsoft-centric SOC | Microsoft Threat Intelligence (included) | A DRP vendor, an underground-intelligence vendor |
| Mid-market external risk | Cyble / SOCRadar / CYFIRMA / Flare | GreyNoise, DomainTools |
| ISAC / sharing community | Cyware / EclecticIQ / MISP | OSINT aggregators (Silobreaker) |
| Third-party risk | Bitsight / SecurityScorecard | CTI from the same vendor (Bitsight CTI) |

These are illustrative patterns, not recommendations. Validate them with your own PoC.
