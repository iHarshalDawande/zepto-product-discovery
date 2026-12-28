# zepto print

a 0-to-1 product discovery case study evaluating 10-minute on-demand document, photo, and academic printing from existing urban dark stores. it covers market sizing, competitive positioning, user research templates, PRD/MVP scope, dark-store unit economics, an interactive 10-slide HTML deck, and a 3-minute walkthrough script.

all market sizing, unit economics, and research templates are illustrative bottom-up estimates or clearly labeled simulated artifacts — not proprietary Zepto data.

![zepto print interactive deck](./assets/preview.png)

## key numbers (illustrative base case)

| metric | estimate | basis |
| :--- | :--- | :--- |
| India urban print TAM | ~₹10,800 Cr / yr | ~60M urban HH, students & SOHO × ₹1,800/yr |
| q-commerce SAM | ~₹1,800 Cr / yr | ~15M active users × 12 urgent orders/yr × ₹100 AOV |
| year-3 SOM (print only) | ~₹78.9 Cr / yr | 350 Tier-A stores × 65 orders/day × 365 × ₹95 AOV |
| total GMV influenced | ~₹122.5 Cr / yr | adds 35% attached grocery/stationery baskets |
| break-even volume | 10 orders / day | blended 65/35 mix covering ₹300/day fixed cost |
| hardware payback | ~80 days | ₹1,00,000 pod capex ÷ ₹1,253/day @ 45 orders/day |
| target SLA | ≤ 10 min doorstep | queue-to-sleeve p90 ≤ 3.5 min |

## fulfillment & privacy flow

```mermaid
flowchart LR
  U["Customer Upload (PDF or JPG)"] --> S["Encrypted Storage (30-Min TTL)"]
  S -->|"Single-use signed URL"| P["Dark-Store Print Pod (RAM-Only)"]
  P --> Q["QC, Kraft Sleeve & Auto-Delete"]
  Q --> R["Rider Batching & Doorstep (<= 10 min)"]
```

zero-retention printing removes the main trust barrier keeping professionals and KYC/legal filers away from local print shops.

## core hypotheses

| id | hypothesis | test |
| :--- | :--- | :--- |
| H1 | users pay a ₹19 fee for 10-min urgent printing | fake-door smoke test in 5 pilot pin codes |
| H2 | auto-delete removes privacy objection | ephemeral signed URLs + delete receipt in MVP |
| H3 | printing stays inside grocery SLA | RAM pod + 50-page cap + peak bundled toggle |
| H4 | unit economics break even under 15 orders/day | 10 blended / 11 standalone on paper |
| H5 | print bundles lift grocery basket size | 1-tap cross-sell tray in Phase 1 pilot |

## contents

| file | purpose |
| :--- | :--- |
| [docs/01-market-and-competitors.md](docs/01-market-and-competitors.md) | TAM/SAM/SOM model, competitor matrix, and positioning 2×2 |
| [docs/02-user-research-synthesis.md](docs/02-user-research-synthesis.md) | simulated personas, JTBD canvas, pain points, interview protocol |
| [docs/03-prd-and-mvp.md](docs/03-prd-and-mvp.md) | problem framing, OST, MVP scope, privacy model, ops constraints, metrics |
| [docs/04-unit-economics.md](docs/04-unit-economics.md) | standalone vs bundled economics, capex payback, sensitivity tables |
| [deck/index.html](deck/index.html) | standalone 10-slide HTML deck (inline SVGs, print/PDF styles, zero deps) |
| [loom-script.md](loom-script.md) | 3-minute slide-by-slide walkthrough script |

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
