# CallMate AI — Call Forwarding Setup Guide
*The 5-minute setup script to walk tradies through it live*
*Covers: Telstra, Optus, Vodafone + troubleshooting*

---

## How This Works

When a customer signs up for CallMate AI, they forward their existing business mobile to their assigned Twilio/Vapi number. This means:

1. Customer's phone rings first (for X seconds — configurable)
2. If they don't answer → call forwards to CallMate AI
3. AI answers, collects lead details, sends SMS summary to customer
4. Customer calls the lead back when free

**The customer keeps their existing number.** Callers never see or dial the Twilio number.

---

## Setup Options

There are 3 types of call forwarding. **We recommend Option B** for most tradies:

| Option | What It Does | Best For |
|--------|-------------|----------|
| **A. Forward All Calls** | Every call goes straight to AI | After-hours only mode (activate at knock-off, deactivate in morning) |
| **B. Forward When Unanswered** | AI picks up only if they don't answer within 15-25 seconds | Default — AI catches missed calls only |
| **C. Forward When Busy** | AI picks up when they're already on another call | High-volume businesses |

**Recommended setup: B + C together** — the AI catches both unanswered and busy calls.

---

## Telstra Mobile

### Option A — Forward All Calls
```
Activate:   **21*[TWILIO NUMBER]#    then press CALL
Deactivate: ##21#                     then press CALL
Check:      *#21#                     then press CALL
```

### Option B — Forward When Unanswered (after ~15 seconds)
```
Activate:   **61*[TWILIO NUMBER]#    then press CALL
Deactivate: ##61#                     then press CALL
Check:      *#61#                     then press CALL
```

### Option C — Forward When Busy
```
Activate:   **67*[TWILIO NUMBER]#    then press CALL
Deactivate: ##67#                     then press CALL
Check:      *#67#                     then press CALL
```

### Set Custom Ring Time (Optional — Telstra only)
By default, forward-when-unanswered activates after ~15 seconds (~4 rings). To change:
```
**61*[TWILIO NUMBER]*11*[SECONDS]#    then press CALL
```
- Replace `[SECONDS]` with: 5, 10, 15, 20, 25, or 30
- Recommended: **20 seconds** (gives them 5 rings to answer)

### Activate Both B + C Together
```
**61*[TWILIO NUMBER]#    then press CALL
**67*[TWILIO NUMBER]#    then press CALL
```

### Deactivate Everything
```
##002#    then press CALL
```
This cancels ALL forwarding in one go.

---

## Optus Mobile

### Option A — Forward All Calls
```
Activate:   **21*[TWILIO NUMBER]#    then press CALL
Deactivate: ##21#                     then press CALL
Check:      *#21#                     then press CALL
```

### Option B — Forward When Unanswered
```
Activate:   **61*[TWILIO NUMBER]#    then press CALL
Deactivate: ##61#                     then press CALL
Check:      *#61#                     then press CALL
```

### Option C — Forward When Busy
```
Activate:   **67*[TWILIO NUMBER]#    then press CALL
Deactivate: ##67#                     then press CALL
Check:      *#67#                     then press CALL
```

### Set Custom Ring Time (Optus)
```
**61*[TWILIO NUMBER]*11*[SECONDS]#    then press CALL
```
- Supported values: 5, 10, 15, 20, 25, 30 seconds
- Recommended: **20 seconds**

### Deactivate Everything
```
##002#    then press CALL
```

---

## Vodafone Mobile

### Option A — Forward All Calls
```
Activate:   **21*[TWILIO NUMBER]#    then press CALL
Deactivate: ##21#                     then press CALL
Check:      *#21#                     then press CALL
```

### Option B — Forward When Unanswered
```
Activate:   **61*[TWILIO NUMBER]#    then press CALL
Deactivate: ##61#                     then press CALL
Check:      *#61#                     then press CALL
```

### Option C — Forward When Busy
```
Activate:   **67*[TWILIO NUMBER]#    then press CALL
Deactivate: ##67#                     then press CALL
Check:      *#67#                     then press CALL
```

### Set Custom Ring Time (Vodafone)
```
**61*[TWILIO NUMBER]*11*[SECONDS]#    then press CALL
```
- Supported: 5, 10, 15, 20, 25, 30 seconds

### Deactivate Everything
```
##002#    then press CALL
```

---

## TPG / iiNet / Amaysim / Boost / Aldi Mobile

These MVNOs (Mobile Virtual Network Operators) use the same GSM codes as their host network:

| MVNO | Host Network | Use Codes For |
|------|-------------|---------------|
| Boost Mobile | Telstra | Telstra |
| Aldi Mobile | Telstra | Telstra |
| Belong | Telstra | Telstra |
| Amaysim | Optus | Optus |
| Moose Mobile | Optus | Optus |
| Dodo Mobile | Optus | Optus |
| TPG Mobile | Vodafone/TPG | Vodafone |
| iiNet Mobile | Vodafone/TPG | Vodafone |
| Felix Mobile | Vodafone/TPG | Vodafone |

---

## Telstra Landlines (Business Lines)

Telstra landlines use a different system. The customer needs to either:

**Option 1 — Via My Telstra App:**
1. Open My Telstra app
2. Go to Services → select the landline number
3. Tap "Call forwarding"
4. Enter the Twilio number
5. Choose: All calls / When unanswered / When busy

**Option 2 — Contact Telstra Business:**
- Call 13 2000 (Telstra Business)
- Request "conditional call forwarding" to `[TWILIO NUMBER]`
- They'll set it up remotely

**Option 3 — GSM Codes (if supported on their plan):**
Same codes as Telstra Mobile above. Works on most ISDN and SIP lines.

---

## iPhone-Specific Instructions

Some tradies may prefer setting it up through their iPhone settings instead of dialling codes:

1. Open **Settings** → **Phone** → **Call Forwarding**
2. Toggle **Call Forwarding** ON
3. Enter the Twilio number (with country code: e.g., `+61 2 XXXX XXXX`)
4. Tap Back — "Call Forwarding" should show the number

> **Note:** iPhone settings only support "Forward All Calls" (Option A). For conditional forwarding (unanswered/busy), you MUST use the GSM dial codes.

---

## Android-Specific Instructions

1. Open **Phone** app → tap **⋮** (menu) → **Settings**
2. Tap **Supplementary services** (or **Call forwarding** — varies by manufacturer)
3. Tap **Voice**
4. Choose forwarding type:
   - "Always forward" = Option A
   - "Forward when unanswered" = Option B
   - "Forward when busy" = Option C
5. Enter the Twilio number and tap **Enable**

> **Note:** Menu location varies by phone brand (Samsung, Google Pixel, Oppo, etc.). If they can't find it, use the GSM dial codes instead.

---

## 5-Minute Live Setup Call Script

Use this script when walking a new customer through call forwarding over the phone:

> **You:** "Alright [First Name], this is the last step — we're going to forward your missed calls to your new AI receptionist. Takes about 2 minutes. What phone carrier are you on — Telstra, Optus, or Vodafone?"

*[They answer]*

> **You:** "Perfect. So what you need to do is open your phone's dial pad — like you're making a regular call. Then type in this code exactly..."

*[Read out the relevant code for Option B]*

> **You:** "Now replace [TWILIO NUMBER] with this number: [read out their assigned Twilio number digit by digit]. Got it? Now press the green call button."

*[They dial it]*

> **You:** "You should hear a quick beep or see a confirmation message on screen. Did that work?"

**If YES:**
> "Brilliant — you're live. From now on, any call you miss will be picked up by your AI receptionist. Let's test it — I'm going to call your number right now. Don't answer it, and you'll hear the AI pick up."

*[Call their number, let it ring through to AI, let them hear it]*

> "How good is that? And check your texts — you should have the lead summary in about 30 seconds."

**If they got an error:**
> "No worries — that happens sometimes. Let me double-check the number..."

*[See troubleshooting below]*

---

## Troubleshooting

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| "Connection problem" or error tone after dialling code | Carrier doesn't support that GSM code on their plan | Try via phone Settings instead (iPhone/Android instructions above). If that fails, they need to call their carrier. |
| Calls go straight to voicemail instead of AI | Voicemail is intercepting before the forward kicks in | Disable voicemail first: dial `##002#` to cancel all diversions, then re-activate forwarding to Twilio. On Telstra: `1101` to manage voicemail settings. |
| AI answers immediately (no ring time) | They activated Option A (forward all) instead of Option B | Deactivate: `##21#`, then activate Option B: `**61*[NUMBER]#` |
| Forwarding works but SMS summary doesn't arrive | n8n workflow or webhook issue, not a forwarding problem | Check n8n execution log + Vapi dashboard for errors |
| "Call forwarding not supported" | Some cheap prepaid plans block forwarding | Customer needs to call carrier and request "call divert" be enabled on their account. May require plan upgrade. |
| Caller hears ringing for too long before AI answers | Ring timeout too long | Reduce ring time: `**61*[NUMBER]*11*15#` (15 seconds = ~3-4 rings) |
| Forwarding deactivates randomly | Carrier resets settings after SIM swap, plan change, or network reset | Re-activate using the dial code. If persistent, set up via carrier's app/website for a more permanent setting. |

---

## Quick Reference Card

Print this or screenshot it for the customer:

```
╔══════════════════════════════════════════════╗
║        CallMate AI — Call Forwarding         ║
║                                              ║
║  YOUR AI NUMBER: +61 ___ ___ ___             ║
║                                              ║
║  ACTIVATE (missed calls → AI):               ║
║  Dial: **61*+61XXXXXXXXX#  then press CALL   ║
║                                              ║
║  DEACTIVATE (back to normal):                ║
║  Dial: ##61#  then press CALL                ║
║                                              ║
║  DEACTIVATE ALL FORWARDING:                  ║
║  Dial: ##002#  then press CALL               ║
║                                              ║
║  NEED HELP? Text [Your Name]: 04XX XXX XXX   ║
╚══════════════════════════════════════════════╝
```

---

*This file is referenced by: MASTER-EXECUTION-PLAN.md (Steps 8-11), cold-call-scripts.md (demo script), manual_runback_v2.md*
