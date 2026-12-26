# 03 — Product Requirements Document (PRD) & MVP Scope

**Feature:** Zepto Print (On-Demand 10-Minute Printing)  
**Stage:** 0-to-1 Discovery → Pilot PRD  
**Target Pilot:** 5 Tier-A dark stores (university, tech-park & high-density residential clusters)  
**Status:** Draft for Cross-Functional Review

---

## 1. Problem Statement & Target Outcome

### Problem Statement
Urban Indian consumers, students, and remote professionals frequently need **urgent, small-batch physical prints** (1–50 pages) outside standard shop hours—for exams, interviews, KYC/legal filings, client reviews, and travel. Existing alternatives force a poor trade-off: neighborhood shops are slow, closed early/late, and expose sensitive files via WhatsApp/shared PCs; online printers take 24–72 hours; owning a home printer is uneconomical in urban rentals.

### Target Outcome (12-Week Pilot)
Prove that Zepto can deliver urgent document and photo prints from dark stores **within a 10–12 minute SLA**, maintain **zero grocery SLA regression**, achieve **positive per-order contribution margin (CM1 ≥ ₹20 standalone / ≥ ₹32 blended)**, and reach **≥ 25 orders/day/store** across 5 pilot nodes—unlocking scale to 350 Tier-A stores.

---

## 2. Opportunity Solution Tree

```mermaid
flowchart TD
    %% Opportunity Solution Tree mapping target outcome to MVP bets
    O["Desired Outcome: 25+ profitable print orders/day/store without breaking 10-min grocery SLA"]

    O --> Op1["Opp 1: Urgent off-hours access (7-9 AM and 8:30-11 PM)"]
    O --> Op2["Opp 2: Privacy anxiety on IDs and confidential PDFs"]
    O --> Op3["Opp 3: Formatting errors and creased or wet transit damage"]
    O --> Op4["Opp 4: Standalone rider cost compresses small-cart margin"]

    Op1 --> S1["Dark-store printer pod (auto-queue, 6 AM-11 PM+)"]
    Op2 --> S2["Zero-retention pipeline (signed URLs + auto-delete receipt)"]
    Op3 --> S3["In-app live page preview + rigid kraft/poly A4 sleeve"]
    Op4 --> S4["INR 19 standalone fee + 1-tap stationery/grocery bundling"]
```

---

## 3. Scope Definition: MVP vs Fast-Follow vs Out-of-Scope

| Tier | Capabilities | Rationale |
|---|---|---|
| **MVP (Pilot v1)** | • Upload PDF / JPG / PNG (up to 50 pages / 25 MB)<br/>• Options: B&W / Color A4, Single / Duplex, Orientation, Copies (1–5), Page Range<br/>• 4×6 glossy photo sheet (1–4 photos/order)<br/>• Live thumbnail page preview & exact price breakdown<br/>• Auto-delete encrypted print pipeline + deletion confirmation badge<br/>• Tamper-evident sealed kraft/poly A4 sleeve<br/>• Contextual cross-sell tray (folders, pens, stapler pins, essentials)<br/>• Standalone ₹19 handling fee (waived when bundled with grocery cart ≥ ₹149) | Delivers the core urgent-print job safely inside dark-store SLA constraints with zero SKU bloat. |
| **Fast-Follow (v1.1–v1.2)** | • OS Share Sheet ("Print with Zepto" directly from WhatsApp/Drive/Files)<br/>• Passport-size photo grid auto-crop (8-up on 4×6 sheet)<br/>• Staple finishing (in-printer stapler cassette)<br/>• B2B / campus club accounts with GST invoices<br/>• Reorder recent receipt spec (no file retained—just spec presets)<br/>• Smart off-peak pricing nudges (e.g., ₹0 fee between 1–4 PM) | Deepens retention, AOV, and corporate/student repeat rate once hardware reliability is proven. |
| **Out-of-Scope (Won't Build)** | • Bulk printing (> 50 pages / textbook xerox)<br/>• Spiral binding, lamination, hardcover thesis binding<br/>• Large-format posters, banners, business cards, apparel merch<br/>• In-app PDF editing or form filling<br/>• Cash-on-Delivery (COD) for print orders | High labor/time overhead breaks the 10-min SLA; non-returnable custom goods make COD return fraud unacceptable. |

---

## 4. User Stories & Acceptance Criteria

### Story 1 — Confident Upload & Live Preview
> *As a user with an urgent PDF, I want to configure print settings and inspect exact rendered pages before paying so I don't receive cropped or overpriced prints.*
- **AC1:** Accepts `.pdf`, `.jpg`, `.jpeg`, `.png` ≤ 25 MB and ≤ 50 pages; rejects password-protected PDFs with clear unlock guidance before payment.
- **AC2:** Server flattens PDF to print-ready raster/PDF-A and renders accurate thumbnails within `p95 ≤ 4 sec`.
- **AC3:** Switching B&W ↔ Color, Single ↔ Duplex, or page range updates total sheet count, per-page price, and standalone/bundle fee in `< 150 ms`.

### Story 2 — Privacy-Verified Auto-Deletion
> *As a professional or KYC filer, I want assurance that my file cannot be viewed by staff and is deleted immediately after printing.*
- **AC1:** Print job UI on dark-store picker device displays **only Order ID, page count, sleeve size, and print status**—never file name or content preview.
- **AC2:** Encrypted file is pulled via single-use signed URL to a locked local print spooler (no OS desktop/Downloads persistence).
- **AC3:** On printer `JOB_COMPLETE` callback (or 30-min TTL on failure/cancellation), cloud object is hard-deleted and user receives an in-app **Deletion Timestamp Receipt** (`"File permanently purged at 10:14 AM"`).

### Story 3 — Seamless Basket Bundling
> *As a user ordering urgent documents, I want to add a folder, pen, or snacks without paying a second delivery fee.*
- **AC1:** Checkout displays 3 contextually relevant dark-store SKUs (in-stock only) in a one-tap horizontal tray.
- **AC2:** Adding any grocery/stationery item bringing non-print subtotal ≥ ₹149 automatically waives the ₹19 print handling fee and updates the live savings label.

### Story 4 — Dark-Store Fault Resilience
> *As a dark-store operator, I need print jams or toner depletion to never silently stall customer orders.*
- **AC1:** Printer telemetry (paper-out, jam, toner < 10%) pings store lead dashboard immediately.
- **AC2:** If a job fails to start within 90 sec, the system auto-routes to the secondary pod (if present) or triggers an instant SMS/push offer to cancel for 100% auto-refund + ₹25 Zepto Cash apology credit.

---

## 5. Privacy & Security Model (Zero-Retention Pipeline)

| Layer | Control | Guarantee |
|---|---|---|
| **Transit & Upload** | TLS 1.3 + client-side SHA-256 checksum; short-lived presigned upload URL | No public buckets; zero WhatsApp/email relays. |
| **At Rest (Transient)** | KMS-encrypted ephemeral S3 prefix with **hard 30-minute S3 lifecycle expiration** | Even if webhooks fail, files physically cannot persist past 30 min. |
| **Dark-Store Print Agent** | Headless kiosk agent runs in RAM-backed spooler; OS downloads disabled; auto-shred after CUPS/IPP `completed` event | Store pickers never see filenames, thumbnails, or raw PDFs. |
| **Physical Handling** | Single-page blind cover sheet (`Order #ZP-4821 — 6 sheets, Seal Immediately`) placed face-down into **opaque tamper-evident kraft/poly sleeve** | Reduces incidental visual exposure during packing & transit. |
| **Audit & Compliance** | Store `order_id`, `page_count`, `print_spec`, `upload_ts`, `purge_ts` only (no file content or filenames in analytics/logs) | Ready for India DPDP Act 2023 data-minimization alignment. |

---

## 6. Dark-Store Operations Constraints

- **Space Footprint:** ~12 sq ft wall-mounted rack near packing station (1 commercial duplex B&W laser, 1 color laser/inktank, 1 UPS/stabilizer, paper/kraft-sleeve bin).
- **Concurrency & Cap:** Max **50 pages/order** and max **5 concurrent queued jobs/printer**; overflow gracefully switches card to `"High Demand — ETA 20–25 min"` rather than failing SLA silently.
- **Peak-Hour Protection:** During extreme grocery surges (e.g., IPL match end, heavy rain, 7–9 PM dinner spike), store ops toggle can temporarily enforce **bundled-only** or cap standalone print orders to protect grocery dispatch `p90`.
- **Consumables Replenishment:** Nightly restock trigger when A4 paper bin < 500 sheets or toner < 15%, automated via existing dark-store inventory ERP.
- **Maintenance:** AMC vendor SLA of 4-hour swap on Tier-A metro clusters; store backup pod ensures near-zero downtime.

---

## 7. Instrumentation, Metrics & Experiment Plan

### Metric Tree
- **North Star Metric:** **Weekly Profitable Print Orders per Enabled Dark Store** (target pilot exit: ≥ 175/week = 25/day with CM1 ≥ ₹20 standalone / ₹32 blended).
- **Acquisition & Activation:** Print card CTR, Upload-to-Preview completion rate (target ≥ 70%), Preview-to-Paid conversion (target ≥ 45%).
- **Retention & Cross-Sell:** 30-day repeat print user rate (target ≥ 22%), Bundled order share (target ≥ 35%), Non-print attach rate (target ≥ 25%).
- **Operational Guardrails:**
  - Print queue-to-sleeve time `p90 ≤ 3.5 min`
  - Print defect/refund rate `< 1.5%`
  - Grocery dispatch `p90` regression `≤ +20 sec`
  - Zero privacy/purge-TTL SLA breaches (`purge_ts - completed_ts ≤ 5 min` for 99.9%+ jobs)

### Phased Rollout & Experiment Plan

| Phase | Duration | Scope | Experiment / Gate | Exit Criteria to Advance |
|---|---|---|---|---|
| **Phase 0: Smoke Test** | 2 weeks | 5% traffic in 5 pin codes | Fake-door card + price/privacy survey | ≥ 3.5% card CTR & ≥ 35% stated fee acceptance |
| **Phase 1: Controlled Pilot** | 6 weeks | 5 Tier-A dark stores | Full MVP; A/B test ₹19 flat fee vs ₹0 bundled ≥ ₹149 | ≥ 25 orders/day/store, CM1 ≥ ₹20 standalone, defect < 1.5% |
| **Phase 2: Optimization** | 4 weeks | 5 → 25 dark stores | Cross-sell tray ranking + Share-Sheet rollout + auto-delete trust badge A/B | Bundled share ≥ 35%, 30-day repeat ≥ 22%, payback < 4 months |
| **Phase 3: Scale** | Quarters 2–4 | 25 → 350 Tier-A stores | Regional rollout using campus/metro density scoring | Network-wide profitable CM2 & zero grocery SLA degradation |
