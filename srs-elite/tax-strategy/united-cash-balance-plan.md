---
tags: [tax, united, cbp, mbcbp, rha, retirement]
aliases: ["CBP", "Cash Balance Plan", "MBCBP"]
updated: 2026-12-10
---

# United Cash Balance Plan — Integrated & Reconciled

**Summary**: United's new market-based **Cash Balance Plan (CBP)** receives the **401(a)(17) spill** — the 18% company contribution blocked by the $360,000 pensionable-comp cap. Each December, Ryan elects how that spill splits between the CBP and the Active HRA/RHA, **two years forward** (Dec 2026 → 2028 spill). **Decision taken 2026-12-01: 100% CBP, 0% RHA**, vacation forfeiture → CBP, 415(c) spill held at $0. This note integrates the Mac Mini analysis into the vault, **corrects two figures in it**, and flags the one consequence the original didn't price: with the RHA closed to new money it runs dry around **Ryan age 80**, after which ~$780K of real medical costs must come out of the IRA — roughly **$1.09M of pre-tax withdrawals**.
**Source**: Mac Mini agent, 2026-12-01, imported from Drive — verbatim in `imported/`
**Primary authority**: ALPA R&I "Cash Balance Plan (CBP) Guide," Dec 1 2026
**Status**: ⚠️ Plan document + optionality PLR **pending IRS approval** (submitted early Nov 2026). Everything is contingent on that.
**Related**: [[united-comp-waterfall]] · [[rha-retiree-health-account]] · [[roth-conversion-annual-protocol]] · [[strategy-review-2026-10]]

---

## 1. The corrected waterfall

The imported analysis is **more precise than the vault's earlier model** — there are two *separate* spills with different destinations, not one cascade:

| Order | Bucket | Fed by | Destination | Who controls it |
|---|---|---|---|---|
| 1 | **PRAP / 401(k)** | 18% of comp up to the **$360,000** 401(a)(17) cap = **$64,800** | Pre-tax | Automatic |
| 2 | **415(c) spill** | Annual additions above the **$72,000** §415(c) cap | **Active HRA/RHA only** | **Ryan — by how fast he fills the PRAP** |
| 3 | **401(a)(17) spill** | 18% × (comp − $360,000) | **CBP or RHA — elected** | **Ryan — December election, 2 yrs forward** |

> [!important] This supersedes the vault's earlier "PRAP → RHA → PRAP Cash" description
> That model was built from the July 2026 pay advice, where the 401(a)(17) spill appeared as taxable **PRAP Cash** — because the CBP did not exist yet. From 2028 that same money goes to the CBP instead. The $10,601 of "PRAP Cash" on the July stub *is* the 401(a)(17) spill, paid as wages for want of anywhere better.

## 2. What the CBP is

- Defined-benefit hybrid. **United** invests it; target **30% equities**, rest conservative.
- **Pre-tax in, tax-deferred growth, ordinary income out** (after transfer to the PRAP).
- **Fees**: 0.7% for 5 years, 0.5% after, 0.25% once the fee account reaches 1% of assets.
- **Preservation of Capital**: at *final* distribution United makes up any shortfall below total contributions. **Does not apply to in-service sweeps** — sweeping at 59½ trades that guarantee for investment control.
- **Payout**: from **age 59½**, annual in-service transfer of the whole balance into the PRAP; final transfer at retirement. **Default is an annuity — always elect the PRAP rollover.**
- **Lifetime cap**: annuity of $290K/yr at 62 (~$3.5M lump, 2026) or 100% of high-3 comp. Not binding at projected balances.

## 3. Corrections to the imported analysis

### ❌ §461(l) excess business loss cap: **$512,000**, not "~$640K"

The source cites *"the §461(l) excess business loss cap, ~$640K MFJ 2026."* **The 2026 MFJ threshold is $512,000** — OBBBA made the limitation permanent and reset the threshold to its original TCJA base, *reducing* it from $626,000 in 2025. The $640,000 figure is a projection that circulated before the reset and is wrong.

**This matters directly**: the 2026 acquisitions produce ~$1.0–1.26M of bonus depreciation, and the cap decides how much lands this year. Using $640K would overstate the usable deduction by **$128,000**. See [[2026-acquisitions-analysis]] and [[key-figures-2026]].

### ❌ W-2 figure: the pay advice says ~$800K, not $664,125

The source uses **$664,125**, sourced from a planning document and flagged there as *"assume ~all pensionable — confirm on pay stubs."* The **July 2026 pay advice** (primary evidence) shows **$494,169 gross YTD through 7/29**, of which $440,801 is Regular Pay. Annualized:

| | |
|---|---|
| Regular Pay YTD, annualized (58% of year elapsed) | $762,523 |
| Plus profit sharing already received | $42,283 |
| **Tracking toward** | **~$805,000** |

**Effect on the CBP** — the spill is 18% × (comp − $360,000):

| Comp assumption | Annual 401(a)(17) spill |
|---|---|
| $664,125 (source) | $54,742 |
| ~$800,000 (pay advice) | **$79,200** |

A **$24,458/yr** difference — **$342,405** of contributions over 2028–2041, roughly **$479,000** of CBP balance at retirement after growth. The source's CBP projections are understated by about a third.

→ **Open item**: confirm *pensionable* comp (the 18% base) against total W-2. Profit sharing, PRAP Cash and imputed income may not be pensionable, which would pull the base back toward Regular Pay (~$762K) — still far above $664K.

### ⚠️ The age-50 catch-up is **outside** §415(c) — don't suppress it

Execution rule 3 of the source says to hold employee PRAP deferrals to *"the room left after full company contributions ($7,200 in the 2026 example)"* so the 415(c) spill stays at zero. **Correct for regular 402(g) deferrals. It must not be applied to catch-up contributions.**

Under **IRC §414(v)(3)(A)(ii), catch-up contributions are not counted in applying §415.** Ryan turned 50 on 8/3/2026, so his **$8,000 catch-up sits entirely outside the $72,000 limit**, displaces no company money, creates no 415(c) spill — and under the 2026 Roth catch-up mandate it must be **Roth**.

> [!danger] It is still not running, and 2026 is nearly over
> The vault has flagged this since August. It is free Roth space with no offsetting cost, and only a couple of pay periods remain in 2026.

## 4. The consequence the source didn't price: the post-80 medical gap

With the RHA **closed to new money**, modelling it at 4.5% real growth against a couple's Medicare + upper-tier IRMAA + Medigap + out-of-pocket cost (~$30K in 2026 dollars, escalating 2.5%/yr *real*):

| | |
|---|---|
| RHA at retirement (2041) | **~$531,000** real |
| Runs dry | **~2056 — Ryan 80, Stacy 85** |
| Medical funded from the IRA, 80 → 90 | **~$782,000** real |
| **Pre-tax dollars needed to deliver it** (28% blended) | **~$1,086,000** |

*(This matches the source's own "runs dry age 77–84." An earlier pass in this vault used a lower medical cost and wrongly showed it lasting to 90; the source's range was the better estimate.)*

**What redirecting part of the spill would do:**

| RHA funding | % of spill | Medical from the IRA | Left stranded at 2066 |
|---|---|---|---|
| $0 *(current decision)* | 0% | **$781,646** | $0 |
| $10,000/yr | 13% | $323,247 | $0 |
| $20,000/yr | 25% | $0 | $277,866 ⚠️ forfeitable |

→ **Around 13–19% of spill appears to be the efficient point** — it closes most of the gap while leaving nothing stranded. At 25% the RHA over-funds and reintroduces exactly the forfeiture risk the decision was made to avoid.

> [!note] Not a challenge to the decision — new information since it was made
> Ryan chose 100% CBP on 2026-12-01 for control, heirs, and forfeiture risk, and those reasons stand. Two things have changed since: the **Florida move is now dated (~2030)**, and this depletion model quantifies the post-80 gap. **The election is re-made every December, two years forward — it is a dial, not a one-way door.** Worth one look before the Dec 2027 election (governing 2029); the Dec 2026 election can stand as decided.

### The Florida move makes the 100% CBP decision *more* defensible

The source valued a CBP dollar at **$0.58–0.64**, taxed at 32–37% federal **plus Colorado's 4.4%**. With the move to Florida around 2030, retirement-era withdrawals and conversions are **federal-only**:

| | Source's assumption (CO) | With FL from ~2030 |
|---|---|---|
| CBP dollar converted at 24% | — | **$0.76** |
| CBP dollar taken as RMD at 32% | $0.58–0.64 | **$0.68** |
| RHA dollar (if spent on medical) | $1.00 | $1.00 |
| **RHA : CBP advantage** | **~1.6 : 1** | **~1.3–1.5 : 1** |

The gap narrows materially. Ryan's decision looks better under the corrected assumptions than under the ones it was made with.

## 5. What this does to the conversion plan

**It makes the central problem worse, and the source says so too**: *"Because more lands in pre-tax accounts that heirs will inherit, the 65–74 Roth-conversion program becomes more important."*

Re-running the lifetime projection with CBP contributions at $75K/yr (conservative middle of the corrected range) and the RHA closed:

| Strategy | Lifetime tax | **Pre-tax at 75** | First RMD |
|---|---|---|---|
| **A.** Convert only 2042–2050 | $3,913,018 | **$6,678,139** | $270,787 |
| **B.** + post-FL cost-seg working-year conversions | $3,752,853 | $4,771,214 | — |
| **C.** + a cost-seg deal every year, larger retirement conversions | **$2,384,500** | **$1,248,907** | $50,585 |

Both the correction (higher CBP contributions) and the decision (100% pre-tax) push the pile up. **Strategy C's ~$1.5M lifetime advantage is reinforced, and the post-80 medical gap adds roughly another $1.09M of pre-tax withdrawals on top of it** — strengthening the case for converting aggressively in the cheap years. See [[strategy-review-2026-10]].

## 6. Points where the source and the vault already agreed

Worth recording, because independent agreement is evidence: Ryan's and Stacy's dates and RMD years; mandatory retirement 8/3/2041; the 2042–2050 conversion window with 2041 excluded as a high-W-2 partial year; Stacy delaying Part B while covered by United's active plan, with no pre-Medicare gap; the IRMAA two-year lookback; pairing conversions with Stacy's REP/cost-seg losses as *"the single biggest lever for shrinking future RMDs"*; QCDs from 70½; the widow's-penalty argument for converting more; and a no-income-tax state before the conversion years.

**One refinement**: the source has Stacy taking **premium-free Part A** at 65 while delaying Part B. That is right *as long as no HSA is in play* — Part A ends HSA eligibility. Ryan is currently HSA-ineligible anyway (general-purpose health FSA), so there is no conflict today. **If open enrollment ever moves him to an HDHP + HSA, revisit this.** See [[household-timeline]].

## 7. Execution rules (as decided, with the catch-up corrected)

1. **Every December**: elect **100% of 401(a)(17) spill → CBP**. The Dec 2026 election governs **2028**.
2. **Vacation forfeiture → CBP.**
3. **Keep 415(c) spill at $0**: regular 402(g) deferrals only up to the room left after full company contributions — recompute each year as §415(c) − 18% × the 401(a)(17) limit. Make them **Roth**.
4. ✅ **Make the $8,000 age-50 catch-up anyway** — it is outside §415(c), displaces nothing, and must be Roth. *(Correction to the source.)*
5. **At 59½ (Feb 2036)**: begin the annual in-service sweep CBP → PRAP; accept the loss of Preservation of Capital on swept money.
6. **At retirement (Aug 2041)**: final CBP → PRAP → rollover IRA. **Never accept the annuity default.**
7. **In retirement**: spend the RHA first on every eligible expense (Part B/D premiums including IRMAA, Medigap, dental/vision, OOP). Never let it sit unused.
8. **2042–2050**: convert hard, sized by [[roth-conversion-annual-protocol]].

## 8. Open items

Carried from the source, plus new:

- [ ] **Confirm pensionable comp vs total W-2** — the single biggest input; changes the CBP projection by ~$479K *(elevated from the source's list)*
- [ ] **IRS PLR outcome** — if optionality is denied, a default split controls and the 415(c) lever becomes the only RHA dial
- [ ] **December 2026 election window dates and form** on the Schwab PRAP site — **this month**
- [ ] Current RHA investment allocation and the VEBA fund lineup (the model assumes 4.5% real)
- [ ] RHA death/survivor rules in the plan document
- [ ] Whether the RHA reimburses **long-term-care premiums** — Ryan pays $2,600/yr post-tax; if eligible, it raises "need" and shifts the efficient split toward the RHA
- [ ] Part B delay process for Stacy (CMS-L564 employer verification at 2041 enrollment)
- [ ] Revisit the CBP/RHA split before the **Dec 2027** election using §4's gap numbers
- [ ] Run the conversion + REP-loss plan with Zach Fox

**Related**: [[united-comp-waterfall]] · [[rha-retiree-health-account]] · [[strategy-review-2026-10]] · [[roth-conversion-annual-protocol]] · [[2026-acquisitions-analysis]] · [[household-timeline]]
