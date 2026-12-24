# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This is a documentation repository: independent Markdown assessments of 64 enterprise Cyber Threat Intelligence (CTI) products, published as **yearly editions**. The upstream is `github.com/Masriyan/CTI-Product-Assesment-Matrix`. The local copy is not a git checkout. Everything renders as GitHub Markdown, so relative links and image paths must stay valid.

## Commands

The only tooling is one script, which uses only the Python standard library:

```bash
python3 scripts/build_comparison.py 2026   # regenerate 2026/COMPARISON-MATRIX.md from every file's capability matrix
```

Run it after any rating change. It exits with an error if a file is missing one of the 10 rating rows. The weights in the script's `WEIGHTS` dict must match `METHODOLOGY.md`.

## Layout

- `2026/<tier>/<slug>.md` is the **current edition**. `2025/` is archived and must not be edited, except to fix typos or broken links.
- Tier folders: `tier1` (14), `tier2` (15), `tier3` (9), `tier4` (3), `tier5` (6), `tier6` (12), `regional` (5).
- Slugs are stable across editions. When a product is acquired or rebranded, it keeps its file and slug. Only the title, status, and website change. For example, `tier3/cybersixgill.md` is now "Bitsight Cyber Threat Intelligence".
- `images/icon/<slug>.png` holds one 128×128 PNG per product. These icons are used in the README tables, `2026/README.md`, `COMPARISON-MATRIX.md`, and each 2026 file's H1. `images/CTI Product Assessment Matrix.png` is the README banner (URL-encode the space as `%20`).
- Root docs: `METHODOLOGY.md` (v3.0 scoring rules), `EVALUATION-GUIDE.md`, `GLOSSARY.md`, `CHANGELOG.md`, `CONTRIBUTING.md` (template; its "2026 Template Additions" section is the spec). Edition docs: `2026/README.md`, `2026/COMPARISON-MATRIX.md` (generated, never hand-edit), `2026/MARKET-LANDSCAPE.md`.

**Adding, removing, or re-rating a product touches several files.** Update the product file, regenerate `COMPARISON-MATRIX.md`, and update the README tier table (icon, title, owner, 2026 score) and the counts (tier heading, statistics table, badge). Then update the same tables in `2026/README.md` and add an entry to `CHANGELOG.md`.

## 2026 assessment structure (methodology v3.0)

Each 2026 file contains, in order:
1. An H1 with an inline icon `<img src="../../images/icon/<slug>.png" ...>`, then a `> **2026 Edition** · <tier> · Score **X.XX/5** · Confidence **…** · [2025 edition](…)` banner. The build script parses `Confidence **X**` from this banner.
2. `📋 Overview`, then **`## 🆕 2026 Snapshot`**: a status table, sourced key-development bullets, and a verdict.
3. `## 🎯 Capability Matrix (2026 · Methodology v3.0)`, a 10-row table `| Category | Weight | 2026 Rating | Δ vs 2025 | Notes |` with a `**Weighted Score 2026: …**` line after it.
4. The remaining sections inherited from 2025, in one of two formats:
   - **Full template**: tier1, tier2, and hand-written files such as `tier2/cyfirma.md`.
   - **Condensed format**: tier3–6 and regional. These have a combined Strengths/Limitations section and `📚 Sources (15+)`. The old placeholder citation lines were replaced with a note.

The 10 criteria and their weights: Coverage 20, ML/AI 8, **Agentic AI & Automation 10**, Integration 12, UI 7, API 10, Pricing 10, Support 8, Deployment 5, **Vendor Viability & Sovereignty 10**. Pricing is an **inverse** rating: more ⭐ means better value.

## Content rules

- Evidence first. A rating changes only with a cited reason in the Notes cell, written as `· **2026:** reason`, or `· **2026 (confirmed):** reason` when new evidence supports an unchanged rating.
- Every Snapshot development bullet links a source. Label vendor-reported claims as *vendor-reported*. Flag single-source or unconfirmed claims as unverified, or leave them out. Don't invent URLs.
- Keep the tone neutral and third-person, with no promotional language. Requests to make a vendor "look better" mean adding richer, better-sourced content. They do not mean inflating ratings beyond the evidence.
- Strengths use `✓`, limitations use `✗`, and decision matrices use `✅ ⚠️ ❌`. Format sources as `1. [Title](URL) - *annotation*`.
- Update "Last Updated" when editing a file.
