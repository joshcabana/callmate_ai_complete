# CallMate AI — Week 1 Executable Checklist
**Start Date: Monday 24 March 2026 | Founder: Solo Technical | Location: Canberra, ACT**

> **How to use this checklist:** Every item is copy-paste executable. Work through each day in order. Check each box as you complete it. Total time budget: ~35 hrs across 5 days.

---

## Cost Summary (Week 1 — Upfront)

| Item | Cost |
|------|------|
| ABN registration | FREE |
| CBA Business Transaction Account | FREE (fee-free year 1) |
| callmateai.com.au domain (VentraIP) | ~$9.95 AUD |
| callmateai.com domain (VentraIP) | ~$24.95 AUD |
| Supabase Pro plan | $25 USD/mo (~$39 AUD) |
| Vercel Hobby (deployment) | FREE |
| Vapi Ad-Hoc plan | FREE to start ($10 credit) |
| Twilio AU local number | ~$2.50 USD/mo (~$3.90 AUD) |
| Twilio account top-up (testing) | ~$20 USD |
| Stripe account | FREE (1.75% + $0.30 per transaction AU domestic) |
| Resend (transactional email) | FREE (3,000 emails/mo) |
| Loom (demo recording) | FREE (Starter tier) |
| **Total Week 1 Outlay** | **~$90–110 AUD** |

---

## Day 1 (Monday 24 March) — Business Foundations
**Time budget: ~4 hrs**

---

### Step 1 — Register ABN via business.gov.au
**Time: ~30–45 mins | Cost: FREE | Output: 11-digit ABN issued same-day**

- [ ] Navigate to: **https://abr.gov.au/For-Business,-Super-funds---Charities/Applying-for-an-ABN/**
- [ ] Click **"Apply for an ABN"** → redirects to the Australian Business Register portal
- [ ] Direct link: **https://register.abr.gov.au/AbrWeb/ABRSearch/Default**
- [ ] Select **"Apply for an ABN"**
- [ ] **Have ready before you start:**
  - Tax File Number (TFN)
  - Proof of identity (driver's licence or passport number)
  - Business structure decision (recommend: **Sole Trader** to start — fastest, no ASIC registration required)
  - Business activity description (use: *"AI-powered telephone answering services for small businesses"*)
  - Business start date (use: 24 March 2026)
  - Business address (your home address in ACT is fine)
- [ ] Complete the online form (~15 fields)
- [ ] If your application is successful, **your ABN is issued immediately on screen** — save it
- [ ] You'll receive a confirmation letter within 14 days by mail

> ✅ **Success criteria:** 11-digit ABN displayed on screen (e.g., `XX XXX XXX XXX`). Write it down here: `____________________`

> ⚠️ **Note:** You need your ABN *before* registering a `.com.au` domain — VentraIP requires ABN verification for Australian domain extensions.

---

### Step 2 — Open Business Bank Account
**Time: ~30–60 mins | Cost: FREE (year 1) | Output: Separate business account for Stripe payouts and expenses**

**Recommendation for AU startup founders (2026):**

| Bank | Monthly Fee | Best For |
|------|-------------|----------|
| **CBA Business Transaction Account** | $0 for first year (then $10/mo) | Best branch/ATM network, Xero integration |
| **Up (Bendigo Bank)** | $0 forever | Mobile-first, instant notifications, good API |
| **Macquarie Business** | $0 (min $250K balance required) | Not suitable at this stage |

**Recommended: CBA Business Transaction Account** — named Business Bank of the Year 2025 by Money magazine, no monthly fee for the first year, strong Xero accounting integration, and the most widely accepted bank for AU government/ATO purposes.

- [ ] Go to: **https://www.commbank.com.au/business/bank-accounts/business-transaction-account.html**
- [ ] Click **"Apply online"**
- [ ] Select **Sole Trader** as business structure
- [ ] Have ready: ABN (from Step 1), driver's licence, TFN
- [ ] Complete online application (~20 mins)
- [ ] Account typically activated within 1–2 business days; a temporary BSB/account number is provided immediately

> ✅ **Success criteria:** BSB and account number received. Online banking access activated.

> **Alt option:** If you prefer mobile-first, open **Up Business** at https://up.com.au/business/ — instant setup, $0/mo forever, but no branch access.

---

### Step 3 — Register Domains via VentraIP
**Time: ~20 mins | Cost: ~$34.90 AUD total | Output: callmateai.com.au + callmateai.com registered**

> ⚠️ **Prerequisite:** You must have your ABN (Step 1) to register `.com.au`.

- [ ] Go to: **https://ventraip.com.au/**
- [ ] Search for `callmateai.com.au` in the domain search bar
- [ ] Add to cart:
  - `callmateai.com.au` — **$9.95 AUD** (promo first-year price)
  - `callmateai.com` — **$24.95 AUD/yr**
  - Optionally: `callmateai.ai` — if available (check pricing; .ai domains run ~$60–80/yr)
- [ ] During checkout, when prompted for ABN/ACN eligibility: enter your ABN from Step 1
- [ ] Select **1-year registration** for both
- [ ] Enable **free WHOIS ID Protection** (tick the checkbox — VentraIP offers this free)
- [ ] Pay by credit card

**After purchase — configure DNS to point to Vercel (done in Day 2, Step 6):**
```
# You will add these DNS records in VentraIP's control panel later:
# For callmateai.com.au (apex domain):
A record  @  →  76.76.21.21

# For www subdomain:
CNAME  www  →  cname.vercel-dns-0.com
```

> ✅ **Success criteria:** Both domains show as "Active" in VentraIP dashboard. Confirmation email received.

---

## Day 2 (Tuesday 25 March) — Infrastructure Setup
**Time budget: ~8 hrs**

---

### Step 4 — Create Supabase Project (Pro Plan)
**Time: ~30 mins | Cost: $25 USD/mo | Output: Live Supabase project with URL + anon key**

- [ ] Go to: **https://supabase.com** → click **"Start your project"**
- [ ] Sign up with GitHub (recommended — links to your repo easily)
- [ ] Click **"New project"**
- [ ] Settings:
  - **Organisation:** Create new → name it `CallMate AI`
  - **Project name:** `callmateai-prod`
  - **Database password:** Generate a strong password — **save it in your password manager now**
  - **Region:** `ap-southeast-2` (Sydney — mandatory for AU data residency and Privacy Act compliance)
  - **Plan:** Select **Pro** ($25 USD/mo)
- [ ] Click **"Create new project"** — provisioning takes ~2 mins
- [ ] Once live, go to **Settings → API** and copy:
  - `Project URL` (e.g., `https://xyzxyzxyz.supabase.co`)
  - `anon` public key
  - `service_role` secret key (**never expose this client-side**)

**Install Supabase CLI locally:**
```bash
npm install supabase --save-dev
npx supabase --version   # should print version number

# Link CLI to your new project:
npx supabase login       # opens browser for auth
npx supabase init        # run inside your project folder (created in Step 5)
```

> ✅ **Success criteria:** Project URL accessible in browser returns Supabase API response. `npx supabase --version` outputs a version number.

---

### Step 5 — Create Next.js 14 Project
**Time: ~45 mins | Cost: FREE | Output: Local Next.js app with TypeScript + Tailwind + App Router running on localhost:3000**

```bash
# Create the project (answer prompts as shown below)
npx create-next-app@latest callmateai --typescript --tailwind --eslint --app --src-dir

# Prompts — select these options:
# ✔ Would you like to use TypeScript? › Yes
# ✔ Would you like to use ESLint? › Yes
# ✔ Would you like to use Tailwind CSS? › Yes
# ✔ Would you like your code inside a `src/` directory? › Yes
# ✔ Would you like to use App Router? (recommended) › Yes
# ✔ Would you like to use Turbopack? › Yes
# ✔ Customize import alias? › No (use default @/*)

cd callmateai

# Install Supabase client + SSR helpers
npm install @supabase/supabase-js @supabase/ssr

# Install Stripe
npm install stripe @stripe/stripe-js

# Install Resend
npm install resend

# Install shadcn/ui (component library)
npx shadcn@latest init
# Accept defaults when prompted

# Start dev server
npm run dev
# → Open http://localhost:3000
```

**Create `.env.local` with all secrets:**
```bash
# .env.local — DO NOT commit this file to git
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key_here
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key_here

VAPI_API_KEY=your_vapi_key_here          # filled in Day 3
VAPI_WEBHOOK_SECRET=your_webhook_secret  # filled in Day 3

TWILIO_ACCOUNT_SID=your_twilio_sid       # filled in Day 3
TWILIO_AUTH_TOKEN=your_twilio_token      # filled in Day 3
TWILIO_PHONE_NUMBER=+61XXXXXXXXX         # filled in Day 3

STRIPE_SECRET_KEY=sk_live_...            # filled in Day 5
STRIPE_PUBLISHABLE_KEY=pk_live_...       # filled in Day 5
STRIPE_WEBHOOK_SECRET=whsec_...          # filled in Day 5

RESEND_API_KEY=re_...                    # filled in Day 5
```

**Verify `.gitignore` includes `.env.local`:**
```bash
grep ".env.local" .gitignore   # should return `.env.local`
# If not: echo ".env.local" >> .gitignore
```

> ✅ **Success criteria:** `http://localhost:3000` loads the default Next.js welcome page. No TypeScript errors on `npm run dev`.

---

### Step 6 — Set Up Git Repo
**Time: ~15 mins | Cost: FREE | Output: GitHub repo with initial commit**

```bash
# Initialise git (already done by create-next-app, but verify)
git status

# Create GitHub repo — go to https://github.com/new
# Name: callmateai
# Visibility: Private
# Do NOT initialise with README (you already have one locally)

# Add remote and push
git remote add origin https://github.com/YOUR_USERNAME/callmateai.git
git branch -M main
git add .
git commit -m "feat: initial Next.js scaffold with Supabase + Tailwind"
git push -u origin main
```

> ✅ **Success criteria:** Repo visible at `https://github.com/YOUR_USERNAME/callmateai` with initial commit.

---

### Step 7 — Deploy to Vercel + Connect Domain
**Time: ~45 mins | Cost: FREE (Hobby plan) | Output: callmateai.com.au live on Vercel**

**Deploy via Vercel UI (recommended for first deploy):**
- [ ] Go to: **https://vercel.com/new**
- [ ] Click **"Import Git Repository"**
- [ ] Select your `callmateai` GitHub repo
- [ ] Framework: **Next.js** (auto-detected)
- [ ] Add all environment variables from your `.env.local` file
  - **Important:** `NEXT_PUBLIC_*` variables are public; all others are server-only
- [ ] Click **"Deploy"** — first deploy takes ~2 mins
- [ ] Your app is now live at `callmateai-xxx.vercel.app`

**Install Vercel CLI and connect domain:**
```bash
npm install -g vercel
vercel login    # authenticate with your Vercel account

# Link local project to Vercel
vercel link     # select your callmateai project

# Add custom domains
vercel domains add callmateai.com.au callmateai
vercel domains add www.callmateai.com.au callmateai
vercel domains add callmateai.com callmateai

# Check what DNS records you need
vercel domains inspect callmateai.com.au
```

**In VentraIP DNS panel (https://vip.ventraip.com.au/):**
- [ ] Log in → Domains → callmateai.com.au → Manage DNS
- [ ] Add these records:
```
Type  Name  Value           TTL
A     @     76.76.21.21     3600
CNAME www   cname.vercel-dns-0.com   3600
```
- [ ] Repeat for `callmateai.com`
- [ ] Wait ~5–15 mins for DNS propagation

**Verify:**
```bash
vercel domains inspect callmateai.com.au
# Status should change to "Valid Configuration" ✓

vercel certs ls
# SSL certificate should be provisioned automatically
```

> ✅ **Success criteria:** `https://callmateai.com.au` loads your Next.js app. SSL padlock visible in browser. No Vercel deployment errors.

---

## Day 3 (Wednesday 26 March) — Voice AI Engine
**Time budget: ~10 hrs**

---

### Step 8 — Sign Up for Vapi + Get API Key
**Time: ~20 mins | Cost: FREE to start ($10 trial credit, then pay-as-you-go ~$0.05/min platform fee + LLM/TTS/STT costs, total ~$0.18–0.30/min all-in) | Output: API key + test assistant**

- [ ] Go to: **https://vapi.ai**
- [ ] Click **"Get Started"** — sign up with email or Google
- [ ] You receive **$10 free credit** on signup (pay-as-you-go plan)
- [ ] Go to **Dashboard → API Keys**
- [ ] Click **"Create API Key"** → name it `callmateai-prod`
- [ ] Copy the key → paste into your `.env.local` as `VAPI_API_KEY=...`

> ✅ **Success criteria:** API key displayed in Vapi dashboard. $10 credit balance visible.

---

### Step 9 — Create First Vapi Assistant (Tradie Use Case)
**Time: ~2–3 hrs | Cost: ~$0.20–0.50 in call testing credits | Output: Configured inbound assistant answering tradie calls**

**Option A — Via Vapi Dashboard (easiest to start):**
- [ ] Go to: **https://dashboard.vapi.ai/assistants**
- [ ] Click **"Create Assistant"**
- [ ] Configure:
  - **Name:** `CallMate Tradie Demo`
  - **Model:** OpenAI GPT-4o (or GPT-4o-mini for lower cost during testing)
  - **Voice:** ElevenLabs - Rachel (Australian-neutral accent) or Azure - Emma
  - **First Message:** `"Hi, you've reached [Business Name]. I'm their virtual receptionist. How can I help you today?"`
  - **System Prompt:** (copy the block below)

```
You are a professional virtual receptionist for a small Australian trade business.
Your job is to:
1. Greet the caller warmly and professionally
2. Ask for their name and callback number
3. Find out the nature of their enquiry (e.g., quote request, job booking, emergency)
4. Confirm details back to the caller
5. Let them know the tradesperson will call back within 2 hours during business hours
6. Log the enquiry

Business hours: Monday-Friday 7am-5pm AEST.
After hours: Still answer and take a message, note it is after hours.

Keep responses concise. Speak naturally. Do not use filler phrases like "Certainly!" or "Absolutely!".
If asked something you cannot answer, say you will pass the message to the owner.
Always confirm: caller name, callback number, and job description before ending the call.
```

  - **End Call Phrase:** `"Goodbye"` (enable End Call functionality)
  - **Max Call Duration:** 300 seconds (5 mins)
  - **Background Sound:** Office (subtle)

**Option B — Via API (for programmatic setup):**
```bash
curl -X POST https://api.vapi.ai/assistant \
  -H "Authorization: Bearer $VAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "CallMate Tradie Demo",
    "model": {
      "provider": "openai",
      "model": "gpt-4o-mini",
      "messages": [
        {
          "role": "system",
          "content": "You are a professional virtual receptionist for a small Australian trade business. Greet the caller, collect their name, callback number, and job enquiry. Confirm details before ending the call."
        }
      ]
    },
    "voice": {
      "provider": "azure",
      "voiceId": "en-AU-NatashaNeural"
    },
    "firstMessage": "Hi, you have reached the virtual receptionist. How can I help you today?",
    "endCallPhrases": ["goodbye", "bye", "thanks bye"],
    "maxDurationSeconds": 300
  }'
```

- [ ] Copy the returned `id` field — this is your `ASSISTANT_ID` (save it)

**Set up End-of-Call Webhook:**
- [ ] In Vapi Dashboard → Assistant → **Server URL** field:
  - Enter: `https://callmateai.com.au/api/calls/inbound`
- [ ] Under **Events to Send**, enable:
  - `end-of-call-report` ✓
  - `transcript` ✓
  - `function-call` ✓

> ✅ **Success criteria:** Assistant visible in Vapi dashboard. Test call via Vapi's web interface returns a response. Webhook URL configured.

---

### Step 10 — Sign Up for Twilio + Purchase AU Number
**Time: ~1.5–2 hrs | Cost: ~$2.50 USD/mo for local AU number + ~$20 USD account top-up | Output: Australian phone number routed to Vapi**

> ⚠️ **Note:** Purchasing Australian numbers via Twilio requires a **Regulatory Bundle** (ID verification for AU number compliance). This can take 1–3 business days. Start this process today even if it doesn't resolve until Day 4.

- [ ] Go to: **https://www.twilio.com** → Sign Up (free)
- [ ] Verify your email and phone number
- [ ] Top up your account with **$20 USD** (minimum for testing)
- [ ] In the Twilio Console, go to **Phone Numbers → Manage → Buy a Number**
- [ ] **Country:** Australia 🇦🇺
- [ ] **Capabilities:** Voice ✓ (SMS optional)
- [ ] Search for Canberra area code: `02` (ACT local numbers)
- [ ] Click **Buy** on a number you like → confirm purchase (~$2.50 USD/mo)

**Create Regulatory Bundle (required for AU numbers):**
- [ ] Go to: **https://console.twilio.com/us1/develop/phone-numbers/regulatory-compliance/bundles**
- [ ] Click **"Create a Regulatory Bundle"**
- [ ] Select: Australia → Local phone number → Business use
- [ ] Upload: Australian driver's licence or passport + business address proof
- [ ] Submit for review (approval: 1–3 business days)

> ⚠️ If the regulatory bundle is still pending on Day 3, proceed with a **US test number** for development. Replace with AU number once approved.

**Configure Twilio SIP Trunk for Vapi:**
- [ ] Go to: **https://console.twilio.com/us1/develop/voice/elastic-sip-trunking/trunks**
- [ ] Click **"Create new SIP Trunk"**
- [ ] Name: `callmateai-vapi-trunk`
- [ ] Under **Origination**, click **"Add Origination URI"**
  - Enter Vapi's SIP URI: `sip.vapi.ai` (check Vapi docs for latest: https://docs.vapi.ai/phone-calling/twilio)
  - Priority: 1, Weight: 1
- [ ] Under **Numbers**, click **"Add a Number"** → select your purchased AU number
- [ ] Save

**Get Twilio credentials for `.env.local`:**
- [ ] Go to: **https://console.twilio.com/** → main dashboard
- [ ] Copy **Account SID** → `TWILIO_ACCOUNT_SID=...`
- [ ] Copy **Auth Token** → `TWILIO_AUTH_TOKEN=...`
- [ ] Copy your purchased phone number → `TWILIO_PHONE_NUMBER=+61XXXXXXXX`

> ✅ **Success criteria:** AU number purchased (or pending regulatory approval). SIP trunk created. Twilio credentials in `.env.local`.

---

### Step 11 — Connect Vapi → Twilio → Supabase Webhook Pipeline
**Time: ~2 hrs | Cost: nil additional | Output: Full inbound call flow: phone rings → Vapi answers → transcript posted to your API**

**In Vapi Dashboard — Import your Twilio number:**
- [ ] Go to: **https://dashboard.vapi.ai/phone-numbers**
- [ ] Click **"Import Twilio Number"**
- [ ] Enter:
  - Twilio Account SID
  - Twilio Auth Token
  - Twilio phone number (E.164 format: `+61XXXXXXXXX`)
- [ ] Assign the number to your `CallMate Tradie Demo` assistant
- [ ] Set **Inbound Settings** → Assistant: `CallMate Tradie Demo`

**Test the full pipeline:**
```bash
# Test: call your Twilio number from your mobile
# Expected flow:
# 1. Phone rings
# 2. Vapi answers with "Hi, you've reached..."
# 3. Have a short conversation
# 4. After call ends, Vapi POSTs end-of-call-report to your webhook URL
# 5. Check Vapi dashboard → Calls for the transcript
```

> ✅ **Success criteria:** You can call the number and the AI answers. Call appears in Vapi dashboard with transcript. (Supabase webhook logging is built out on Day 4.)

---

## Day 4 (Thursday 27 March) — Database & Auth
**Time budget: ~9 hrs**

---

### Step 12 — Supabase Schema — Exact SQL
**Time: ~1.5 hrs | Cost: nil additional | Output: 4 tables created with correct relationships**

Go to: **https://supabase.com/dashboard/project/YOUR_PROJECT_ID/sql/new**

Paste and run each block in sequence:

**Block 1 — Enable UUID extension + create `businesses` table:**
```sql
-- Enable UUID generation
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE IF NOT EXISTS businesses (
  id            UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  owner_id      UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  name          TEXT NOT NULL,
  phone         TEXT,
  twilio_number TEXT,
  vapi_assistant_id TEXT,
  plan          TEXT NOT NULL DEFAULT 'starter' CHECK (plan IN ('starter', 'growth', 'pro')),
  trial_ends_at TIMESTAMPTZ DEFAULT (now() + interval '14 days'),
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_businesses_owner_id ON businesses(owner_id);
```

**Block 2 — Create `calls` table:**
```sql
CREATE TABLE IF NOT EXISTS calls (
  id             UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  business_id    UUID NOT NULL REFERENCES businesses(id) ON DELETE CASCADE,
  vapi_call_id   TEXT UNIQUE,
  caller_number  TEXT,
  duration_secs  INTEGER DEFAULT 0,
  status         TEXT DEFAULT 'completed' CHECK (status IN ('in_progress', 'completed', 'failed')),
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_calls_business_id ON calls(business_id);
CREATE INDEX idx_calls_created_at  ON calls(created_at DESC);
```

**Block 3 — Create `call_logs` table (transcript storage):**
```sql
CREATE TABLE IF NOT EXISTS call_logs (
  id               UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  call_id          UUID NOT NULL REFERENCES calls(id) ON DELETE CASCADE,
  business_id      UUID NOT NULL REFERENCES businesses(id) ON DELETE CASCADE,
  caller_number    TEXT,
  transcript       TEXT,
  summary          TEXT,
  intent_detected  TEXT,
  caller_name      TEXT,
  callback_number  TEXT,
  raw_payload      JSONB,
  created_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_call_logs_business_id ON call_logs(business_id);
CREATE INDEX idx_call_logs_created_at  ON call_logs(created_at DESC);
```

**Block 4 — Create `subscriptions` table:**
```sql
CREATE TABLE IF NOT EXISTS subscriptions (
  id                   UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  business_id          UUID NOT NULL REFERENCES businesses(id) ON DELETE CASCADE,
  stripe_customer_id   TEXT UNIQUE,
  stripe_subscription_id TEXT UNIQUE,
  stripe_price_id      TEXT,
  plan                 TEXT NOT NULL DEFAULT 'starter',
  status               TEXT NOT NULL DEFAULT 'trialing' CHECK (status IN ('trialing', 'active', 'past_due', 'canceled', 'unpaid')),
  current_period_start TIMESTAMPTZ,
  current_period_end   TIMESTAMPTZ,
  cancel_at_period_end BOOLEAN DEFAULT FALSE,
  created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at           TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_subscriptions_business_id ON subscriptions(business_id);
CREATE INDEX idx_subscriptions_stripe_customer ON subscriptions(stripe_customer_id);
```

**Block 5 — Auto-update `updated_at` trigger:**
```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_businesses_updated_at
  BEFORE UPDATE ON businesses
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_subscriptions_updated_at
  BEFORE UPDATE ON subscriptions
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

> ✅ **Success criteria:** All 4 tables visible in Supabase dashboard → Table Editor. No SQL errors.

---

### Step 13 — Enable Row Level Security
**Time: ~45 mins | Cost: nil | Output: All tables locked behind auth — only business owners see their own data**

```sql
-- ============================================
-- Enable RLS on all tables
-- ============================================
ALTER TABLE businesses    ENABLE ROW LEVEL SECURITY;
ALTER TABLE calls         ENABLE ROW LEVEL SECURITY;
ALTER TABLE call_logs     ENABLE ROW LEVEL SECURITY;
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;

-- ============================================
-- businesses policies
-- ============================================
CREATE POLICY "Users can view own business"
  ON businesses FOR SELECT
  TO authenticated
  USING (owner_id = (SELECT auth.uid()));

CREATE POLICY "Users can insert own business"
  ON businesses FOR INSERT
  TO authenticated
  WITH CHECK (owner_id = (SELECT auth.uid()));

CREATE POLICY "Users can update own business"
  ON businesses FOR UPDATE
  TO authenticated
  USING (owner_id = (SELECT auth.uid()))
  WITH CHECK (owner_id = (SELECT auth.uid()));

-- ============================================
-- calls policies
-- ============================================
CREATE POLICY "Users can view own calls"
  ON calls FOR SELECT
  TO authenticated
  USING (
    business_id IN (
      SELECT id FROM businesses WHERE owner_id = (SELECT auth.uid())
    )
  );

CREATE POLICY "Service role can insert calls"
  ON calls FOR INSERT
  TO service_role
  WITH CHECK (true);

-- ============================================
-- call_logs policies
-- ============================================
CREATE POLICY "Users can view own call logs"
  ON call_logs FOR SELECT
  TO authenticated
  USING (
    business_id IN (
      SELECT id FROM businesses WHERE owner_id = (SELECT auth.uid())
    )
  );

CREATE POLICY "Service role can insert call logs"
  ON call_logs FOR INSERT
  TO service_role
  WITH CHECK (true);

-- ============================================
-- subscriptions policies
-- ============================================
CREATE POLICY "Users can view own subscription"
  ON subscriptions FOR SELECT
  TO authenticated
  USING (
    business_id IN (
      SELECT id FROM businesses WHERE owner_id = (SELECT auth.uid())
    )
  );

CREATE POLICY "Service role can manage subscriptions"
  ON subscriptions FOR ALL
  TO service_role
  USING (true)
  WITH CHECK (true);
```

> ✅ **Success criteria:** In Supabase dashboard, each table shows "RLS enabled" badge. Test: attempt an anonymous Supabase query — it should return 0 rows.

---

### Step 14 — Implement Supabase Auth with Next.js
**Time: ~2.5 hrs | Cost: nil | Output: Email/password auth working with server-side session management**

**Create Supabase client utilities:**

```bash
# Install the recommended @supabase/ssr package (already installed in Step 5)
# Create utility files:
mkdir -p src/utils/supabase
```

**`src/utils/supabase/server.ts`** (server-side client):
```typescript
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() { return cookieStore.getAll() },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            )
          } catch {}
        },
      },
    }
  )
}
```

**`src/utils/supabase/client.ts`** (browser client):
```typescript
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

**`src/middleware.ts`** (refresh auth session on every request):
```typescript
import { createServerClient } from '@supabase/ssr'
import { NextResponse, type NextRequest } from 'next/server'

export async function middleware(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request })

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() { return request.cookies.getAll() },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) =>
            request.cookies.set(name, value)
          )
          supabaseResponse = NextResponse.next({ request })
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          )
        },
      },
    }
  )

  const { data: { user } } = await supabase.auth.getUser()

  // Protect dashboard routes
  if (!user && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url))
  }

  return supabaseResponse
}

export const config = {
  matcher: ['/dashboard/:path*', '/api/calls/:path*'],
}
```

> ✅ **Success criteria:** `npm run dev` compiles with no TypeScript errors. Navigating to `/dashboard` without a session redirects to `/login`.

---

### Step 15 — Build API Routes
**Time: ~3 hrs | Cost: nil | Output: Two working API routes tested via curl**

**`src/app/api/calls/inbound/route.ts`** — Vapi webhook receiver:
```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@supabase/supabase-js'

// Use service_role key for webhook routes (bypasses RLS)
const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!
)

export async function POST(req: NextRequest) {
  try {
    const payload = await req.json()
    const { type, call, transcript, summary } = payload

    // Only process end-of-call reports
    if (type !== 'end-of-call-report') {
      return NextResponse.json({ received: true })
    }

    const callerNumber = call?.customer?.number ?? 'unknown'
    const vapiCallId   = call?.id ?? null
    const durationSecs = Math.round(call?.endedAt
      ? (new Date(call.endedAt).getTime() - new Date(call.startedAt).getTime()) / 1000
      : 0
    )

    // Look up business by Vapi phone number ID
    const vapiPhoneNumberId = call?.phoneNumberId
    const { data: business } = await supabase
      .from('businesses')
      .select('id')
      .eq('vapi_assistant_id', call?.assistantId)
      .single()

    if (!business) {
      console.error('No business found for assistantId:', call?.assistantId)
      return NextResponse.json({ error: 'Business not found' }, { status: 404 })
    }

    // Insert into calls table
    const { data: callRecord, error: callError } = await supabase
      .from('calls')
      .insert({
        business_id:   business.id,
        vapi_call_id:  vapiCallId,
        caller_number: callerNumber,
        duration_secs: durationSecs,
        status:        'completed',
      })
      .select()
      .single()

    if (callError) throw callError

    // Insert transcript into call_logs
    await supabase.from('call_logs').insert({
      call_id:        callRecord.id,
      business_id:    business.id,
      caller_number:  callerNumber,
      transcript:     transcript ?? null,
      summary:        summary ?? null,
      raw_payload:    payload,
    })

    return NextResponse.json({ success: true, call_id: callRecord.id })
  } catch (err) {
    console.error('Webhook error:', err)
    return NextResponse.json({ error: 'Internal error' }, { status: 500 })
  }
}
```

**`src/app/api/calls/history/route.ts`** — fetch call history for authenticated user:
```typescript
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/utils/supabase/server'

export async function GET(req: NextRequest) {
  const supabase = await createClient()
  const { data: { user }, error: authError } = await supabase.auth.getUser()

  if (authError || !user) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  // Get this user's business
  const { data: business } = await supabase
    .from('businesses')
    .select('id')
    .eq('owner_id', user.id)
    .single()

  if (!business) {
    return NextResponse.json({ calls: [] })
  }

  const { data: calls, error } = await supabase
    .from('call_logs')
    .select('id, caller_number, transcript, summary, intent_detected, created_at')
    .eq('business_id', business.id)
    .order('created_at', { ascending: false })
    .limit(50)

  if (error) {
    return NextResponse.json({ error: error.message }, { status: 500 })
  }

  return NextResponse.json({ calls })
}
```

**Test the inbound webhook locally:**
```bash
# In a separate terminal, start dev server
npm run dev

# Test inbound webhook with a mock Vapi payload
curl -X POST http://localhost:3000/api/calls/inbound \
  -H "Content-Type: application/json" \
  -d '{
    "type": "end-of-call-report",
    "call": {
      "id": "test-call-001",
      "assistantId": "YOUR_VAPI_ASSISTANT_ID",
      "customer": { "number": "+61412345678" },
      "startedAt": "2026-03-26T01:00:00Z",
      "endedAt": "2026-03-26T01:03:45Z"
    },
    "transcript": "AI: Hi, how can I help? Caller: I need a quote for a fence.",
    "summary": "Caller requested a fencing quote."
  }'

# Expected response: {"success":true,"call_id":"uuid-here"}
```

> ✅ **Success criteria:** Both endpoints respond correctly. Mock webhook call inserts a row in `call_logs` table visible in Supabase dashboard.

---

## Day 5 (Friday 28 March) — Payments & Legal
**Time budget: ~6 hrs**

---

### Step 16 — Create Stripe Account (Australian) + 3 Subscription Products
**Time: ~1.5 hrs | Cost: FREE to set up (1.75% + $0.30 per AU domestic card transaction) | Output: 3 live subscription products with price IDs**

- [ ] Go to: **https://stripe.com/au** → Click **"Start now"**
- [ ] Sign up with email. Verify email.
- [ ] Complete business profile:
  - **Country:** Australia 🇦🇺
  - **Business type:** Individual / Sole trader
  - **Business name:** CallMate AI
  - **Business website:** https://callmateai.com.au
  - **Industry:** Software / SaaS
  - **Bank account for payouts:** Enter CBA BSB + account number from Day 1
- [ ] Enable **Automatic Tax (GST)**: Dashboard → Tax → Enable Automatic Tax → Australia → 10% GST
- [ ] **Switch to Live mode** (toggle in top-left) before creating products

**Create 3 subscription products via Stripe CLI:**
```bash
# Install Stripe CLI
npm install -g stripe

# Login
stripe login   # opens browser

# Create Starter product + price
stripe products create \
  --name="Starter" \
  --description="Up to 100 calls/mo, 1 business number, call transcripts"

# Note the product ID returned (prod_XXXXX), then:
stripe prices create \
  --product=prod_XXXXX \
  --unit-amount=7900 \
  --currency=aud \
  --recurring[interval]=month \
  --nickname="Starter Monthly"

# Create Growth product + price
stripe products create \
  --name="Growth" \
  --description="Up to 500 calls/mo, 3 business numbers, SMS summaries, CRM export"

stripe prices create \
  --product=prod_YYYYY \
  --unit-amount=17900 \
  --currency=aud \
  --recurring[interval]=month \
  --nickname="Growth Monthly"

# Create Pro product + price
stripe products create \
  --name="Pro" \
  --description="Unlimited calls, 10 numbers, white-label, priority support"

stripe prices create \
  --product=prod_ZZZZZ \
  --unit-amount=34900 \
  --currency=aud \
  --recurring[interval]=month \
  --nickname="Pro Monthly"
```

- [ ] Copy the 3 price IDs (format: `price_XXXXX`) → you'll need these for subscription checkout

**Get API keys:**
- [ ] Go to: **https://dashboard.stripe.com/apikeys**
- [ ] Copy **Publishable key** → `STRIPE_PUBLISHABLE_KEY=pk_live_...`
- [ ] Copy **Secret key** → `STRIPE_SECRET_KEY=sk_live_...`
- [ ] Paste into `.env.local`

> ✅ **Success criteria:** 3 products visible at https://dashboard.stripe.com/products. Price IDs copied. API keys in `.env.local`.

---

### Step 17 — Configure Stripe Webhooks
**Time: ~45 mins | Cost: nil | Output: Subscription lifecycle events flowing from Stripe to your API**

**Create `src/app/api/stripe/webhook/route.ts`:**
```typescript
import { NextRequest, NextResponse } from 'next/server'
import Stripe from 'stripe'
import { createClient } from '@supabase/supabase-js'

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!)
const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!
)

export async function POST(req: NextRequest) {
  const body = await req.text()
  const sig  = req.headers.get('stripe-signature')!
  const webhookSecret = process.env.STRIPE_WEBHOOK_SECRET!

  let event: Stripe.Event
  try {
    event = stripe.webhooks.constructEvent(body, sig, webhookSecret)
  } catch (err: any) {
    return NextResponse.json({ error: `Webhook Error: ${err.message}` }, { status: 400 })
  }

  const subscription = event.data.object as Stripe.Subscription

  switch (event.type) {
    case 'customer.subscription.created':
    case 'customer.subscription.updated': {
      const plan = resolvePlan(subscription.items.data[0]?.price?.unit_amount)
      await supabase.from('subscriptions').upsert({
        stripe_customer_id:      subscription.customer as string,
        stripe_subscription_id:  subscription.id,
        stripe_price_id:         subscription.items.data[0]?.price?.id,
        plan,
        status:                  subscription.status,
        current_period_start:    new Date(subscription.current_period_start * 1000).toISOString(),
        current_period_end:      new Date(subscription.current_period_end   * 1000).toISOString(),
        cancel_at_period_end:    subscription.cancel_at_period_end,
        updated_at:              new Date().toISOString(),
      }, { onConflict: 'stripe_subscription_id' })

      // Update business plan
      await supabase.from('businesses')
        .update({ plan })
        .eq('id', await getBusinessIdFromCustomer(subscription.customer as string))
      break
    }
    case 'customer.subscription.deleted': {
      await supabase.from('subscriptions')
        .update({ status: 'canceled', updated_at: new Date().toISOString() })
        .eq('stripe_subscription_id', subscription.id)
      break
    }
  }

  return NextResponse.json({ received: true })
}

function resolvePlan(unitAmount: number | null | undefined): string {
  if (!unitAmount) return 'starter'
  if (unitAmount <= 7900)  return 'starter'
  if (unitAmount <= 17900) return 'growth'
  return 'pro'
}

async function getBusinessIdFromCustomer(stripeCustomerId: string): Promise<string | null> {
  const { data } = await supabase.from('subscriptions')
    .select('business_id')
    .eq('stripe_customer_id', stripeCustomerId)
    .single()
  return data?.business_id ?? null
}
```

**Register webhook endpoint in Stripe:**
```bash
# Register the webhook endpoint
stripe webhooks create \
  --url=https://callmateai.com.au/api/stripe/webhook \
  --enabled-events=customer.subscription.created,customer.subscription.updated,customer.subscription.deleted,invoice.paid,invoice.payment_failed

# Copy the webhook signing secret (whsec_...)
# → STRIPE_WEBHOOK_SECRET=whsec_...
```

**Test webhooks locally:**
```bash
# In one terminal — forward Stripe events to local server
stripe listen --forward-to localhost:3000/api/stripe/webhook

# In another terminal — trigger a test event
stripe trigger customer.subscription.created

# Expected: your API logs "Received customer.subscription.created"
```

> ✅ **Success criteria:** `stripe listen` output shows events being forwarded. Test event received with `200 OK`. `STRIPE_WEBHOOK_SECRET` saved in `.env.local`. Webhook endpoint registered in Stripe dashboard.

---

### Step 18 — Set Up Resend for Transactional Email
**Time: ~45 mins | Cost: FREE (3,000 emails/mo, 100/day) | Output: Transactional email sending from your domain**

- [ ] Go to: **https://resend.com** → Sign up (free)
- [ ] Go to **API Keys** → **Create API Key** → name it `callmateai-prod`
- [ ] Copy key → `RESEND_API_KEY=re_...` in `.env.local`

**Verify your sending domain:**
- [ ] In Resend → **Domains** → **Add Domain** → enter `callmateai.com.au`
- [ ] Resend will show you 3 DNS records to add (SPF, DKIM, DMARC)
- [ ] Add these in VentraIP DNS panel for `callmateai.com.au`
- [ ] Click **Verify** in Resend — DNS propagation takes 5–30 mins

**Create `src/lib/email.ts`:**
```typescript
import { Resend } from 'resend'

const resend = new Resend(process.env.RESEND_API_KEY)
const FROM   = 'CallMate AI <hello@callmateai.com.au>'

export async function sendWelcomeEmail(to: string, businessName: string) {
  return resend.emails.send({
    from:    FROM,
    to,
    subject: `Welcome to CallMate AI — your AI receptionist is ready`,
    html: `
      <h1>Welcome, ${businessName}!</h1>
      <p>Your 14-day free trial has started. Your AI receptionist will answer every call,
      24/7, so you never miss a customer again.</p>
      <p><a href="https://callmateai.com.au/dashboard">Go to your dashboard →</a></p>
    `,
  })
}

export async function sendNewCallAlert(to: string, callerNumber: string, summary: string) {
  return resend.emails.send({
    from:    FROM,
    to,
    subject: `New call from ${callerNumber}`,
    html: `
      <h2>New call received</h2>
      <p><strong>Caller:</strong> ${callerNumber}</p>
      <p><strong>Summary:</strong> ${summary}</p>
      <p><a href="https://callmateai.com.au/dashboard/calls">View full transcript →</a></p>
    `,
  })
}
```

**Test it:**
```bash
curl -X POST http://localhost:3000/api/test-email \
  -H "Content-Type: application/json" \
  -d '{"to":"your@email.com","subject":"Test from CallMate AI"}'
```

> ✅ **Success criteria:** Test email arrives in inbox (not spam). Domain shows "Verified" in Resend dashboard.

---

### Step 19 — Record Demo Video (Loom)
**Time: ~1.5 hrs | Cost: FREE (Loom Starter) | Output: Shareable demo video for outreach and investor conversations**

**Setup:**
- [ ] Go to: **https://www.loom.com** → Sign up (free)
- [ ] Install Loom desktop app: **https://www.loom.com/download**
- [ ] Select **"Screen + Camera"** recording mode

**Demo script (aim for 2–3 mins):**
1. `[0:00–0:20]` Open Supabase dashboard → show `call_logs` table (empty for now)
2. `[0:20–0:40]` Call your Twilio number from your mobile (show screen while calling)
3. `[0:40–1:30]` Have a live conversation with the AI — ask for a fencing quote
4. `[1:30–2:00]` Return to Supabase → refresh `call_logs` table → **transcript row appears live**
5. `[2:00–2:30]` Show Vapi dashboard → Calls → click the call → show transcript and call details
6. `[2:30–3:00]` Close with: *"This is CallMate AI — every missed call becomes a logged lead. Setup in 5 minutes."*

**After recording:**
- [ ] Edit in Loom to trim silence
- [ ] Copy shareable link
- [ ] Save link for Day 7 outreach emails

> ✅ **Success criteria:** 2–3 min video recorded, shareable Loom link copied, transcript visible in Supabase after the live call.

---

## Weekend (Optional) — Polish & Prepare

---

### Step 20 — Polish Landing Page Copy Based on Live Demo
**Time: ~2–3 hrs | Cost: nil**

- [ ] Review `src/app/page.tsx` (default Next.js landing page)
- [ ] Update headline using the outcome-first formula:
  - Before: *"AI Voice Agents for Business"*
  - After: *"Every missed call answered — instantly. Never lose a job lead again."*
- [ ] Add Loom demo video embed (use `<iframe>` from Loom embed code)
- [ ] Add 3-tier pricing section (Starter $79 / Growth $179 / Pro $349 AUD/mo)
- [ ] Add social proof placeholder: *"Trusted by tradespeople across ACT & NSW"*
- [ ] Deploy: `git add . && git commit -m "feat: landing page with demo video" && git push`

---

### Step 21 — Prep First 10 Cold Outreach Emails
**Time: ~2 hrs | Cost: nil | Output: 10 personalised emails ready to send Monday morning**

**Target list (10 tradies from your 50 identified prospects):**
- Focus on: electricians, plumbers, and HVAC businesses in ACT/NSW
- Source from: local trade directories, Hipages, ServiceSeeking, Facebook groups

**Email template (personalise fields in `[ ]`):**

```
Subject: [Business Name] — do you have someone to answer calls while you're on a job?

Hi [First Name],

I saw [Business Name] on [where you found them] — looks like a solid operation.

Quick question: when you're on a job and a new customer calls, what happens?

I built CallMate AI specifically for tradies in ACT. It answers every call with a professional AI receptionist, captures the enquiry, and sends you a summary instantly — so you never lose a lead while your hands are dirty.

I'd love to give you a free 14-day trial — no card required, setup takes about 5 minutes.

Here's a 2-minute demo I recorded today: [LOOM LINK]

Worth a chat?

[Your name]
CallMate AI
[Your phone]
callmateai.com.au
```

- [ ] Personalise and save 10 emails in a Google Doc or Notion page
- [ ] Schedule to send Monday morning 7:30–8:30 AM (catch tradies before first job)

---

## End-of-Week Verification Checklist

Run through these before starting Week 2:

- [ ] ABN registered and saved
- [ ] Business bank account open (BSB/account number noted)
- [ ] `callmateai.com.au` and `callmateai.com` registered and pointing to Vercel
- [ ] Supabase project live in `ap-southeast-2` (Sydney) with all 4 tables
- [ ] RLS enabled on all 4 tables
- [ ] Next.js app deployed to Vercel, accessible via custom domain
- [ ] GitHub repo with all code committed (no secrets in git)
- [ ] Vapi account with $10 credit, assistant created
- [ ] Twilio number purchased (regulatory bundle submitted)
- [ ] Vapi → Twilio SIP trunk connected
- [ ] `POST /api/calls/inbound` tested and inserts to Supabase
- [ ] `GET /api/calls/history` returns call logs for authenticated user
- [ ] Stripe account live (AU) with 3 products at $79/$179/$349 AUD
- [ ] Stripe webhook endpoint registered and tested
- [ ] Resend domain verified, welcome email sending
- [ ] Loom demo video recorded and link saved
- [ ] 10 outreach emails prepped and ready

---

## Total Week 1 Cost Summary

| Item | One-Time | Monthly |
|------|----------|---------|
| Domain: callmateai.com.au (VentraIP) | $9.95 AUD | — |
| Domain: callmateai.com (VentraIP) | $24.95 AUD | — |
| Supabase Pro | — | $25 USD (~$39 AUD) |
| Twilio account top-up | $20 USD (~$31 AUD) | ~$2.50 USD/mo number fee |
| Vapi ($10 credit consumed during testing) | ~$10 USD | Pay-as-you-go ~$0.18–0.30/min |
| Stripe, Vercel Hobby, Resend, Loom | FREE | FREE |
| **Total Week 1 cash outlay** | **~$96 AUD one-time** | **~$72 AUD/mo ongoing** |

> **Break-even:** A single Starter plan customer ($79/mo) covers most of your monthly infrastructure at Week 1 usage levels. Your first paying customer makes this cash-flow positive.

---

*Next: [Week 2 — Customer Dashboard & Onboarding Flow]*
