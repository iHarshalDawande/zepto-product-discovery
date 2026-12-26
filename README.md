# Zepto Print — 0-to-1 Product Discovery Case Study

> **Portfolio Case Study Framing:** Independent product discovery and 0-to-1 strategy concept exploring an on-demand 10-minute document, photo, and academic printing vertical inside Zepto dark stores. *All market sizing, unit economics, and research templates are illustrative bottom-up estimates or explicitly labeled simulated discovery artifacts—not proprietary Zepto data or a course submission.*

---

## Executive Summary

**Zepto Print** turns existing urban dark stores into hyperlocal, 10-minute print-and-deliver nodes. By adding a compact, ₹1.0L commercial printer pod (~12 sq ft) to high-density dark stores near university clusters, residential high-rises, and co-working corridors, Zepto can monetize idle off-peak store and rider capacity while opening a high-frequency, low-SKU wedge into urgent document printing.

### Why This Wedge Matters
1. **High-urgency, zero-inventory economics:** No SKUs to spoil or forecast; raw inputs (75 GSM paper, toner, kraft sleeves) are shelf-stable commodities with **~68.9% gross margin before delivery**.
2. **Dark-store utilization lift:** Print demand peaks during midday academic/work hours (9–11 AM, 2–5 PM)—complementing grocery peaks (morning milk & evening dinner).
3. **Basket-bundling flywheel:** Standalone orders clear **+₹20.83 CM2/order** (21.9%), while print orders bundled into grocery carts clear **+₹33.83 CM2/order** (44.5%) after ₹6 marginal delivery cost and allocated store fixed cost—driving higher order frequency and stationery attach.
4. **Trust as differentiation:** Privacy-first auto-deletion (zero-retention print pipeline) removes the #1 objection preventing professionals and legal filers from emailing PDFs to neighborhood print shops.

---

## Headline Metrics (Illustrative Base Case)

| Metric | Estimate | Basis |
|---|---|---|
| **India Urban Print TAM** | ~₹10,800 Cr / yr (~$1.29B) | ~60M urban HH/students/SOHO × ~₹1,800/yr out-of-home print spend |
| **Q-Commerce Serviceable SAM** | ~₹1,800 Cr / yr (~$214M) | ~15M active q-commerce users × 12 urgent orders/yr × ₹100 AOV |
| **Zepto Print Year-3 SOM** | ~₹78.9 Cr / yr (~$9.4M) | 350 dark stores × 65 orders/day × 365 days × ₹95 AOV (~4.4% of SAM) |
| **Blended CM1 (before fixed store)** | **₹32.05 / order (36.3%)** | 65% standalone (₹27.50 CM1) / 35% bundled (₹40.50 CM1) |
| **Blended CM2 (at 45 orders/day)** | **₹25.38 / order (28.7%)** | After ₹300/day fixed printer, AMC, space & power allocation |
| **Break-Even Volume / Store** | **10 orders / day** | Blended mix covering ₹300/day fixed store cost (11 standalone-only) |
| **Hardware Payback / Store** | **~2.7 months (~80 days)** | ₹1,00,000 pod capex ÷ ₹1,253/day net cash contribution @ 45 orders/day |

---

## Key Hypotheses & Discovery Outcomes

| # | Hypothesis | Risk Type | Target Validation Threshold | Discovery Verdict & Next Test |
|---|---|---|---|---|
| **H1** | Urban users experience acute friction during urgent print moments (last-minute submissions, interviews, KYC) and will pay a ₹19 convenience fee for 10-min delivery. | Desirability | ≥ 35% of surveyed target users report paying ≥ ₹50–₹100 in emergency commute/delay cost in the past 60 days. | **Validate via Wizard-of-Oz / Fake-Door** inside 5 college-adjacent & tech-park pin codes. |
| **H2** | Privacy anxiety (files sitting on a shopkeeper's WhatsApp/PC) blocks professionals and legal filers from using neighborhood shops. | Desirability / Trust | ≥ 50% of legal/remote-work interviewees rank "auto-delete after print" in top-2 selection criteria. | **Build into MVP day 1**: ephemeral signed URLs + hard-delete on print-complete webhook. |
| **H3** | Adding printouts won't breach Zepto's 10-minute pick-pack-dispatch SLA during dinner/morning grocery peaks. | Feasibility | Print job queue-to-sleeve time p90 ≤ 3.5 min without degrading grocery dispatch p90 by > 20 sec. | **Isolate workflow**: dedicated print-pod alert + cap color/photo batch size in MVP (≤ 50 pages). |
| **H4** | Unit economics stay contribution-positive on standalone ₹95 orders and break even well below 20 orders/day/store. | Viability | Standalone CM1 ≥ ₹20/order and break-even ≤ 15 orders/day/store. | **Pass on paper** (₹27.50 standalone CM1, 11 orders/day break-even). Stress-test AOV & rider cost in pilot. |
| **H5** | Bundling print with stationery/essentials lifts basket size and subsidizes delivery economics. | Viability | ≥ 25% of print orders attach at least 1 non-print SKU (folder, pen, coffee, snack) within 60 days. | **Instrument checkout cross-sell** ("Add transparent A4 folder — ₹25") in Phase 1 pilot. |

---

## User Journey & Opportunity Map

```mermaid
flowchart LR
    A["Trigger: Urgent doc needed<br/>(Exam, Interview, KYC, Boarding)"] --> B["Upload & Preview<br/>(PDF/JPG from phone, zero WhatsApp)"]
    B --> C{"Trust & Spec Gate<br/>Auto-delete badge + Live Preview"}
    C -->|Confident| D["Configure & Bundle<br/>(B&W/Color, Duplex, +Folder/Coffee)"]
    C -->|Uncertain| X["Drop-off Risk<br/>(Wrong crop / Privacy fear)"]
    D --> E["Dark-Store Print Pod<br/>(Auto-queued, sealed kraft sleeve)"]
    E --> F["10-Min Last-Mile Dispatch<br/>(Standalone or Grocery Rider)"]
    F --> G["Delivered & Purged<br/>(File auto-deleted + receipt)"]
```

---

## Repository Navigation

| Deliverable | Purpose |
|---|---|
| [01 — Market Sizing & Competitive Landscape](docs/01-market-and-competitors.md) | Bottom-up India TAM/SAM/SOM estimates, competitor matrix (Blinkit Print, local shops, Printo, campus kiosks), and positioning 2×2. |
| [02 — User Research Synthesis](docs/02-user-research-synthesis.md) | Structured personas, Jobs-to-be-Done (JTBD) canvas, pain-point synthesis, and interview protocol *(simulated templates clearly labeled)*. |
| [03 — PRD & MVP Specification](docs/03-prd-and-mvp.md) | Problem statement, Opportunity Solution Tree, MVP vs Fast-Follow vs Out-of-Scope, user stories/AC, privacy/auto-deletion model, dark-store ops constraints, metrics & experiment plan. |
| [04 — Unit Economics & Sensitivity Model](docs/04-unit-economics.md) | Standalone vs bundled per-order economics, hardware capex amortization, break-even analysis, and sensitivity matrices. |
| [Interactive Slide Deck](deck/index.html) | Standalone daylight-editorial HTML presentation (10 slides, keyboard arrow navigation, zero external dependencies). |
| [3-Minute Loom Walkthrough Script](loom-script.md) | Slide-by-slide speaker script with timing and visual cues. |
