# Airola — Launch Checklist

Ten things, in order. 1–5 block launch. 6–10 make launch actually work.

Already done, verified in the code: Australian phone number, AUD/GST pricing,
`lang="en-AU"`, Perth coordinates and WA suburbs in the LocalBusiness schema,
`sitemap.xml` and `robots.txt` (which correctly hides `/admin` and `/dashboard`
from Google). No UK leftovers anywhere.

---

## 1. Stand up the Sydney database — 30 min

Follow **Part A** of `SETUP-GUIDE.md`. Create the Supabase project in
`ap-southeast-2`, run `supabase/schema.sql`, update `.env`, restart the dev
server.

Nothing else on this list works until this is done. Right now the site has no
database it can legally use.

## 2. Give yourself admin access — 5 min

**Part B** of `SETUP-GUIDE.md`. Sign up, promote yourself, load `/admin`.

Then test it properly: open a private browser window, submit a quote as if you
were a customer, and watch it appear in the Command Centre. If it doesn't
appear, stop and fix it before anything else — that's your entire lead flow.

## 3. Get the ABN in — 10 min

`pages/LegalPage.tsx` still says `[ABN TO BE ADDED]`.

You cannot trade properly without it: no GST claims, no compliant invoices, and
your terms page currently has a visible placeholder in it. Register free at
<https://abr.gov.au> if you haven't. Then also register for GST — your prices
are advertised as GST-inclusive, which commits you to it.

## 4. Point the domain at Vercel — 20 min, then wait

Vercel → your project → **Settings** → **Domains** → add `airola.com.au` and
`www.airola.com.au`. Vercel tells you exactly which records to add at your
registrar.

Do this **before** the Google Workspace MX records (Part C), so you're only in
one DNS panel once and less likely to knock out your own mail.

Then check `https://airola.com.au` loads over HTTPS, and that `/pricing` works
on a hard refresh — that's what `vercel.json` is there for.

## 5. Buy contact@airola.com.au — 30 min, then wait for DNS

**Part C** of `SETUP-GUIDE.md`. ~$12.98 AUD/month month-to-month.

The address is already printed on your contact page, in your footer, in your
legal page and in your Google schema. Every one of those is currently a dead
link. This is the most visible broken thing on the site.

Don't skip SPF and DKIM. Quote follow-ups landing in spam costs you bookings.

---

## 6. Decide how you get paid

There is **no payment system on the site at all.** The `payment_status` field in
the database is something you tick by hand.

That's a legitimate choice for this business — quote, confirm, clean, invoice.
But decide it deliberately:

- **Manual (free, start here):** invoice by email, take bank transfer or PayID.
  Track it in `/admin` by setting payment status yourself.
- **Stripe (~1.7% + 30c):** proper card payments and deposits on the site. Real
  work to build — a few hours. Worth it once you're turning away no-shows.

Start manual. Move to Stripe when the admin becomes the bottleneck.

## 7. Create the Google Business Profile

<https://business.google.com>. Free, and for a local service business it's the
single biggest source of enquiries — bigger than the website itself early on.

Set it up as a **service-area business** (you travel to customers, you don't
have a shopfront), and list the same suburbs as your schema: Perth CBD,
Northbridge, East/West Perth, Victoria Park, Burswood, South Perth, Como,
Applecross, Fremantle.

Then two follow-ups in the code:

- Paste the review link into `GOOGLE_REVIEW_LINK` in `components/ActionQueue.tsx`
  — it's empty, so your review-request automation currently sends people nowhere
- Add your profile URL to `"sameAs": []` in `index.html`

## 8. Confirm the insurance actually covers WA

Your site says "fully insured". Check the public liability policy covers
Western Australia and covers cleaning work in properties you don't own.

If it doesn't, either fix the policy or remove the claim before you go live.
An unbacked insurance claim is a real problem, not a marketing quibble.

## 9. Tighten two security loose ends

**Change `VITE_SHEETS_TOKEN`.** It's still the default
`airola-sheets-2026-CHANGE-ME`. Set the same new value in `.env`, in your Apps
Script, and in Vercel.

**Move Supabase to Pro (US$25/mo) before you take real bookings.** The free plan
pauses your project after 7 days of no traffic and gives you **no backups at
all**. Losing a week of leads to a pause you didn't know about is a bad way to
learn this.

## 10. Test the whole thing on a phone, then go live

Not the desktop. Most of your hosts will find you on a phone.

Walk the full path yourself on a real mobile: land on the homepage → get a quote
→ submit it → confirm it lands in `/admin` → tap the WhatsApp button → tap the
phone number → tap the email address. Then sign up as a fake host, add a
property, book, and check from your admin account that you can see it — and that
a *second* fake host cannot.

Then deploy: `vercel --prod`.

Submit `https://airola.com.au/sitemap.xml` to Google Search Console the same day.

---

## The critical path

If you only do things in one order:

**1 → 2 → 4 → 5 → 3 → 10**

Database, admin, domain, email, ABN, test. Items 6–9 can follow in your first
week of trading. Item 7 (Google Business Profile) should be the same week —
it takes days to verify, so start it early even though it's not blocking.
