<div align="center">

# Zepto Print

**0-to-1 product discovery evaluating 10-minute on-demand printing from existing urban dark stores.**

[![CI](https://github.com/iHarshalDawande/zepto-product-discovery/actions/workflows/ci.yml/badge.svg)](https://github.com/iHarshalDawande/zepto-product-discovery/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-0f766e?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/iHarshalDawande/zepto-product-discovery?style=flat-square&color=1d4ed8)
![Deck](https://img.shields.io/badge/Deck-10%20Interactive%20Slides-5A189A?style=flat-square)

[Summary](#executive-summary) · [Metrics](#headline-metrics-callout-illustrative-base-case) · [Architecture](#end-to-end-dark-store-fulfillment--privacy-architecture) · [Interactive Deck](deck/index.html)

</div>

<br/>

<details>
<summary><strong>Framing, assumptions & validation plan</strong></summary>

<br/>

- **Independent case study:** Not affiliated with Zepto. All market sizing, unit economics, and research templates are transparent bottom-up estimates or explicitly labeled simulated artifacts — zero fabricated quotes.
- **Core bet:** Rather than leading with features, the case anchors on **10 orders/day break-even (~80-day payback)**, off-peak dark-store utilization, and a zero-retention auto-delete pipeline as the trust moat over local print shops.
- **What's next:** A 2-store pilot smoke test measuring attach rate and grocery dispatch SLA regression.

</details>

---

## Executive Summary

**Zepto Print** converts existing urban dark stores into hyperlocal, 10-minute print-and-deliver nodes. Installing a compact ₹1.0L commercial printer pod (~12 sq ft) inside Tier-A dark stores near universities, residential high-rises, and co-working hubs lets Zepto monetize idle off-peak capacity (9–11 AM, 2–5 PM) with a high-frequency, zero-perishable-inventory utility wedge.

### Strategic Thesis
- **High-margin, low-SKU commodity inputs:** 75 GSM paper, high-yield toner, and rigid kraft/poly sleeves deliver **68.9% gross margin before delivery** on a ₹95 standalone base order.
- **Off-peak utilization lift:** Print demand complements—rather than collides with—dinner and morning grocery peaks.
- **Bundling flywheel:** Standalone orders clear **+₹20.83 CM2 (21.9%)**, while print orders bundled into grocery carts clear **+₹33.83 CM2 (44.5%)** after marginal rider cost drops from ₹38 to ₹6.
- **Privacy as differentiation:** A zero-retention pipeline with visible auto-deletion removes the #1 objection keeping professionals and legal/KYC filers away from neighborhood shops.

---

## Headline Metrics Callout (Illustrative Base Case)

| Metric | Estimate | Basis / Reference |
|---|---|---|
| **India Urban Print TAM** | **~₹10,800 Cr / yr** (~$1.29B) | ~60M urban HH, students & SOHO × ₹1,800/yr out-of-home print spend |
| **Q-Commerce Serviceable SAM** | **~₹1,800 Cr / yr** (~$214M) | ~15M active q-commerce users × 12 urgent orders/yr × ₹100 AOV |
| **Zepto Print Year-3 SOM** | **~₹78.9 Cr / yr** (~$9.4M) | 350 Tier-A stores × 65 orders/day × 365 days × ₹95 AOV (4.4% of SAM) |
| **Total GMV Influenced (Yr 3)** | **~₹122.5 Cr / yr** | Adds ₹43.6 Cr from 35% attach rate × ₹150 incremental grocery/stationery cart |
| **Break-Even Volume / Store** | **10 orders / day** | Blended 65/35 mix covering ₹300/day fixed cost (11 standalone-only) |
| **Hardware Payback / Store** | **~80 days (~2.7 mo)** | ₹1,00,000 pod capex ÷ ₹1,253/day net cash contribution @ 45 orders/day |
| **Target Fulfillment SLA** | **≤ 10 min doorstep** | Store queue-to-sleeve p90 ≤ 3.5 min; grocery dispatch regression ≤ +20 sec |

---

## End-to-End Dark-Store Fulfillment & Privacy Architecture

```mermaid
flowchart LR
    %% Horizontal flow showing security boundaries from upload to hard-delete and delivery
    U["Customer Upload: PDF or JPG via TLS 1.3"] --> S["Ephemeral Encrypted Storage: KMS + 30-Min TTL"]
    S -->|"Single-use signed URL"| P["Dark-Store Print Pod: RAM-Only Spooler"]
    P --> QC["Blind Cover QC: Opaque Kraft Sleeve"]
    P -->|"JOB_COMPLETE webhook"| AD["Auto-Delete Timer: Hard Purge + Receipt"]
    S -->|"Fail-safe TTL expiry"| AD
    QC --> RB["Rider Batching: Bundled or Standalone"]
    RB --> D["10-Min Doorstep Delivery"]
```

---

## Customer Journey & Opportunity Flow

```mermaid
flowchart TD
    %% Top-down journey highlighting conversion gate and operational safeguards
    A["Urgent Trigger: Exam, Interview, KYC, or Travel"] --> B["In-App Upload and Live Page Preview"]
    B --> G{"Trust and Spec Gate Passed?"}
    G -->|"No: crop fear or privacy anxiety"| X["Drop-Off Risk"]
    G -->|"Yes: auto-delete badge visible"| C["Configure B&W or Color, Duplex, and Cross-Sell Folder"]
    C --> D["Dark-Store Pod Print and Seal (p90 ≤ 3.5 min)"]
    D --> E["Last-Mile Dispatch: Bundled or Standalone"]
    E --> F["Delivered + Deletion Timestamp Receipt"]
```

---

## Unit Economics Summary (Illustrative Base Case @ 45 Orders/Day/Store)

| Line Item (INR / Order) | Standalone | Bundled (w/ Grocery) | Blended (65% / 35%) |
|---|---:|---:|---:|
| **Net Print Revenue (Subtotal + ₹19 fee)** | **₹95.00** | **₹76.00** | **₹88.35** |
| Direct Variable Cost (Paper, Toner, Sleeve, Labor, PG) | −₹29.50 | −₹29.50 | −₹29.50 |
| **Gross Profit (Before Delivery)** | **₹65.50** (68.9%) | **₹46.50** (61.2%) | **₹58.85** (66.6%) |
| Last-Mile Rider Cost Allocation | −₹38.00 | −₹6.00 | −₹26.80 |
| **CM1 (Before Fixed Store Cost)** | **₹27.50** (28.9%) | **₹40.50** (53.3%) | **₹32.05** (36.3%) |
| Fixed Store Cost Allocation (₹300/day ÷ 45) | −₹6.67 | −₹6.67 | −₹6.67 |
| **CM2 (Fully Loaded Contribution Margin)** | **₹20.83** (21.9%) | **₹33.83** (44.5%) | **₹25.38** (28.7%) |

> *Full cost breakdown, ₹1.0L hardware depreciation schedule, volume curve, and AOV × rider surge stress tests live in [docs/04-unit-economics.md](docs/04-unit-economics.md).*

---

## Key Hypotheses & Discovery Outcomes

| # | Hypothesis | Risk Type | Target Validation Threshold | Discovery Verdict & Next Test |
|---|---|---|---|---|
| **H1** | Urban users pay a ₹19 convenience fee for 10-min delivery during urgent print moments. | Desirability | ≥ 35% report ≥ ₹50–₹100 emergency delay/commute cost in past 60 days. | Validate via fake-door smoke test in 5 pilot pin codes. |
| **H2** | Privacy fear (files on a shopkeeper's WhatsApp/PC) blocks sensitive ID/work printing. | Desirability / Trust | ≥ 50% of legal/remote interviewees rank auto-delete in top-2 criteria. | Ship ephemeral signed URLs + hard-delete receipt in MVP day 1. |
| **H3** | Printouts won't breach Zepto's 10-min grocery SLA during peaks. | Feasibility | Queue-to-sleeve p90 ≤ 3.5 min; grocery dispatch regression ≤ +20 sec. | Isolate RAM print pod + 50-page cap + peak bundled-only toggle. |
| **H4** | Unit economics stay profitable standalone and break even under 15 orders/day. | Viability | Standalone CM1 ≥ ₹20; break-even ≤ 15 orders/day/store. | Pass on paper (₹27.50 CM1, 10 blended / 11 standalone BEP). |
| **H5** | Bundling print with stationery/essentials lifts basket size and margin. | Viability | ≥ 25% of print orders attach ≥ 1 non-print SKU within 60 days. | Instrument 1-tap folder/pen/coffee cross-sell tray in Phase 1 pilot. |

---

## Repository Navigation

| Deliverable | Purpose |
|---|---|
| [01 — Market Sizing & Competitive Landscape](docs/01-market-and-competitors.md) | Bottom-up India TAM/SAM/SOM estimates, competitor matrix (Blinkit Print, local shops, Printo, campus kiosks), and positioning 2×2. |
| [02 — User Research Synthesis](docs/02-user-research-synthesis.md) | Structured personas, Jobs-to-be-Done (JTBD) canvas, pain-point synthesis, and Sprint 0 interview protocol *(simulated templates clearly labeled)*. |
| [03 — PRD & MVP Specification](docs/03-prd-and-mvp.md) | Problem statement, Opportunity Solution Tree, MVP vs Fast-Follow vs Out-of-Scope, user stories/AC, zero-retention privacy model, dark-store ops constraints, metrics & experiment plan. |
| [04 — Unit Economics & Sensitivity Model](docs/04-unit-economics.md) | Standalone vs bundled per-order economics, hardware capex amortization, break-even analysis, and sensitivity matrices. |
| [Interactive Slide Deck](deck/index.html) | Standalone daylight-editorial HTML presentation (10 slides, inline SVG charts, print/PDF styles, keyboard arrow navigation, zero external dependencies). |
| [3-Minute Loom Walkthrough Script](loom-script.md) | Slide-by-slide speaker script with timing and visual cues. |

---

<div align="center">
  <a href="https://github.com/iHarshalDawande">
    <img src="./assets/hrshl-mark.png" alt="hrshl." width="110" />
  </a>
  <br/>
  <sub>Built by <a href="https://github.com/iHarshalDawande">Harshal Dawande</a> · <a href="https://github.com/iHarshalDawande/portfolio-showcase-site">Portfolio</a> · MIT License</sub>
</div>
