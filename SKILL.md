---
name: cascap-data-collage
description: Dedicated hybrid skill combining Cascap 002 (Vox-style hand-cut paper-collage posters, torn-paper banners, tape, halftone dots, red wax seals) directly with open-source graphical presentation & comparison libraries (D3.js, Chart.js, Apache ECharts) styled as torn-paper editorial charts. Zero paid API keys ($0 cost). Built for USA Finance, Economics, Investing, and Real Estate comparison/data explainers in 16:9 and 9:16.
---

# Cascap Data Collage — Paper-Collage + Graphical Comparison Studio (`cascap-data-collage`)

A focused hybrid skill pairing **`Cascap 002`** (bold-color hand-cut paper-collage posters) directly with **studio-grade animated charts & side-by-side financial comparisons** powered by **`D3.js`**, **`Chart.js`**, and **`Apache ECharts`** — running **100% locally ($0 API cost)**.

## Why This Combination Works
- Pure paper-collage is emotionally punchy but weak for precise numbers, historical trends, and multi-bar comparisons.
- Plain charts look boring like PowerPoint slides.
- **Mounting animated `D3.js` / `Chart.js` / `ECharts` graphs directly inside torn cream paper cards over bold-color collage posters** gives you the signature **Vox / NYT / PolyMatter** look with zero paid API keys.

---

## Core Visual System
1. **Bold Flat Collage Poster Per Beat** (`image-generator`, **zero baked-in text**):
   - Cobalt Blue `#1B4965` · Mustard Yellow `#E5A91A` · Vermilion Red `#C83E2B` · Forest Teal `#134E4A` · Archival Cream `#EDE3CC`
   - Torn edges, masking tape corners, halftone Ben-Day dots, paper drop shadows, clean open negative space reserved for the chart card.
2. **Torn-Paper Chart Card Overlay:**
   - Every graph sits inside a torn cream card (`#F6EFE0`) with yellow masking tape at top, subtle drop shadow, bold serif eyebrow, headline, and `tabular-nums` callout badge.
   - Chart palette strictly matches the collage: Ink `#0E2233`, Emerald `#0F8A5F` (growth/savings/yes), Vermilion `#D64032` (cost/debt/no), Brass Gold `#E6A817`/`#FFD43B` (highlight/active bar).
3. **100% Spelling-Verified HTML/SVG Typography:** Titles, legends, axis labels, callouts, and raised lower-third caption pills (`bottom: 84px` 16:9, `bottom: 185px` 9:16).

---

## Chart & Comparison Library Routing (Free Open-Source Repos)
| Visual Need | Best Library | Official Repo |
| :--- | :--- | :--- |
| **Custom line charts, shaded gap, annotated timelines, slope comparisons** | **`D3.js`** *(Primary)* | https://github.com/d3/d3 |
| **Side-by-side bars, stacked breakdowns (P&I/Tax/Ins), doughnut allocations** | **`Chart.js`** | https://github.com/chartjs/Chart.js |
| **Waterfall cash-flow, Sankey money-flow, dual-axis dashboards, gauges** | **`Apache ECharts`** | https://github.com/apache/echarts |

---

## Beat Flow Grammar (Data Storytelling)
1. **Hook Collage (`slow push-in`):** Bold poster + `$X` odometer + red wax seal.
2. **Chart Card Reveal (`lateral pan`):** Poster shifts slightly while a torn-paper `D3.js` / `Chart.js` card drops in and bars/lines animate in sync with the narrator.
3. **Side-by-Side Comparison (`slow rise`):** Two torn cards (`Option A` vs `Option B`) with animated delta badge (`+$1,420/mo`) and red marker circle around the winner/loser.
4. **Payoff Summary (`static hold`):** Key takeaway headline with yellow highlighter block + clean source line.

---

## Pipeline & Mandatory QA
1. **Dependencies:** Confirm `node`, `npx hyperframes`, `gsap.min.js`, `ffmpeg`/`ffprobe`, and the required chart package (`d3` / `chart.js` / `echarts`). Ask the user before installing missing repos.
2. **Demo-First Rule:** Always build and verify a **15–20s demo** before full long-form rendering.
3. **Low-RAM Safety:** Always pass `--workers 1` to `npx hyperframes render`.
4. **Audio & Export:** Normalize audio to `-15 LUFS`, encode H.264 `yuv420p` (`-crf 20 -preset fast -c:a aac -b:a 192k`).
5. **Spelling & Visual QA:** Proofread every label/axis/legend/caption word-by-word, then visually inspect a 2×2 contact sheet via `read_file` for zero overlaps and crisp chart legibility.
