# MERAKI Hotels & Resorts — Luxury Hospitality & Direct Booking

Production-ready static web experience for **Meraki Hotels & Resorts** (a Meraki Companies enterprise).  
Built as a zero-build single-page application with client-side booking flow, itinerary management, and Meraki Privé loyalty interactions.

## What's included

- `index.html` — production single-page app (booking engine, property showcase, loyalty, concierge, itinerary)
- `favicon.svg` — brand favicon/app icon
- `site.webmanifest` — PWA metadata
- `vercel.json` — Vercel deployment config (security headers, clean URLs, caching)
- `robots.txt` / `sitemap.xml` — crawl/indexing basics
- `meraki_hotels_resorts_project_production_documentation.md` — product/architecture notes

## Local preview

Open `index.html` directly in a browser, or run a static server:

```bash
# Python
python -m http.server 8080

# Node (if installed)
npx serve .
```

Then visit `http://localhost:8080`.

## Deploy to Vercel

### Option A — Vercel CLI (recommended)

```bash
npm i -g vercel
vercel login
vercel --prod
```

When prompted:
- **Set up and deploy?** Yes
- **Framework preset:** Other
- **Build command:** *(leave empty)*
- **Output directory:** `.`

### Option B — Vercel Dashboard (Git)

1. Push this folder to a GitHub/GitLab/Bitbucket repository.
2. In Vercel, click **Add New Project** and import the repo.
3. Framework preset: **Other**.
4. Build Command: **None** (leave empty).
5. Output Directory: `.` (root).
6. Deploy.

### Option C — Drag and drop

Deploy the folder as a static project in the Vercel dashboard (no build step).

## Post-deploy checklist

- [ ] Update the placeholder production URL in `index.html`, `robots.txt`, and `sitemap.xml` if you use a custom domain (search for `meraki-hotels-resorts.vercel.app`).
- [ ] Confirm security headers in browser devtools (Response Headers) after deploy.
- [ ] Test booking flow, points redemption, itinerary persistence, and concierge forms on mobile and desktop.
- [ ] Replace demo Unsplash imagery with licensed brand assets for commercial use.
- [ ] Connect real services (see below) before accepting live reservations/payments.

## Production integration points

The UI is production-shaped, but the following flows are currently client-side demos:

- **Availability/rates:** replace static `PROPERTIES` rates with your CRS/PMS availability API.
- **Payments:** integrate Stripe/Adyen inside `completeDirectReservation()` before confirming a reservation.
- **CRM/concierge:** wire `handleModalConciergeSubmit()` and `handleInlineConciergeSubmit()` to your CRM/ticketing/WhatsApp workflow.
- **Auth/loyalty:** replace local demo sign-in with real identity (OAuth/OIDC) and a loyalty ledger backend.
- **Persistence:** bookings/points currently persist in `localStorage` (`meraki_hospitality_prod_v1`).

## Notes

- The app uses the Tailwind CDN for zero-build styling. For stricter CSP/performance at scale, consider a compiled Tailwind build.
- External images are loaded from Unsplash for demo purposes.
