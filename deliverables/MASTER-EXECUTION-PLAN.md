# CallMate AI — Master Execution Plan
**14-Day Sprint to First Live Call & First Paying Customer**
*Start Date: Monday 24 March 2026 | Founder: Solo Technical | Location: Canberra, ACT*

---

## How to Use This Document

This is your single-threaded execution plan. Every day has a clear deliverable. Work top-to-bottom — each step depends on the one before it.

- **Bold items** = your hands required (credentials, payments, account creation)
- `Code blocks` = exact commands to run
- ✅ = success criteria — don't move on until you see the green tick condition met
- ⏱ = estimated time for that step

**Total estimated time: ~35 hours across 14 days (~2.5 hrs/day average)**

---

## Day 1 (Mon 24 Mar) — Legal & Business Foundations
**⏱ ~4 hours**

### 1.1 Register ABN
- Go to https://abr.gov.au → Apply for ABN
- Entity type: **Sole Trader**
- Business description: *"AI-powered telephone answering services for small businesses"*
- Start date: 24 March 2026
- Have ready: TFN, driver's licence or passport, home address (ACT)
- ✅ 11-digit ABN issued on screen. Write it down: `____________________`

### 1.2 Open CBA Business Account
- Go to https://www.commbank.com.au/business/bank-accounts/business-transaction-account.html
- Apply online as Sole Trader with your new ABN
- ✅ BSB and account number received (even if provisional)

### 1.3 Register Domains
*Requires ABN from 1.1*
- Go to https://ventraip.com.au
- Search and purchase:
  - `callmateai.com.au` — ~$9.95 AUD
  - `getcallmate.com.au` — ~$9.95 AUD (defensive)
- Enter ABN during checkout (required for .com.au)
- Enable free WHOIS ID Protection
- ✅ Both domains show "Active" in VentraIP dashboard

### 1.4 IP Australia Trademark Search
- Go to https://search.ipaustralia.gov.au/trademarks/search/
- Search "CallMate" in Class 9 (software) and Class 38 (telecommunications)
- Search "Call Mate" (two words) — same classes
- Document findings
- Decision: proceed or rebrand based on results (see manual_runback_v2.md Section C1)

---

## Day 2 (Tue 25 Mar) — Infrastructure Setup
**⏱ ~6 hours**

### 2.1 Create Supabase Project
- Go to https://supabase.com → Sign up with GitHub
- New project:
  - Organisation: `CallMate AI`
  - Project name: `callmateai-prod`
  - Region: **ap-southeast-2 (Sydney)** ← mandatory for AU data residency
  - Plan: **Pro** ($25 USD/mo)
- Copy from Settings → API:
  - Project URL
  - `anon` public key
  - `service_role` secret key
- ✅ Dashboard loads. All 3 keys saved to password manager.

### 2.2 Sign Up for Vercel
- Go to https://vercel.com → Sign up with GitHub
- Plan: **Hobby** (free)
- Do NOT deploy yet — wait for 2.4

### 2.3 Push Landing Page to GitHub
```bash
cd callmate-landing
git init
git add .
git commit -m "Initial landing page"
git remote add origin git@github.com:YOUR_USERNAME/callmate-landing.git
git push -u origin main
```

### 2.4 Deploy Landing Page to Vercel
- Vercel dashboard → New Project → Import `callmate-landing` from GitHub
- Framework: **Other** (static HTML)
- Click Deploy
- Add custom domain: `callmateai.com.au`

### 2.5 Configure DNS in VentraIP
```
Type   Name   Value                    TTL
A      @      76.76.21.21              3600
CNAME  www    cname.vercel-dns-0.com   3600
```
- ✅ `https://callmateai.com.au` loads your landing page with SSL padlock

### 2.6 Set Up Business Email
- Go to https://workspace.google.com/intl/en_au/ → Get Started
- Domain: `callmateai.com.au`
- Create: `hello@callmateai.com.au` and `[yourname]@callmateai.com.au`
- Add MX records in VentraIP
- ✅ Can send/receive email at `hello@callmateai.com.au`

---

## Day 3 (Wed 26 Mar) — Voice AI Engine ← YOU ARE HERE
**⏱ ~6 hours**

### 3.1 Create Stripe Products + Payment Links
**⏱ ~30 min | Guide: `stripe-pricing-setup.md`**

This is Task 1 from your credential-required list. Follow the step-by-step in `stripe-pricing-setup.md`:
- Sign up at https://stripe.com/au
- Create 3 subscription products ($79/mo Sparky, $179/mo Site Manager, $0.30/min metered overage, $299 setup anchor)
- Generate payment links
- Save API keys to `.env.local`

### 3.2 Configure Vapi Assistant + ElevenLabs Voice
**⏱ ~1 hr | Guide: `vapi-system-prompt.md` + `vapi-structured-output.json`**

This is Task 2 from your credential-required list:
- Sign up at https://vapi.ai → get $10 free credit
- Create assistant using system prompt from `vapi-system-prompt.md`
- Configure structured output using `vapi-structured-output.json`
- Voice: ElevenLabs Australian-neutral female (Rachel) or Azure `en-AU-NatashaNeural`
- Set webhook URL: `https://callmateai.com.au/api/calls/inbound`
- Enable events: `end-of-call-report`, `transcript`, `function-call`

### 3.3 Buy Twilio AU Number + Link to Vapi
**⏱ ~15 min | Guide: Master Plan Step 3 (below)**

This is Task 3 from your credential-required list:
- Sign up at https://www.twilio.com
- Top up $20 USD
- Buy Australian local number (02 prefix for ACT) — ~$2.50 USD/mo
- Submit AU Regulatory Bundle (ID + address proof) — approval 1–3 business days
- If regulatory bundle is pending, use a US test number for dev
- In Vapi dashboard → Phone Numbers → Import Twilio Number:
  - Enter Twilio Account SID, Auth Token, phone number (E.164: `+61XXXXXXXXX`)
  - Assign to your assistant

### 3.4 Import n8n Workflow + Add API Credentials
**⏱ ~30 min | Guide: `n8n-workflow-sms-pipeline.json`**

This is Task 4 from your credential-required list:
- Open n8n (self-hosted or cloud at https://n8n.io)
- Import `n8n-workflow-sms-pipeline.json`
- Configure credential nodes:
  - Vapi webhook URL
  - Twilio Account SID + Auth Token + Phone Number
  - OpenAI API key (for GPT-4o-mini extraction)
  - ServiceM8 credentials (disabled node — activate when customer uses ServiceM8)
- ✅ Workflow imported, all credential nodes green, no errors

### 3.5 Test End-to-End
- Call your Twilio number from your mobile
- Expected: Vapi answers → AI conversation → call ends → webhook fires → n8n processes → SMS sent
- Check: Vapi dashboard shows call with transcript
- Check: n8n execution log shows successful run
- ✅ Full pipeline working. You heard the AI, you received the SMS summary.

---

## Day 4 (Thu 27 Mar) — Database & Auth
**⏱ ~6 hours**

### 4.1 Run Supabase Schema
- Open Supabase SQL editor
- Run the 5 SQL blocks from `week1_checklist.md` Step 12 (creates `businesses`, `calls`, `call_logs`, `subscriptions` tables)
- ✅ All 4 tables visible in Table Editor

### 4.2 Enable Row Level Security
- Run the RLS SQL block from `week1_checklist.md` Step 13
- ✅ All tables show "RLS enabled" badge

### 4.3 Create Next.js Project
```bash
npx create-next-app@latest callmateai --typescript --tailwind --eslint --app --src-dir
cd callmateai
npm install @supabase/supabase-js @supabase/ssr stripe @stripe/stripe-js resend
```

### 4.4 Implement Auth
- Create Supabase client utilities (server.ts, client.ts, middleware.ts)
- Follow exact code from `week1_checklist.md` Steps 14–15
- ✅ `/dashboard` redirects to `/login` when unauthenticated

---

## Day 5 (Fri 28 Mar) — API Routes & Webhook Pipeline
**⏱ ~6 hours**

### 5.1 Build Vapi Webhook Receiver
- Create `src/app/api/calls/inbound/route.ts`
- Follow exact code from `week1_checklist.md` Step 15
- Test with mock curl payload

### 5.2 Build Call History API
- Create `src/app/api/calls/history/route.ts`
- ✅ Mock webhook inserts row in `call_logs` visible in Supabase

### 5.3 Set Up Stripe Webhooks
- Create `src/app/api/stripe/webhook/route.ts`
- Register webhook endpoint in Stripe dashboard
- Test locally with `stripe listen --forward-to localhost:3000/api/stripe/webhook`
- ✅ Test event returns 200 OK

### 5.4 Set Up Resend Email
- Sign up at https://resend.com → Get API key
- Verify `callmateai.com.au` sending domain (add SPF, DKIM, DMARC to VentraIP DNS)
- Create `src/lib/email.ts` with welcome + call alert templates
- ✅ Test email arrives in inbox

### 5.5 Deploy to Vercel
```bash
git add .
git commit -m "feat: MVP with auth, webhook pipeline, Stripe integration"
git push origin main
```
- Add all `.env.local` variables to Vercel dashboard
- ✅ `https://callmateai.com.au` serves the Next.js app

---

## Days 6–7 (Weekend 29–30 Mar) — Polish
**⏱ ~4 hours (optional)**

### 6.1 Update Landing Page Copy
- Replace default Next.js page with outcome-first messaging
- Add pricing section ($79 / $179 / $349 AUD/mo)
- Redeploy

### 6.2 Record Loom Demo
- Sign up at https://www.loom.com
- Record 2–3 min screen + camera demo showing a live call
- Save shareable link for outreach

### 6.3 Update Domain References
- Replace all `callmate.ai` → `callmateai.com.au` in:
  - `callmate-landing/index.html` (7 instances)
  - `research/07_outreach_sequences.md` (21 instances)
- Redeploy landing page

---

## Days 8–10 (Mon–Wed, Week 2) — Sales Preparation
**⏱ ~6 hours**

### 8.1 Prep Cold Outreach
- Open `cold-call-scripts.md`
- Select top 10 prospects from `callmate_prospects.csv` (Priority = High)
- Personalise scripts with business names and trade types
- Set up call forwarding on your own phone using `call-forwarding-guide.md`

### 8.2 Start Dialling
- Call the first 5 prospects using the voicemail + 15-second pitch scripts
- Follow up with SMS templates from `cold-call-scripts.md`
- Target: 3 demo conversations by end of day

### 8.3 Send Email Sequences
- Load templates from `research/07_outreach_sequences.md`
- Update `{{placeholders}}` and email addresses to `@callmateai.com.au`
- Send Day 0 emails to remaining 5 prospects

---

## Days 11–14 (Thu–Sun, Week 2) — First Customers
**⏱ ~6 hours**

### 11.1 Run Demos
- For every tradie who responds: 15-minute live demo
- Call their own number → show AI answering → show them the SMS summary
- Close with: "Want to try this on your own number for 14 days, free?"

### 11.2 Onboard Beta Users
- Walk them through call forwarding setup using `call-forwarding-guide.md`
- Configure their Vapi assistant with their business name and greeting
- Set up their n8n SMS routing

### 11.3 Follow Up on Email Sequences
- Send Day 3 and Day 7 follow-up emails per `07_outreach_sequences.md`
- Track opens/clicks, skip if prospect has replied

---

## End-of-Sprint Verification Checklist

Run through before declaring "launch complete":

- [ ] ABN registered and saved
- [ ] Business bank account open
- [ ] `callmateai.com.au` live on Vercel with SSL
- [ ] Business email working
- [ ] Supabase: 4 tables + RLS enabled
- [ ] Vapi assistant configured with AU voice
- [ ] Twilio AU number purchased and linked to Vapi
- [ ] n8n workflow imported and tested
- [ ] Full call pipeline tested end-to-end (call → AI → webhook → SMS)
- [ ] Stripe: 3 products + payment links created
- [ ] Stripe webhook receiving events
- [ ] Resend domain verified
- [ ] Loom demo video recorded
- [ ] 10 prospects contacted (calls + emails)
- [ ] ≥1 demo completed
- [ ] ≥1 beta user onboarded with call forwarding active

---

## Reference Files

| File | Use For |
|------|---------|
| `stripe-pricing-setup.md` | Step 3.1 — Stripe product creation |
| `vapi-system-prompt.md` | Step 3.2 — Copy-paste into Vapi assistant |
| `vapi-structured-output.json` | Step 3.2 — Structured output schema for Vapi |
| `n8n-workflow-sms-pipeline.json` | Step 3.4 — Import directly into n8n |
| `cold-call-scripts.md` | Steps 8–11 — Word-for-word sales scripts |
| `call-forwarding-guide.md` | Steps 8–11 — Customer onboarding |
| `week1_checklist.md` | Steps 4–5 — Exact SQL and code |
| `manual_runback_v2.md` | Full context and decisions |
| `callmate_prospects.csv` | Prospect contact details |
| `07_outreach_sequences.md` | Email templates |

---

## Cost Summary (14-Day Sprint)

| Item | One-Time | Monthly |
|------|----------|---------|
| Domains (VentraIP) | ~$20 AUD | — |
| Supabase Pro | — | $39 AUD |
| Twilio (AU number + top-up) | $31 AUD | $4 AUD |
| Google Workspace | — | $7.20 AUD |
| Vapi (testing credits) | ~$10 AUD | Pay-as-you-go |
| Stripe, Vercel, Resend, Loom | FREE | FREE |
| **Total** | **~$61 AUD** | **~$50 AUD/mo** |

> **Break-even:** 1 Starter customer ($79/mo) covers all infrastructure.

---

*This plan references: week1_checklist.md, manual_runback_v2.md, 08_90day_roadmap.md, 03_gtm_strategy.md*
