# zepto print

a 0-to-1 product discovery case study evaluating 10-minute on-demand document, photo, and academic printing from existing urban dark stores. installing a compact ₹1.0L commercial printer pod (~12 sq ft) inside Tier-A dark stores near universities, residential high-rises, and co-working hubs monetizes idle off-peak capacity (9–11 AM, 2–5 PM) with a high-frequency, zero-perishable-inventory utility wedge.

all market sizing, unit economics, and research templates are illustrative bottom-up estimates or clearly labeled simulated artifacts — not proprietary Zepto data.

![zepto print interactive deck](./assets/preview.png)

## strategic thesis

- **high-margin, low-SKU inputs.** 75 GSM paper, high-yield toner, and rigid kraft/poly sleeves deliver **68.9% gross margin before delivery** on a ₹95 standalone base order.
- **off-peak utilization lift.** print demand complements — rather than collides with — dinner and morning grocery peaks.
- **bundling flywheel.** standalone orders clear **+₹20.83 CM2 (21.9%)**, while print orders bundled into grocery carts clear **+₹33.83 CM2 (44.5%)** after marginal rider cost drops from ₹38 to ₹6.
- **privacy as differentiation.** a zero-retention pipeline with visible auto-deletion removes the #1 objection keeping professionals and legal/KYC filers away from neighborhood print shops.

## headline metrics (illustrative base case)

| metric | estimate | basis / reference |
| :--- | :--- | :--- |
| India urban print TAM | **~₹10,800 Cr / yr** (~$1.29B) | ~60M urban HH, students & SOHO × ₹1,800/yr out-of-home print spend |
| q-commerce serviceable SAM | **~₹1,800 Cr / yr** (~$214M) | ~15M active q-commerce users × 12 urgent orders/yr × ₹100 AOV |
| year-3 SOM (print only) | **~₹78.9 Cr / yr** (~$9.4M) | 350 Tier-A stores × 65 orders/day × 365 days × ₹95 AOV (4.4% of SAM) |
| total GMV influenced (yr 3) | **~₹122.5 Cr / yr** | adds ₹43.6 Cr from 35% attach rate × ₹150 incremental grocery/stationery cart |
| break-even volume / store | **10 orders / day** | blended 65/35 mix covering ₹300/day fixed cost (11 standalone-only) |
| hardware payback / store | **~80 days (~2.7 mo)** | ₹1,00,000 pod capex ÷ ₹1,253/day net cash contribution @ 45 orders/day |
| target fulfillment SLA | **≤ 10 min doorstep** | store queue-to-sleeve p90 ≤ 3.5 min; grocery dispatch regression ≤ +20 sec |

## dark-store fulfillment & privacy architecture

```mermaid
flowchart LR
  U["Customer Upload: PDF or JPG via TLS 1.3"] --> S["Ephemeral Encrypted Storage: KMS + 30-Min TTL"]
  S -->|"Single-use signed URL"| P["Dark-Store Print Pod: RAM-Only Spooler"]
  P --> QC["Blind Cover QC: Opaque Kraft Sleeve"]
  P -->|"JOB_COMPLETE webhook"| AD["Auto-Delete Timer: Hard Purge + Receipt"]
  S -->|"Fail-safe TTL expiry"| AD
  QC --> RB["Rider Batching: Bundled or Standalone"]
  RB --> D["10-Min Doorstep Delivery"]
```

## customer journey & opportunity flow

```mermaid
flowchart TD
  A["Urgent Trigger: Exam, Interview, KYC, or Travel"] --> B["In-App Upload and Live Page Preview"]
  B --> G{"Trust and Spec Gate Passed?"}
  G -->|"No: crop fear or privacy anxiety"| X["Drop-Off Risk"]
  G -->|"Yes: auto-delete badge visible"| C["Configure B&W or Color, Duplex, and Cross-Sell Folder"]
  C --> D["Dark-Store Pod Print and Seal (p90 <= 3.5 min)"]
  D --> E["Last-Mile Dispatch: Bundled or Standalone"]
  E --> F["Delivered + Deletion Timestamp Receipt"]
```

## unit economics (illustrative @ 45 orders/day/store)

| line item (INR / order) | standalone | bundled (w/ grocery) | blended (65% / 35%) |
| :--- | ---: | ---: | ---: |
| **net print revenue (subtotal + ₹19 fee)** | **₹95.00** | **₹76.00** | **₹88.35** |
| direct variable cost (paper, toner, sleeve, labor, PG) | −₹29.50 | −₹29.50 | −₹29.50 |
| **gross profit (before delivery)** | **₹65.50** (68.9%) | **₹46.50** (61.2%) | **₹58.85** (66.6%) |
| last-mile rider cost allocation | −₹38.00 | −₹6.00 | −₹26.80 |
| **CM1 (before fixed store cost)** | **₹27.50** (28.9%) | **₹40.50** (53.3%) | **₹32.05** (36.3%) |
| fixed store cost allocation (₹300/day ÷ 45) | −₹6.67 | −₹6.67 | −₹6.67 |
| **CM2 (fully loaded contribution margin)** | **₹20.83** (21.9%) | **₹33.83** (44.5%) | **₹25.38** (28.7%) |

full cost breakdown, ₹1.0L hardware depreciation schedule, volume curve, and AOV × rider surge stress tests live in [docs/04-unit-economics.md](docs/04-unit-economics.md).

## key hypotheses & discovery outcomes

| # | hypothesis | risk type | validation threshold | verdict & next test |
| :--- | :--- | :--- | :--- | :--- |
| H1 | users pay a ₹19 convenience fee for 10-min urgent print delivery | desirability | ≥ 35% report ≥ ₹50–₹100 emergency delay/commute cost in past 60 days | validate via fake-door smoke test in 5 pilot pin codes |
| H2 | privacy fear (files on a shopkeeper's WhatsApp/PC) blocks sensitive printing | desirability / trust | ≥ 50% of legal/remote interviewees rank auto-delete in top-2 criteria | ship ephemeral signed URLs + hard-delete receipt in MVP day 1 |
| H3 | printouts won't breach the 10-min grocery SLA during peaks | feasibility | queue-to-sleeve p90 ≤ 3.5 min; grocery dispatch regression ≤ +20 sec | isolate RAM print pod + 50-page cap + peak bundled-only toggle |
| H4 | unit economics stay profitable standalone and break even under 15 orders/day | viability | standalone CM1 ≥ ₹20; break-even ≤ 15 orders/day/store | pass on paper (₹27.50 CM1, 10 blended / 11 standalone BEP) |
| H5 | bundling print with stationery/essentials lifts basket size and margin | viability | ≥ 25% of print orders attach ≥ 1 non-print SKU within 60 days | instrument 1-tap folder/pen/coffee cross-sell tray in Phase 1 pilot |

## repository contents

| deliverable | purpose |
| :--- | :--- |
| [01 — market sizing & competitive landscape](docs/01-market-and-competitors.md) | bottom-up India TAM/SAM/SOM estimates, competitor matrix (Blinkit Print, local shops, Printo, campus kiosks), and positioning 2×2 |
| [02 — user research synthesis](docs/02-user-research-synthesis.md) | structured personas, JTBD canvas, pain-point synthesis, and Sprint 0 interview protocol *(simulated templates clearly labeled)* |
| [03 — PRD & MVP specification](docs/03-prd-and-mvp.md) | problem statement, opportunity solution tree, MVP vs fast-follow vs out-of-scope, user stories/AC, zero-retention privacy model, dark-store ops constraints, metrics & experiment plan |
| [04 — unit economics & sensitivity model](docs/04-unit-economics.md) | standalone vs bundled per-order economics, hardware capex amortization, break-even analysis, and sensitivity matrices |
| [interactive slide deck](deck/index.html) | standalone 10-slide HTML presentation (inline SVG charts, print/PDF styles, keyboard nav, zero external dependencies) |
| [3-minute loom walkthrough script](loom-script.md) | slide-by-slide speaker script with timing and visual cues |

## open the deck

[view the live interactive deck](https://iharshaldawande.github.io/zepto-product-discovery/deck/) (arrow keys navigate, `Print / PDF` exports cleanly). you can also open `deck/index.html` locally with no build step or server required.

## license

[MIT](./LICENSE)

---

<div align="center">
  <a href="https://github.com/iHarshalDawande">
    <img src="./assets/hrshl-mark.png" alt="hrshl." width="96" />
  </a>
</div>
