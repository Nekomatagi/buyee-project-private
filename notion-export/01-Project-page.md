# 🇯🇵 Japan → Thailand Sourcing Project

*Copied from Notion on 27 Nov 2026 (last edited 26 Nov 2026).*

> 🧭 CEO decides, Claude executes. To update: tell Claude "update module X" in any chat and it edits this page and the Tasks database below.

## Goal

Buy second-hand goods in Japan through Buyee, hold and consolidate for up to 3 months, test and repair in Japan, then ship ready-to-sell items to Thailand.

*(Note 26 Nov 2026: positioning has since moved to a **service**: Thai inspector and repairer in Japan for items customers already bought. See Platform vision.)*

## Open decisions for the CEO

- [ ] Approve sourcing app v2 spec (Module 1) *(done)*
- [ ] App updates: new .exe each time, or self-update via GitHub *(done: self-update)*
- [ ] Which sister's address is the Japan hub (Module 2)
- [ ] Start with watches while the electronics import rules are checked, or buy all categories now (Module 6)
- [ ] Hourly rate and gift for sisters' help (Module 3 / 7)

## Modules

| # | Module | What it covers | Status |
|---|---|---|---|
| 1 | Sourcing app | Windows .exe search builder, DeepL translation, romaji, custom presets and filters | v0.4.4 released; v0.5.0 installer next |
| 2 | Japan hub and storage | Sister's address now; warehouse later | Decision needed |
| 3 | Testing | Tester, checklist, photo standard, hourly pay | Not started |
| 4 | Repair network | Specialists per category (main + backup) | Not started |
| 5 | Shipping Japan → Thailand | Cargo agent / Japan Post quotes | Not started |
| 6 | Thai import compliance | Customs broker check on used electronics | Not started, high risk |
| 7 | Team and communication | Sisters, gifts, LINE messages | Not started |
| 8 | Selling in Thailand | Now: selling our *service* to buyers | Repositioned 26 Nov |
| 9 | Cost per item | Purchase + Buyee + repair + shipping + duty | Not started |

## Module 1 spec: Buyee search builder v2

- Built with Neutralino (open source) on Microsoft Edge WebView2; portable .exe, about 7–10 MB, no Claude dependency
- Translation: DeepL API (free tier); POC: key built into the .exe
- Romaji: kuroshiro + kuromoji, offline, shown under every Japanese result
- Product: English on top, Japanese + romaji below; editable; Japanese typed directly skips translation
- Quick presets with "+ Add preset"; Selling format includes "Any format"; Additional filter list + "+ Add custom filter" (EN → JP + romaji)
- Final query shown with romaji and a Copy button; saved words stored next to the .exe so they travel on USB

## Module 1 next: v0.5.0 Windows installer (plan)

- **Installer:** Inno Setup (free), built on GitHub's Windows build machines and attached to each release as `BuyeeSearch-Setup.exe`. The portable zip stays available.
- **Install location:** `C:\Program Files\Buyee Search Builder`; Windows asks for admin permission once.
- **Setup asks:** create a desktop shortcut? Start with Windows? Both remembered on reinstall/upgrade.
- **Updates keep working without admin:** `resources.neu` and `.storage` live in `%LOCALAPPDATA%\BuyeeSearch`.
- **Uninstall** from Windows Settings → Apps; presets and data kept unless you choose to remove them.
- Docs minimal. Also: remove the failing GitHub Pages step from the release workflow.

## Key facts found so far

- Watchlist (26 Nov 2026): 77 items. Watches 21, Nintendo/PSP handhelds 18, cassette and CD Walkman 17, fishing 15, cameras 5. About a third are 1円 auctions.
- Buyee can deliver to a Japanese address, except Mercari items. (faq.buyee.jp/article/95)
- Buyee warehouse: free 30 days, then a daily fee, maximum 90 days. (faq.buyee.jp/article/92)
- Thailand sets permit conditions for importing used electrical and electronic equipment as a business; e-waste import ban expanded to 463 items in June 2025. Confirm with a customs broker.
- LINE has 100M+ users in Japan; approach shops in person or by phone first, then LINE.
- Japanese game repair shops often accept mail-in repair (郵送修理).

## Decision log

| Date | Decision |
|---|---|
| 2026-11-26 | Use Notion to track the project by module |
| 2026-11-26 | Sourcing app must not depend on Claude; use DeepL + open-source romaji |
| 2026-11-26 | Simple single-column app layout; watchlist used only for preset categories |
| 2026-11-26 | POC: DeepL key embedded in the .exe; security not required for POC |
| 2026-11-26 | v0.3.0 released and tested: DeepL with sourcing instructions (10/10), Buyee filters, ¥/฿ prices, themes |
| 2026-11-26 | Work through GitHub Copilot for pushes; Claude prepares patches and reviews. Public repo docs cover the app only; platform vision stays private |
| 2026-11-26 | v0.3.1 polish and v0.3.2 ASEAN home-flag picker (decorative) |
| 2026-11-26 | v0.4.0–0.4.1: update arrow, keep last search, Windows Startup switch; Windows notifications dropped |
| 2026-11-26 | v0.4.2: Any defaults, bold frames, Buyee sort, ฿/$/¥, back-translation. Rule: every change gets a new version number |
| 2026-11-26 | v0.4.3: foreign brands stay in English; "Used" becomes Buyee's condition filter (not 中古) |
| 2026-11-26 | v0.4.4: ask to update on start; second update source from GitHub Releases |
| 2026-11-26 | Positioning: partner of proxies, not competitor; we sell a service (inspect, repair, import correctly), not goods |
