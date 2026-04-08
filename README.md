# Champion Automotive Care — Website Redesign Pipeline

## Quick Reference
- **Owner:** Dennis Oyler
- **Contact:** dklo54@aol.com / (321) 729-0708
- **Current Site:** https://automotiverepairpalmbay.com
- **Recommended Price:** $1,200
- **Site Score:** 4/10
- **Tier:** HIGH

---

## Implementation Plan

### Design Direction

**Color Palette**
| Role | Color | Hex |
|---|---|---|
| Primary Brand | Championship Red | `#B01020` |
| Deep Background | Midnight Navy | `#152140` |
| Surface | Clean White | `#FFFFFF` |
| Light Surface | Ice Gray | `#F4F5F7` |
| Text | Near-Black | `#1B1B1B` |
| Muted | Medium Gray | `#6B7280` |
| Accent Line | Silver | `#C0C4CC` |

The existing red/navy/white identity is appropriate for an automotive brand — it reads as American, competent, and established. The redesign refines the palette rather than replacing it: the racing red becomes slightly deeper and more professional (less bright red, more maroon-adjacent), the navy is darker and richer, and the overall effect is "19-year established shop" rather than "racing promo flyer." Checkered flag motifs stay but are used as subtle design accents, not the visual focus.

**Typography**
- **Headings:** *Barlow Condensed* (Google Fonts) — Automotive industry standard, strong, slightly condensed for impact. Bold and SemiBold weights.
- **Body:** *Inter* (Google Fonts) — Clean, versatile, works well at small sizes for service lists and details
- **Labels / Badges:** *Barlow Condensed* uppercase — service categories, trust badges, ASE certification callouts

**Mood / Vibe:** Established, trustworthy, professional. This is a shop with 19 years in Palm Bay and ASE-certified techs — the site should feel like it's earned its reputation. Not flashy, not budget-looking. Think: the well-organized, clean shop where you actually want to leave your car.

---

### Sitemap

| Page | Purpose |
|---|---|
| **Home** | First impression — credibility, core services, working CTAs, social proof |
| **Services** | Complete organized service menu (replaces thin sub-pages with properly written content) |
| **Tires** | Dedicated page for new + used tire inventory and services |
| **About** | Dennis's story, ASE certification, 19 years, team credentials |
| **Reviews** | Google review showcase with 4.4 stars / 267 reviews |
| **Contact & Booking** | Real contact form, accurate hours, map, and an actual appointment request system |

---

### Page-by-Page Breakdown

---

#### HOME

**Section 1 — Hero (Full Viewport)**
- **Layout:** Full-bleed image of the shop exterior or service bay. Dark navy overlay (50%). Text left-aligned on desktop. Checkered flag used as a subtle diagonal stripe element in the bottom-right corner only — not a dominant visual.
- **Components:**
  - Eyebrow label (Barlow Condensed, uppercase, red): "PALM BAY, FL · SERVING BREVARD SINCE 2007"
  - Headline (Barlow Condensed Bold, ~60px): *"ASE-Certified Auto Repair You Can Count On."*
  - Subline (Inter, 18px): *"Champion Automotive Care has served Palm Bay and Brevard County for 19 years. Honest estimates, certified technicians, and service done right the first time."*
  - **Two CTAs — both must work:**
    - "Request an Appointment" → links to contact form on Contact page (functional)
    - "Call (321) 729-0708" → `tel:` link
  - Trust badge row: "4.4 ★ Google — 267 Reviews" + "ASE Certified" + "Since 2007"
- **Copy guidance:** Lead with 19 years and ASE certification — these are the two most credible signals for an auto shop. Absolutely no fake "Book Now" buttons.
- **Image guidance:** Shop exterior or a clean service bay with a vehicle on lift. If Dennis has real photos, use them. Avoid generic stock images of smiling mechanics with perfect teeth.
- **Mobile behavior:** Text centers, CTAs stack full-width, hero height 90vh.

**Section 2 — Trust Strip**
- **Layout:** Navy background, 4 columns of icon+stat
- **Components:**
  - ★ 4.4 Google Rating (267 Reviews)
  - 🔧 ASE Certified Technicians
  - 📅 Serving Brevard Since 2007
  - 🚗 All Makes & Models
- **Mobile behavior:** 2×2 grid

**Section 3 — Core Services Grid**
- **Layout:** 3-column card grid (2 tablet, 1 mobile). Red accent top border on cards.
- **Components:** 9 primary service cards:
  - Oil Changes & Lube | Brakes | AC Service | Alignments | Tires (New & Used) | Transmission | Cooling System | Tune Ups | Batteries & Electrical
- Each card: icon (line art), service name (Barlow Condensed Bold), 2-sentence description.
- **"View All Services" CTA** below grid → Services page.
- **Mobile behavior:** Single column, full-width cards.

**Section 4 — Why Champion (Differentiators)**
- **Layout:** Ice gray background. 3-column icon layout on desktop (1 column mobile).
- **Components:**
  - **ASE Certified** — "Our technicians hold current ASE certifications and complete ongoing training. You get expertise, not guesswork."
  - **Family-Owned** — "Champion has been Dennis Oyler's shop since 2007. When you bring your car here, you're working with the owner — not a corporate service manager."
  - **Honest Estimates** — "We'll tell you exactly what needs fixing and why before any work starts. No surprises on the invoice."
- **Mobile behavior:** Stacked single column.

**Section 5 — Reviews**
- **Layout:** Clean white background, 3-column card grid.
- **Components:** 3 featured reviews with 5-star strip, quote, attribution. Below: "See all 267 reviews on Google →" link.
- **Reviews to feature:**
  - "Always great service! Great quality used tires, quick service."
  - "Great job on repairs, honest and reliable service."
  - Third review: pull from current Google listing (Dennis to provide or authorize).
- **Mobile behavior:** Single card, carousel.

**Section 6 — Tires Feature**
- **Layout:** Red background section, white text. 2-column: left text, right tire image.
- **Components:**
  - Heading: "New & Used Tires — Palm Bay's Best Selection"
  - Body: "Champion carries new and used tires for passenger vehicles, trucks, and SUVs. Need a budget option? We have quality used tires at a fraction of new-tire prices."
  - CTA: "See Our Tire Selection" → Tires page
- **Mobile behavior:** Image above text.

**Section 7 — Contact Callout**
- **Layout:** Navy background, centered.
- **Components:**
  - Heading: "Ready to Book? Let's Get You Scheduled."
  - Subline: Mon–Sat 8am–5pm (corrected from footer inconsistency)
  - Two CTAs: "Request an Appointment" (red, solid) + "Call (321) 729-0708"
- **Mobile behavior:** Stacked, centered.

---

#### SERVICES PAGE

**Section 1 — Page Header**
- "Our Services" in Barlow Condensed. Subline: "ASE-certified repair and maintenance for all makes and models. Palm Bay, FL."

**Section 2 — Service Sections (Full Content)**

This page replaces the current ~15 thin sub-pages with properly written content organized in one scannable page. Each category has a header, description, and service list.

**Maintenance Services**
- Lube/Oil/Filter — "We use the right oil for your engine spec. Quick service, complete inspection."
- New Vehicle Maintenance — "Keep your warranty intact and your vehicle in peak condition from day one."
- Belts & Hoses — "Cracked belts or swollen hoses are a breakdown waiting to happen. We inspect and replace before they fail."
- Battery Service — "Testing, replacement, and terminal cleaning for all battery types."
- Wiper Blades — "Florida rain is intense. Fresh wiper blades every season."
- Tune Ups — "Spark plugs, air filters, fuel system — a complete tune-up improves performance and fuel economy."

**Brakes & Safety**
- Brake Repair & Replacement — "Pads, rotors, calipers, brake lines. We inspect the full system, not just what's squealing."
- Shocks & Struts — "Worn struts affect handling and safety. We test and replace for a smoother, safer ride."
- Wheel Balancing & Alignment — "Uneven tire wear, pulling, or vibration? We balance and align to factory specs."

**Engine & Drivetrain**
- Engine Diagnostics — "Check engine light, rough idle, misfires. We read the codes and trace the real cause."
- Transmission Service — "Fluid changes, filter service, and automatic transmission repair."
- CV Boots — "Torn CV boots lead to joint failure. We catch them early and replace before they cost more."
- Fuel & Air Intake — "Fuel injector cleaning, throttle body service, air filter replacement."

**Climate & Cooling**
- AC Service — "Recharge, leak repair, compressor replacement. Brevard summers demand a working AC."
- Cooling System — "Radiator, thermostat, water pump, coolant flush. Overheating is preventable."
- Radiator Replacement — "When a flush isn't enough, we replace with quality parts."

**Tires**
- See Tires page (linked)

**Section 3 — ASE Certification Callout**
- "Every service at Champion is performed by ASE-certified technicians. That's not a slogan — it's a credential that requires ongoing testing and renewal."

---

#### TIRES PAGE

**Section 1 — Hero**
- "New & Used Tires — Palm Bay" — Barlow Condensed, large. Subline about selection.

**Section 2 — New Tires**
- Description of new tire services: brands carried, installation, balancing included.

**Section 3 — Used Tires**
- Description of used tire quality standards, price range, availability note ("call for current inventory").
- Pull quote: "Great quality used tires, quick service." — Google review

**Section 4 — Tire Services**
- Rotation | Balancing | TPMS | Flat Repair — brief descriptions.

**Section 5 — CTA**
- "Call (321) 729-0708 to check current tire availability." + Contact form link.

---

#### ABOUT PAGE

**Section 1 — Dennis's Story**
- Full-width 2-column: photo of Dennis (or shop) left, text right.
- Heading: "19 Years. One Standard."
- Body: Champion Automotive Care has operated at 1533 Georgia St NE in Palm Bay since 2007. Dennis Oyler has built the shop on a straightforward principle: ASE-certified work, honest estimates, no surprises. He and his team treat every vehicle like it belongs to someone who depends on it — because it does.

**Section 2 — ASE Certification Explained**
- What ASE certification means, why it matters, how Champion's techs maintain it.
- Photo: ASE certification plaques/badges if available.

**Section 3 — Shop Facts**
- 3-column: "In Business Since 2007" | "ASE Certified Team" | "267 Google Reviews"

---

#### REVIEWS PAGE

**Section 1 — Header**
- "What Palm Bay Says About Champion" — 4.4 ★ / 267 Reviews

**Section 2 — Reviews Grid**
- 3-column (stacks to 1 on mobile). 9+ review cards.
- Each: 5-star strip, quote, first name + date, Google logo.

**Section 3 — Write a Review CTA**
- "Had a great experience? Help others find us." → Direct Google review link.

---

#### CONTACT & BOOKING PAGE

**Section 1 — Contact Info (Accurate & Consistent)**
- Address: 1533 Georgia St NE, Palm Bay, FL 32907
- Phone: (321) 729-0708
- Email: dklo54@aol.com (or updated address if Dennis wants a professional one)
- **Hours: Mon–Sat 8am–5pm** — corrected, consistent across ALL pages including footer

**Section 2 — Appointment Request Form** (replaces broken "Book Now" button)
- Fields: Name*, Phone*, Email*, Vehicle (Year/Make/Model)*, Service Needed (dropdown + "Other" text)*, Preferred Day, Preferred Time (AM/PM), Additional Notes
- Submit: "Request My Appointment" (red, solid)
- Below form: "We'll call or email to confirm your appointment within 24 hours. For immediate assistance, call (321) 729-0708."
- **No "Book Now" wording unless real-time booking is integrated.** Use "Request an Appointment" throughout.

**Section 3 — Map**
- Embedded Google Maps iframe for 1533 Georgia St NE, Palm Bay.

---

### Component Specifications

**Navigation Bar**
- Sticky, navy background with thin red bottom border (2px)
- Logo: "CHAMPION AUTOMOTIVE CARE" in Barlow Condensed Bold white (or SVG recreation of existing logo)
- Links: Home | Services | Tires | About | Reviews | Contact
- Right: "Call (321) 729-0708" in red pill
- Mobile: hamburger → full-screen navy overlay, links in Barlow Condensed 28px

**Footer**
- 3-column (stacks to 1 mobile)
- Col 1: Logo + "Serving Brevard County Since 2007" + tagline
- Col 2: Service links
- Col 3: Address, phone, **corrected hours: Mon–Sat 8am–5pm** (NOT Mon–Fri)
- Bottom: "© 2025 Champion Automotive Care · Palm Bay, FL"
- Background: `#152140` (navy)
- Red top border (3px)

**Appointment Request Form**
- White card on ice gray background
- Red accent on focused fields
- Vehicle details field prominently placed — sets expectation that scheduling is vehicle-specific
- "Request My Appointment" — NOT "Book Now" (avoids the misleading promise)
- Success state: "Got it! We'll reach out within 24 hours to confirm your appointment."

**CTA Buttons**
- Primary: `background: #B01020; color: #fff; border-radius: 4px; padding: 13px 28px; font-family: Barlow Condensed; font-weight: 700; font-size: 16px; letter-spacing: 0.06em; text-transform: uppercase;`
- Phone CTA: same styling but links to `tel:3217290708`
- Ghost: `border: 2px solid #B01020; color: #B01020; background: transparent;`
- Hover: Primary darkens; ghost fills red

**Review Cards**
- White card, thin red top border (3px)
- 5 gold stars (SVG)
- Quote: Inter Regular, 15px, near-black
- Attribution: Inter, 12px, muted gray
- Google logo bottom right

---

### Technical Notes

**Stack:** Static HTML5 + Tailwind CSS v3 + vanilla JS. No CMS for v1.

**Critical Fixes — Must-Have Deliverables:**
1. **"Book Now" button replaced with "Request an Appointment" form** — functional, no misleading wording
2. **"Get Estimate" button replaced with a working contact form** — no more redirect to just a phone number
3. **Hours corrected to Mon–Sat 8am–5pm on every page** — footer, contact page, schema markup, and Google Business Profile (note to Dennis)
4. **Thin sub-page content consolidated** into the Services page with properly written descriptions per service

**Responsive Breakpoints:** 375px / 768px / 1280px. Mobile-first.

**SEO Basics:**
- `<title>`: "Champion Automotive Care | Auto Repair Palm Bay FL | ASE Certified"
- Meta per page
- LocalBusiness schema: NAP, hours (Mon–Sat), services list
- Target keywords: "auto repair Palm Bay FL," "ASE certified mechanic Palm Bay," "used tires Palm Bay FL"
- 267 reviews + 19 years in business are strong signals — make sure schema reflects review count and date established

**Performance Targets:** Lighthouse ≥ 90 mobile. Service page is content-heavy — use progressive loading for below-fold sections.

**Hours Consistency Audit:** Before launch, verify Mon–Sat 8am–5pm appears in: HTML footer, Contact page, LocalBusiness schema, meta description where mentioned. Do not go live with any inconsistency.

---

## Pricing Analysis

### Recommended Price: $1,200

**Scope Justification:**
- 6-page site: Home, Services, Tires, About, Reviews, Contact = Standard/Complex tier
- Services page consolidates ~15 thin existing sub-pages into one well-written, properly structured page — significant content writing and organization work
- Appointment request form replaces multiple broken CTAs — form design + success states
- Hours inconsistency correction is a specific deliverable tracked across all pages + schema
- Tires page is a distinct revenue-driving service that warrants its own page

**Price Breakdown:**
| Item | Value |
|---|---|
| Design & Development (6 pages) | $1,000 |
| Services content rewrite (15 services → organized, properly written) | $100 |
| Appointment request form build | $50 |
| SEO setup + schema | $50 |
| **Total** | **$1,200** |

**Payment Structure:**
- $600 upfront (50%)
- $600 on delivery

**Optional Upsells:**
| Service | Price |
|---|---|
| Monthly maintenance (updates, form monitoring, backups) | $75/mo |
| Google Business Profile optimization (hours fix, photos, service updates) | $150 one-time |
| Domain/hosting setup | $100 one-time |

**Upsell Note:** The GBP optimization is especially compelling here because the hours inconsistency is likely present on the GBP listing too. Fixing it there (and adding current photos) directly impacts whether Champion appears in local pack results. With 267 reviews at 4.4 stars, the raw material for top local visibility is already there.

---

## Pitch — Email Version

**Subject:** Your "Book Now" button doesn't actually book anything

Hi Dennis,

My name is David — I do web design for local Brevard businesses. I was looking at Champion Automotive Care's site at automotiverepairpalmbay.com and I want to flag a few things I noticed, because I think they're costing you customers.

Your "Book Now" button doesn't book an appointment. It redirects to your phone number. Same with your "Get Estimate" button — it doesn't give estimates, it just shows your contact info. In 2025, most customers — especially younger ones — expect to actually book online when they click "Book Now." When the button lies, they feel misled and go to the next result on Google. It's not a trust issue with you — it's a trust issue with the button.

There's also an hours inconsistency: your footer says Monday–Friday, but your main content says Monday–Saturday. Anyone planning a Saturday visit who checks the footer might not come. I can't tell you how many leads that's cost, but it's not zero.

Beyond those: your ~15 service sub-pages have very thin content (a few sentences each), which makes it hard for Google to rank you for specific searches like "brake repair Palm Bay" or "AC service Palm Bay." A 19-year-old shop with 267 Google reviews and ASE-certified techs should be dominating local search — and the site is holding that back.

I'd love to rebuild this site right. Six pages, a real appointment request form, corrected hours everywhere, all services written properly in one organized page, and a design that actually looks like a shop that's been earning trust since 2007. I'm quoting this at $1,200 — $600 upfront, $600 on delivery.

Happy to put together a quick mockup if that would help. No pressure — just wanted you to see what I saw.

David Gibson
dgib.me | Brevard County Web Design

---

## Pitch — In-Person Script

**Opening (stop by mid-morning, ask for Dennis):**
> "Hey Dennis — I'm David, I do web design for local businesses. Got about two minutes? I noticed something on your website I think is worth seeing."

**Bridge — Show the Problem (phone in hand):**
> "*(Load automotiverepairpalmbay.com)* You see this 'Book Now' button? *(tap it)* It doesn't book anything. It just shows your phone number. The button says 'Book Now' but the customer gets a phone number. For anyone who's browsing on their phone at 9pm trying to schedule for the morning, they either call right then or — more likely — they go to the next shop."

> "And this 'Get Estimate' button — same thing. Doesn't estimate anything. Just contact info."

> "*(scroll to footer)* Now look at your hours down here. Says Monday–Friday. But up top it says Monday–Saturday. Someone plans a Saturday visit, checks the footer, and thinks you're closed."

*(let that land)*

> "You've got 267 reviews at 4.4 stars. That's a great track record. The site's just not showing it — and two broken buttons are actively sending people away."

**Mockup Teaser:**
> "I put together a rough look at what this could look like. *(show mockup)* The 'Book Now' becomes a real appointment request form that emails you when someone fills it out. Hours are consistent everywhere. ASE certification is front and center. All your services are written out properly so Google actually ranks you for 'brake repair Palm Bay' and 'AC service Brevard.'"

**Price:**
> "I'm quoting this at $1,200. Six pages, a real working contact form, hours fixed everywhere, all the services properly written. $600 to start, $600 when you approve the finished site. I can also clean up your Google Business Profile listing for $150 — make sure the hours match there too and get your photos updated. But that's optional."

**Close:**
> "I won't push you on it. But those two broken buttons are a real problem and you deserve to know. If you want to think about it, I'll leave a card. If you want to move forward, we can shake on it right now."

---

### Objection Handlers

**Objection 1: "People just call me — I don't need an online booking thing."**
> "Phone works great when people are ready to call. But a lot of people — especially anyone under 40 — will fill out a form at 10pm and wait for your call in the morning rather than call a shop cold. The form doesn't replace your phone, it catches the people who won't call. Right now, those people hit 'Book Now,' see a phone number, and close the tab."

**Objection 2: "We've been in business 19 years — the site hasn't hurt us that much."**
> "Nineteen years is exactly the point. You've built a real reputation. The question is whether someone finding you for the first time on Google is seeing that reputation or seeing a site with broken buttons and inconsistent hours. Your loyal customers know you — but every new customer has to decide in 10 seconds whether to trust you. The site is making that harder than it should be."

**Objection 3: "I had someone build this already — I don't want to spend again."**
> "Totally fair. The site you have was probably the right decision at the time. But a few things have changed: customer expectations for online booking are different now, and the inconsistencies — the buttons, the hours — are actively turning people away. This isn't redoing something that works, it's fixing something that's broken. $1,200 is a one-time cost and the site is yours permanently."

---

## Strategic Notes

**Best time to visit:** Weekday morning, 8–10am. Dennis is likely to be in the shop and accessible before the full day rush. Avoid late afternoon — customers are often picking up cars and the team is wrapping jobs.

**Rapport tips:** 19 years in Palm Bay is the pride point — lead with it. "I looked at your site and saw you've been at this since 2007 — that's genuinely rare in this industry." Dennis likely knows his customers personally and prides himself on a family-run atmosphere. The word "honest" appears in his reviews repeatedly — mirror it.

**Urgency framing:** The broken CTAs are the most actionable issue because they're actively turning away warm leads — people who were already on the site and ready to book. Every day those buttons are broken, they're functioning as a "please go somewhere else" button. Frame it: "The customer already found you — the button is the only thing stopping them from booking."

**Hours Inconsistency:** This is a great secondary hook for the in-person visit — pull up the footer, show Mon–Fri, then scroll up and show Mon–Sat. A simple factual contradiction that takes 10 seconds to demonstrate. It demonstrates you looked closely at the site and it makes the case for a clean rebuild without being confrontational.

**GBP opportunity:** With 267 reviews, Champion is one of the higher-reviewed shops in the Palm Bay area. If the GBP listing also shows incorrect hours or is missing service categories, fixing it could move Champion from a lower map result to the local 3-pack — potentially doubling inbound traffic. This makes the $150 GBP upsell an easy sell once the main project is agreed.
