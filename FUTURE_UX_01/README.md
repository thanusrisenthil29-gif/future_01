# FUTURE_UX_01 — AquaPure: Local Service Business Website Redesign

Future Interns UI/UX Design Task 1 — Local Service Business Website Redesign.

## Project Overview
AquaPure is a fictional RO water purifier service and AMC (Annual Maintenance Contract) business in Madurai. The website is redesigned around one goal: turning visitors into booked service visits. Every page repeats a single primary call-to-action ("Book Free TDS Test"), shows transparent starting prices, and uses trust signals (ratings, warranty, same-day slots) to reduce hesitation before the lead form.

## Screens / Pages
1. **Homepage** — Hero with free TDS test offer, before/after TDS visual, trust stats, 3 core services with starting prices, 4-step "how it works", customer reviews, closing CTA banner.
2. **AMC Service Page** — 3 annual maintenance plans (Essential / Complete Care / Premium) with a highlighted popular plan, service areas across Madurai, and an expandable FAQ.
3. **Contact / Lead Page** — Short callback form (name, mobile, service, area, preferred time) with inline validation and a personalised success confirmation, plus phone/email/address card.

## Design Decisions / UX Rationale
- **One repeated CTA:** The free TDS test is the lowest-friction first step, so it appears in the header, hero and closing banners instead of competing actions.
- **Price transparency:** "From ₹499" pricing on the homepage answers the first question every visitor has and filters out unqualified leads.
- **Proof before the form:** Ratings, homes serviced, warranty and reviews appear before the contact page so trust is built before asking for a phone number.
- **Short lead form:** Only name and mobile are required; service/area/time are dropdowns. Selecting a service or plan anywhere on the site pre-fills the form, so users never re-type their choice.
- **Validation with friendly errors:** Invalid mobile numbers are flagged inline with a clear message, and success confirms exactly what will happen next (callback within 30 minutes).

## Colour Palette
- Deep blue `#075985` — headers, footer, trust
- Sky blue `#0284c7` — primary actions and highlights
- Aqua `#22d3ee` — accents, water freshness
- Background `#f0f9ff`, ink `#07304a`, muted text `#527084`

## How to Run
Open `index.html` in any browser. It is a single self-contained file (inline CSS/JS, no dependencies, no build step). Use the top navigation to switch between Home, AMC Service and Contact pages.

## Notes
Demo prototype for a UI/UX portfolio. Business name, prices, reviews and contact details are illustrative.

---
**Author:** Thanusri — Future Interns UI/UX Design Internship
