# 04 — Unit Economics & Sensitivity Model

> **Estimation Notice:** All costs and prices below are **illustrative bottom-up estimates in INR** modeled for a Tier-1 Indian metro dark store (FX reference: `₹84 = $1 USD`). Actual vendor contracts, city-level rider costs, and store rent allocations would be calibrated during the 5-store pilot.

---

## 1. Pricing Structure (Customer-Facing, Net of GST)

| SKU / Option | Customer Price | Notes |
|---|---|---|
| **B&W A4 (Single-sided)** | ₹4.00 / page | 75 GSM crisp A4 paper |
| **B&W A4 (Duplex)** | ₹6.00 / sheet (₹3/side) | Encourages lower paper cost + higher sheet margin |
| **Color A4 (Single-sided)** | ₹15.00 / page | High-yield color laser / inktank |
| **4×6 Glossy Photo** | ₹25.00 / sheet | Optional photo add-on |
| **Handling / Small-Cart Fee** | ₹19.00 / order | **Waived** when bundled with non-print basket ≥ ₹149 |

### Base Case Order Profile (Blended 12 Effective Pages)
- Weighted print subtotal across B&W, Color, and occasional photo orders: **₹76.00**
- Standalone handling fee (when not bundled): **₹19.00**
- **Standalone AOV (Print + Fee):** **₹95.00**
- **Bundled Print AOV (Fee waived):** **₹76.00** *(excludes attached grocery/stationery cart value)*

---

## 2. Fixed Store Pod Cost (Per Print-Enabled Dark Store)

| Cost Component | Capex / Monthly Basis | Daily Cost (INR) |
|---|---|---|
| Commercial B&W Duplex Laser Printer | ₹45,000 capex | — |
| Commercial Color Laser / Inktank Printer | ₹38,000 capex | — |
| UPS / Stabilizer + Wall Rack + Cabling | ₹17,000 capex | — |
| **Total Hardware Capex** | **₹1,00,000** (30-month / 900-day useful life) | **₹111.11 / day** |
| Preventive Maintenance, Rollers & AMC Reserve | ~₹1,167 / month | **₹38.89 / day** |
| **Subtotal: Printer Pod Fixed Cost** | **₹4,500 / month** | **₹150.00 / day** |
| Allocated Dark-Store Space (12 sq ft @ ₹250/sq ft/mo) | ₹3,000 / month | **₹100.00 / day** |
| Electricity / AC Thermal Load | ₹1,500 / month | **₹50.00 / day** |
| **Total Store Fixed Cost (Fully Loaded)** | **₹9,000 / month** | **₹300.00 / day** |

---

## 3. Per-Order Unit Economics (Base Case @ 45 Orders/Day/Store)

| Line Item (INR / order) | Standalone Order | Bundled Order (w/ Grocery) | Blended (65% / 35%) |
|---|---|---|---|
| Print Subtotal | ₹76.00 | ₹76.00 | ₹76.00 |
| Handling / Convenience Fee | ₹19.00 | ₹0.00 | ₹12.35 |
| **Net Print Order Revenue (AOV)** | **₹95.00** | **₹76.00** | **₹88.35** |
| Paper (10 sheets @ ₹0.55 + ₹1.50 photo reserve) | −₹7.00 | −₹7.00 | −₹7.00 |
| Toner / Ink (blended B&W + Color) | −₹9.50 | −₹9.50 | −₹9.50 |
| Packaging (rigid kraft mailer / waterproof A4 sleeve) | −₹5.50 | −₹5.50 | −₹5.50 |
| Store Pick/Pack & Tending (2.5 min @ ₹120/hr) | −₹5.00 | −₹5.00 | −₹5.00 |
| Payment Gateway (2%) + Cloud/Auto-Delete Compute | −₹2.50 | −₹2.50 | −₹2.50 |
| **Total Direct Variable Cost (excl. rider)** | **−₹29.50** | **−₹29.50** | **−₹29.50** |
| **Gross Profit (Before Delivery)** | **₹65.50** *(68.9%)* | **₹46.50** *(61.2%)* | **₹58.85** *(66.6%)* |
| Last-Mile Rider Cost Allocation | −₹38.00 *(dedicated trip)* | −₹6.00 *(marginal add-on)* | −₹26.80 |
| **CM1 (Contribution Margin, pre-fixed store)** | **₹27.50** *(28.9%)* | **₹40.50** *(53.3%)* | **₹32.05** *(36.3%)* |
| Fixed Store Cost Allocation (₹300 ÷ 45 orders/day) | −₹6.67 | −₹6.67 | −₹6.67 |
| **CM2 (Fully Loaded Contribution Margin)** | **₹20.83** *(21.9%)* | **₹33.83** *(44.5%)* | **₹25.38** *(28.7%)* |

> **Key Economic Insight:** Even after *waiving* the ₹19 handling fee, a **bundled print order delivers +₹13.00 MORE CM1** than a standalone order because the marginal rider cost drops from ₹38 to ₹6. This is why checkout bundling is a strategic priority, not just a UX nice-to-have.

---

## 4. Break-Even & Capex Payback Analysis

- **Printer-Only Break-Even (covering ₹150/day pod + AMC):**
  - Standalone only: `₹150 ÷ ₹27.50 = 5.45` → **6 orders / day**
  - Blended (65/35): `₹150 ÷ ₹32.05 = 4.68` → **5 orders / day**
- **Fully Loaded Break-Even (covering ₹300/day pod + AMC + space + power):**
  - Standalone only: `₹300 ÷ ₹27.50 = 10.91` → **11 orders / day**
  - Blended (65/35): `₹300 ÷ ₹32.05 = 9.36` → **10 orders / day**
- **Hardware Capex Payback (₹1,00,000 pod, Base Case Blended @ 45 orders/day):**
  - Daily CM1: `45 × ₹32.05 = ₹1,442.25 / day`
  - Less cash fixed costs (excl. non-cash depreciation): `₹38.89 AMC + ₹150.00 space/power = ₹188.89 / day`
  - **Net daily cash contribution:** `₹1,253.36 / day` (~₹37,600 / month)
  - **Payback period:** `₹1,00,000 ÷ ₹1,253.36` = **~80 days (~2.7 months)**

---

## 5. Sensitivity Analysis

### A. Daily Volume vs Fully Loaded CM2 / Order (Blended 65/35, Base AOV ₹88.35)

| Daily Orders / Store | Fixed Cost / Order | CM2 / Order (INR) | CM2 % | Monthly Net Cash / Store* |
|---|---|---|---|---|
| **15 orders/day** (Slow pilot) | ₹20.00 | ₹12.05 | 13.6% | ~₹8,756 |
| **25 orders/day** (Pilot exit gate) | ₹12.00 | ₹20.05 | 22.7% | ~₹18,371 |
| **45 orders/day** (Base Case) | ₹6.67 | **₹25.38** | **28.7%** | **~₹37,601** |
| **65 orders/day** (Year-3 SOM avg) | ₹4.62 | ₹27.43 | 31.1% | ~₹56,831 |
| **90 orders/day** (Tier-A peak store) | ₹3.33 | ₹28.72 | 32.5% | ~₹80,868 |

*\*Monthly Net Cash = (Orders/day × ₹32.05 − ₹188.89 cash fixed cost) × 30 days, before depreciation and corporate overhead.*

### B. Stress Test: Standalone AOV vs Dedicated Rider Cost (CM1 / Order)

| Standalone AOV \ Rider Cost | ₹30 (Dense zone) | **₹38 (Base Case)** | ₹45 (Peak/Rain surge) | ₹52 (Severe crunch) |
|---|---|---|---|---|
| **₹65** (Low B&W-only) | ₹14.80 | ₹6.80 | −₹0.20 | −₹7.20 |
| **₹80** | ₹25.10 | ₹17.10 | ₹10.10 | ₹3.10 |
| **₹95 (Base Case)** | **₹35.50** | **₹27.50** | **₹20.50** | **₹13.50** |
| **₹115** (Color/Photo heavy) | ₹49.20 | ₹41.20 | ₹34.20 | ₹27.20 |

*(Assumes direct variable cost scales proportionally at ~31% of AOV for paper/toner/PG; exact ₹29.50 at ₹95 base case. Notice that at ₹65 AOV during a ₹45+ rain surge, standalone orders flip negative—justifying a **peak-hour surge/bundled-only toggle** and the **₹19 handling fee** floor.)*
