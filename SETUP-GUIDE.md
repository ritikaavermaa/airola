# Airola — Setup Guide

**Everything you need to do, in order, in plain English.**

There are three jobs here:

| # | Job | Time | Cost |
| --- | --- | --- | --- |
| A | Set up the database in Sydney so bookings come to you | ~30 min | Free to start |
| B | Give yourself admin access to see every booking | ~5 min | Free |
| C | Buy contact@airola.com.au with Google Workspace | ~30 min | ~$11/month |

Do them in that order. A and B must happen together. C can wait, but there's one
step in B that's easier if you do C first — I'll flag it when we get there.

---

# PART A — The database (Supabase)

## A1. What Supabase actually is

Think of it as three things in one:

- **A filing cabinet** — every booking, lead, host and cleaner gets stored here
- **A bouncer** — decides who's allowed to see which files
- **A front desk** — handles logins and passwords for your hosts

Your website already knows how to talk to Supabase. The code is written. What's
missing is the filing cabinet itself — the folders and the bouncer's rulebook.
That's what we're building.

Right now your `.env` file points at a Supabase project sitting in **London**.
Two problems: your own privacy policy tells Australian customers their data is
held in Australia, and every click from Perth has to travel to England and back.
So we're making a new one in Sydney.

## A2. Create the account

1. Go to **<https://supabase.com>** and click **Start your project**
2. Sign up with GitHub or with your email — either is fine
3. If it asks you to create an **organisation**, name it `Airola`.
   Choose the **Free** plan for now.

## A3. Create the project — get the region right

Click **New project** and fill it in:

| Field | What to put |
| --- | --- |
| Name | `airola-au` |
| Database Password | Click **Generate a password**, then **copy it somewhere safe** |
| Region | **Southeast Asia (Sydney) — `ap-southeast-2`** |
| Plan | Free |

> **The password.** Save it in your password manager right now. You will almost
> never need it, but if you ever do and you don't have it, the only fix is
> resetting it. It is *not* your login password — it's the database's own.

> **The region is the one thing you cannot change later.** If you pick wrong you
> have to delete the project and start again. Sydney. `ap-southeast-2`.

Click **Create new project** and wait about two minutes while it builds.

## A4. Build the tables

1. In the left sidebar click **SQL Editor**
2. Click **New query**
3. Open the file `supabase/schema.sql` from your project folder
4. Select **everything** in it (Ctrl+A), copy, paste into the Supabase editor
5. Click **Run** (bottom right, or Ctrl+Enter)

You want to see **"Success. No rows returned"** in green.

If you get a red error, copy the error message and come back to me — don't try to
guess at it. The file is safe to run more than once, so nothing is broken.

### What you just created

| Table | What lives in it |
| --- | --- |
| `profiles` | One row per person who signs up — name, email, phone, and whether they're a host or you |
| `quote_requests` | **Your leads.** Someone fills in the quote form without an account, it lands here |
| `properties` | The Airbnbs your hosts register |
| `cleaning_tasks` | Real bookings — scheduled, assigned to a cleaner, paid, done |
| `staff` | Your cleaners |
| `notifications` | The in-app alerts |
| `giveaway_entries` | Entries to the $1 clean giveaway |

### The bouncer, explained

The technical name is **Row Level Security**, and it's the most important thing in
that file. Without it, your website's public key — which sits in the browser of
every single visitor, where anyone can find it — would let a stranger download
every customer record you have.

With it on, the rules are:

- A host who logs in sees **only their own** properties and bookings. Nobody
  else's. It's enforced by the database itself, not by the website, so there's no
  way to trick the page into showing more.
- **Anyone** can submit a quote request or a giveaway entry — they need to be able
  to, they're not logged in.
- **Only an admin** can read those quote requests. That's you.

## A5. Point your website at the new database

1. In Supabase, go to **Project Settings** (gear icon) → **API Keys**
2. Copy the **Project URL** — it looks like `https://abcdefgh.supabase.co`
3. Copy the **anon / public** key
4. Open `.env` in your project folder and replace the first two lines:

```
VITE_SUPABASE_URL="https://YOUR-NEW-URL.supabase.co"
VITE_SUPABASE_ANON_KEY="YOUR-NEW-ANON-KEY"
```

Leave the two Google Sheets lines underneath exactly as they are.

> **Which key?** Only ever the **anon / public** one. If you see a key labelled
> `service_role` or `secret` — that one bypasses every security rule in the file
> you just ran. It never goes in `.env`, never goes on the website, never goes in
> a screenshot.

5. **Restart the dev server.** Stop it with `Ctrl+C`, then `npm run dev` again.
   Vite only reads `.env` when it starts, so without this nothing changes.

## A6. Set the site URL so confirmation emails work

In Supabase: **Authentication** → **URL Configuration**

- **Site URL**: `https://airola.com.au`
- **Redirect URLs**: add `http://localhost:3000/**` as well, so signup still works
  while you're testing on your own machine

Without this, the confirm-your-email links people click will send them to the
wrong place.

## A7. Do the same on Vercel

Your live site does **not** read your local `.env` file. You have to tell Vercel
separately.

1. <https://vercel.com> → your `airola` project → **Settings** → **Environment Variables**
2. Add all four, for Production, Preview and Development:

| Name | Value |
| --- | --- |
| `VITE_SUPABASE_URL` | your new Sydney URL |
| `VITE_SUPABASE_ANON_KEY` | your new anon key |
| `VITE_APPS_SCRIPT_URL` | copy from `.env` |
| `VITE_SHEETS_TOKEN` | copy from `.env` |

3. Go to **Deployments** → newest one → **⋯** → **Redeploy**

Environment variables are baked in at build time, so an existing deployment won't
pick them up. You have to redeploy.

---

# PART B — Your admin access

## B1. How the admin role works

Inside `schema.sql` there's a short list of email addresses. When someone signs up
on the website, the database checks their email against that list. On the list →
**admin**. Not on it → **owner** (a normal host).

Right now the list contains exactly one address: **contact@airola.com.au**

- **Admin** sees the Command Centre at `/admin` — every booking, every lead, every
  host, plus the team page and the follow-up Action Queue
- **Owner** sees only their own properties and bookings

## B2. Create your account

**If you've already done Part C** and contact@airola.com.au works:

1. Go to your site → **Log In** → **Sign Up**
2. Sign up as `contact@airola.com.au`
3. Check that inbox, click the confirmation link
4. Log in — you'll land straight on `/admin`

**If you haven't set up the email yet** — sign up with your Gmail instead, then
promote yourself by hand:

1. Sign up as `ritsandugc@gmail.com`, confirm, log in
2. Supabase → **SQL Editor** → **New query** → paste and Run:

```sql
update public.profiles
set role = 'admin'
where lower(email) = lower('ritsandugc@gmail.com');
```

3. Log out of the website, log back in. You're now on `/admin`.

Later, once the business email exists, sign up again with it and it becomes admin
automatically — the list already has it.

## B3. Check it worked

Supabase → **SQL Editor**:

```sql
select email, name, role from public.profiles;
```

You want `admin` next to your email.

## B4. Where your leads actually appear

**On the website**, logged in as admin, at `/admin` — the Command Centre shows
guest quote requests alongside real bookings, with the customer's name, phone,
email, address and the price they were quoted.

**In Supabase directly**, which is often faster in the morning. Left sidebar →
**Table Editor** → `quote_requests`. Newest at the top.

**As ready-made queries** — I've put a set in `supabase/admin-access.sql`. Paste
any section into the SQL Editor and Run. There's a today's-leads list, a
call-back list, upcoming jobs, a money summary, and a marketing list that only
includes people who actually ticked the opt-in box.

## B5. Getting told about a new lead

Supabase stores the lead but won't ring your phone. Three options, cheapest first:

1. **Just check `/admin` each morning.** Free. Honestly fine at low volume.
2. **Database Webhook → your phone.** Supabase → **Database** → **Webhooks** →
   create one on `quote_requests`, event `INSERT`, pointing at a Zapier or Make
   webhook URL. From there, send yourself an SMS, an email, or a WhatsApp.
   Zapier's free tier covers a handful a day.
3. **Email yourself via an Edge Function** using a service like Resend. Free for
   3,000 emails a month, but it's a bit of code — worth doing once you're getting
   real volume.

Say the word and I'll wire up option 2 or 3.

## B6. Two things about the free plan

**It pauses.** A free Supabase project with no traffic for **7 days** gets paused
automatically. Your data is safe, but the site stops working until you log in and
un-pause it. Once you have real customers, move to **Pro at US$25/month** — it
never pauses and it gives you daily backups, which on the free plan you do not
have at all.

**No backups.** Until you're on Pro, take your own copy now and then: Supabase →
**Table Editor** → `quote_requests` → the export button → CSV.

---

# PART C — contact@airola.com.au with Google Workspace

## C1. What you're buying

You already own `airola.com.au`. That gets you the *name*. It does not come with
a mailbox — a mailbox is a separate thing you rent from someone whose job is
storing and delivering mail. You've picked Google, so you get Gmail's interface
and app, with your business address instead of a gmail.com one.

## C2. What it costs

Google Workspace **Business Starter**, Australia, as of 2026:

| Billing | Price per person per month |
| --- | --- |
| Annual commitment | **~$10.98 AUD** inc. GST (~$9.90 ex-GST) |
| Month-to-month (Flex) | **~$12.98 AUD** inc. GST |

Start on **Flex**. Yes it's ~$2 more a month, but you can walk away any time, and
you don't yet know how many mailboxes you'll want. Switch to annual once you do.

One user is enough to begin with. `contact@airola.com.au` can be that user, and
you can add **aliases** — `hello@`, `bookings@`, `accounts@` — that all land in
the same inbox at **no extra cost**. You only pay again when a second *person*
needs their own separate login.

There's usually a **14-day free trial**, and Google often gives new customers
around 20% off the first year — the code appears during signup, don't go hunting
for one elsewhere.

## C3. Sign up

1. Go to **<https://workspace.google.com>** → **Get started**
2. Business name `Airola`, number of employees **Just you** (you can add people
   later), country **Australia**
3. Enter your name and a contact email — **use your Gmail here**, this is just
   where Google reaches you during setup
4. When it asks *"Does your business have a domain?"* → **Yes, I have one** →
   type `airola.com.au`
5. Create your username: `contact` → giving you **contact@airola.com.au**
6. Set a password. Add your payment details for the trial.

## C4. Prove you own the domain

This is the fiddly bit, and it's fiddly for everyone. Google needs proof you
actually control `airola.com.au` before it will deliver mail for it. You prove it
by adding a record to your domain's DNS settings.

**DNS** is the phone book of the internet. Your domain has an entry in it, and
you edit that entry wherever you're managing the domain.

### First: work out where your DNS actually lives

This trips people up. You bought the domain from a registrar — VentraIP, Crazy
Domains, GoDaddy, Netregistry, whoever. But your **website** is on Vercel. So
your DNS records are in one of two places:

- **Still at the registrar** — you pointed the domain at Vercel using A/CNAME
  records. Edit DNS at the registrar.
- **At Vercel** — you changed the domain's *nameservers* to Vercel's. Then the
  registrar no longer controls DNS and everything happens in the Vercel dashboard
  under **Settings → Domains → airola.com.au**.

Quick way to tell: log into your registrar and look at the nameservers. If they
say something with `vercel-dns.com`, your DNS is at Vercel. Otherwise it's at the
registrar.

### Then: add Google's verification record

Google shows you a **TXT record** that looks like
`google-site-verification=xxxxxxxxxxxxxxxxxxxx`.

Wherever your DNS lives, add:

| Field | Value |
| --- | --- |
| Type | `TXT` |
| Name / Host | `@` (or leave blank — it means the domain itself) |
| Value | the whole `google-site-verification=...` string |
| TTL | leave default, or `3600` |

Save, go back to Google, click **Verify**. Usually a couple of minutes; can take
up to an hour. If it fails, wait 15 minutes and try again before changing
anything.

## C5. Add the MX records — this is what makes mail arrive

Verification proves ownership. **MX records** are what actually route mail to
Google. Without them the address exists but nothing reaches it.

In the same DNS panel, **delete any existing MX records first** (leftovers from
the registrar's default parking mail will silently swallow your mail), then add:

| Type | Name / Host | Priority | Value |
| --- | --- | --- | --- |
| MX | `@` | 1 | `smtp.google.com` |

That single record is Google's current setup. If Google's own setup wizard shows
you five records instead (`aspmx.l.google.com`, `alt1...` and so on), that's the
older format — use whatever the wizard shows you, both work.

MX changes typically take 10–60 minutes, occasionally up to 24 hours.

## C6. Test it, both directions

1. From your Gmail, send a message to `contact@airola.com.au`
2. Open <https://mail.google.com> logged in as contact@airola.com.au — it should
   be sitting there
3. Reply, and check it lands back in your Gmail

Both directions have to work. Receiving alone isn't enough.

## C7. Then do these three things

**Add your aliases.** Admin console (<https://admin.google.com>) → **Directory** →
**Users** → click your user → **User information** → **Alternate email addresses**.
Add `hello@`, `bookings@`, `info@`. Free, and they all arrive in the one inbox.

**Set up SPF and DKIM.** Without these, mail you send to customers has a real
chance of landing in spam — and quote follow-ups landing in spam costs you
bookings.

- **SPF** — add a TXT record: Name `@`, Value `v=spf1 include:_spf.google.com ~all`
- **DKIM** — Admin console → **Apps** → **Google Workspace** → **Gmail** →
  **Authenticate email** → **Generate new record**, then paste what it gives you
  as a TXT record in your DNS, then come back and click **Start authentication**

**Put it in your phone.** Gmail app → add account → Google → sign in as
contact@airola.com.au. Now you see enquiries the moment they arrive.

## C8. If Google Workspace turns out to be more than you need

Not a recommendation to switch, just so you know what's out there:

| Option | Cost | Trade-off |
| --- | --- | --- |
| **Zoho Mail** | Free for 1 user, or ~$1.50/user/month | Genuinely good. Interface isn't Gmail. |
| **Registrar mailbox** | ~$2–5/month | Simple, but basic webmail and weak spam filtering |
| **Email forwarding** | Often free | Mail arrives in your Gmail, but replying *as* contact@ needs extra setup and often looks wrong to the recipient |
| **Microsoft 365 Business Basic** | ~$8.20/user/month | Worth it only if you want Outlook and Office |

At one mailbox, the difference between Google and Zoho is about $10/month. Google
is the safer choice if you already live in Gmail.

---

# The checklist

**Database**

- [ ] Supabase account created
- [ ] Project `airola-au` created in **Sydney (ap-southeast-2)**
- [ ] Database password saved somewhere safe
- [ ] `schema.sql` run — "Success. No rows returned"
- [ ] `.env` updated with the new URL and anon key
- [ ] Dev server restarted
- [ ] Site URL + redirect URLs set under Authentication
- [ ] All four variables added in Vercel, and redeployed

**Admin**

- [ ] Signed up on the site
- [ ] `select email, role from public.profiles` shows `admin`
- [ ] `/admin` loads the Command Centre
- [ ] Submitted a test quote as a guest and watched it appear
- [ ] Decided how you'll be told about new leads

**Email**

- [ ] Google Workspace signed up
- [ ] TXT verification record added, domain verified
- [ ] Old MX records deleted, Google's MX added
- [ ] Sent and received a test message
- [ ] Aliases added
- [ ] SPF and DKIM set up
- [ ] Mailbox on your phone

**Still outstanding from the README, unrelated to the above**

- [ ] ABN — `pages/LegalPage.tsx` still says `[ABN TO BE ADDED]`
- [ ] Google review link — `GOOGLE_REVIEW_LINK` in `components/ActionQueue.tsx` is empty
- [ ] Public liability insurance confirmed to cover WA, before "fully insured" goes live
- [ ] Change `VITE_SHEETS_TOKEN` from its default `airola-sheets-2026-CHANGE-ME`

---

# Things that will bite you

**Never share the `service_role` key.** It ignores every security rule. The
`anon` key is designed to be public; that one is not. If it ever leaks, rotate it
immediately in Project Settings → API.

**Don't delete the London Supabase project yet.** Wait until the Sydney one has
been running fine for a couple of weeks. It costs nothing to leave it sitting
there.

**Restart after editing `.env`.** Every time. Vite reads it once, at startup.

**Vercel needs the variables separately, and needs a redeploy.** Changing them
without redeploying does nothing.

**Australian Privacy Act.** You're collecting names, phones, emails and home
addresses. Keep the data in Australia (that's what Sydney is for), only email
people who opted in (that's the Spam Act — the giveaway form has a tick box, and
query 9 in `admin-access.sql` respects it), and delete records you no longer need.
