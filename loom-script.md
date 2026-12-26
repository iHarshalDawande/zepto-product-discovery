# 3-Minute Loom Walkthrough Script — Zepto Print

> **Format:** Screen-share [deck/index.html](deck/index.html) with small webcam bubble in bottom-right. Target duration: **2:55–3:10**. Calm, crisp pacing—let each headline number breathe for a beat.

---

### `0:00 – 0:18` | Slide 1 — Cover
- **Visual cue:** Hold on Slide 1; cursor lightly traces the 4 headline KPI cards.
- **Script:**
  > "Hi, I'm Harshal. This is a 0-to-1 product discovery case study for **Zepto Print**—turning existing urban dark stores into 10-minute, privacy-first printing nodes. In three minutes, I'll walk through the opportunity, why Zepto can win against local shops and Blinkit, how we protect the 10-minute SLA and user privacy, and why the unit economics pay back a ₹1 lakh printer pod in under three months."

---

### `0:18 – 0:38` | Slide 2 — Problem & Thesis
- **Visual cue:** Advance to Slide 2; hover briefly on *Broken Alternative* then *Zepto's Unfair Edge*.
- **Script:**
  > "Urban India is digital-first, yet still hits paper last-mile walls—exam submissions, KYC, visas, client decks—often at 8 AM or 10 PM when local xerox shops are shut. Online printers like Printo take 24 to 72 hours. Zepto already sits 1.5 kilometers from these users with idle midday rider capacity. The thesis is simple: don't compete on ₹2 bulk xerox. Own urgent 1-to-50-page moments with zero inventory risk."

---

### `0:38 – 0:55` | Slide 3 — Market Sizing
- **Visual cue:** Advance to Slide 3; highlight the ₹1,800 Cr SAM and the bottom GMV bar.
- **Script:**
  > "Using transparent bottom-up estimates, India's urban retail print market is roughly ₹10,800 crore. Narrowing to 15 million active quick-commerce users across top metros gives a ₹1,800 crore serviceable wedge. A conservative Year-3 target of 350 Tier-A stores doing 65 orders a day captures ₹79 crore in print-only revenue—just 4.4% of SAM—or ₹122.5 crore once ₹150 incremental baskets on 35% attached orders are counted."

---

### `0:55 – 1:12` | Slide 4 — Competitive Positioning
- **Visual cue:** Advance to Slide 4; underline the *Zepto Print* highlighted row.
- **Script:**
  > "Blinkit Print proved dark-store printing is technically feasible, which de-risks the category. Where we differentiate is trust and UX: neighborhood shops rely on WhatsApp and shared PCs, exposing IDs and contracts. Zepto wins on visible auto-deletion, live flattened previews, and one-tap stationery bundling."

---

### `1:12 – 1:30` | Slide 5 — Personas & JTBD
- **Visual cue:** Advance to Slide 5; note the disclaimer line at the bottom.
- **Script:**
  > "I modeled three urgent personas as simulated discovery templates—not fabricated interviews: students racing 8 AM deadlines, remote professionals printing sensitive decks or visas, and legal/KYC filers who can't risk formatting errors or leaked ID scans. Before building hardware, Sprint 0 validates these with 18 live interviews."

---

### `1:30 – 1:48` | Slide 6 — MVP Scope
- **Visual cue:** Advance to Slide 6; scan from *MVP* to *Out-of-Scope*.
- **Script:**
  > "Our MVP stays ruthlessly tight to protect the 10-minute SLA: PDF and image uploads capped at 50 pages, B&W or color A4, duplex, 4×6 photos, live preview, sealed kraft sleeve, and a ₹19 handling fee waived on ₹149 bundled carts. Bulk textbook runs, spiral binding, and COD are explicitly out of scope."

---

### `1:48 – 2:06` | Slide 7 — Privacy Architecture & Ops
- **Visual cue:** Advance to Slide 7; move left-to-right across the 4 steps.
- **Script:**
  > "For privacy, store staff never see customer files. Uploads hit encrypted storage with a hard 30-minute TTL, spool straight into RAM on a headless print agent showing only an Order ID, go face-down into an opaque sealed sleeve, and trigger an automated hard-delete receipt the moment printing completes."

---

### `2:06 – 2:28` | Slide 8 — Unit Economics
- **Visual cue:** Advance to Slide 8; point to the *CM1* and *CM2* rows across Standalone vs Bundled.
- **Script:**
  > "Here's the economic engine on a ₹95 standalone base order: direct consumables, sleeve, tending, and payment fees total ₹29.50—that's nearly 69% gross margin before delivery. After a ₹38 dedicated rider, standalone still clears ₹27.50 CM1 and ₹20.83 CM2. Better yet, even when we waive the ₹19 fee on a bundled order, marginal rider cost drops to ₹6—so bundled orders generate ₹13 more CM1."

---

### `2:28 – 2:45` | Slide 9 — Break-Even & Sensitivity
- **Visual cue:** Advance to Slide 9; circle the red `−₹0.20` cell in the stress test.
- **Script:**
  > "Fully loaded break-even is just 10 blended orders a day—or 11 standalone—and at 45 orders a day, the ₹1 lakh pod pays back in about 80 days. The stress test highlights one real risk: a ₹65 low-B&W order during a ₹45 rain surge goes slightly negative. That's why we pair a ₹19 fee floor with a peak-hour bundled-only toggle."

---

### `2:45 – 3:02` | Slide 10 — Metrics & Rollout
- **Visual cue:** Advance to Slide 10; end cleanly on *Next Decision Needed*.
- **Script:**
  > "Our North Star is weekly profitable print orders per store, guarded by a 3.5-minute queue-to-sleeve p90 and zero regression on core grocery dispatch. Rather than scaling blind, we gate rollout: a 2-week fake-door smoke test, a 5-store pilot targeting 25 orders a day, then expansion toward 350 Tier-A stores. All docs, unit economics, and code-free deck are linked in the repo—thanks for watching."
