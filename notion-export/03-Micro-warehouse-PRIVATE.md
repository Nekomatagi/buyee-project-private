# 🏭 Micro-warehouse service (vision, private)

*Copied from Notion on 27 Nov 2026.*

> 🔒 Confidential. Idea stage: do not build yet. Captured from the CEO's notes on 26 Nov 2026.

## Why it sells

The app bridges the **knowledge gap in import/export**: language, marketplaces, consolidation, repair, shipping and customs. That gap exists in every country, so this can scale to a very large business.

## The app, in sections

| Section | What the client gets | Status |
|---|---|---|
| Sourcing | Japanese search builder (today's app) | Built (v0.4) |
| Buyee international shipping | Client ships directly with Buyee, no warehouse | Works today via Buyee |
| **Micro-warehouse** | Client subscribes and pays for **their own space in Japan**; sellers ship there; items are checked, sorted, consolidated, then shipped | Vision |
| Repair / testing | Add-on services on items in the warehouse | Vision |

## Micro-warehouse: how it would work

1. A Thai client subscribes in the app and pays the CEO (in-app payment).
2. The space in Japan is rented **under the CEO's control** (contract name: see constraints) and checked by the CEO's sister.
3. In the app the client sees a **map**, which spaces are **available**, their **rates**, and opening hours.
4. The client buys on Buyee and gives the warehouse address; the CEO labels each order on Buyee so items are easy to identify.
5. A helper comes in **Saturday and Sunday** to receive, sort, photograph and consolidate.
6. Consolidated boxes ship to Thailand.

## Research: storage units in Japan (26 Nov 2026)

- **Opening hours:** self-storage and container units are usually **open 24 hours** but unstaffed; storage run by warehouse companies usually only allows access during business hours. (Oricon)
- **Example:** Quraz offers **24-hour access, 365 days**, staff typically 10am–5pm, units from 1 to 10 m², one-month minimum. (quraz.com)
- **ID needed to rent:** Japanese driving licence, health insurance card or residence card, so the contract must be in the name of someone living in Japan (e.g. a sister).
- **Receiving parcels:** a locked unit can't sign for deliveries from sellers. *To confirm with operators.*
- **Model to study:** Terrada Warehouse's **minikura** stores items by the box and photographs them.

## Decision: storage unit vs a person in Japan

| | Storage unit (トランクルーム) | Person you hire (friend or sister), paid for time |
|---|---|---|
| Receives seller parcels | No (nobody to sign) | **Yes** (at their address) |
| Test, photograph, repair runs | Needs someone anyway | **Yes** |
| Cost | Monthly rent from about ¥3,000 | Hourly pay |
| Contract | Needs Japanese ID (their name) | Simple agreement |
| Scales to many clients | Yes, with staff | Limited by one person's time |

**Claude's recommendation:** start with **a paid person in Japan** (sister or trusted friend) and their address. Add a storage unit next to them only when volume outgrows their home. Productise as the "micro-warehouse" only once the process works.

## Open questions before building

- Legal set-up for taking Thai clients' money for a service in Japan (registration, contracts, tax)
- Insurance and liability for clients' goods in storage
- Payments: Thailand → CEO → Japan rent and wages
- Import rules per client category (used electronics permits in Thailand)
- Pricing: subscription per space vs per-item fees
- Which city in Japan (sister's location vs cheaper areas)
