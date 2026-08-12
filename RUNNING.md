# How to run Airola

## 0. The one thing to get right: the folder

Your project is nested one level deep. Everything runs from the **inner** folder:

```
C:\Users\ritik\Downloads\Airola\          <- outer wrapper, do NOT run commands here
└── Airola\                               <- RUN EVERYTHING HERE (package.json lives here)
    ├── package.json
    ├── .env
    ├── index.html
    ├── index.tsx
    ├── App.tsx
    ├── pages\
    ├── components\
    └── node_modules\
```

**Rule of thumb:** if `dir` in your terminal doesn't show `package.json`, you are in the wrong folder.

---

## 1. Install Node.js (one time only)

Vite 6 and React 19 need **Node.js 20 or newer**. Download the LTS build from
<https://nodejs.org> and install it with the default options.

Check it worked — open PowerShell and run:

```powershell
node -v
npm -v
```

You want `node -v` to print `v20.x.x` or higher. If it says "not recognized", close and
reopen PowerShell (the installer needs a fresh terminal to pick up the PATH change).

---

## 2. Open a terminal in the right place

Easiest way: open File Explorer, navigate to `C:\Users\ritik\Downloads\Airola\Airola`,
click the address bar, type `powershell` and press Enter.

Or from any PowerShell window:

```powershell
cd C:\Users\ritik\Downloads\Airola\Airola
```

Confirm you are in the right spot:

```powershell
dir package.json
```

If that lists a file, you're good.

---

## 3. Install the dependencies (one time, then only after `package.json` changes)

```powershell
npm install
```

Takes 1–3 minutes the first time. It reads `package.json` and fills the `node_modules`
folder. You already have a `node_modules`, so this will be quick — but run it anyway to
be sure nothing is missing.

---

## 4. Run the site locally

```powershell
npm run dev
```

You'll see something like:

```
VITE v6.4.3  ready in 400 ms
➜  Local:   http://localhost:3000/
```

Open **<http://localhost:3000>** in your browser. Edit any file in `pages\` or
`components\`, hit save, and the browser updates instantly — no restart needed.

**To stop the server:** click the terminal and press `Ctrl + C`.

---

## 5. The commands, in full

Run all of these from `C:\Users\ritik\Downloads\Airola\Airola`.

| Command | What it does | When you use it |
| --- | --- | --- |
| `npm install` | Downloads dependencies into `node_modules\` | First time, and after pulling changes |
| `npm run dev` | Starts the live dev server on port 3000 | Every day, while working |
| `npm run build` | Compiles the whole site into `dist\` | Before deploying, to check it compiles |
| `npm run preview` | Serves the built `dist\` folder locally | To test the real production build |
| `npx tsc --noEmit` | Type-checks without building | To catch TypeScript errors early |

---

## 6. What each file actually does

You never run these directly — Vite loads them for you. This is just so you know where
to make changes.

**Entry point and shell**

| File | Role |
| --- | --- |
| `index.html` | The HTML page the browser loads first. Holds the `<title>`, meta description, and the Google **LocalBusiness schema** (your Perth address, phone, prices). Edit this for SEO. |
| `index.tsx` | Boots React and mounts `App` into the page. You will rarely touch this. |
| `App.tsx` | The router. Maps each URL (`/pricing`, `/quote`) to a page component, and holds the **page titles and meta descriptions** for SEO. |
| `index.css` | Global styles + Tailwind import. |
| `types.ts` | Shared TypeScript types (Property, CleaningTask, QuoteData…). |
| `db.ts` | All Supabase calls — login, signup, properties, bookings, notifications. |
| `sheets.ts` | Write-only backup of quotes/giveaway entries to your Google Sheet. |

**Pages** (in `pages\`) — one file per screen

| File | URL | What it is |
| --- | --- | --- |
| `LandingPage.tsx` | `/` | Homepage: hero, services, suburb list, FAQ, giveaway banner |
| `PricingPage.tsx` | `/pricing` | The two package cards and prices customers see |
| `QuotePage.tsx` | `/quote` | The live quote calculator |
| `QuoteReview.tsx` | `/quote/review` | Confirm-and-submit step |
| `GiveawayPage.tsx` | `/giveaway` | $1 clean giveaway entry form |
| `AboutUs.tsx` | `/about-us` | About page |
| `ContactPage.tsx` | `/contact` | Phone, email, WhatsApp, service area |
| `LegalPage.tsx` | `/legal` | Privacy, terms, cookies (**your ABN goes here**) |
| `LoginPage.tsx` | `/login` | Host sign up / sign in |
| `OwnerDashboard.tsx` | `/dashboard` | What a logged-in host sees |
| `AdminDashboard.tsx` | `/admin` | Your Command Centre — all bookings |
| `StaffManagementPage.tsx` | `/admin/team` | Add and manage cleaners |
| `AddPropertyPage.tsx` | `/add-property` | Host registers a property |
| `ThanksPage.tsx`, `BonusPage.tsx` | `/thanks`, `/giveaway/entered` | Confirmation screens |

**Components** (in `components\`) — reused across pages

| File | What it is |
| --- | --- |
| `Navbar.tsx` / `Footer.tsx` | Top nav and footer (footer holds your contact details) |
| `ChatBot.tsx` | The chat assistant — has its **own copy of the prices** |
| `ActionQueue.tsx` | Admin tool that drafts your WhatsApp follow-up messages |
| `NotificationCenter.tsx` | The notifications slide-out panel |
| `WhatsAppFAB.tsx` | The floating WhatsApp button |

**Config — leave alone unless you know why**

`package.json` (dependencies + the npm scripts), `vite.config.ts` (dev port 3000),
`tsconfig.json`, `vercel.json` (routing rules for deployment), `.env` (secrets).

---

## 7. Where to change prices

Prices live in **three** files. Change one and the others go out of sync, so always do
all three together:

1. `pages\QuotePage.tsx` → `TIER_BASE` and `tierPrice()` — the real calculator
2. `components\ChatBot.tsx` → `TIER_BASE` and `priceFor()` — what the chatbot quotes
3. `pages\PricingPage.tsx` → the `packages` array — the display-only cards

Also update `index.html` (the schema `makesOffer` block) and `App.tsx` (the pricing meta
description) so Google shows the right numbers.

---

## 8. The `.env` file

Already filled in. It holds your Supabase URL and key, and the Google Sheets script URL
and token.

Two rules:

- **Never commit it or share it.** It's already in `.gitignore`.
- **Restart `npm run dev` after editing it.** Vite only reads `.env` at startup.

Every variable must start with `VITE_` or the app can't see it.

---

## 9. Putting it live

The project is already linked to a Vercel project called `airola`.

```powershell
npm install -g vercel     # one time
vercel login              # one time
vercel --prod
```

Before the site works properly you also need to, in the **Vercel dashboard**, add the
same four `VITE_` variables from `.env` under Settings → Environment Variables. Vercel
does not read your local `.env` file. Then point the `airola.com.au` DNS at Vercel under
Settings → Domains.

---

## 10. When something breaks

**"npm is not recognized"**
Node.js isn't installed, or your terminal is stale. Install Node, then open a *new*
PowerShell window.

**"Could not read package.json" / "ENOENT"**
Wrong folder. `cd C:\Users\ritik\Downloads\Airola\Airola` and try again.

**"cannot be loaded because running scripts is disabled on this system"**
Windows is blocking npm. Run PowerShell as Administrator once:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**Port 3000 already in use**
Something else is on that port. Either stop it, or run `npm run dev -- --port 3001`.

**Blank white page, or login doesn't work**
Press `F12` in the browser and read the Console tab. Usually it's a missing or wrong
value in `.env` — check `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, then restart
the dev server.

**Weird errors after changing dependencies**
Delete `node_modules` and `package-lock.json`, then `npm install` again.
