# Airola — Airbnb Turnover Cleaning (airola.com.au)

Marketing site + host portal for Airola, a turnover cleaning service for short-stay hosts in Perth, Western Australia.

## Stack

- React 19 + TypeScript + Vite
- Tailwind CSS v4 (via `@tailwindcss/vite`)
- Supabase (auth + Postgres database with Row Level Security)
- Google Sheets (write-only backup log via Apps Script — see `docs/google-apps-script.gs`)

## Market & positioning

- Service area: Perth CBD and inner city (Northbridge, East/West Perth, Victoria Park, Burswood) plus the southern river suburbs (South Perth, Como, Applecross) and Fremantle.
- All prices are AUD and GST-inclusive.

| Package | One-off | Every turnover |
| --- | --- | --- |
| Standard Turnover (1 bed) | $129 | $109 |
| Guest-Ready Plus (1 bed) | $189 | $169 |

Additional bedrooms are +$40 each on any package. Add-ons: linen change $35/bed; essentials restocking, dishwashing, and fridge & microwave $25 each. Loyalty: $75 rebooking credit within 10 days of a completed clean; $25 win-back offer after 30 days of inactivity.

Pricing lives in three places and must be kept in sync:

- `pages/QuotePage.tsx` — `TIER_BASE` and `tierPrice()` (the live quote engine)
- `components/ChatBot.tsx` — `TIER_BASE` and `priceFor()` (chat assistant quotes)
- `pages/PricingPage.tsx` — the display-only `packages` array

## Run locally

1. `npm install`
2. `npm run dev` → http://localhost:3000

Environment variables live in `.env` (Supabase URL/key, Apps Script URL + token).

## Accounts & roles

- Visitors can request quotes and enter the giveaway without an account.
- Hosts sign up on the site (Log In → Sign Up); their properties/bookings are private to them (enforced by RLS).
- Admin: sign up with the admin email (jhansapratham@gmail.com or admin@airola.com.au) — the account is automatically granted the admin role and sees the Command Centre.

## Google Sheets backup

Quote and giveaway submissions are also appended to your Google Sheet as a backup log.
The old public read endpoint has been removed for data protection. Install the updated
script from `docs/google-apps-script.gs` and set the same secret token there and in
`.env` (`VITE_SHEETS_TOKEN`) — change it from the default value.

## Before launch — outstanding items

- [ ] **Supabase region.** The existing project sits in `eu-west-2` (London). Create a fresh project in `ap-southeast-2` (Sydney) and repoint `.env`, so Australian customer data is hosted onshore as the privacy policy states, and so latency is sane from Perth.
- [ ] **ABN.** `pages/LegalPage.tsx` has an `[ABN TO BE ADDED]` placeholder in the terms section.
- [ ] **Google review link.** `GOOGLE_REVIEW_LINK` in `components/ActionQueue.tsx` is empty; paste it once the Google Business Profile is live so the review-request automation can link directly.
- [ ] **Admin email.** Update the admin allowlist if `jhansapratham@gmail.com` is not the operator for the Australian business.
- [ ] **Domain.** Point `airola.com.au` at the Vercel deployment and confirm the canonical/sitemap URLs resolve.
- [ ] **Insurance wording.** Confirm the public liability policy covers WA before the "fully insured" claim goes live.
