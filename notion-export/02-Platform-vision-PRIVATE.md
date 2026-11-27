# 🔒 Platform vision (private)

*Copied from Notion on 27 Nov 2026 (last edited 26 Nov 2026).*

> 🔒 Confidential. Keep off GitHub and any public page. Idea and plan only: nothing here is being built yet.

## The pitch

**Buyee Sourcer closes the import knowledge gap.** From finding the item in Japan to the parcel at your door in Thailand: checked, repaired if needed, **declared correctly**, and tracked step by step. The gap (language, marketplaces, consolidation, repair, shipping, customs) exists in every country, so the model scales across ASEAN and beyond.

## Two ways to buy

| | Self-service | **Buyee Sourcer Advanced** |
|---|---|---|
| Who it's for | People happy to handle Buyee themselves | Serious buyers and small businesses |
| What they get | Buyee Search Builder + Buyee's own international shipping | Japan hub, inspection, photos, repair, consolidation, export, Thai customs, Thai courier |
| How they pay | Nothing to us | **Zero subscription: real costs + one clear service fee per order** |
| Risk | Theirs, with Buyee | Shared and disclosed up front; customer accepts a risk notice per order |

## Pricing: "Zero subscription. Real cost only."

| Model | How it works | Good | Bad |
|---|---|---|---|
| Flat fee per order | e.g. ฿X per order | Simplest to explain | Too expensive for small orders, too cheap for big ones |
| Flat % of order | e.g. 10% of item total | Scales with value | A ฿500 order earns ฿50 but costs the same human time as a ฿20,000 one |
| **Sliding % + minimum fee** (recommended) | Higher % on small orders, lower % on big ones, never below a minimum | Fair to both; covers the fixed work per order | Needs a small table to explain |
| Per-task fees | Charge per check, photo set, repair coordination | Pays for actual work | Customers dislike surprise line items |

Recommended structure:
1. **Real costs passed through at cost, with receipts:** item price, Buyee fees, Japan shipping, repair parts and labour, export shipping, Thai duty + VAT, Thai courier.
2. **One service fee per order:** sliding % of item total with a minimum (Up to ฿A → minimum ฿M; ฿A–฿B → p1 %; ฿B–฿C → p2 %; above ฿C → p3 % or quote).
3. **Repair coordination** quoted per job before any work.
4. **Launch offer:** "zero fixed cost" for the first orders, as long as the minimum covers the human time.

How to set the numbers: time 5–10 of your own orders end to end; minimum fee ≥ the cost of that time for one small order.

## After inspection: the customer chooses (no surprise fees)

```mermaid
flowchart TD
  IN["Item inspected + photographed"] --> RV["Customer reviews photos and notes"]
  RV --> CH{"What next? (prices shown)"}
  CH -->|"Ship now"| SP["Split shipment: ship ready items now"]
  CH -->|"Repair / extra check"| RQ["Repair page: item pre-selected, customer describes the fix"]
  CH -->|"Hold"| HD["Keep at hub for next consolidation"]
  RQ --> TR["Request translated to Japanese (DeepL)"]
  TR --> CEO["CEO forwards to repairer (LINE / call)"]
  CEO --> QT["Repair quote back to customer"]
  QT --> OK{"Approve?"}
  OK -->|"Yes"| JOB["Repair job: before/after photos, time stamps"]
  OK -->|"No"| SP
  JOB --> RATE["Customer rates the repairer"]
  JOB --> SP
```

## Repairer network: the big opportunity

Anyone can forward parcels. A **network of trusted repairers in Japan, with a public track record for Thai buyers**, is hard to copy and grows more valuable with every rated job.

- Start with one repairer (introduced by the CEO's sister); add more as volume grows.
- Each repairer has a profile: specialities, past jobs with before/after photos, rating, turnaround.
- Customers can pick the same repairer again.

Design rules: verified reviews only (job done through us, with photos) · no single point of failure (backup repairer) · keep jobs on the platform (written agreement, steady volume, fast payment) · promise a response time you can always keep (e.g. quote within 24 h) · repairer consent in writing to show name/photo/history · decide disputes and warranty.

### Specialists by category, two per category

| Category | Main | Backup | Can also do |
|---|---|---|---|
| Game consoles & handhelds (PSP, 3DS, Xbox…) | to find | to find | Spare parts; cosmetic restoration (new shell, screen) |
| Fishing reels | to find | to find | Professional overhaul, bearing and drag service |
| Vintage quartz watches | to find | to find | Movement service, battery, case and glass |

### The repair ladder: small first step, bigger steps only if the customer wants

Every step is a paid transaction, and **we take a percentage of each one**.

```mermaid
flowchart TD
  S0["Inspection photos at hub"] --> S1{"Step 1: Specialist check? ฿50–100 per item"}
  S1 -->|"No"| SHIP["Ship as is"]
  S1 -->|"Yes"| B["Items merged into one express parcel per specialist (batch day)"]
  B --> D["Specialist writes back: fixable? cost? parts?"]
  D --> S2{"Step 2: Approve repair? (quote shown)"}
  S2 -->|"No"| RET["Returned to hub → ship as is"]
  S2 -->|"Yes"| S3{"Step 3: Cosmetic restoration / spare parts? (optional, priced)"}
  S3 --> FIX["Repair done: before/after photos"]
  FIX --> RATE["Customer rates the specialist"]
  RATE --> SHIP
```

| Step | Customer pays | We earn |
|---|---|---|
| 1. Specialist check | ฿50–100 per item (cheap because items are merged into one shipment) | Our % of the check fee |
| 2. Repair | Specialist's quote | Our % of the repair |
| 3. Parts / cosmetic restoration | Parts at cost + specialist's work | Our % of the add-on |

To decide: credit the check fee back if the repair is approved? · does ฿50–100 cover our share of the parcel + diagnosis time (test with the first batch)? · our % per step, shown or built in?

### Job ticket: the paper that travels with the item

Customer approves repair in the app → job ticket printed at the hub (Japanese) → attached to the item → sister sends by express to the category specialist → repairer fixes per ticket, sends before/after photos → item returned → re-check at hub.

On the ticket: job number + QR code, item and photo, request translated to Japanese, approved budget limit, spare parts allowed (yes/no, up to ¥…), cosmetic restoration (yes/no), deadline, return address. Batch days: one parcel per specialist.

## How we run it before automation (concierge)

Customer request (LINE or simple form: Buyee link, budget) → we check and quote (real costs + fee) → customer approves and pays deposit → we bid/buy on Buyee and label the order → each status updated by hand in a tracking sheet (time-stamped) → final invoice with receipts → delivered + review. Tools now: LINE, Notion or a sheet, bank transfer or PromptPay.

## Flow 1: sign-up and choosing a path

Thai user opens the app → sign in (Google or phone OTP) → PDPA consent screen (separate, specific consents) → "How do you want to buy?" → Self-service (Search Builder + Buyee shipping) or Buyee Sourcer Advanced (one-page infographic: warehouse → check → photos → repair? → ship → customs → your door) → accept terms + risk notice → order dashboard.

## Flow 2: one order, from winning bid to doorstep (every step time-stamped)

1 Bid won → 2 Seller ships to hub → 3 Received → 4 Checked + photographed → 5 Needs repair? → 6 Quote approved → 7 Repair (start/finish) → 8 Re-checked → 9 Consolidated → 10 Export shipment → 11 Thai customs (declared, duty + VAT paid) → 12 Thai courier (tracking) → 13 Delivered → 14 Review + satisfaction score.

## Flow 3: customs, done right

Buyee order confirmation → extract metadata (title, category, price, Japan shipping, date, qty, condition) → classify (HS code + customs value) → draft declaration per item → licensed customs broker submits → duty + 7% VAT assessed → payment (future: in the app) → released to Thai courier.

Why it sells now:
- From **1 January 2026**, all imported goods from **THB 1** pay import duty and **7% VAT** (old THB 1,500 exemption gone). (BDO)
- **30 March 2026:** Thai Customs announced duty rises on many consumer goods, incl. electronics accessories, towards their ceilings (often 30–40%). (Tilleke & Gibbins)
- Buyers who relied on small parcels slipping through now need someone who declares correctly.

Recommendation: use a **licensed customs broker** under a written agreement.

## Accounts and sign-in

Google (OAuth) + Thai phone OTP. Options: **Supabase Auth** (recommended: auth + Postgres + file storage), Logto, Ory Kratos, Keycloak. Open source is free, **SMS is not**: budget per OTP, prefer Google login.

## PDPA consent (Thailand)

Consent explicit, informed, specific and separate · withdraw any time, as easy as giving it · minor = under 20 unless married (ask date of birth) · no deceptive screens. Separate consents: (1) account/service data, (2) sharing with customs broker and couriers, (3) item photos, (4) marketing (optional). Store each with version + time stamp; withdraw button in settings; Thai lawyer review before launch.

## Data plan

USER gives CONSENT; USER places ORDER; ORDER contains ITEM; ITEM has STATUS_EVENT (timeline), PHOTO, optional REPAIR_JOB; ORDER ships in SHIPMENT; SHIPMENT declared by CUSTOMS_DECLARATION; ORDER gets REVIEW.

## Roadmap (proposed)

| Phase | What | Depends on |
|---|---|---|
| 0 (now) | Search Builder app; own sourcing through sister in Japan | Running |
| 1 | Hub process: check sheet, photos, repair partners, export, broker | Modules 2–6 |
| 2 | Accounts (Supabase), PDPA consent, order timeline for own orders | Phase 1 |
| 3 | Service for invited customers, run by hand (concierge) | Legal set-up, broker, pricing |
| 4 | In-app payments; duty payment; micro-warehouse subscriptions | Phase 3 traction |
| 5 | Next ASEAN country | Phase 3 traction |

## Open questions

Pricing numbers · who carries which risk (repair damage, customs hold, lost parcel) and insurance · company set-up in Thailand (and Japan?) · SMS provider cost · repairer terms (pay, timing, warranty, exclusivity) · second repairer.

## Proxies are partners, not competitors (ZenMarket review, 26 Nov 2026)

ZenMarket runs a Thai-language page and pays for Google Ads in Thailand. They own **buying and getting the item to a Thai home**. We own **what happens between the Japanese warehouse and a working item in Thai hands**.

What they do well (don't rebuild): paste any Japanese link, one cart; pay by card, PayPal, **PromptPay**, crypto; 60 days free storage, free insurance, free consolidation; Thai customer service incl. "we'll find it for you"; ¥500 sign-up bonus, loyalty program; 9,741 Trustpilot reviews; categories overlap ours (cameras, retro games, fishing, watches, vinyl, guitars).

Where they stop (our space): photos only (¥500/item), no testing; broken items often can't be returned; no repair/restoration/parts; Thai customs left to the buyer; per-item fee (¥800 for auction and Mercari items) hurts cheap repair candidates; little Thai social proof.

Our direction: use proxies as the buying route (app idea: **Open on ZenMarket** button) · our customer is theirs at the "photos show it's broken / I'm scared to buy used" moment · sell what they can't promise: tested, repaired, declared correctly, Thai + LINE, baht, PromptPay · verify whether ZenMarket ships to a domestic Japanese address · later: referral/partner talk once we have volume.

**CEO decision (26 Nov 2026):** partner, not competitor, to Buyee and ZenMarket. ZenMarket is Japanese-owned (Osaka): the Thai-owned "after the proxy" brand is open. No outreach for now; CEO tests ZenMarket as a normal customer first.

**CEO decision (26 Nov 2026): we sell a service, not goods.** The customer already bought the item through a proxy; they pay us for inspection, repair and getting it home correctly. Marketplaces (Thaimart, Shopee, Lazada) aren't our channel. Module 8 now means selling our service.

## Note to self (26 Nov 2026): positioning and protecting the idea

**Positioning:** "Your Thai inspector and repairer in Japan." Nobody owns this position yet.

**Thaimart:** maybe later, for their resources (TV shopping show, creators, fairness brand), not as the first funnel. Our customers gather in proxy and collector communities, Facebook groups, LINE. Talk only once something is running and proven.

**How to sleep at night (idea bought, not taken):**
1. The hard part to copy is in Japan: trusted specialist repairers + sisters on the ground.
2. Register the company and trademark the brand name in Thailand before talking to anyone.
3. Share results (jobs done, rating, turnaround), never the how.
4. NDA before any detailed talk. Ask an IP lawyer when it gets serious.
5. Simple agreements with repairers (main + backup).
6. Most of all: run the first 10 repair jobs.
