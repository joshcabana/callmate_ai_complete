# CallMate AI — 90-Day Execution Roadmap
**Solo Technical Founder | Canberra, ACT | Stack: Supabase + Vapi/Bland AI + Next.js**
**Start Date: Week of 24 March 2026**

---

## Executive Summary

This roadmap takes CallMate AI from a live landing page and 50 identified prospects to a validated SaaS business with paying customers across 13 weeks. The strategy runs in three phases: build a shippable MVP (Weeks 1–4), validate product-market fit through direct sales (Weeks 5–8), and begin scaling the acquisition engine (Weeks 9–13).

**90-Day North Star:** 20 paying customers, $3,580 AUD MRR, zero churn.

---

## Phase Structure Overview

| Phase | Weeks | Theme | North Star |
|-------|-------|-------|-----------|
| 1 | 1–4 | Build & Launch | MVP live, 3–5 beta users |
| 2 | 5–8 | Validate & Iterate | 20 paying customers |
| 3 | 9–13 | Scale & Optimise | Repeatable acquisition engine |

---

## PHASE 1: BUILD & LAUNCH (Weeks 1–4)

---

### Week 1 — MVP Core

**Focus:** Voice Engine

**Specific Tasks:**

1. **Vapi account setup + first call flow** — Sign up for Vapi Ad-Hoc plan (pay-as-you-go, ~$0.18/min all-in). Configure a single inbound call flow for a tradie use case: answer → capture caller name/number → log job enquiry → send SMS confirmation. Test end-to-end in staging. (Est. ~10 hrs)

2. **Supabase project init** — Create production Supabase project ($25/mo Pro plan). Schema: `businesses`, `calls`, `call_logs`, `subscriptions`. Enable Row Level Security from day one. Set up `pg_cron` for daily call summary jobs. (Est. ~4 hrs)

3. **Twilio AU number provisioning** — Purchase one local ACT number ($3.00 AUD/mo) and one national 1300 number ($16.00 AUD/mo) as fallback. Configure SIP trunking to Vapi. Test inbound call routing. (Est. ~3 hrs)

4. **Next.js project scaffold** — Deploy to Vercel (Hobby/free tier for now). Set up environment variables for Vapi API key, Supabase URL/anon key, Twilio credentials. Connect custom domain (callmate.com.au) via Vercel DNS. (Est. ~2 hrs)

5. **Supabase Auth + basic API routes** — Implement email/password auth. Build API routes: `POST /api/calls/inbound` (Vapi webhook), `GET /api/calls/history`, `POST /api/businesses/register`. (Est. ~6 hrs)

6. **Call transcript storage** — Vapi sends transcripts via webhook. Store in Supabase `call_logs` with columns: `caller_number`, `transcript`, `intent_detected`, `created_at`, `business_id`. (Est. ~3 hrs)

7. **ABN registration + business bank account** — Register ABN via business.gov.au (free, same-day online). Open a separate business account (Commonwealth Bank Business transaction account — no monthly fee for first year). (Est. ~2 hrs)

8. **Stripe account setup** — Create Stripe account in AUS. Set up three subscription products: Starter $79/mo, Growth $179/mo, Pro $349/mo. Note: Stripe charges 1.75% + $0.30 per domestic card transaction in Australia. Enable automatic tax (GST). (Est. ~1.5 hrs)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 28 hrs |
| Sales / Business setup | 3.5 hrs |
| Marketing | 0 hrs |
| Operations / Admin | 3.5 hrs |

**Key Milestone:** Inbound call lands → AI answers → transcript stored in Supabase → Stripe products live.

**Deliverable:** Demo video (screen + audio) of a live call being answered, logged, and appearing in Supabase dashboard. Save to Loom for use in outreach.

---

### Week 2 — Dashboard + Onboarding

**Focus:** Customer-Facing Product

**Specific Tasks:**

1. **Customer dashboard build** — Next.js pages: `/dashboard` (call summary, recent calls, minutes used), `/calls` (searchable call log with transcript viewer), `/settings` (business name, call script editor, after-hours toggle). Use Tailwind CSS + shadcn/ui components for speed. (Est. ~10 hrs)

2. **Onboarding flow** — 4-step wizard post-signup: (1) Business name + phone, (2) Call forwarding instructions (forward existing number to Twilio number), (3) Choose greeting script from template library, (4) Test call. Auto-provision a Twilio local number per business on signup. (Est. ~6 hrs)

3. **Stripe billing integration** — Integrate Stripe Billing with Supabase. On subscription create/cancel → update `businesses.plan` via webhook. Build `/billing` page showing current plan, next invoice date, usage. (Est. ~5 hrs)

4. **Call forwarding setup guide** — Write a 1-page PDF + in-app guide for the three major AU telcos (Telstra, Optus, Vodafone): exact USSD codes to forward missed/all calls to the CallMate number. This is the #1 customer activation step. (Est. ~2 hrs)

5. **Email notification system** — Use Resend (free up to 3,000 emails/mo) to send: daily call summary email (7 AM AEST), new call alert (within 5 min), trial expiry warning (3 days before). (Est. ~3 hrs)

6. **14-day free trial logic** — On signup: set `trial_ends_at = now() + 14 days`. Block dashboard if trial expired + no active subscription. Send D-3 and D-1 warning emails automatically. (Est. ~2 hrs)

7. **Privacy policy + Terms of Service** — Use an Australian-specific template (not US-centric). Must include: data storage location (Supabase/AWS ap-southeast-2), call recording disclosure, ACMA compliance statement, Privacy Act 1988 compliance. Generate via Termly.io (~$30 USD/mo or use free tier). Post at /privacy and /terms. (Est. ~2 hrs)

8. **Vercel upgrade to Pro** — Upgrade to Vercel Pro ($20 USD/mo) for custom domains on all branches, better performance, and no hobby-plan cold starts. (Est. ~0.5 hrs)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 26 hrs |
| Sales | 0 hrs |
| Marketing | 0 hrs |
| Operations / Admin | 4.5 hrs |

**Key Milestone:** End-to-end: new user signs up → completes onboarding → forwards their number → receives a test call → sees it in dashboard.

**Deliverable:** Functional staging environment with full onboarding flow. Internal QA checklist (20 test scenarios) completed and all passing.

---

### Week 3 — Beta Testing

**Focus:** Validation

**Specific Tasks:**

1. **Recruit 3–5 beta testers from personal network** — Target: plumber, electrician, landscaper, HVAC, or similar tradie in Canberra. Offer 3 months free (Growth plan value = $537 AUD) in exchange for weekly 20-min feedback calls + a testimonial. Reach out via SMS/phone first, not email. (Est. ~3 hrs outreach + ~2 hrs calls)

2. **Onboard each beta tester manually** — Screen-share setup call with each beta user (30 min each). Configure their greeting script, set call hours, walk through call forwarding. Document every friction point in a shared Notion doc "Beta Feedback Log". (Est. ~5 hrs)

3. **Monitor first live calls** — Check Supabase `call_logs` table daily. Listen to 100% of call recordings in Week 3. Tag each call: `handled_well` / `needs_improvement` / `failed`. Target: <5% failure rate. (Est. ~3 hrs)

4. **Fix highest-impact bugs** — Prioritise fixes from beta feedback. Expected issues: call forwarding confusion, greeting script too long, SMS confirmation not received, dashboard mobile layout broken. Fix in priority order, ship daily. (Est. ~8 hrs)

5. **Build FAQ / help docs** — Create 10 help articles on Notion (public) covering: setting up call forwarding (Telstra/Optus/Vodafone), editing the AI greeting, understanding your call log, upgrading your plan, billing FAQ. (Est. ~3 hrs)

6. **ACMA compliance check** — Review Voice AI Compliance requirements: (a) AI must identify itself as an AI if directly asked, (b) do not call numbers on DNCR for outbound marketing (CallMate receives inbound calls — lower risk, but validate outbound SMS notifications comply with Spam Act), (c) calling hours 9 AM–8 PM weekdays, 9 AM–5 PM Saturdays for any outbound notifications. Document compliance position. Source: [ACMA telemarketing rules](https://www.acma.gov.au/). (Est. ~2 hrs)

7. **Record demo video** — Use real beta user call (with permission) for a 90-second product demo: "Watch CallMate answer a plumber's phone while he's on the job." Use Loom + screen recording. This becomes primary marketing asset. (Est. ~2 hrs)

8. **Set up Google Analytics 4 + Search Console** — Install GA4 on landing page and dashboard. Set up conversion events: `trial_signup`, `onboarding_complete`, `subscription_started`. Verify domain in Search Console, submit sitemap. (Est. ~1.5 hrs)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 14 hrs |
| Sales / Customer Success | 10 hrs |
| Marketing | 3.5 hrs |
| Operations / Compliance | 2 hrs |

**Key Milestone:** 3 beta users have active call forwarding, are live on platform, and have had >5 real calls handled by CallMate AI.

**Deliverable:** Beta Feedback Log (Notion) with 20+ tagged issues, 5 resolved. 90-second demo video published to Loom.

---

### Week 4 — Public Launch

**Focus:** Launch

**Specific Tasks:**

1. **Activate email outreach to first 10 prospects** — From the 50 identified prospects, select the 10 most likely: sole-trader tradies in ACT who list phone as primary contact method on their website. Personalise sequence: Email 1 (Day 1): pain point framing ("Missed calls = lost jobs"). Email 2 (Day 3): Loom demo video. Email 3 (Day 6): social proof ("3 Canberra tradies are already using it"). Use Instantly.ai or Lemlist for sequencing (~$39 USD/mo). (Est. ~4 hrs setup + 1 hr/day follow-up)

2. **LinkedIn announcement post** — Write and publish launch post. Format: story hook → problem → product → social proof → CTA. Tag Canberra business groups. Target: 500+ impressions, 20+ reactions. (Est. ~2 hrs)

3. **Post in relevant Facebook groups** — Join and post in: "Canberra Tradies", "ACT Small Business Network", "Canberra Business Owners". Post: genuine question/story about missed calls → introduce product naturally. No spammy direct selling. (Est. ~1.5 hrs)

4. **Set up HubSpot free CRM** — Import 50 prospects into HubSpot. Create pipeline stages: `Prospect → Contacted → Demo Booked → Trial → Paid`. Set tasks for each contact. Track all email opens and link clicks. (Est. ~2 hrs)

5. **Stripe subscription + first paying customer target** — Aim to convert at least 1 beta user to a paid plan (even at discounted rate). If not converting, offer "founding customer" rate: 20% lifetime discount = $63/$143/$279 for early sign-up this month only. (Est. ~1 hr)

6. **Press release to Canberra local media** — Send to: Canberra Times (tech/business section), Riotact (local news), ABC Canberra. Angle: "Canberra startup builds AI receptionist for tradies — already answering calls." One page, include beta user quote. (Est. ~2 hrs)

7. **Product Hunt draft** — Draft Product Hunt listing for a Week 6–7 launch. Collect 5 upvote pledges from network before launch day. (Est. ~1.5 hrs)

8. **Week 4 metrics review** — Measure: landing page conversion rate (visitors → trial signups), trial → onboarding completion rate, beta user NPS (send 1-question survey: "How likely are you to recommend CallMate AI?"). Document in a weekly metrics spreadsheet. (Est. ~1 hr)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 4 hrs |
| Sales | 12 hrs |
| Marketing | 7 hrs |
| Operations | 2 hrs |

**Key Milestone:** First paid subscription active. 10 prospects in active outreach sequence. Landing page converting at ≥2%.

**Deliverable:** HubSpot CRM populated with 50 prospects, pipeline active. First MRR dollar collected in Stripe.

---

## PHASE 2: VALIDATE & ITERATE (Weeks 5–8)

---

### Week 5 — Cold Outreach Scale

**Focus:** Outreach

**Specific Tasks:**

1. **Launch full 50-prospect email sequence** — Activate remaining 40 prospects in Instantly/Lemlist. A/B test two subject lines: (A) "Do you answer every call while on a job?" vs (B) "Canberra tradies are using AI to answer their phones." Monitor open rate (target >40%) and reply rate (target >8%). (Est. ~3 hrs)

2. **Phone follow-up on email openers** — Call every prospect who opened the email but didn't reply, within 24 hours of open. Script: "Hi [Name], I saw you checked out the email about CallMate — wanted to jump on a quick call to show you how it works. Got 5 minutes?" Target: 5 demo calls booked. (Est. ~6 hrs)

3. **Demo call script + Calendly** — Set up Calendly (free plan) for 30-min demo slots. Build a structured demo script: (1) Qualify — "How many calls do you miss per week?" (2) Demo live call answered by AI (3) Walk through dashboard (4) Pricing + trial offer. (Est. ~2 hrs)

4. **Trial activation follow-up** — For any trial user not completing onboarding within 48 hours: trigger automated Resend email with call forwarding setup guide. For users stuck after 72 hours: personal phone call. (Est. ~2 hrs)

5. **LinkedIn connection campaign** — Send 20 personalised connection requests/day to Canberra tradies on LinkedIn. Use filter: Location = Canberra, Industry = Construction/Trades. Message after connection: "Noticed you're a [trade] in Canberra — happy to show you something that saves tradies 3–5 hours/week on missed calls." (Est. ~1 hr/day = 5 hrs)

6. **Set up referral tracking** — Add a referral field to signup form ("How did you hear about us?"). Track in HubSpot. Identify which outreach channel is converting best. (Est. ~1 hr)

7. **Collect and publish first testimonial** — Ask most engaged beta user for a written testimonial. Format: problem → solution → result. Publish on landing page hero section within 48 hours. (Est. ~1.5 hrs)

8. **Feature: SMS follow-up after missed calls** — Build and ship: when a caller hangs up before the AI can answer, send an automated SMS to the business owner: "Missed call from [number] at [time]. Call back to avoid losing a lead." (Est. ~4 hrs)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 5 hrs |
| Sales | 16 hrs |
| Marketing | 6 hrs |
| Operations | 2 hrs |

**Key Milestone:** 5+ demo calls completed. 3+ new trials started from cold outreach. Open rate >40%, reply rate >8%.

**Deliverable:** Outreach performance report (open rates, reply rates, demo book rate by sequence). First published testimonial on landing page.

---

### Week 6 — Content Marketing Launch

**Focus:** Content

**Specific Tasks:**

1. **LinkedIn content calendar** — Plan 3 posts/week for the next 4 weeks. Format mix: (a) "Did you know" stat post (e.g., "Australian tradies miss 27% of inbound calls"), (b) Customer story / before-after, (c) Behind-the-scenes (founder building in Canberra). Schedule with Buffer (free plan). (Est. ~3 hrs)

2. **First long-form LinkedIn article** — Title: "Why Canberra plumbers are losing $500/week to missed calls (and the fix)." 600–800 words. Data-backed. Include CallMate CTA at end. Optimise for LinkedIn search: include "Canberra", "tradie", "AI receptionist" naturally. (Est. ~3 hrs)

3. **Facebook group content strategy** — Post once/week in 3 Canberra business/tradie Facebook groups. Content: genuine tips on running a tradie business, not pure product promotion. 1 in 4 posts can mention CallMate. Build community presence first. (Est. ~1.5 hrs/week)

4. **SEO foundation** — Write 3 blog posts targeting low-competition keywords: (a) "AI receptionist for tradies Australia" (b) "How to never miss a business call again" (c) "Best answering service for plumbers Canberra". 800–1,000 words each. Publish on /blog. (Est. ~6 hrs)

5. **Product Hunt launch** — Execute Product Hunt launch (drafted in Week 4). Post at 12:01 AM PST Tuesday. Activate upvote pledges. Post in maker communities. Target: top 5 of the day. (Est. ~3 hrs)

6. **Google Analytics conversion review** — Pull first month of GA4 data. Identify: top traffic sources, bounce rate by page, funnel drop-off. Make one data-driven change to landing page based on findings. (Est. ~1.5 hrs)

7. **Build "Missed Call Calculator" tool** — Simple interactive calculator on landing page: "Enter your average job value + how many calls you miss/week → See your annual revenue loss." Increases conversion by making ROI tangible. Build with Next.js, deploy same day. (Est. ~4 hrs)

8. **Canva brand asset kit** — Create a brand kit in Canva: logo variations, social post templates (LinkedIn, Facebook), email signature, quote card template (for testimonials). (Est. ~2 hrs)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 5 hrs |
| Sales | 6 hrs |
| Marketing | 16 hrs |
| Operations | 1.5 hrs |

**Key Milestone:** 3 blog posts indexed in Google Search Console. LinkedIn follower growth +50. Product Hunt launched.

**Deliverable:** Content calendar (4 weeks, 3 posts/week). Missed Call Calculator live on landing page. 3 blog posts published.

---

### Week 7 — Social Proof & Case Studies

**Focus:** Proof

**Specific Tasks:**

1. **Full case study (1 beta user)** — Interview your most successful beta user (30 min). Structure: (1) Background, (2) Problem before CallMate, (3) Setup experience, (4) Specific results (calls answered, jobs booked, time saved). Publish as a 600-word page at /customers/[name]. Include real photo. (Est. ~4 hrs)

2. **Video testimonial collection** — Ask 2 beta users to record a 60-second video on their phone: "Here's what CallMate does for my business." Provide a simple script. Edit in CapCut (free). Publish to LinkedIn and embed on landing page. (Est. ~3 hrs)

3. **NPS survey to all users** — Send 1-question NPS survey via Resend to all trial + paid users: "How likely are you to recommend CallMate to another tradie? (0–10)". Follow up with a qualitative question for detractors (0–6): "What would make it better?" Target NPS ≥ 40. (Est. ~1 hr)

4. **Churn prevention: check in with at-risk users** — Identify trial users who have not had a call handled in 7+ days (query Supabase: `WHERE last_call_at < now() - interval '7 days'`). Call them personally. Common issue: call forwarding not set up correctly. Fix in real-time. (Est. ~3 hrs)

5. **Refine pricing page** — Add a comparison table to pricing page: CallMate AI vs Human Receptionist vs Answering Service. Human receptionist: ~$4,000–$6,000/mo AUD. Answering service: ~$200–$400/mo. CallMate: from $79/mo. Make the ROI undeniable. (Est. ~2 hrs)

6. **Email nurture sequence for trials** — Build a 7-email drip for new trial signups: Day 0 (welcome + setup guide), Day 2 (tips to get max value), Day 4 (feature spotlight: SMS alerts), Day 6 (case study), Day 9 (mid-trial check-in), Day 12 (upgrade nudge + offer), Day 14 (last chance before trial expires). Use Resend + custom logic in Next.js or a simple Supabase cron job. (Est. ~4 hrs)

7. **G2 / Capterra profile setup** — Create free business profiles on G2.com and Capterra.com. Ask 3 beta users to leave a review. These profiles rank in Google for "[product] reviews" searches and build trust. (Est. ~1.5 hrs)

8. **Feature: call summary email** — Ship daily 7 AM AEST email to all active users: "Yesterday's call summary — 4 calls answered, 2 job enquiries captured." Drives product stickiness and perceived value. (Est. ~3 hrs)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 7 hrs |
| Sales / Customer Success | 8 hrs |
| Marketing | 8 hrs |
| Operations | 2 hrs |

**Key Milestone:** 1 published case study. 2 video testimonials collected. NPS survey sent to all users. Trial-to-paid email nurture sequence live.

**Deliverable:** Customer case study page live at /customers. NPS baseline score documented. 7-email trial nurture sequence activated.

---

### Week 8 — Pricing Validation & First 20 Customers

**Focus:** Revenue

**Specific Tasks:**

1. **Sprint to 20 paying customers** — Tally current paid users. To hit 20: (a) convert remaining active trials with personal calls, (b) re-engage demo-booked-but-not-converted prospects with a time-limited "founding customer" offer (20% off for life if they start before end of Week 8), (c) ask current customers for 1 referral each. (Est. ~8 hrs sales effort)

2. **Pricing experiment** — If conversion rate from trial is below 20%, test a lower entry point: introduce a "Solo" plan at $49/mo (50 calls/mo, no SMS alerts) to capture price-sensitive sole traders. If conversion is above 30%, remove the discount offer and hold firm on pricing. (Est. ~2 hrs)

3. **MRR tracking spreadsheet** — Build a Google Sheet tracking: Date, New MRR, Churned MRR, Net New MRR, Cumulative MRR, Customer count by plan, Average plan value. Update weekly. (Est. ~1.5 hrs)

4. **Churn analysis: anyone who cancelled** — Call every user who cancelled (even trial). Script: "I won't try to sell you anything — I just want to understand what didn't work." Document in Notion. Use to prioritise product fixes. (Est. ~2 hrs)

5. **Second batch of prospects: identify 50 more** — Exhaust the original 50 list. Source next 50 from: (a) Yellow Pages / True Local search "plumber Canberra", (b) Google Maps "electrician ACT", (c) LinkedIn search. Add to HubSpot. (Est. ~3 hrs)

6. **Competitor monitoring** — Set Google Alerts for: "AI receptionist Australia", "answering service small business Australia", "Vapi AI Australia". Check what competitors (if any) are saying on LinkedIn. Document findings. (Est. ~1 hr)

7. **Phase 1–2 retrospective** — Write a 1-page document covering: what's working (keep), what's not working (stop or change), biggest surprise, one thing you'd do differently. File in Notion as "Month 2 Retro". (Est. ~1 hr)

8. **Feature: call transfer** — Build live call transfer: if caller says "I need to speak to someone urgently", AI says "Let me transfer you now" and transfers to the owner's mobile via Twilio. This removes the #1 objection ("But what if a customer needs a real person?"). (Est. ~5 hrs)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 7 hrs |
| Sales | 14 hrs |
| Marketing | 2 hrs |
| Operations | 3 hrs |

**Key Milestone:** 20 paying customers. MRR ≥ $2,000 AUD. Trial → Paid conversion rate documented.

**Deliverable:** MRR tracking spreadsheet (live, auto-updating). Phase 1–2 retrospective document. 50 new prospects in HubSpot.

---

## PHASE 3: SCALE & OPTIMISE (Weeks 9–13)

---

### Week 9 — Paid Acquisition

**Focus:** Google Ads

**Specific Tasks:**

1. **Google Ads account setup** — Create Google Ads account. Link to GA4 and Search Console. Set up conversion tracking for: trial signup, subscription started. Budget: $30/day AUD = ~$900/mo. Start with Search campaigns only (higher intent than Display). (Est. ~3 hrs)

2. **Keyword research for Google Ads** — Target keywords: "AI receptionist Australia", "missed call service tradies", "virtual receptionist for plumbers", "answering service small business Canberra", "business answering service Australia". Use Google Keyword Planner. Expected CPC: $3–8 AUD for low-competition niche terms. (Est. ~2 hrs)

3. **Write 3 ad variants per ad group** — Each ad: headline 1 (problem), headline 2 (solution), headline 3 (social proof). Example: "Missing Calls While On The Job?" / "AI Answers Every Call, 24/7" / "Trusted By Canberra Tradies | From $79/mo". (Est. ~2 hrs)

4. **Landing page for ads (separate from homepage)** — Build a dedicated landing page `/lp/tradies` with: (a) headline matching ad, (b) Missed Call Calculator, (c) testimonial, (d) single CTA. No navigation (reduce distractions). A/B test with Google Optimize or simple manual rotation. (Est. ~4 hrs)

5. **SEO: start link building** — Reach out to 5 Australian tradie-focused blogs/directories for a free listing or guest post. Target: hipages.com.au (vendor directory), ServiceSeeking.com.au, Master Plumbers ACT, ACT Master Builders Association. (Est. ~2 hrs)

6. **Set up Google Search Console monitoring** — Check weekly: keyword rankings for target terms, click-through rate, index coverage errors. Add structured data (FAQ schema) to pricing page. (Est. ~1 hr)

7. **Automate Stripe → Slack notifications** — Use a Stripe webhook to post to a private Slack channel (free) every time: new subscription starts, subscription cancelled, payment fails. Keeps you emotionally engaged with growth without checking Stripe manually. (Est. ~1.5 hrs)

8. **Upgrade Vapi plan if needed** — If monthly call minutes are approaching pay-as-you-go breakeven, evaluate Vapi Agency plan ($400 USD/mo, 3,000 min included) vs Retell AI ($0.07/min, all-in). At 20 customers averaging 100 min/mo each = 2,000 min/mo. Vapi Ad-Hoc at $0.18/min = $360 USD. Agency plan likely not yet worth it. Document decision. Source: [Vapi pricing via Telnyx](https://telnyx.com/resources/vapi-pricing). (Est. ~1 hr analysis)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 5.5 hrs |
| Sales | 4 hrs |
| Marketing | 11 hrs |
| Operations | 1.5 hrs |

**Key Milestone:** Google Ads live and generating impressions. First paid-ad trial signup. SEO content indexed for 3+ target keywords.

**Deliverable:** Google Ads campaign live (with conversion tracking). Dedicated ad landing page at /lp/tradies.

---

### Week 10 — Referral Program

**Focus:** Referrals

**Specific Tasks:**

1. **Design referral program** — Structure: "Refer a tradie → you get 1 month free, they get 14-day trial + 20% off first month." Keep it simple. No complex affiliate tracking software needed yet — manual tracking in HubSpot with a custom `referred_by` contact property. (Est. ~2 hrs)

2. **Build referral landing page** — `/refer/[code]` — personalised landing page with referring customer's name: "Your mate [Name] thought you'd love this." Auto-populate referral code in signup form. (Est. ~4 hrs)

3. **Email referral program to all active customers** — Personal email from founder (not mass-marketing template). Subject: "Quick favour from a happy customer?". Body: 3 sentences explaining the referral reward. Include their unique referral link. (Est. ~1 hr)

4. **Testimonial amplification** — Repurpose existing testimonials: (a) Turn written testimonial into LinkedIn quote card (Canva), (b) Clip the best 20 seconds from video testimonials for LinkedIn/Facebook ads, (c) Email case study to prospects who have been sitting in "Contacted" stage for 2+ weeks. (Est. ~3 hrs)

5. **Cold outreach batch 2** — Launch sequences to the 50 new prospects identified in Week 8. Same 3-email sequence, but updated with social proof: "20 tradies are now using CallMate AI." (Est. ~2 hrs)

6. **Automate trial-to-paid reminder calls** — Build a Supabase cron job: 3 days before trial expires → trigger a task in HubSpot for you to personally call the user. Personal calls convert far better than emails at this stage. (Est. ~2 hrs)

7. **Evaluate Bland AI as alternative** — Bland AI offers simpler pricing vs Vapi. Compare: call quality (run test calls), latency, Australian number support, webhook reliability. Document findings. If Bland AI is superior at current volume, plan migration in Month 4. (Est. ~2 hrs)

8. **Customer success check-in calls** — Book 30-min calls with your top 5 paying customers. Goal: understand what they love, what's missing, and what they tell other tradies about the product. Use Jobs-to-be-Done framework. Record with permission. (Est. ~4 hrs)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 6 hrs |
| Sales | 8 hrs |
| Marketing | 6 hrs |
| Operations | 2 hrs |

**Key Milestone:** Referral program live. First referral conversion. 5 customer success calls completed.

**Deliverable:** Referral program page live. Customer success interview notes in Notion. Batch 2 outreach sequence launched.

---

### Week 11 — Second Vertical Exploration

**Focus:** Expansion

**Specific Tasks:**

1. **Medical/dental vertical research** — Identify 20 GP clinics and dental practices in Canberra ACT. Key difference: healthcare calls require HIPAA/Australian Privacy Principles (APP) compliance for handling patient data. Research: (a) Do Supabase/Vapi have healthcare data handling? (b) Is a Business Associate Agreement (BAA) required? Source: [Privacy Act compliance for healthcare AI](https://trillet.ai/blogs/voice-ai-compliance-requirements-2026). (Est. ~3 hrs)

2. **Medical vertical call flow design** — Build a separate call template for medical: "Thank you for calling [Clinic Name]. I'm an AI receptionist. I can book appointments, provide clinic hours, or take a message for your doctor. For medical emergencies, please hang up and call 000." Critical: do not attempt to give medical advice. (Est. ~3 hrs)

3. **Adjust pricing for medical** — Medical/dental can absorb higher prices. Test a "Healthcare" plan at $499/mo: includes ACMA compliance documentation, dedicated support, data handling agreement, monthly call quality report. (Est. ~1 hr)

4. **Reach out to 5 dental practices** — Phone-first outreach: "Hi, I'm [Name] from CallMate AI — I'm calling because I noticed your practice doesn't have after-hours call handling. We've built an AI that answers patient calls 24/7. Worth a 15-minute demo?" (Est. ~3 hrs)

5. **Google Ads: add medical keywords** — Add ad group targeting: "answering service for dental clinic", "medical receptionist AI Australia", "GP clinic after hours answering". Budget: $10/day additional. (Est. ~1 hr)

6. **Feature: appointment booking integration** — Evaluate integrating with Cliniko or HotDoc (Australian clinic management systems) for automated appointment booking. This is the killer feature for medical. Scope the integration but do not build yet — validate demand first. (Est. ~2 hrs scoping)

7. **Update landing page for multi-vertical** — Add a "Who uses CallMate?" section with icons: Plumbers, Electricians, HVAC, Dental, Real Estate. This signals broader applicability without diluting the tradie focus. (Est. ~2 hrs)

8. **Metrics review: CAC by channel** — Calculate Customer Acquisition Cost by channel so far: Cold email CAC, LinkedIn CAC, Referral CAC, Google Ads CAC (early data). Reallocate time and money to the lowest-CAC channel. (Est. ~1 hr)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 5 hrs |
| Sales | 7 hrs |
| Marketing | 4 hrs |
| Operations / Research | 6 hrs |

**Key Milestone:** Medical/dental vertical validated (5 outreach calls made, 2+ interested). CAC by channel documented.

**Deliverable:** Medical vertical feasibility brief (1 page). Medical call flow template in Vapi. CAC analysis spreadsheet.

---

### Week 12 — Partnerships

**Focus:** Partnerships

**Specific Tasks:**

1. **ServiceM8 partnership outreach** — ServiceM8 is the dominant job management app for Australian tradies (used by 60,000+ businesses). Email their partnership team via [servicem8.com/partners](https://www.servicem8.com/partners). Pitch: CallMate AI integrates with ServiceM8 to automatically create a new job when a caller requests a quote. Mutual benefit: ServiceM8 users get more value, you get referrals from their partner directory. (Est. ~2 hrs)

2. **Build ServiceM8 webhook integration (MVP)** — Even if partnership not yet confirmed, build the integration: when CallMate captures a job enquiry → POST to ServiceM8 API to create a draft job with caller details. This becomes the centrepiece of the partnership pitch and a premium feature. (Est. ~6 hrs)

3. **Master Plumbers ACT + ACT Master Builders outreach** — Contact the membership/events manager of both associations. Offer: (a) Speak at a member event (15-min talk: "How AI is changing how tradies handle calls"), (b) Offer 30% discount to all association members. Trade association endorsement = instant credibility with hundreds of tradies. (Est. ~2 hrs)

4. **Canberra Innovation Network (CBRIN) application** — Apply to CBRIN's startup programs. ACT Government has invested $270,000 in CBRIN programs as of 2025. Benefits: co-working space, mentor access, potential grant eligibility, media exposure, investor introductions. Source: [ACT Small Business Strategy 2025](https://www.act.gov.au/__data/assets/pdf_file/0011/2888300/ACT-Small-Business-Strategy-2023-2026-Progress-Update-2025.pdf). (Est. ~2 hrs)

5. **Referral partnership with bookkeepers/accountants** — Canberra accountants who service tradie clients are warm referral sources. Identify 5 accounting firms that work with tradies. Offer: $50 AUD referral fee per customer they send (via HubSpot referral tracking). (Est. ~2 hrs outreach)

6. **Automate ServiceM8 job creation in dashboard** — Add a toggle in customer dashboard: "Sync new job enquiries to ServiceM8 — Connect Account". Implement OAuth flow with ServiceM8. This is now a paid upsell (available on Growth and Pro plans only). (Est. ~4 hrs if partnership progresses)

7. **PR push: second round** — Pitch to Startup Daily and SmartCompany (national Australian startup media): "Solo Canberra developer builds AI receptionist that's already answering calls for 20+ local tradies." Include MRR data. (Est. ~1.5 hrs)

8. **Infrastructure review** — Review all running costs (Supabase, Vapi, Twilio, Vercel, Resend, Stripe). Project costs at 50 customers. At 50 customers: Vapi minutes ≈ 5,000/mo → $900 USD/mo ($0.18/min); Supabase Pro = $25 USD/mo; Twilio numbers ≈ 50 × $3 = $150 USD/mo. Validate margins hold at scale. (Est. ~1 hr)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product / Engineering | 10 hrs |
| Sales / Partnerships | 8 hrs |
| Marketing / PR | 2.5 hrs |
| Operations | 2 hrs |

**Key Milestone:** ServiceM8 integration MVP shipped. Partnership conversations initiated with 2+ organisations. CBRIN application submitted.

**Deliverable:** ServiceM8 integration live (beta). Partnership outreach email templates. CBRIN application submitted.

---

### Week 13 — Month 3 Review & Phase 2 Planning

**Focus:** Strategy

**Specific Tasks:**

1. **Full 90-day retrospective** — Document against all KPIs: actual vs target. Identify: (a) biggest wins, (b) biggest misses, (c) one thing that surprised you, (d) one thing you would do earlier. File in Notion as "90-Day Retrospective". (Est. ~2 hrs)

2. **Unit economics analysis** — Calculate final: MRR, ARPU (Average Revenue Per User), CAC by channel, LTV estimate (assume 18-month average tenure = ARPU × 18), LTV:CAC ratio (target ≥ 3:1), gross margin per customer. (Est. ~2 hrs)

3. **Month 4–6 roadmap draft** — Based on what's working: If referrals are highest-converting → invest in a formal referral/affiliate program. If Google Ads ROI is positive → scale budget. If medical vertical is responding → build dedicated landing page and call flow. Write a 1-page Phase 2 plan. (Est. ~2 hrs)

4. **Hiring/outsourcing assessment** — At 20–30 customers, support and QA take 2–4 hours/week. Evaluate: (a) hire a part-time customer success person (10 hrs/week, $30/hr AUD = $1,200/mo), (b) outsource to a VA in the Philippines ($8–12/hr), (c) build better self-serve tools so customers don't need support. Make a decision. (Est. ~1.5 hrs)

5. **Investor update (if applicable)** — If you have angel investors or advisors, send a 1-page update: MRR, customers, key learnings, next 90 days plan. Builds trust and keeps warm relationships even at early stage. (Est. ~1 hr)

6. **Feature roadmap prioritisation** — With customer interview data from Week 10, run a simple impact vs effort matrix for the top 10 requested features. Top 3 become Month 4 priorities. Common tradie requests expected: (a) call recording playback in app, (b) WhatsApp integration, (c) multi-number support. (Est. ~1.5 hrs)

7. **Competitive landscape update** — Re-check: has any competitor launched in Australia targeting tradies? Check Bing, Google, LinkedIn, ProductHunt, Reddit (r/smallbusiness Australia). Update your competitive positioning if needed. (Est. ~1.5 hrs)

8. **Personal health check** — Solo founder burnout is the #1 startup killer. Assess: average weekly working hours over 90 days (target: sustainable ≤50 hrs/week), activities you dropped that you need to restore (exercise, sleep, social), one thing to change in Month 4 to reduce unsustainable work patterns. (Est. ~0.5 hrs)

**Time Allocation:**
| Category | Hours |
|----------|-------|
| Product | 1.5 hrs |
| Sales | 1 hr |
| Marketing | 0 hrs |
| Strategy / Operations | 12 hrs |

**Key Milestone:** 90-day retrospective complete. Month 4–6 roadmap written. Unit economics fully understood.

**Deliverable:** 90-Day Retrospective (Notion). Unit Economics one-pager. Phase 2 roadmap (1-page). Feature priority matrix.

---

## KPIs DASHBOARD

Track every Friday at 5 PM. Update in Google Sheets.

| KPI | Week 1–4 Target | Week 5–8 Target | Week 9–13 Target | How to Measure |
|-----|----------------|----------------|-----------------|----------------|
| **MRR (AUD)** | $79 (1 customer) | $2,000 (15+ customers) | $4,000+ (25+ customers) | Stripe Dashboard |
| **Total Paying Customers** | 1–3 | 15–20 | 25–35 | Stripe → Supabase |
| **Trial Signups (cumulative)** | 5–10 | 30–50 | 70–100 | Supabase `businesses` table |
| **Trial → Paid Conversion** | n/a (too early) | ≥20% | ≥25% | Stripe / Supabase |
| **Churn Rate (monthly)** | n/a | <5% | <3% | Cancelled subscriptions / total |
| **NPS** | n/a | ≥40 | ≥50 | Resend survey → manual |
| **CAC (all-channel blended, AUD)** | n/a | <$150 | <$100 | Marketing spend / new customers |
| **Website Visitors (weekly)** | 100–200 | 300–500 | 600–1,000 | GA4 |
| **Outreach Sent** | 10 | 100 | 150+ | Instantly / Lemlist |
| **Outreach Reply Rate** | n/a | ≥8% | ≥10% | Instantly / Lemlist |
| **Demo Calls Completed** | 2–5 | 15–25 | 30–45 | HubSpot |
| **Calls Handled by AI (total)** | 50 | 500 | 2,000+ | Supabase `call_logs` |
| **Average Calls/Customer/Month** | n/a | 80–150 | 80–150 | Supabase |
| **Support Tickets/Week** | n/a | <5 | <3 | Email/HubSpot |
| **Gross Margin (%)** | n/a | ≥70% | ≥75% | Revenue minus Vapi+Twilio costs |

### MRR Projection (Conservative)

| Week | Customers | Avg Plan | MRR |
|------|-----------|----------|-----|
| 4 | 2 | $129 | $258 |
| 6 | 8 | $129 | $1,032 |
| 8 | 20 | $129 | $2,580 |
| 10 | 25 | $140 | $3,500 |
| 13 | 30 | $150 | $4,500 |

*Average plan assumes mix of Starter ($79) and Growth ($179) with majority on Starter/Growth.*

---

## RISK REGISTER

| # | Risk | Probability | Impact | Mitigation | Owner | Review |
|---|------|-------------|--------|-----------|-------|--------|
| 1 | **AI call quality too poor for tradies** — Vapi latency or misunderstanding strong accents (AU regional accents) causes customer complaints | Medium | High | (a) Pre-launch: test with 10 AU-accented test calls. (b) Use Deepgram Nova-2 transcription (best AU accent support). (c) Add "Press 1 to repeat" fallback. (d) Easy-cancel policy if call quality is unacceptable. | Founder | Weekly (Weeks 1–4), then Monthly |
| 2 | **ACMA compliance breach** — Outbound SMS notifications to customers land on DNCR numbers or breach Spam Act | Low | High | (a) CallMate receives inbound calls only — outbound risk is SMS alerts to business owners only (not consumers). (b) All SMS sent only to the number provided at signup (opted-in). (c) Include "Reply STOP to unsubscribe" on all SMS. (d) Document compliance position before launch. Source: [ACMA](https://www.acma.gov.au/) | Founder | Monthly |
| 3 | **Vapi/Bland AI outage** — Third-party AI voice platform goes down, leaving customers' calls unanswered | Low-Medium | High | (a) Monitor Vapi status page (set up UptimeRobot alert). (b) Maintain a fallback: if Vapi webhook fails to respond within 3 seconds, route call to owner's mobile via Twilio. (c) Maintain a Bland AI account as hot standby. (d) Customer SLA: 99.5% uptime (no penalty until Month 4+). | Founder | Weekly |
| 4 | **Solo founder burnout** — Unsustainable work pace across product, sales, and marketing simultaneously | High | High | (a) Enforce 50-hr/week cap using Toggl time tracking. (b) Identify one task per week to delegate or automate. (c) One day per weekend completely off (no Slack, no email). (d) Monthly 1:1 with a mentor/advisor (CBRIN or CBASS). | Founder | Weekly |
| 5 | **Low trial-to-paid conversion (<10%)** — Customers try but don't pay, indicating poor value delivery | Medium | High | (a) Weekly analysis of trial behaviour (call volume, feature usage). (b) Personal phone call to every trial user before expiry. (c) If systemic: reduce friction (simpler onboarding), test lower entry price ($49/mo Solo plan). (d) Exit interview every churned trial. | Founder | Weekly (Weeks 5–8) |
| 6 | **Twilio AU number issues** — Poor call audio quality on Australian PSTN, or regulatory issues with Twilio in AU | Low | Medium | (a) Test call quality week 1 across Telstra, Optus, Vodafone networks before customer launch. (b) Alternative: Vonage (Nexmo) AU numbers as backup. (c) BYOC (Bring Your Own Carrier) option via a local AU SIP provider (e.g., Symbio Networks) if Twilio quality is insufficient. | Founder | Monthly |
| 7 | **A larger competitor enters** — A US-based AI voice SaaS (e.g., Dialpad, RingCentral) launches an AU-targeted tradie product | Low | Medium | (a) Speed advantage: already live and building customer relationships. (b) Local advantage: Canberra-based, speaks tradie language, personal support. (c) Integration advantage: ServiceM8 deep integration they won't prioritise. (d) Monitor monthly via Google Alerts. | Founder | Monthly |
| 8 | **Payment processing failure** — Stripe payment fails for multiple customers simultaneously (bank fraud flags, card expiry) | Low | Low-Medium | (a) Enable Stripe Smart Retries (automatic). (b) Set up Stripe webhook for `payment_failed` → send personal email within 1 hour. (c) Grace period: 7-day payment failure before service suspension. (d) Enable BECS Direct Debit (AU bank transfer) as alternative for high-value customers. | Founder | Monthly |

---

## WEEKLY TIME BLOCK TEMPLATE

*For a solo founder in Canberra. Adjust seasonally (school holidays = more customer enquiries).*

### Monday
| Time | Block | Activity |
|------|-------|----------|
| 7:00–7:30 AM | Admin | Review weekend call logs, check Stripe/Supabase |
| 7:30–9:00 AM | Deep Work | Product/engineering (most cognitively demanding task of the week) |
| 9:00 AM–12:00 PM | Deep Work | Product sprint: build, test, deploy |
| 12:00–1:00 PM | Break | Lunch, walk, no screens |
| 1:00–3:00 PM | Sales | Follow up on weekend email opens, book demo calls, LinkedIn outreach |
| 3:00–5:00 PM | Sales | Demo calls (schedule them Mon/Tue/Wed afternoon only — preserve mornings) |
| 5:00–6:00 PM | Support | Answer support emails, check HubSpot for at-risk trials |
| Evening | OFF | Hard stop. Protect this. |

### Tuesday
| Time | Block | Activity |
|------|-------|----------|
| 7:00–9:00 AM | Deep Work | Product: continue sprint from Monday |
| 9:00–12:00 PM | Deep Work | Product sprint |
| 12:00–1:00 PM | Break | |
| 1:00–3:00 PM | Sales | Demo calls + pipeline management in HubSpot |
| 3:00–5:00 PM | Marketing | Write 1 LinkedIn post (draft + schedule for Wed/Thu publish) |
| 5:00–6:00 PM | Support | Respond to all customer emails (target: same-day response Mon–Fri) |
| Evening | Content | Optional: write 1 blog post draft (low-energy task, no deadline pressure) |

### Wednesday
| Time | Block | Activity |
|------|-------|----------|
| 7:00–9:00 AM | Strategy | Weekly KPI review (15 min), adjust priorities for rest of week |
| 9:00–12:00 PM | Deep Work | Product: QA, bug fixes, feature dev |
| 12:00–1:00 PM | Break | |
| 1:00–3:00 PM | Outreach | Cold email + LinkedIn outreach (new prospects) |
| 3:00–5:00 PM | Sales | Customer success calls (check-ins with paying customers) |
| 5:00–6:00 PM | Marketing | Engage in Facebook/LinkedIn groups (reply to comments, add value) |
| Evening | Learning | Podcast/reading on SaaS growth, voice AI, or tradie market (1 hr max) |

### Thursday
| Time | Block | Activity |
|------|-------|----------|
| 7:00–9:00 AM | Deep Work | Product: new feature or infrastructure improvement |
| 9:00–12:00 PM | Deep Work | Product sprint |
| 12:00–1:00 PM | Break | |
| 1:00–3:00 PM | Sales | Follow-up calls on open demos, proposal emails |
| 3:00–5:00 PM | Marketing | Publish LinkedIn post, respond to all social comments |
| 5:00–6:00 PM | Ops | Invoicing, Stripe reconciliation, Xero bookkeeping (~20 min/week) |
| Evening | Content | Record Loom demo update or short-form video for social (optional) |

### Friday
| Time | Block | Activity |
|------|-------|----------|
| 7:00–8:00 AM | Admin | Update KPI tracking spreadsheet (Friday ritual — never skip) |
| 8:00–11:00 AM | Deep Work | Finish any open product tasks for the week |
| 11:00 AM–1:00 PM | Planning | Write next week's 3 most important outcomes (MIT framework). Update HubSpot pipeline. |
| 1:00–3:00 PM | Sales | Last outreach push before weekend. Follow up on any outstanding demos. |
| 3:00 PM | STOP | Hard stop. Weekend begins. |

### Saturday
| Time | Block | Activity |
|------|-------|----------|
| 9:00–11:00 AM | Strategy | Reading, industry research, or market exploration (medical vertical research, partnership ideas) — no execution, ideas only |
| Rest of day | OFF | Completely off. Recharge. |

### Sunday
| Time | Block | Activity |
|------|-------|----------|
| 7:00–8:00 AM | Planning | Write weekly plan for Monday. Review outstanding HubSpot tasks. Set MIT for the week. |
| Rest of day | OFF | |

**Time Budget Per Week (Target):**
| Category | Hours/Week |
|----------|-----------|
| Product / Engineering | 20 hrs |
| Sales | 10 hrs |
| Marketing / Content | 6 hrs |
| Customer Success / Support | 4 hrs |
| Operations / Admin | 3 hrs |
| Strategy / Learning | 3 hrs |
| **Total** | **46 hrs** |

---

## TOOLS & INFRASTRUCTURE CHECKLIST

### Product & Engineering

| Tool | Purpose | Cost | Action |
|------|---------|------|--------|
| **Vapi** (vapi.ai) | AI voice engine, inbound call handling | ~$0.18/min (Ad-Hoc, all-in) | Sign up, configure AU phone number, test webhook |
| **Twilio AU** | Phone number provisioning, SIP trunking | $3/mo local number + $0.01/min inbound | Purchase ACT local number (+612 prefix) |
| **Supabase** | Database, Auth, Storage, Edge Functions | $25/mo (Pro plan) | Create project in `ap-southeast-2` (Sydney) region |
| **Next.js + Vercel** | Frontend framework + hosting | $20 USD/mo (Pro) | Deploy from GitHub, connect custom domain |
| **callmate.com.au** | Domain | ~$15 AUD/yr | Register via VentraIP or Crazy Domains |
| **Resend** | Transactional email (daily summaries, alerts) | Free to 3,000 emails/mo | Set up, verify sending domain |
| **GitHub** | Version control | Free | Private repo, branch protection on `main` |
| **Deepgram** | Transcription (STT) — if not using Vapi bundled | ~$0.01/min | Evaluate vs Vapi default |

### Sales & CRM

| Tool | Purpose | Cost | Action |
|------|---------|------|--------|
| **HubSpot Free CRM** | Contact management, pipeline tracking, email tracking | Free | Set up pipeline stages, import 50 prospects |
| **Instantly.ai** | Cold email sequencing with deliverability tools | ~$39 USD/mo (Hypergrowth) | Connect custom domain email, warm up sending address for 2 weeks before use |
| **Calendly** | Demo call scheduling | Free (1 event type) | Set up 30-min "CallMate Demo" link, embed in email signature |
| **LinkedIn Sales Nav** | Prospect research (optional — defer until Month 2) | $100+ USD/mo | Defer — free LinkedIn sufficient for now |
| **Loom** | Async demo videos, outreach personalisation | Free (25 videos) | Record product demo Week 1 |

### Marketing

| Tool | Purpose | Cost | Action |
|------|---------|------|--------|
| **Google Search Console** | SEO monitoring, keyword tracking | Free | Verify domain, submit sitemap.xml |
| **Google Analytics 4** | Website traffic, conversion tracking | Free | Install via Next.js, configure events |
| **Google Ads** | Paid search (Week 9+) | $900/mo budget | Create account, link to GA4 |
| **Buffer** | Social media scheduling | Free (3 channels) | Connect LinkedIn + Facebook Page |
| **Canva** | Graphics, social posts, brand assets | Free (or $20/mo Pro) | Create brand kit: logo, colours, fonts |
| **Termly.io** | Privacy policy + Terms of Service generator | Free tier available | Generate AU-specific privacy policy |

### Operations & Finance

| Tool | Purpose | Cost | Action |
|------|---------|------|--------|
| **Stripe** | Subscription billing, payments | 1.75% + $0.30/transaction (AU cards) | Create account, set up 3 products, enable GST |
| **Xero Ignite** | Accounting, GST, invoicing | ~$35 AUD/mo (regular price) | Sign up, connect Stripe via integration |
| **ABN** | Australian Business Number | Free | Register at business.gov.au (same-day) |
| **Toggl Track** | Time tracking (prevent burnout) | Free | Track hours by category: Product, Sales, Marketing |
| **Notion** | Documentation, beta feedback log, roadmaps | Free | Workspace for all internal docs |
| **1Password** | Password management | ~$4 USD/mo | Store all API keys, credentials |
| **UptimeRobot** | Infrastructure monitoring | Free (50 monitors) | Monitor Vapi webhook, Vercel deployment, Supabase |

### Legal & Compliance

| Requirement | What to Do | Priority |
|-------------|-----------|----------|
| **Privacy Policy** | Generate via Termly.io. Must reference: Privacy Act 1988 (Cth), data stored in AWS ap-southeast-2, right to access/delete data. Publish at /privacy | Before launch |
| **Terms of Service** | Cover: subscription terms, refund policy (14-day free trial, no refunds after), acceptable use (no illegal calls), service availability | Before launch |
| **ACMA Compliance (Spam Act)** | All outbound SMS sent only to opted-in business owners. Include STOP opt-out. No marketing SMS to consumers. Source: [ACMA Spam Act](https://www.acma.gov.au/) | Week 2 |
| **Do Not Call Register** | CallMate answers inbound calls — lower DNC risk. However, if any outbound calling campaign is planned: screen numbers against DNCR first. Calling hours: 9 AM–8 PM weekdays, 9 AM–5 PM Saturdays | Ongoing |
| **AI Disclosure** | If a caller directly asks "Am I speaking to a real person?" the AI must disclose it is an AI. ACMA is increasing scrutiny on AI voice disclosure. Build this into call flow Week 1. Source: [ACMA AI disclosure 2026](https://www.acma.gov.au/articles/2026-02/ai-disclosure-required-under-new-commercial-radio-rules) | Week 1 — Critical |
| **Call Recording Consent** | Under AU law (varies by state), at least one party must consent to recording. Best practice: include "This call may be recorded for quality and training purposes" in the AI greeting. | Week 1 |
| **GST Registration** | Register for GST once turnover exceeds $75,000 AUD/yr OR voluntarily register from launch (cleaner invoicing for B2B). File BAS quarterly via Xero. | Week 2 |
| **Contractor agreements** | If engaging any freelancers for design/content: simple services agreement with IP assignment clause. Use LawPath.com.au (free templates). | As needed |

---

## BUDGET BREAKDOWN (MONTHS 1–3)

All costs in AUD unless noted. USD converted at 0.63 (as of March 2026).

### Monthly Infrastructure & Tools

| Category | Item | Monthly Cost (AUD) | Notes |
|----------|------|-------------------|-------|
| **Product** | Vapi AI (Ad-Hoc) | $0 base + usage | At 20 customers × 100 min = 2,000 min × $0.29 AUD ≈ **$580** | 
| **Product** | Twilio AU numbers | ~$80 | $3/number × 20 customers + 1 shared number |
| **Product** | Twilio call costs (inbound) | ~$30 | $0.016 AUD/min × 2,000 min (inbound) |
| **Product** | Supabase Pro | $40 | $25 USD/mo |
| **Product** | Vercel Pro | $32 | $20 USD/mo |
| **Product** | Resend | $0 | Free tier (3,000 emails/mo) |
| **Sales** | Instantly.ai (cold email) | $62 | $39 USD/mo |
| **Sales** | Calendly | $0 | Free |
| **Sales** | HubSpot CRM | $0 | Free |
| **Marketing** | Canva (optional Pro) | $22 | $13.99 USD/mo |
| **Marketing** | Buffer | $0 | Free |
| **Marketing** | Google Ads (Week 9+) | $1,400 | ~$45/day AUD (Month 3 only) |
| **Ops** | Xero Ignite | $35 | Post-discounted price |
| **Ops** | Termly.io | $0–$25 | Free tier or basic paid |
| **Ops** | 1Password | $6 | $4 USD/mo |
| **Ops** | Domain (.com.au) | $1 | Amortised: $15/yr ÷ 12 |
| **Ops** | Toggl Track | $0 | Free |

### Monthly Cost Summary by Phase

| Cost Category | Month 1 (AUD) | Month 2 (AUD) | Month 3 (AUD) |
|--------------|---------------|---------------|---------------|
| Infrastructure (Vapi + Twilio + Supabase + Vercel) | ~$200 (low volume) | ~$450 | ~$750 |
| Sales tools (Instantly) | $62 | $62 | $62 |
| Marketing tools + Canva | $22 | $22 | $22 |
| Google Ads | $0 | $0 | $1,400 |
| Operations (Xero, 1Password, domain) | $42 | $42 | $42 |
| Legal (Termly, LawPath) | $25 | $0 | $0 |
| **Total Monthly Burn** | **~$351** | **~$576** | **~$2,276** |

*Month 3 burn spike is almost entirely Google Ads. If ads are not yet profitable, delay or reduce budget.*

### Variable Cost Per Customer (at scale)

| Cost Item | Per Customer/Month | Assumption |
|-----------|-------------------|-----------|
| Vapi (2,000 min ÷ 20 customers = 100 min) | $29 AUD | $0.18 USD/min × 0.63 × 100 min |
| Twilio number | $5 AUD | $3 USD/mo |
| Twilio inbound call cost | $1.60 AUD | 100 min × $0.016 AUD/min |
| Supabase (per customer share) | $2 AUD | $40 ÷ 20 |
| Resend (per customer email) | $0.50 AUD | Estimate |
| **Total COGS per customer** | **~$38 AUD/mo** | |

### Gross Margin by Plan

| Plan | Revenue | COGS | Gross Profit | Margin |
|------|---------|------|-------------|--------|
| Starter ($79/mo) | $79 | $38 | $41 | **52%** |
| Growth ($179/mo) | $179 | $38 | $141 | **79%** |
| Pro ($349/mo) | $349 | $38 | $311 | **89%** |
| Blended (mix 60/30/10) | $130 | $38 | $92 | **71%** |

*Starter margin is acceptable for early traction. Upselling customers to Growth is the #1 profitability lever.*

### Break-Even Analysis

| Metric | Value |
|--------|-------|
| Monthly fixed costs (excl. Google Ads) | ~$350 AUD |
| Monthly fixed costs (incl. Google Ads, Month 3) | ~$1,800 AUD |
| Break-even at Starter ($79): fixed costs only | **5 customers** |
| Break-even at Starter ($79): with Google Ads | **23 customers** |
| Break-even at blended ARPU ($130): with Google Ads | **14 customers** |
| **Target: 20 customers by Week 8 → positive cash flow** | ✓ |

### Founder Runway Note

As a solo technical founder with existing income or savings: this business reaches break-even on infrastructure costs at **5 paying customers** (without Google Ads). At 20 customers (~$2,600 AUD MRR), the business covers all tool costs and contributes ~$1,300 AUD/month toward founder salary or reinvestment — before paying yourself anything meaningful, but validation is complete.

---

## APPENDIX: QUICK-REFERENCE EXECUTION CARDS

### The Weekly Rhythm (Every Week)
1. **Monday 7 AM** — Check Stripe MRR, Supabase call logs, HubSpot pipeline
2. **Tuesday/Wednesday** — Deep product work (mornings only)
3. **Wednesday/Thursday** — Sales calls and outreach (afternoons)
4. **Thursday PM** — Publish 1 piece of content
5. **Friday 7 AM** — Update KPI spreadsheet (non-negotiable)
6. **Friday 3 PM** — Hard stop, weekend begins

### The 3 Most Important Actions Each Day
Apply the MIT (Most Important Task) framework. Before opening email or Slack:
1. Write 3 MITs on paper
2. Complete at least MIT #1 before any reactive work
3. Review at end of day: did you do the things that move the needle, or just stay busy?

### The Sales Conversation Flow (5-Minute Version)
1. **Open** — "How many calls do you miss in a typical week while on a job?"
2. **Quantify** — "If your average job is $X, and you miss Y calls/week, that's $Z/year walking out the door."
3. **Demo** — Call your own CallMate number live in the conversation. Let them hear it.
4. **Close** — "You can start a free 14-day trial right now. Takes 5 minutes to set up. Want me to walk you through it?"
5. **Follow-up** — If yes: send Calendly link for onboarding call. If no: ask what would need to be true for them to try it.

---

*Document version: 1.0 | Created: 22 March 2026 | Owner: CallMate AI Founder*
*Sources: [ACMA Telemarketing Compliance](https://www.acma.gov.au/), [Vapi Pricing — Telnyx](https://telnyx.com/resources/vapi-pricing), [Twilio AU Pricing](https://www.twilio.com/en-us/voice/pricing/au), [Supabase Pricing](https://supabase.com/pricing), [Vercel Pro](https://vercel.com/pricing), [Stripe AU](https://stripe.com/au/resources/more/processing-fees), [Google Ads AU Cost](https://netstripes.com/blog/how-much-do-google-ads-cost-in-australia/), [ACT Small Business 2025](https://www.act.gov.au/__data/assets/pdf_file/0011/2888300/ACT-Small-Business-Strategy-2023-2026-Progress-Update-2025.pdf), [ACMA AI Disclosure 2026](https://www.acma.gov.au/articles/2026-02/ai-disclosure-required-under-new-commercial-radio-rules), [Voice AI Compliance 2026](https://trillet.ai/blogs/voice-ai-compliance-requirements-2026), [ServiceM8 Partners](https://www.servicem8.com/partners)*
