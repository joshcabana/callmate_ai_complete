# CallMate AI — Stripe Pricing & Payment Link Setup
*Exact Stripe product configuration — copy-paste ready*

---

## Prerequisites

Before starting:
- [ ] ABN registered (from Day 1)
- [ ] CBA business bank account open with BSB + account number
- [ ] Stripe account created at https://stripe.com/au

---

## Step 1 — Complete Stripe Business Profile

1. Go to https://dashboard.stripe.com/settings/account
2. Fill in:
   - **Country:** Australia
   - **Business type:** Individual / Sole trader
   - **Legal business name:** CallMate AI
   - **ABN:** [your 11-digit ABN]
   - **Business website:** https://callmateai.com.au
   - **Industry:** Software → SaaS / Subscription
   - **Product description:** AI voice receptionist service for small businesses
3. Under **Bank account for payouts:**
   - BSB: [your CBA BSB]
   - Account number: [your CBA account number]
   - Account holder name: [your legal name]
4. Save

---

## Step 2 — Enable Stripe Tax (GST)

1. Go to https://dashboard.stripe.com/settings/tax
2. Click **Enable Stripe Tax**
3. Set:
   - **Origin address:** Your business address (Canberra, ACT)
   - **Tax behaviour:** Inclusive (prices shown include GST — Australian consumer expectation)
   - **Default product tax code:** `txcd_10000000` (General - Electronically Supplied Services)
4. Under **Registrations**, click **Add registration:**
   - Country: Australia
   - Type: GST
   - Registration number: Your ABN (or leave blank if not yet registered for GST — GST registration is mandatory once you exceed $75,000 revenue)
5. Save

> **Note:** You don't need to register for GST until revenue exceeds $75,000/year. But setting up Stripe Tax now means invoices will be compliant from day one.

---

## Step 3 — Switch to Live Mode

**Important:** Before creating products, toggle from **Test mode** to **Live mode** using the switch in the top-right of the Stripe dashboard. All products and prices created in test mode are separate from live mode.

---

## Step 4 — Create Products

### Product 1: Sparky (Starter Plan)

**Via Dashboard:**
1. Go to https://dashboard.stripe.com/products/create
2. Fill in:
   - **Name:** Sparky
   - **Description:** Up to 200 calls/mo. 1 business number. Call transcripts & SMS summaries. Appointment booking. Spam blocking. 14-day free trial.
   - **Image:** Upload CallMate AI logo (optional)
3. Under **Pricing:**
   - **Pricing model:** Recurring
   - **Price:** $79.00 AUD
   - **Billing period:** Monthly
   - **Tax behaviour:** Inclusive (includes GST)
4. Click **Save product**
5. Copy the **Price ID** (format: `price_XXXXX`) — save it

**Also create an annual price for Sparky:**
1. On the Sparky product page, click **Add another price**
2. Fill in:
   - **Price:** $828.00 AUD ($69/mo billed annually — saves $120/year)
   - **Billing period:** Yearly
   - **Tax behaviour:** Inclusive
3. Save and copy this Price ID too

---

### Product 2: Site Manager (Professional Plan)

1. Go to https://dashboard.stripe.com/products/create
2. Fill in:
   - **Name:** Site Manager
   - **Description:** Up to 500 calls/mo. 1 business number. Advanced call transcripts, SMS + email summaries. ServiceM8, Simpro, HubSpot integrations. Multi-language support. Custom greeting scripts. 14-day free trial.
3. Under **Pricing:**
   - **Price:** $179.00 AUD monthly
   - **Tax behaviour:** Inclusive
4. Save and copy Price ID

**Annual price for Site Manager:**
   - **Price:** $1,788.00 AUD ($149/mo billed annually — saves $360/year)
   - **Billing period:** Yearly

---

### Product 3: Metered Overage

This is for per-minute charges when a customer exceeds their included minutes.

1. Go to https://dashboard.stripe.com/products/create
2. Fill in:
   - **Name:** CallMate AI — Call Minutes (Overage)
   - **Description:** Additional call minutes beyond plan inclusion. Charged per minute at end of billing cycle.
3. Under **Pricing:**
   - **Pricing model:** Usage-based (metered)
   - **Usage type:** Metered usage
   - **Price per unit:** $0.30 AUD per minute (default rate — adjust per plan: Sparky $0.35, Site Manager $0.28, Enterprise $0.22)
   - **Billing period:** Monthly
   - **Aggregate usage:** Sum of usage during period
4. Save and copy the Price ID

---

### Product 4: Setup Anchor (Optional — For Sales Conversations)

This is a one-time fee you can waive during demos to create urgency. "Normally there's a $299 setup fee, but if you start today I'll waive it."

1. Go to https://dashboard.stripe.com/products/create
2. Fill in:
   - **Name:** CallMate AI — Setup & Onboarding
   - **Description:** One-time setup fee. Includes custom greeting configuration, call flow setup, integration configuration, and 30-minute onboarding call.
3. Under **Pricing:**
   - **Pricing model:** One-time
   - **Price:** $299.00 AUD
   - **Tax behaviour:** Inclusive
4. Save and copy Price ID

> **Sales tip:** Always list this on quotes but waive it verbally: "I'll knock the setup fee off if you start your trial this week." Creates perceived value + urgency.

---

## Step 5 — Configure Free Trials

For both Sparky and Site Manager:

1. Go to the product page
2. Click on the monthly price
3. Under **Subscription settings:**
   - **Free trial days:** 14
4. Save

This means customers won't be charged for 14 days after subscribing. Stripe handles the trial automatically.

---

## Step 6 — Create Payment Links

Payment links let customers subscribe without you building a checkout page. Share them in emails, SMS, and on your website.

### Sparky Payment Link
1. Go to https://dashboard.stripe.com/payment-links/create
2. Select the **Sparky** product, monthly price ($79)
3. Settings:
   - **After payment:** Redirect to `https://callmateai.com.au/welcome`
   - **Collect:** Email address ✓, phone number ✓, billing address ✓
   - **Allow promotion codes:** ✓ (for future discount campaigns)
   - **Adjustable quantity:** No
   - **Free trial:** Confirm 14 days shows
4. Click **Create link**
5. Copy the URL — this is your Sparky signup link

### Site Manager Payment Link
1. Same process with **Site Manager** product, $179 monthly
2. Same settings
3. Copy URL

### Save Your Payment Links

| Plan | Monthly Price | Payment Link | Price ID |
|------|-------------|-------------|----------|
| Sparky (Starter) | $79 AUD | `https://buy.stripe.com/XXXXX` | `price_XXXXX` |
| Sparky Annual | $828 AUD/yr | `https://buy.stripe.com/XXXXX` | `price_XXXXX` |
| Site Manager (Professional) | $179 AUD | `https://buy.stripe.com/XXXXX` | `price_XXXXX` |
| Site Manager Annual | $1,788 AUD/yr | `https://buy.stripe.com/XXXXX` | `price_XXXXX` |
| Overage (per minute) | $0.30/min | N/A (billed automatically) | `price_XXXXX` |
| Setup Fee (one-time) | $299 AUD | `https://buy.stripe.com/XXXXX` | `price_XXXXX` |

---

## Step 7 — Get API Keys

1. Go to https://dashboard.stripe.com/apikeys
2. Copy:
   - **Publishable key** → `STRIPE_PUBLISHABLE_KEY=pk_live_...`
   - **Secret key** → `STRIPE_SECRET_KEY=sk_live_...`
3. Paste into your `.env.local` file

---

## Step 8 — Set Up Webhook Endpoint

1. Go to https://dashboard.stripe.com/webhooks
2. Click **Add endpoint**
3. Enter URL: `https://callmateai.com.au/api/stripe/webhook`
4. Select events to listen to:
   - `customer.subscription.created`
   - `customer.subscription.updated`
   - `customer.subscription.deleted`
   - `invoice.paid`
   - `invoice.payment_failed`
   - `checkout.session.completed`
5. Click **Add endpoint**
6. Copy the **Signing secret** (starts with `whsec_...`)
7. Save as `STRIPE_WEBHOOK_SECRET=whsec_...` in `.env.local`

---

## Step 9 — Test Locally (Optional)

```bash
# Install Stripe CLI
npm install -g stripe

# Login
stripe login

# Forward webhooks to local dev server
stripe listen --forward-to localhost:3000/api/stripe/webhook

# In another terminal, trigger test events
stripe trigger checkout.session.completed
stripe trigger customer.subscription.created
stripe trigger invoice.paid
```

Check your terminal — you should see events flowing with `200 OK` responses.

---

## Step 10 — Create Coupon Codes (Optional)

Useful for beta testers, referrals, and sales:

### 100% Off First Month (Beta Tester)
1. Go to https://dashboard.stripe.com/coupons/create
2. Settings:
   - **Name:** BETA100
   - **Type:** Percentage off
   - **Discount:** 100%
   - **Duration:** Once (first month free)
   - **Redemption limit:** 10
3. Create

### 50% Off First 3 Months (Referral)
1. Same flow:
   - **Name:** MATERATES
   - **Discount:** 50%
   - **Duration:** Repeating — 3 months
2. Create

### $50 Off Setup Fee (Sales Urgency)
1. Same flow:
   - **Name:** NOSETUP
   - **Discount:** 100% off the Setup & Onboarding product
   - **Duration:** Once
2. Create

---

## Pricing Summary

| Plan | Monthly | Annual | Included | Overage |
|------|---------|--------|----------|---------|
| **Sparky** (Starter) | $79 AUD | $828 AUD ($69/mo) | 200 min | $0.35/min |
| **Site Manager** (Professional) | $179 AUD | $1,788 AUD ($149/mo) | 500 min | $0.28/min |
| **Enterprise** | $349 AUD | $3,468 AUD ($289/mo) | 1,500 min | $0.22/min |

> **Note:** Enterprise tier is handled via custom quotes (no self-serve payment link). Create the product in Stripe when you land your first Enterprise customer.

---

## Environment Variables Checklist

After completing all steps, your `.env.local` should contain:

```bash
STRIPE_PUBLISHABLE_KEY=pk_live_...
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Price IDs for programmatic use
STRIPE_PRICE_SPARKY_MONTHLY=price_...
STRIPE_PRICE_SPARKY_ANNUAL=price_...
STRIPE_PRICE_SITEMANAGER_MONTHLY=price_...
STRIPE_PRICE_SITEMANAGER_ANNUAL=price_...
STRIPE_PRICE_OVERAGE_PER_MINUTE=price_...
STRIPE_PRICE_SETUP_FEE=price_...
```

---

*This file is referenced by: MASTER-EXECUTION-PLAN.md (Step 3.1), week1_checklist.md (Step 16), manual_runback_v2.md (Section B1.5)*
