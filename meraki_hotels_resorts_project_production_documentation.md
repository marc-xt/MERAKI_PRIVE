# MERAKI HOTELS & RESORTS — Flagship Hospitality & Direct Booking Platform

**Division:** Meraki Hotels & Resorts (A Meraki Companies Enterprise)  
**Benchmark:** Marriott Bonvoy Luxury Digital Experience  
**Architecture:** Zero-Build Production Single-Page Application (`index.html`) with Persistent Client State

---

## 1. Executive Summary & Brand Identity

**Meraki Hotels & Resorts** is a luxury hospitality and direct-reservation web application engineered to merge the brushed-titanium aerospace precision of **Meraki Companies** with the commercial booking velocity, brand-tier segmentation, and loyalty ecosystem of **Marriott Bonvoy**.

### Visual & Typographic System
* **Primary Brand Mark:** Custom inline geometric SVG `M` monogram crowned by a tapered orbital arch (`#FFFFFF` & `#C5CDD6` metallic gradients).
* **Color Architecture:**
  * **Obsidian (`#0A0D12`) & Obsidian Light (`#131822`):** Sticky navigation, twilight hero, loyalty portal, and reservation checkout.
  * **Architectural Alabaster (`#F8F7F4`) & Linen (`#EFECE6`):** High-legibility editorial portfolio and suite specification surfaces.
  * **Champagne Gold (`#C6A87C`):** Primary conversion CTAs, member rates, and status accents.
  * **Meraki Privé Blue (`#1E88E5`):** Loyalty points redemption, `5th Night Free` badges, and elite member indicators.
* **Typography:** `Cormorant Garamond` (editorial serif display), `Montserrat` (wide-tracked geometric display & badges), and `Plus Jakarta Sans` (high-legibility UI & booking controls).

---

## 2. Core Functional Modules

### A. Live Direct Booking Engine
* **Destination & Property Filtering:** Instant filtering across all 6 global sanctuaries (*The Meraki Kampala*, *Tokyo Ginza Sky Tower*, *Zermatt Alpine Glass Chalets*, *Amalfi Cliffside Terraces*, *Serengeti Starlight Reserve*, and *New York Hudson Penthouse*).
* **Dynamic Stay Calculator:** Real-time night count validation between check-in and check-out dates, multi-room (`1–4`) and guest (`Adults` / `Children`) stepper popover.
* **Rate Plans & Multi-Currency Conversion:** Live conversion across `USD ($)`, `EUR (€)`, `GBP (£)`, and `UGX (USh)`, paired with Special Rate selectors (`Member Rate -10%`, `Corporate -15%`, `Diplomatic -12%`, and `Standard Flexible`).
* **Meraki Privé Points Toggle:** One-click switch between cash and points pricing with automated **5th Night Free** math (`Chargeable Nights = N - floor(N / 5)`).

### B. Brand Tier Segmentation & 6 Flagship Sanctuaries
Benchmarked to Marriott Bonvoy's portfolio architecture, properties are organized across four distinct hospitality tiers:
1. **Meraki Sovereign:** Flagship palaces and sky towers (*The Meraki Kampala*, *Tokyo Ginza Sky Tower*).
2. **Meraki Reserve:** Zero-footprint nature, safari, and alpine sanctuaries (*Zermatt Alpine Glass Chalets*, *Serengeti Starlight Reserve*).
3. **Meraki Residences:** Extended-stay coastal villas with private yacht tenders (*Amalfi Cliffside Terraces*).
4. **Meraki Pulse:** Design-forward urban executive towers (*New York Hudson Penthouse*).

### C. Deep Property & Suite Reservation Drawer
* **Multi-Tab Visual Galleries:** Switch between `Architecture`, `Signature Suite`, and `Fine Dining & Spa` photography alongside heliport/aviation access specifications.
* **3 Suite Tiers:** Compare *Horizon Deluxe King* ($1.0\times$), *Panoramic Corner Suite* ($1.85\times$), and *The Meraki Presidential Sky Villa* ($3.15\times$).
* **Instant Confirmation & Persistence:** Generates unique `MRK-XXXXX` confirmation codes, credits/debits Privé Points, and persists reservations to `localStorage`.

### D. `My Trips` Portfolio & `Meraki Moments`
* **Itinerary Management:** Slide-over drawer displaying confirmed sanctuary stays and curated experiences (*Private Helipad Transfer Over Lake Victoria*, *Michelin Omakase Chef's Table*, *Crater Dawn Safari*, *Alpine Cryo Ritual*) with full cancellation and points-refund support.

### E. Meraki Privé Loyalty & 24/7 Global Concierge
* **Tier Explorer & Annual Estimator:** Interactive tabs (`Silver`, `Gold`, `Platinum`, `Obsidian`) and dual-slider calculator estimating annual points and complimentary reward nights.
* **24/7 Priority Dispatch:** Modal and inline concierge forms for private jet charters, helipad transfers, and executive summits.

---

## 3. Production Readiness Checklist & Architecture

| Layer | Implementation Details |
| :--- | :--- |
| **Resilient Tailwind Initialization** | Guarded `applyMerakiTailwindConfig()` executed on CDN `onload` and fallback inline invocation to prevent `ReferenceError: tailwind is not defined`. |
| **Client-Side Persistence** | All bookings, curated Moments, member balances, currency preferences, and special rate selections persist automatically via `localStorage` (`meraki_hospitality_prod_v1`). |
| **Keyboard & ARIA Accessibility** | Semantic landmarks (`<header>`, `<nav>`, `<section>`, `<article>`, `<aside>`, `<footer>`), ARIA modal roles, `aria-live="polite"` toast notifications, outside-click popover dismissal, and global `Escape` key closing for all drawers/modals. |
| **Graceful Image Fallbacks** | All external photography includes `onerror="this.style.display='none'"` over styled obsidian/linen containers so layouts never break offline. |
| **Zero-Build Deployment** | Self-contained `index.html` requires no bundler or build step—ready for immediate static hosting. |
| **Production Hardening** | SEO/meta/OG tags, JSON-LD, favicon/manifest, robots/sitemap, and Vercel security/cache headers included. |

---

## 4. Deployment & Backend Integration Guide

### Static Hosting Deployment (Vercel, Netlify, Cloudflare Pages, S3)
1. Deploy the repository root as a static project (no build command, output directory `.`).
2. `index.html` is the production entry point; `vercel.json` provides security headers and clean URL config for Vercel.
3. Enforce HTTPS and confirm the shipped security headers (`Content-Security-Policy`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`).
4. Update the placeholder domain in `index.html`, `robots.txt`, and `sitemap.xml` after assigning your final domain.

### Connecting Production APIs (Next Steps for Enterprise Scale)
To transition from client-side persistence to live central reservation systems (CRS):
* **Availability & Rates API:** Replace the static `PROPERTIES` base rates in `renderProperties()` with an async fetch to your Opera Cloud / Sabre Hospitality REST endpoint (`/api/v1/availability`).
* **Payment Gateway:** Integrate Stripe Elements or Adyen Drop-in inside `completeDirectReservation()` before issuing the `MRK-XXXXX` confirmation code.
* **CRM & Concierge Dispatch:** Wire `handleModalConciergeSubmit()` and `handleInlineConciergeSubmit()` to Salesforce Hospitality Cloud or a Twilio WhatsApp Business webhook.