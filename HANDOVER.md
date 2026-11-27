# Handover: Japan → Thailand project (Buyee Search Builder + platform vision)

**For:** a new Claude chat on my personal account.
**Written:** 27 Nov 2026, at the end of the first chat (work account).
**Pack:** `buyee-project-handover.zip` (this file is also inside it).

> **New Claude, start here:** read this whole file, then `notion-export/` in the zip. I'm the CEO: I decide, you make it happen. Answer me in plain, simple English. Don't redo finished work; continue from "What's next".

---

## 1. Who I am and how we work

- I run a small business bringing **second-hand goods from Japan** (bought through Buyee and other proxies) to **Thailand**.
- My two sisters live in Japan and help on the ground (paid with a gift or an hourly rate).
- **Roles:** I make decisions. Claude plans, builds, researches and keeps the notes.
- **Code changes go through GitHub Copilot.** Claude prepares a `.patch` file and a prompt for me to paste to Copilot; Copilot applies it (`git am`), opens the PR, merges, and checks the release. Claude doesn't push directly.
- **Every change gets a new version number.** Never reuse a number. Check what's on GitHub before packaging a patch.
- **Docs and notes:** keep them short and plain. Installation docs minimal.
- **Secrets:** never paste the DeepL API key in chat; Claude never copies or types it. It lives only as the GitHub secret `DEEPL_API_KEY`. (I accepted that the key built into the app can be extracted; it's a proof of concept.)
- **Confidential:** the platform vision (section 5) is **secret**. Never put it on GitHub, public pages, or in anything shared. The public repo docs cover the app only.

## 2. Where everything lives

| What | Where |
|---|---|
| App code | GitHub: **github.com/Nekomatagi/buyee-search-builder** (public). Also in this zip: `buyee-search-builder/` with full git history |
| Releases | github.com/Nekomatagi/buyee-search-builder/releases (latest: **v0.4.4**) |
| Patches sent so far | `patches/` in the zip (v0.2.0 → v0.4.4) |
| Project notes | Notion (work account): "🇯🇵 Japan → Thailand Sourcing Project", with a Tasks database and private pages. **Copy in `notion-export/`** in case the new account can't reach it |
| Programming files on my PC | **`C:\Users\Intangible\Downloads\DL DEC 25-26\WORKKK`**, synced to Google Drive |
| This handover | `WORKKK\HANDOVER.md` + `WORKKK\buyee-project-handover.zip` (and a private GitHub repo, see 5b) |

**How I want to work (27 Nov 2026):** save and update files **directly in my WORKKK folder on my PC** (ask me for folder access through the Claude desktop app, then write there). It syncs to Google Drive by itself, so files are in the cloud without extra steps. Don't just send files in chat when you can write them there. Update files in place; don't leave old duplicates. WORKKK also holds my other work (Scapade, XtremeMac, packaging files): **never move, rename or delete those**; only touch this project's files.

**If Notion was on the work account:** recreate it on my personal Notion from `notion-export/` (the project page, the 3 private pages, and the tasks table).

## 3. The app: Buyee Search Builder (Module 1)

**What it does:** I type a product in English (or Japanese), pick condition, format and filter, and get a Japanese search query with romaji and an English back-translation, then open it on Buyee with Buyee's own filters (sort, condition, price in ฿/$/¥).

**Tech:** Neutralinojs 6.10.0 on Microsoft Edge WebView2 (Windows, portable: `BuyeeSearch.exe` + `resources.neu`). DeepL API (called with Windows `curl.exe`) with sourcing instructions; kuroshiro + kuromoji for romaji (offline). No dependence on Claude.

**Key files:** `resources/js/core.js` (pure logic, unit-tested), `platform.js` (Windows/Neutralino calls), `app.js` (UI), `resources/data/defaults.json` (presets, conditions, formats, filters), `test/` (39 tests + `translation-criteria.json` for the DeepL score), `.github/workflows/release.yml` (test → translation score → build → GitHub Release + Pages), `docs/` (USER_GUIDE, ARCHITECTURE, DEVELOPMENT), `CHANGELOG.md`.

**Release flow:** bump `version` in `package.json` (+ lock) → PR → merge to main → the workflow releases automatically if that version has no tag yet.

**Version history (short):**

| Version | What |
|---|---|
| 0.1–0.3.x | First build, DeepL with sourcing instructions (score 4/10 → 10/10), Buyee filters, themes (dark/paper/red), flags, pin, sticky orange "Open on Buyee" |
| 0.4.0–0.4.1 | Update arrow on the globe, keep last search after restart, **Windows Startup** switch (registry Run key with `--path`) |
| 0.4.2 | "Any" defaults, bold frame on changed settings, Buyee sort (default bids high→low), ฿/$/¥ prices, English back-translation |
| 0.4.3 | **Foreign brands stay in English** (Bass Pro Shops キャップ), **"Used" = Buyee condition filter** instead of the word 中古. My test: 中古 + katakana brand = 8 hits; plain English = 230. Translation score 12/12 |
| 0.4.4 | App **asks to update as soon as it opens**; **second update source** = latest GitHub Release (`resources.neu` attached), so updates work even when GitHub Pages fails |

**Known issue:** the GitHub Pages deploy step fails ("No artifacts named github-pages"), twice in a row. The app no longer needs Pages (0.4.4 uses the release). Plan: remove the Pages step in v0.5.0.

## 4. What's next (in order)

1. **Me:** install v0.4.4 by hand once (download the zip from the v0.4.4 release, unzip over the app folder). Check: bottom says *Version 0.4.4*; globe says "You're on the latest version"; "bass pro shops cap" + Used gives *Bass Pro Shops キャップ* and the condition says "(Buyee filter)".
2. **Me:** test Windows Startup (switch on, restart PC, app opens; Task Manager → Startup apps).
3. **Claude: v0.5.0 Windows installer.** Inno Setup built on GitHub's Windows runner (e.g. `Minionguyjpro/Inno-Setup-Action`), `BuyeeSearch-Setup.exe` attached to each release; portable zip stays. Installs to `C:\Program Files\Buyee Search Builder` with an admin prompt. Setup asks: desktop shortcut? start with Windows? (remembered on reinstall). `resources.neu` and `.storage` move to `%LOCALAPPDATA%\BuyeeSearch` so self-update works without admin (launch with `--path`). Uninstall from Windows Settings, data kept. **Remove the GitHub Pages deploy step.** Docs minimal. New version number.
4. **App idea:** an **"Open on ZenMarket"** button next to "Open on Buyee".
5. **Me:** test-buy one cheap used item through **ZenMarket** as a normal customer (checklist in Notion task 41). Ask them if they can ship to an address **inside Japan**.

## 5. The business (CONFIDENTIAL, never publish)

**Positioning (decided 26 Nov 2026):** *"Your Thai inspector and repairer in Japan."* We **sell a service, not goods.** The customer has already bought a Japanese item through a proxy (Buyee, ZenMarket). They pay us to **inspect, repair and bring it home correctly** (customs declared properly). We don't hold stock or resell.

**Proxies are partners, not competitors.** Buyee and ZenMarket do buying, storage and shipping well (ZenMarket: Thai page, PromptPay, 60 days free storage, ¥500 photos). They stop at photos: no testing, no repair, no Thai customs. That's our space. No outreach to them for now.

**The repair ladder (main revenue idea):** Step 1 specialist check ฿50–100 per item (items merged into one express parcel per specialist) → Step 2 repair at the specialist's quote → Step 3 spare parts / cosmetic restoration. **We take a percentage on every step.** Idea: credit the check fee back if the customer approves the repair.

**Repairer network (the moat):** specialists by category, **main + backup each**: game consoles/handhelds (also spare parts and new shells), fishing reels (overhaul), vintage quartz watches. A Japanese **job ticket** travels with each item (job number + QR, photo, request in Japanese, budget limit, parts yes/no, cosmetic yes/no, deadline, return address). Batch days: one parcel per specialist. Verified ratings only.

**Pricing slogan:** "Zero subscription. Real cost only." Real costs passed through with receipts + one service fee per order (sliding % with a minimum). Numbers to be set after timing 5–10 real orders.

**Customs:** since 1 Jan 2026, all imports from THB 1 pay duty + 7% VAT; duty hikes announced 30 Mar 2026. Use a licensed Thai customs broker. Used electronics may need permits (e-waste ban list widened to 463 items in June 2025) → confirm with a broker.

**Later (vision only, don't build yet):** accounts (Supabase: Google + phone OTP), PDPA consent done right, order timeline with time stamps, micro-warehouse in Japan (start with a paid person + their address, not a storage unit), then other ASEAN countries.

**Thaimart (Thai-owned marketplace, launched Jul 2026):** not our sales channel (we don't sell goods). Maybe later for their resources (TV shopping, creators). I know someone close to the owner. **No pitch now.**

**Protecting the idea:** register the company and trademark the brand name in Thailand before talking to anyone; share results, never the how; NDA before detailed talks; agreements with repairers; ask an IP lawyer when serious. Most of all: **run the first 10 repair jobs.**

## 5b. Working with GitHub Copilot (notes, 27 Nov 2026)

**What's in the cloud:** only what's on GitHub. The app code is in the public repo `Nekomatagi/buyee-search-builder`. Folders on my PC are not synced; Copilot works on its own local copy (likely `AI WORK\buyee-search-builder`) and pushes to GitHub.

**Private project repo:** `Nekomatagi/buyee-project-private` (**private**, never public) holds this HANDOVER.md, `notion-export/` and `patches/`. Give the new Claude chat access to both repos.

**What Copilot is best at (use it for these):**
- Applying Claude's patch files (`git am`), opening the PR, waiting for checks, merging, and confirming the release. This is our main flow.
- Reading GitHub Actions logs when a build fails, re-running failed jobs, and reporting the exact error.
- Repo housekeeping: secrets (I paste the value myself), Pages settings, branch clean-up, release assets.
- Small, clear code fixes when I describe exactly what's wrong (Claude reviews the result).
- Keeping the private repo up to date: "add this file to buyee-project-private and push".

**Keep with Claude:** planning, design decisions, research, writing patches for new features, Notion/project notes, and checking Copilot's work.

**Rules for both:** every change gets a new version number; nothing from the platform vision goes into the public repo; never paste API keys in chat.

## 6. Open decisions for me

- Which sister's address is the Japan hub
- Hourly rate / gift for my sisters
- Start with watches only, or all categories (import rules)
- Pricing numbers (minimum fee + % tiers)
- Check-fee credit back on repair approval?

## 7. Claude's open tasks (from Notion)

Testing checklist per category · photo standard · Japanese intro message for repair shops · LINE message to sisters (Thai) · repair job ticket design · find a licensed Thai customs broker · shipping quotes Japan → Thailand · Thai price check · landed-cost calculator · warehouse research (later).
