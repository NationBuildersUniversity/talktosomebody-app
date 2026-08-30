# TalkToSomebody — Real Codebase (Web + API)

This is a genuinely runnable full-stack project — not a UI mockup. It has:

- **`/backend`** — Node.js/Express + Socket.io API. Real auth (OTP), real matching
  queue, real-time chat with **server-side** content moderation, resources,
  experts, membership/referral, and an admin moderation console API.
- **`/frontend`** — React (Vite) web app that talks to the backend over REST
  and WebSockets.

I built this by actually running it — starting the server, signing up two
real test users, matching them, sending messages through the live Socket.io
connection, confirming a personal-info message gets silently blocked and a
crisis-language message triggers the private safety overlay, and building
the frontend for production with zero errors. It works.

## Running it locally

You need Node.js 18+ installed.

**Backend:**
```bash
cd backend
npm install
npm run dev        # starts on http://localhost:4000
```

**Frontend** (in a second terminal):
```bash
cd frontend
npm install
npm run dev         # starts on http://localhost:5173, opens in your browser
```

Open `http://localhost:5173`. Sign up with any email/phone — since there's
no real SMS/email provider wired up yet, the verification code is shown
directly in the UI (clearly labeled "dev mode"). To see a real match, open
the app in two different browser windows (or one normal + one incognito)
and sign up as two different users.

**Admin console:** go to `/admin-login`. Dev credentials (shown on the login
screen): `moderator@talktosomebody.dev` / `changeme123`, any digits for 2FA.

## What's real vs. what's mocked

This project is honest about the difference — every mock is commented in
the code with what it needs to become in production. The big ones:

| Area | Right now | Needs to become |
|---|---|---|
| ID/age verification | Accepts a checkbox, no real check | A real KYC vendor (Persona, Onfido, Stripe Identity) |
| SMS/email codes | Returned directly in the API response | A real provider (Twilio Verify, etc.) — never echoed to the client |
| Voice calls | UI shell only, no real audio | A real WebRTC provider (Twilio, Agora, Daily.co) |
| Database | In-memory (`backend/src/store/db.js`), resets on restart | Postgres via a real ORM (Prisma), with the schema this file already implies |
| Content moderation | Regex-based (`backend/src/middleware/moderation.js`) | A managed moderation API (OpenAI Moderation, Google Perspective) layered on top |
| Payments/subscriptions | Records a plan string, takes no real payment | Apple/Google in-app purchase (required on mobile) or Stripe Billing (web) |
| Admin auth | One hardcoded password + any-digit "2FA" | Real SSO + enforced 2FA + a staff directory |
| Group chat | Routes into the same 1:1 chat as a placeholder | A real multi-party room (Socket.io rooms already exist — needs a proper N-person UI and moderation fan-out) |

## Why this matters more here than in a typical app

This product's entire value proposition rests on people trusting it with
some of the hardest moments in their life — job loss, grief, divorce, and
sometimes real crisis. The moderation layer (`moderation.js`) is genuinely
wired end-to-end and actually blocks/flags things server-side, which is the
correct architecture — but the regex patterns in it are a starting point,
not a validated safety system. Do not treat this code as "safety-complete"
just because it runs. Before any real user touches this:

1. Get the crisis-language detection reviewed by someone with real
   clinical/safety expertise — a false negative there is the highest-stakes
   failure mode in the entire product.
2. Get the Terms of Service, disclaimer, and data handling reviewed by an
   actual attorney (see the PRD's Legal & Compliance section).
3. Verify every hotline number per country against an authoritative source
   before launch, and keep that list under active maintenance.
4. Staff a real, trained human moderation team before opening this to the
   public — the admin console here is the *interface* for that team, not a
   replacement for it.

## Deploying it for real, with your own domain

If you own a domain (e.g. through Bluehost) but your hosting plan is a
**shared/WordPress plan**, it cannot run this backend — shared hosting has
no way to run a persistent Node.js/WebSocket process. That's true of
Bluehost's shared and WordPress-specific plans specifically; only their VPS
or Dedicated Server plans support Node.js at all, and even then it takes
manual setup via WHM.

The simplest reliable path: keep your domain's DNS at Bluehost, but host
the two services elsewhere, built for exactly this:

- **Backend → [Render](https://render.com)** (free tier to start, supports
  long-running Node processes and WebSockets)
- **Frontend → [Vercel](https://vercel.com)** (free tier to start, built for
  static React apps)

### 1. Put the code on GitHub
Both Render and Vercel deploy from a Git repository. Create a free GitHub
account if you don't have one, create a new repository, and push this
project to it.

### 2. Deploy the backend to Render
- New → Web Service → connect your GitHub repo
- Root directory: `backend`
- Build command: `npm install`
- Start command: `npm start`
- Add an environment variable `JWT_SECRET` set to a long random string
  (don't reuse the dev default in `auth.js`)
- After it deploys, Render gives you a URL like
  `https://talktosomebody-backend.onrender.com` — copy it

### 3. Deploy the frontend to Vercel
- New Project → import the same GitHub repo
- Root directory: `frontend`
- Add an environment variable `VITE_API_URL` set to the Render URL from
  step 2 (no trailing slash)
- Deploy — Vercel gives you a URL like `https://talktosomebody.vercel.app`

### 4. Point your domain at it
In Vercel: Project → Settings → Domains → add `talktosomebody.app`. Vercel
will show you exactly which DNS record to add (usually an `A` record for
the root domain and/or a `CNAME` for `www`).

In Bluehost: go to your domain's DNS management (not the hosting/website
side — the domain's DNS zone editor) and add the record(s) Vercel gave you.
DNS changes can take anywhere from a few minutes to a few hours to take
effect.

You do not need to touch or cancel your Bluehost hosting plan — it can keep
serving whatever else it serves (like WordPress sites) on other
subdomains; you're only redirecting where `talktosomebody.app` itself
points.

### Before real users touch it
Everything in the "What's real vs. what's mocked" table above still
applies — deploying this makes it reachable on the internet, not
production-ready. In particular: swap the dev-mode OTP display for a real
SMS/email provider, swap the in-memory database for Postgres before you
restart the server and lose all data, and do not leave the default admin
password in place.

## Where the rest of the plan lives

The PRD, technical architecture doc, and business plan built earlier in
this project cover the product decisions this codebase implements. Worth
re-reading alongside this code, especially the Trust & Safety Architecture
and Legal & Compliance sections.
