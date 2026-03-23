# CallMate AI — Complete Manual Actions Runback
*Compiled: 23 March 2026 | Everything that requires your direct action*

> This document is the single source of truth for every task Computer could not automate. Work through each section in priority order. Every item includes exact URLs, costs, and success criteria — no ambiguity, no guesswork.

---

## HOW TO USE THIS DOCUMENT

1. Start at **Section A** (48-hour critical items) and work downward
2. Each task has a checkbox — copy this into Notion, Linear, or Apple Notes
3. Items marked ⚠️ are blockers — downstream tasks cannot proceed until they're done
4. Items marked 💡 are recommendations, not blockers
5. Estimated total time: ~6–8 hours across the first week

---

## A. CRITICAL — Complete Within 48 Hours

These items gate everything else. Nothing downstream works without them.

---

### A1. Register ABN ⚠️ BLOCKER
*Gates: domain registration, Stripe, Google Workspace, Pty Ltd conversion*

- [ ] Navigate to: **https://www.abr.gov.au/business-super-funds-charities/applying-for-an-abn**
- [ ] Click "Apply for an ABN" → redirects to Australian Business Register portal
- [ ] Select entity type: **Sole Trader** (fastest, no ASIC registration, convert to Pty Ltd before raising seed)

**Have ready:**
| Document | Where to find |
|---|---|
| Tax File Number (TFN) | Your ATO records or myGov |
| Photo ID | Driver's licence number OR passport number |
| Business activity description | Use: *"AI-powered telephone answering services for small businesses"* |
| Business start date | 24 March 2026 |
| Business address | Your home address (Canberra, ACT) |

**Expected outcome:** 11-digit ABN issued immediately on-screen (e.g., `12 345 678 901`). Confirmation letter arrives by post within 14 days.

| Detail | Value |
|---|---|
| Cost | FREE |
| Time | 30–45 minutes |
| Urgency | Do first — blocks Steps A2, A4, A5 |

---

### A2. Register Domains ⚠️ BLOCKER
*Gates: Vercel deployment, email setup, all customer-facing URLs*
*Requires: ABN from Step A1*

**Available domains (confirmed 23 March 2026):**

| Domain | Status | Action | Priority |
|---|---|---|---|
| `callmateai.com.au` | 🟢 Available | **Register immediately** | Critical |
| `getcallmate.com.au` | 🟢 Available | Register as defensive hold | High |

**Taken domains (do not attempt):**

| Domain | Owner | Risk |
|---|---|---|
| `callmate.ai` | Kolkata-based AI calling company | Active competitor |
| `callmate.com.au` | AU competitor — "No Missed Calls!" AI phone agent | **Direct AU competitor** |
| `callmateai.com` | Parked/squatted — no live site | Could attempt purchase ($500–2000 USD typical) |
| `getcallmate.com` | AI Lead Conversion Platform (launched 22 March 2026) | Active, different product |
| `usecallmate.com` | "Callmate Business OS" — AI financial assistant | Active, different product |
| `callmate.io` | Same as getcallmate.com | Active |

**Registration steps:**
- [ ] Go to **https://ventraip.com.au**
- [ ] Create an account
- [ ] Search for `callmateai.com.au` → Add to cart
- [ ] Search for `getcallmate.com.au` → Add to cart
- [ ] During checkout, enter your ABN when prompted (required for `.com.au`)
- [ ] Pay (~$9.95 + $9.95 = ~$20 AUD for both, 1 year)
- [ ] After registration, note the nameservers — you'll update these when connecting to Vercel

| Detail | Value |
|---|---|
| Cost | ~$20 AUD total |
| Time | 15 minutes |
| Registrar | VentraIP (ventraip.com.au) — Australian, AU-domain specialist |

---

### A3. Trademark Search ⚠️ DECISION REQUIRED
*This determines whether you proceed with "CallMate AI" or rebrand now (while cost is $0)*

**The problem:** At least 5 distinct active products globally use "CallMate" — including an active Australian competitor at `callmate.com.au` offering the same category of product (AI phone answering for AU businesses).

**Action steps:**
- [ ] Go to **https://search.ipaustralia.gov.au/trademarks/search/**
- [ ] Search for "CallMate" in Class 9 (software) and Class 38 (telecommunications)
- [ ] Search for "Call Mate" (two words) — same classes
- [ ] Document results: are there existing AU trademark registrations or pending applications?

**Interpreting results:**
- If "CallMate" is registered in Class 9 or 38 by the callmate.com.au operator → **high risk, consider rebranding**
- If no AU registration exists → you can proceed and file your own (cost: ~$330 AUD per class via IP Australia online)
- If results are unclear → book a 30-minute consultation with a trademark attorney

**Recommended trademark attorneys (Canberra):**
- Griffith Hack (griffithhack.com) — Canberra office
- Spruson & Ferguson (spruson.com) — national, Canberra presence
- Budget: $500–$1,000 AUD for a comprehensive search + opinion letter

**Decision framework:**

| Scenario | Recommendation |
|---|---|
| No existing AU trademark for "CallMate" in Class 9/38 | Proceed. File your own trademark ($330/class). |
| Existing trademark held by callmate.com.au operator | **Rebrand now.** Cost today: ~$0. Cost after 100 customers: $5,000–$20,000+. |
| Unclear / multiple partial matches | Pay for attorney opinion ($500–1000) before proceeding. |

| Detail | Value |
|---|---|
| Cost | Free (self-search) or $500–1000 (attorney) |
| Time | 1–2 hours (self) or 3–5 business days (attorney) |
| Urgency | Complete before spending on Google Ads or printed materials |

---

### A4. Open Business Bank Account
*Requires: ABN from Step A1*
*Gates: Stripe payouts, expense tracking, tax reporting*

**Recommendations for AU solo founders:**

| Bank | Monthly Fee | Why |
|---|---|---|
| **CBA Zero Business Account** | $0 (Year 1) | Largest branch network, easy ABN verification, widely accepted |
| Up Business | $0 | Modern app, instant notifications, great for tracking |
| Macquarie Business Account | $0 | High-interest on balance, good for parking funds |

- [ ] Choose one of the above
- [ ] Apply online (CBA: **https://www.commbank.com.au/business/accounts**)
- [ ] You'll need: ABN, photo ID, residential address, mobile number
- [ ] Once approved, note BSB + Account Number — needed for Stripe

| Detail | Value |
|---|---|
| Cost | $0/month (Year 1 for CBA) |
| Time | 15–30 minutes online, instant or 1–2 business days for approval |

---

## B. IMPORTANT — Complete Within Week 1

---

### B1. Sign Up for Seven Services
*None of these accounts can be created on your behalf. Each requires your personal details, payment method, and agreement to terms.*

Complete in this order (dependencies flow downward):

**Step 1 — Supabase (database)**
- [ ] Go to **https://supabase.com** → Sign up with GitHub
- [ ] Create new project → Region: **ap-southeast-2 (Sydney)** ← critical for AU data residency
- [ ] Plan: **Pro** ($25 USD/mo)
- [ ] Note your project URL and `anon` key from Settings → API
- [ ] Success: Dashboard loads at `https://app.supabase.com/project/[your-project-ref]`

**Step 2 — Vercel (hosting)**
- [ ] Go to **https://vercel.com** → Sign up with GitHub
- [ ] Plan: **Hobby** (free) — upgrade to Pro ($20 USD/mo) in Week 2
- [ ] Do NOT deploy yet — wait until Step B2

**Step 3 — Vapi (voice AI engine)**
- [ ] Go to **https://vapi.ai** → Sign up
- [ ] Plan: **Ad-Hoc** (pay-as-you-go, ~$0.18/min all-in, includes $10 free credit)
- [ ] Note your API key from Dashboard → Settings
- [ ] Success: Dashboard loads, $10 credit visible

**Step 4 — Twilio (phone numbers)**
- [ ] Go to **https://www.twilio.com** → Sign up
- [ ] Verify your identity (phone + email)
- [ ] Add funds: $20 USD initial top-up
- [ ] Go to Phone Numbers → Buy a Number → Country: Australia → Search for an ACT local number (02 prefix)
- [ ] Purchase: ~$2.50 USD/mo
- [ ] Optional: Also buy a 1300 number ($16 AUD/mo) for national presence
- [ ] Note: You may need to submit an AU regulatory bundle (proof of AU address) — Twilio walks you through this
- [ ] Success: Active AU phone number visible in Twilio console

**Step 5 — Stripe (payments)**
*Requires: ABN + business bank account*
- [ ] Go to **https://stripe.com/au** → Create account
- [ ] Enter: ABN, business name ("CallMate AI"), business bank BSB + account
- [ ] Enable **Stripe Tax** for automatic GST handling
- [ ] Create 3 subscription products:
  - Starter: $79 AUD/month
  - Professional: $179 AUD/month
  - Enterprise: $349 AUD/month
- [ ] Create a 14-day free trial for each product
- [ ] Success: Three products visible at `https://dashboard.stripe.com/products`

**Step 6 — Resend (email)**
- [ ] Go to **https://resend.com** → Sign up
- [ ] Plan: **Free** (3,000 emails/month)
- [ ] After domain registration, add and verify `callmateai.com.au` for sending
- [ ] Success: API key generated, domain verified

**Step 7 — Loom (demo videos)**
- [ ] Go to **https://www.loom.com** → Sign up
- [ ] Plan: **Starter** (free)
- [ ] Install browser extension and/or desktop app
- [ ] Success: Can record a test video

| Service | Monthly Cost | One-time |
|---|---|---|
| Supabase Pro | $25 USD (~$39 AUD) | — |
| Vercel Hobby | $0 | — |
| Vapi Ad-Hoc | Usage-based (~$0.18/min) | $10 credit included |
| Twilio | ~$3–19 AUD/mo | $20 USD top-up |
| Stripe | 1.75% + $0.30 per txn | — |
| Resend | $0 | — |
| Loom | $0 | — |
| **Total** | **~$42–$58 AUD/mo** | **~$50 AUD** |

---

### B2. Deploy Landing Page to Your Own Hosting
*Requires: Vercel account (Step B1.2) + domain registered (Step A2)*

The landing page is currently hosted on Computer's temporary infrastructure. You need to move it to your own Vercel to own it permanently.

**Steps:**

- [ ] Download the entire `callmate-landing/` folder from this workspace to your local machine
- [ ] Create a new **private** GitHub repository: `callmate-landing`
- [ ] Push the folder contents to the repo:
```bash
cd callmate-landing
git init
git add .
git commit -m "Initial landing page"
git remote add origin git@github.com:YOUR_USERNAME/callmate-landing.git
git push -u origin main
```
- [ ] In Vercel dashboard: **New Project** → Import from GitHub → Select `callmate-landing`
- [ ] Framework Preset: **Other** (it's static HTML)
- [ ] Deploy
- [ ] Go to Vercel project **Settings → Domains** → Add `callmateai.com.au`
- [ ] Vercel will provide DNS records (typically a CNAME to `cname.vercel-dns.com`)
- [ ] Log into VentraIP → DNS Management → Add the CNAME record Vercel provides
- [ ] Wait for DNS propagation (usually 15 minutes–48 hours)
- [ ] Success: `callmateai.com.au` loads your landing page with HTTPS

---

### B3. Set Up Business Email
*Requires: Domain registered (Step A2) + DNS access*

- [ ] Choose a provider:

| Provider | Cost | Recommendation |
|---|---|---|
| **Google Workspace** | $7.20 AUD/mo | Full Gmail interface, calendar, Drive — recommended |
| Zoho Mail | Free (5 users) | Basic email, functional but limited |
| Cloudflare Email Routing | Free | Forwarding only — forwards to your personal Gmail |

- [ ] For Google Workspace: Go to **https://workspace.google.com/intl/en_au/** → Get Started
- [ ] Enter your domain: `callmateai.com.au`
- [ ] Create primary account: `hello@callmateai.com.au`
- [ ] Also create: `james@callmateai.com.au` (or your first name) for outreach emails
- [ ] Add the MX records Google provides to your VentraIP DNS
- [ ] Success: Can send and receive email at `hello@callmateai.com.au`

---

### B4. Update Domain References in Deliverables
*Once your domain is live, update all references from `callmate.ai` to `callmateai.com.au`*

The following files contain `callmate.ai` references that need updating:

**Landing page (7 references):**
- [ ] `callmate-landing/index.html` — Privacy Policy body text (mentions "callmate.ai website")
- [ ] `callmate-landing/index.html` — Privacy Policy contact email (`hello@callmate.ai` → `hello@callmateai.com.au`) — 3 instances
- [ ] `callmate-landing/index.html` — Terms of Service body text (mentions "callmate.ai platform")
- [ ] `callmate-landing/index.html` — Terms of Service contact email — 2 instances
- [ ] After editing, redeploy to Vercel: `vercel --prod` or push to GitHub (auto-deploys)

**Outreach sequences (21 references):**
- [ ] `research/07_outreach_sequences.md` — All sender email addresses (`james@callmate.ai` → `james@callmateai.com.au`)
- [ ] All "Book a call" links and website references

**Note:** The investor pitch PDF and business plan PDF both reference `callmate.ai` as the website. These are baked into the PDF — to update them, you would need to regenerate the PDFs. For now, verbally clarify in investor conversations that the live domain is `callmateai.com.au`.

---

## C. DECISIONS REQUIRING YOUR INPUT

---

### C1. Brand Name — Proceed or Rebrand?

**Current situation:**
- 5 distinct products globally use "CallMate" variations
- `callmate.com.au` is a **direct AU competitor** in the same product category
- You can operate on `callmateai.com.au` which is distinct, but brand confusion risk exists

**Cost of rebranding:**
| Timing | Estimated Cost |
|---|---|
| Now (pre-launch) | ~$0 (update digital files) |
| After 50 customers | $2,000–$5,000 (domain, redirects, updated materials) |
| After 500 customers | $10,000–$20,000+ (brand equity loss, SEO, customer confusion) |
| After trademark dispute | $20,000–$100,000+ (legal defence, forced rebrand under pressure) |

**If you decide to rebrand**, strong alternatives to explore:
- PickUp AI / PickUpAI
- DeskMate AI
- AnswerMate AI
- RingReady AI
- PhoneMate AI

Check domain + trademark availability before committing.

**Recommendation:** At minimum, complete the IP Australia trademark search (Step A3) before spending any money on marketing.

---

### C2. Legal Review of Privacy Policy & Terms of Service

**What was generated:**
- 12-section Privacy Policy (Australian Privacy Act 1988, APPs compliant)
- 15-section Terms of Service (Australian Consumer Law, ACT jurisdiction)
- Both are embedded in the landing page at `#privacy` and `#terms`

**What an attorney should review:**
- [ ] ACMA AI disclosure requirements — current ACMA guidelines may require explicit AI disclosure at the start of every call. The ToS references this but the exact wording of the in-call disclosure needs legal sign-off.
- [ ] Call recording consent — each state/territory has different rules. In the ACT, single-party consent applies (you can record if you're a party to the call). But your customers' callers are in various states. Review whether the AI's greeting needs a recording disclosure.
- [ ] Privacy Act APP 5 — notification requirements when collecting personal information from third parties (i.e., your customer's callers). The Privacy Policy covers this but should be validated.
- [ ] "ABN pending" placeholders — update these once your ABN is issued.

**Recommended approach:**
- Budget: $300–$500 AUD for a 1-hour legal review + markup
- Firms: Any Canberra commercial/tech lawyer — or use LawPath.com.au for a more affordable online option (~$199 for a legal document review)

---

### C3. Investor Pitch — Personalise Before Sending

**What's ready:** A professional 1-page A4 landscape investor pitch PDF with all market data, pricing, competitive positioning, and the ask ($500K–$750K seed).

**What you must customise:**
- [ ] Replace "50+ Prospects identified" with your actual number of conversations/demos
- [ ] Replace "Live Landing page & demo" with actual URL and demo video link
- [ ] Add actual metrics as they materialise (first call, first beta user, first dollar of MRR)
- [ ] For each investor, research their portfolio and mention why CallMate AI fits their thesis
- [ ] Never send the generic version — tailored pitches convert 3–5x higher

**When to send:** After you have at least 3 beta users with real calls handled. Investors want traction signals, not just a plan.

---

## D. ONGOING MANUAL TASKS (Weeks 2–4)

These are from the 90-day roadmap and cannot be automated:

### D1. Beta User Recruitment (Week 3)
- [ ] Reach out to 3–5 tradies in Canberra from the prospect list (CSV provided)
- [ ] Offer: 3 months free (Professional plan value = $537 AUD) in exchange for weekly 20-min feedback calls + a testimonial
- [ ] Contact method: SMS or phone first (not email) — tradies don't read cold email

### D2. ACMA Compliance Check (Week 3)
- [ ] Review ACMA voice AI rules at **https://www.acma.gov.au/calling-and-fax-rules**
- [ ] Confirm: Does the AI greeting disclose it's an AI? (It should)
- [ ] Confirm: Outbound SMS notifications comply with Spam Act 2003
- [ ] Document your compliance position in writing

### D3. Google Analytics + Search Console (Week 3)
- [ ] Create GA4 property at **https://analytics.google.com**
- [ ] Install tracking snippet in landing page `<head>`
- [ ] Set up conversion events: `trial_signup`, `onboarding_complete`, `subscription_started`
- [ ] Verify domain in Google Search Console at **https://search.google.com/search-console**
- [ ] Submit sitemap

### D4. Cold Outreach Launch (Week 4)
- [ ] Select top 10 prospects from the CSV (sort by Priority = High)
- [ ] Sign up for Instantly.ai (~$39 USD/mo) or Lemlist for email sequencing
- [ ] Load outreach templates from `research/07_outreach_sequences.md`
- [ ] Update all `{{placeholders}}` and email addresses to `@callmateai.com.au`
- [ ] Launch sequences

### D5. Local PR & Community (Week 4)
- [ ] Join Facebook groups: "Canberra Tradies", "ACT Small Business Network", "Canberra Business Owners"
- [ ] Write LinkedIn launch post (story hook → problem → product → social proof → CTA)
- [ ] Send press pitch to: Canberra Times (tech section), Riotact, ABC Canberra
- [ ] Angle: "Canberra startup builds AI receptionist for tradies — already answering calls"

---

## E. DELIVERABLES INVENTORY

Every file Computer created. Download all of these to your local machine.

### Research Files (`/research/`)
| File | Size | Contents |
|---|---|---|
| `01_market_research.md` | 54 KB | TAM/SAM/SOM, market sizing, trends, 17 sources |
| `02_competitive_intel.md` | 62 KB | 13 competitors benchmarked, feature comparison |
| `03_gtm_strategy.md` | 41 KB | Positioning, pricing strategy, sales playbook, messaging by vertical |
| `07_prospects.md` | 21 KB | 50 Canberra businesses across 5 verticals, with contact info and fit analysis |
| `07_outreach_sequences.md` | 24 KB | Email and LinkedIn templates for all 5 verticals |
| `08_90day_roadmap.md` | 57 KB | Week-by-week execution plan for 13 weeks |

### Deliverables (`/deliverables/`)
| File | Contents |
|---|---|
| `callmate_investor_pitch.pdf` | 1-page A4 landscape investor pitch |
| `callmate_business_plan.pdf` | 13-page A4 portrait business plan |
| `callmate_prospects.csv` | 50 prospects as actionable CSV (ID, name, vertical, priority, outreach channel) |
| `prospect_summary.md` | Priority rankings and top 10 target analysis |
| `domain_check.md` | Full domain availability audit |
| `week1_checklist.md` | 1,263-line copy-paste executable checklist with exact commands |
| `manual_runback_v2.md` | This document |

### Landing Page (`/callmate-landing/`)
| File | Contents |
|---|---|
| `index.html` | Full landing page with Privacy Policy + Terms of Service |
| `base.css` | Nexus design system base styles |
| `style.css` | CallMate AI custom styles |
| `app.js` | Animations, counters, dark mode, mobile menu, form handling |
| `assets/hero-web.jpg` | Hero section background image |
| `assets/logo-dark.svg` | Full logo for light backgrounds |
| `assets/logo-light.svg` | Full logo for dark backgrounds |
| `assets/favicon.svg` | Browser tab icon |
| `assets/og-image.svg` | Social media preview image (1200x630) |

---

## F. COST SUMMARY

### Week 1 Total

| Category | Item | One-time | Monthly |
|---|---|---|---|
| Domains | callmateai.com.au + getcallmate.com.au | ~$20 AUD | — |
| Database | Supabase Pro | — | $39 AUD |
| Phone | Twilio (AU local number + top-up) | $31 AUD | $4 AUD |
| Hosting | Vercel Hobby | — | $0 |
| Email | Google Workspace | — | $7.20 AUD |
| Voice AI | Vapi Ad-Hoc | — | Usage (~$0) until live calls |
| Payments | Stripe | — | 1.75% + $0.30/txn |
| Email sending | Resend | — | $0 |
| **Totals** | | **~$51 AUD** | **~$50 AUD/mo** |

### Break-even
- At $79/mo (Starter), break-even = **1 customer** (covers all infra costs)
- At $179/mo (Professional), 1 customer gives you ~$129/mo headroom for Twilio usage + Google Ads testing

---

## G. QUICK-REFERENCE ORDERED CHECKLIST

Copy this into your task manager:

```
48-HOUR CRITICAL
- [ ] Register ABN (business.gov.au) — FREE, 30 min
- [ ] Register callmateai.com.au (VentraIP) — $10, 15 min
- [ ] Register getcallmate.com.au (VentraIP) — $10, 5 min
- [ ] IP Australia trademark search for "CallMate" — FREE, 1 hr
- [ ] DECIDE: Proceed with brand or rebrand?
- [ ] Open CBA Zero Business Account — FREE, 30 min

WEEK 1 — SERVICES
- [ ] Sign up Supabase → Create project in ap-southeast-2 (Sydney)
- [ ] Sign up Vercel → Import callmate-landing from GitHub
- [ ] Sign up Vapi → Get API key
- [ ] Sign up Twilio → Buy AU phone number
- [ ] Sign up Stripe AU → Create 3 subscription products ($79/$179/$349)
- [ ] Sign up Resend → Verify domain
- [ ] Sign up Loom → Install extension

WEEK 1 — INFRASTRUCTURE
- [ ] Push callmate-landing to GitHub
- [ ] Deploy to Vercel
- [ ] Connect callmateai.com.au to Vercel (DNS)
- [ ] Set up hello@callmateai.com.au (Google Workspace)
- [ ] Update callmate.ai → callmateai.com.au in landing page (7 instances)
- [ ] Update callmate.ai → callmateai.com.au in outreach sequences (21 instances)
- [ ] Redeploy landing page after updates
- [ ] Download ALL workspace files to local machine

WEEK 1 — RECOMMENDED
- [ ] Book trademark attorney consultation ($500–1000)
- [ ] Book business lawyer for Privacy/ToS review ($300–500)
- [ ] Record first Loom demo video

WEEKS 2–4
- [ ] Build MVP (see week1_checklist.md for exact commands)
- [ ] Recruit 3–5 beta users from prospect CSV
- [ ] ACMA compliance check
- [ ] Set up GA4 + Google Search Console
- [ ] Launch cold outreach to top 10 prospects
- [ ] LinkedIn + Facebook community posts
- [ ] Local press outreach (Canberra Times, Riotact, ABC Canberra)
```
