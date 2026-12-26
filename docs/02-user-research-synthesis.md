# 02 — User Research Synthesis & JTBD Canvas

> **Research Integrity Notice:** Because this is an independent portfolio concept study without access to Zepto's internal panels, the personas, pain-point clusters, and theme frequencies below are **structured hypothetical/simulated discovery templates** derived from domain knowledge and observable urban printing behaviors—*not* primary user interviews. No fabricated verbatim quotes are presented as real participant transcripts. Each persona includes a concrete **validation question** to test in live interviews during a Sprint 0 discovery phase.

---

## 1. Target Personas

### Persona A — "Rohan", College Student (High Frequency, B&W Heavy)
- **Profile:** 20, undergrad living in a hostel/PG within 1.5 km of campus; owns a laptop and smartphone, no printer.
- **Trigger Moments:** 8 AM assignment submissions, lab manuals, admit cards, exam notes, club posters (occasionally).
- **Current Workaround:** Night-before panic runs to campus gate xerox shop (often closed after 8:30 PM) or asking a hostel friend who owns a printer.
- **Willingness to Pay:** Sensitive to per-page price on 100+ page notes, *willing* to pay ₹19–₹25 convenience fee on urgent 5–20 page submissions or split a cart with roommates.
- **Key Validation Question:** *In the last 30 days, how many times did you miss a deadline, delay class, or pay extra transport just to get a document printed?*

### Persona B — "Meera", Remote / Hybrid Professional (High Trust, High Basket)
- **Profile:** 29, product designer / consultant working from a Tier-1 apartment; travels frequently for client reviews.
- **Trigger Moments:** Client deck handouts, signed vendor NDAs, visa/passport renewal packets, boarding passes for elderly parents, resumes before in-person interviews.
- **Current Workaround:** Printing at the office the day before, or reluctantly emailing sensitive docs to a neighborhood shop and waiting while standing in a queue.
- **Willingness to Pay:** Low price sensitivity on printouts; **very high value on time saved, print sharpness, and file privacy.** High propensity to attach coffee, stationery, or household items.
- **Key Validation Question:** *When you last printed a sensitive work or personal ID document outside the office, what concerned you most—price, time, print quality, or file privacy?*

### Persona C — "Vikram", Urgent Legal / Govt Filer (Episodic, Zero-Error Tolerance)
- **Profile:** 38, salaried homeowner or freelancer dealing with rental agreements, bank KYC, court/registrar filings, Aadhaar/PAN copies, insurance claims.
- **Trigger Moments:** Broker/bank agent arriving in 30 minutes needing signed copies; passport appointment tomorrow morning; property tax submission.
- **Current Workaround:** Rushing to a crowded DTP/photocopy center near a bank or tehsil, hunting for parking, hoping the shop doesn't mess up single- vs double-sided formatting.
- **Willingness to Pay:** High willingness to pay for **guaranteed delivery, accurate B&W/color specs, and verifiable deletion of ID scans** (Aadhaar/PAN/bank statements).
- **Key Validation Question:** *If an app guaranteed automatic deletion of your ID document within 5 minutes of sealing the envelope, would that change where you print KYC/legal papers?*

---

## 2. Jobs-to-be-Done (JTBD) Canvas

| Dimension | Functional Job | Emotional Job | Social Job |
|---|---|---|---|
| **Core Job Statement** | *"When I need a physical copy of a digital file right now, help me print it accurately and receive it at my door in minutes without owning a printer or leaving my desk."* | Feel **calm, prepared, and in control** instead of rushed, anxious about missing a deadline, or exposed about leaving personal files on a stranger's PC. | Show up **organized, professional, and dependable**—handing over crisp, clean documents in an exam hall, interview, client room, or government counter. |
| **Push (Away from status quo)** | Closed shops after 8 PM; long queues; USB viruses; wrong duplex/crop prints; WhatsApp forwarding friction. | Embarrassment of scrambling last-minute; unease about Aadhaar/contract PDFs remaining on shop PCs. | Being seen as unprepared during key moments (late submission, sloppy creased printout). |
| **Pull (Toward Zepto Print)** | 10-min delivery; live preview; mobile Share-Sheet upload; sealed tamper-evident sleeve; stationery add-ons. | Relief ("handled in 60 seconds"); peace of mind from visible auto-deletion timer. | Effortless preparedness without interrupting deep work or family time. |
| **Anxiety (Blocking switch)** | Will formatting break (margins/fonts)? Will color match? Will it arrive bent/wet? | "Can I really trust a delivery app with my PAN card or NDA?" | "What if a dark-store picker reads my document while packing?" |
| **Habit (Keeping old behavior)** | Muscle memory of walking to the corner xerox shop; cheaper ₹2/page sticker price. | Perceived control of watching the shopkeeper print it live in front of you. | Supporting a familiar neighborhood shopkeeper (minor factor for urgent runs). |

---

## 3. Hypothesized Pain-Point Themes (Ranked for Discovery Validation)

| Rank | Theme | Affected Personas | Severity | Proposed Design Response |
|---|---|---|---|---|
| **1** | **Unpredictable Access / Closed Hours** — Print needs spike early morning (7–9 AM) and late night (8:30–11 PM) when local shops are shuttered. | Students, Legal/Govt, Remote Pros | **Critical** | Leverage dark-store operating hours (6 AM–11 PM+). Show real-time ETA on upload screen. |
| **2** | **File Privacy & Persistence Fear** — Sending ID proofs, bank statements, or NDAs over WhatsApp to a shared shop computer feels unsafe. | Remote Pros, Legal/Govt | **Critical** | Zero-WhatsApp encrypted upload, server-side print rendering, **no local file storage on store tablets**, automated hard-delete + confirmation receipt. |
| **3** | **Formatting & Spec Errors** — Wrong orientation, clipped margins, unintended duplex/color charges, or low-contrast scans. | All 3 | **High** | Client-side PDF flattening + exact **page-by-page live thumbnail preview** before checkout. Lock duplex/page-range controls clearly. |
| **4** | **Transit Damage & Weather** — Loose A4 sheets folded, dog-eared, or rain-soaked during monsoon bike delivery. | Remote Pros, Legal/Govt | **High** | Mandatory **rigid kraft mailer / waterproof A4 poly-sleeve** (budgeted at ₹5.50/order in unit economics). |
| **5** | **Commute / Queue Time Tax** — Spending 30–45 min round-trip for a ₹20 printout creates a massive hidden time cost. | All 3 | **High** | 10-minute doorstep SLA + one-tap repeat-order/basket bundling. |
| **6** | **Missing Finishing Basics** — People who need a printout almost always need a **folder, pen, highlighter, or stapler** too. | Students, Legal/Govt | **Medium** | Contextual checkout cross-sell tray tied to existing Zepto stationery SKUs. |

---

## 4. Sprint 0 Primary Research Plan (Validation Protocol)

Before writing production code, execute a 2-week Sprint 0 discovery sprint to replace these simulated assumptions with primary evidence:

1. **In-Depth Interviews (n = 18):** 6 students (near target college dark stores), 6 remote/hybrid professionals, 6 recent legal/KYC filers (screened for ≥1 out-of-home print in past 30 days).
2. **Focus Prompts (Non-Leading):**
   - *"Walk me through the very last time you needed something printed outside your home or office."*
   - *"How did the file get from your phone/laptop onto paper?"*
   - *"What was the most annoying or worrying part of that experience?"*
   - *"Did you buy or need anything else with those pages?"*
3. **Behavioral Smoke Test (Fake-Door):** Show a `Zepto Print — Coming Soon (10 min)` card inside the app for 5% of sessions in 5 pilot pin codes; measure CTR, upload intent, and convenience-fee acceptance before deploying ₹5L of hardware.
