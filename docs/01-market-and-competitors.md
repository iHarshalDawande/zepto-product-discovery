# 01 — Market Sizing & Competitive Landscape

> **Data Transparency Note:** All market sizing figures below are **illustrative bottom-up estimates** built from public demographic assumptions and typical Indian urban retail print pricing (FX reference: `₹84 = $1 USD`). They are designed to show structured PM sizing rigor, not audited industry disclosures.

---

## 1. Bottom-Up Market Sizing (TAM / SAM / SOM)

### Scope Definition
- **Included:** Out-of-home, small-batch digital printing for individuals and micro-businesses — academic notes/assignments, resumes, KYC/legal forms, travel tickets, visas, and 4×6 photos.
- **Excluded:** Commercial offset printing, large-format banners/flex, packaging/labels, corporate fleet multifunction printer (MFP) leases, and bulk book publishing.

### Funnel Summary

| Layer | Definition | Formula / Core Assumptions | Annual Market (INR) | Annual Market (USD) |
|---|---|---|---|---|
| **TAM** | India urban retail, campus & SOHO document printing | ~60M urban households, higher-ed students & SOHO workers × ~₹1,800/yr average out-of-home print spend | **~₹10,800 Cr** | **~$1.29B** |
| **SAM** | Quick-commerce serviceable metros (Top 15–20 cities, urgent/convenience digital-first orders) | ~15M active q-commerce users/households × 12 urgent/convenience print orders/yr × ₹100 avg print order | **~₹1,800 Cr** *(16.7% of TAM)* | **~$214M** |
| **SOM (Year 3)** | Zepto Print across 350 print-enabled dark stores (~35% of a ~1,000-store network) | 350 stores × 65 orders/day × 365 days = **8.30M orders/yr** × ₹95 print-only AOV | **~₹78.9 Cr** *(4.4% of SAM)* | **~$9.4M** |

### Why Year-3 SOM Is Intentionally Conservative
- **Incremental Basket Upside:** If 35% of those 8.30M print orders bundle groceries or stationery (adding ~₹150 incremental cart on attached orders, i.e., **+₹43.6 Cr**), total GMV influenced reaches **~₹122.5 Cr / yr**, though only the **₹78.9 Cr** print-only line is counted in SOM above.
- **Store Selection Bias:** Not all dark stores warrant a print pod. Year-1 rollout targets only **Tier-A print zones** (within 2 km of major universities, metro interchanges, courts/registrar offices, and co-working hubs).
- **Demand Seasonality:** Academic exams (Nov–Dec, Apr–May) and tax/visa seasons (Jan–Mar, Jun–Jul) spike volume 1.4×–1.8×; the 65 orders/day figure is a full-year blended average.

---

## 2. Macro Tailwinds Supporting Quick-Commerce Printing
1. **Printer ownership is falling in urban rentals:** Rising mobility among students and young professionals in Tier-1 flats makes owning, maintaining, and replacing toner cartridges uneconomical.
2. **Digital-first India still hits "paper last-mile" walls:** Government offices, notary desks, exam halls, rental agreements, visa centers, and apartment societies still require signed physical copies.
3. **Habit shift from "search & walk" to "10-minute tap":** Urban Indian consumers already delegate low-ticket urgent errands (batteries, adapters, chargers, OTC meds) to quick commerce rather than leaving the building.
4. **First-mover validation:** Blinkit's rollout of an instant PDF/photo print service proved baseline technical feasibility and consumer curiosity for dark-store printing in Indian metros—reducing category creation risk while leaving room to win on UX, trust, preview accuracy, and bundling.

---

## 3. Competitive Landscape Matrix

| Dimension | **Zepto Print (Proposed)** | **Blinkit Print** | **Local Print / Cyber Shops** | **Printo (Retail + Online)** | **Campus / Office Kiosks** |
|---|---|---|---|---|---|
| **Speed / SLA** | ~10 min doorstep delivery | ~10–15 min doorstep delivery | 15–45 min (walk + queue + print) | Same-day pickup or 24–72 hr delivery | Instant if on-site; unavailable off-hours |
| **Operating Hours** | Early morning to late night (dark-store hours, e.g., 6 AM–11 PM+) | Dark-store hours (varies by city) | Typically 9:30 AM–8:30 PM; closed Sundays | 10 AM–9 PM retail; online 24×7 | Campus/office hours only |
| **Price (B&W A4)** | ₹4 / page + ₹19 fee *(fee waived if bundled)* | Low per-page + delivery/handling fee | ₹2–₹3 / page *(lowest sticker price)* | ₹3–₹6 / page (higher retail overhead) | ₹1–₹2 / page (subsidized) |
| **Upload Workflow** | Native in-app picker, Share Sheet, live page preview | In-app PDF/image upload | WhatsApp / email / USB stick | Web/app upload | USB / local portal / ID card |
| **Privacy & Data Hygiene** | **Core wedge:** encrypted transit + auto-delete after print confirmation | Policy-backed deletion, less visible trust UX | **Very poor:** files persist on shared PCs & WhatsApp | Good (enterprise-grade web stack) | Moderate (shared queue exposure) |
| **Order Breadth (MVP)** | B&W/Color A4, Duplex, 4×6 Photo, Folders/Stationery | Docs (B&W/Color) & Photos | High (xerox, spiral, lamination, stamps, notary) | Very high (merch, cards, binding, banners) | Low (mostly B&W A4) |
| **Ecosystem Bundling** | **Strong:** stationery, coffee, snacks, essentials in 1 bag | Strong (Blinkit grocery catalog) | None | Minimal (stationery/gifts) | None |
| **Key Weakness** | Higher per-page price vs walk-in; heavy jobs (>50 pgs) unsuited | Feature parity risk; preview/privacy UX room to beat | Friction, inconsistent hours, privacy exposure, queues | Too slow for urgent 10-min moments | Not accessible from home/hostel |

> **Competitive Note:** FedEx Office (global benchmark, limited retail presence in India) and university print centers are grouped as high-reliability, low-convenience institutional anchors—strong on heavy finishing (binding, posters), weak on doorstep urgency.

---

## 4. Strategic Positioning Map (Speed vs Trust & Convenience)

```mermaid
quadrantChart
    title On-Demand Printing Positioning (India Urban)
    x-axis "Slow / High Friction" --> "10-Min Instant Doorstep"
    y-axis "Low Privacy & Unstructured UX" --> "High Privacy & Seamless Digital UX"
    quadrant-1 "Winning Zone: Instant + Trusted"
    quadrant-2 "Planned / Quality Projects"
    quadrant-3 "Legacy Walk-In Friction"
    quadrant-4 "Fast but Risky / Basic"
    "Zepto Print (Target)": [0.88, 0.86]
    "Blinkit Print": [0.82, 0.62]
    "Printo": [0.35, 0.78]
    "FedEx / Corporate Centers": [0.25, 0.82]
    "Campus / Office Kiosks": [0.62, 0.44]
    "Local Print Shops": [0.30, 0.22]
```

### Strategic Differentiation Playbook
1. **Do NOT fight local shops on ₹2/page bulk xerox.** Zepto loses money on 300-page textbook dumps and clogs dark-store printers.
2. **Win on "zero-walk, zero-WhatsApp, zero-leak" urgency.** Own the 1–50 page moments where the real cost isn't ₹2/page—it's missing an exam hall deadline, a visa appointment, or a client meeting.
3. **Make bundling effortless.** Contextual add-ons (`Transparent A4 Folder`, `Blue Gel Pen`, `Stapler Pins`, `Cold Coffee`) turn a ₹76 print subtotal into a high-margin basket that neutralizes rider cost.
4. **Build visible trust into every screen.** Show a live **"Auto-deleted within 5 min of printing"** status badge and encrypted upload confirmation to capture high-anxiety professionals and legal filers.
