# WORKSTREAM 1 — GLOBAL SPENT NUCLEAR FUEL (SNF) CASK INDUSTRY
## Market Size, Demand and Industry Structure

**Analyst:** WS1 owner · **Date:** 3 September 2026 · **Currency:** constant 2025 US$ unless stated
**Coding:** `[F]` fact w/ source · `[E]` estimate (arithmetic shown) · `[I]` inference · `[M]` manufacturer/company claim
**Source tiers:** T1 regulator/government/utility/licensing · T2 industry association/academic/credible industry press · T3 press release/trade media/database · T4 unverified market-report aggregator (cross-check only, never a basis)

---

## 0. METHODOLOGICAL HEALTH WARNING (read first)

Two constraints materially shape the confidence attaching to everything below, and I state them
up front rather than burying them:

1. **Direct document retrieval was unavailable in this session.** `nrc.gov`, `energy.gov`,
   `nwtrb.gov`, `gao.gov`, `eia.gov`, `iaea.org`, `osti.gov` and all other hosts were blocked by
   the network egress proxy for both `WebFetch` and `curl`. Every primary-source figure below was
   obtained through **search-engine extraction of those primary documents**, not by reading the
   PDF. The figures are therefore attributed to their T1 origin, but each carries a
   *transcription risk* that a direct read would eliminate. Where a figure is load-bearing for the
   model I have cross-checked it against at least one independent arithmetic route (see §3.6, §5.4).
2. **No vendor discloses unit prices.** Holtec, Orano/TN, NAC and GNS are private or embedded in
   larger groups and do not report cask ASPs. Every price in this model is triangulated from
   (a) disclosed *contract totals* divided by disclosed *unit counts*, (b) DOE/NRC cost studies,
   and (c) Court of Federal Claims damages ranges. ASPs are the single largest source of error
   in the market-value estimates — roughly ±30%.

A third point of analytical hygiene, which is the most common error in this sector:

3. **"Cask" is not one product.** See §1. Unit counts published by the US, Germany, Japan, Canada
   and Korea are *not* comparable, and any market model that adds them together without adjustment
   is wrong. This report reports volumes on two bases throughout.

---

## 1. DEFINITIONS — WHY "NUMBER OF CASKS" IS THE MOST ABUSED NUMBER IN THIS INDUSTRY

| Class | What is actually sold, per emplacement | Reusable? | Typical capacity | Typical delivered price (2025$) | Where used |
|---|---|---|---|---|---|
| **A. Canister-based storage system** | Welded stainless multi-purpose canister (MPC/DSC/TSC) **+** concrete or steel storage overpack/module. Both are consumed permanently. | **No** — one per emplacement, permanently emplaced | 32–37 PWR / 61–89 BWR assemblies | **$1.5M hardware; ~$2.1M delivered incl. campaign services** | US, Ukraine, Spain (part), China, Taiwan, Brazil, Mexico, UK, Slovenia, Korea (future) |
| **B. Bolted dual-purpose metal cask (DPC)** | A single forged/ductile-iron body with bolted lids. Doubles as the transport package. | Technically yes (it can be shipped), but in practice it is emplaced and stays | 19–37 PWR / 52–76 BWR | **$1.8M–$3.2M, central $2.4M** | Germany, Czechia, Belgium, Switzerland, Japan, Spain (part), South Africa, Lithuania, Bulgaria |
| **C. Transport-only cask / transport overpack** | A licensed Type B(U)F package (e.g. HI-STAR 190, NUHOMS MP197HB, TN-series). **A capital asset shared across dozens or hundreds of canisters over its life.** | **Yes, heavily** | 1 canister or 21–37 bare assemblies | **$8M–$15M per licensed package** | Global, campaign-driven |
| **D. Integral concrete container / silo / vault module** | Reinforced-concrete container (OPG DSC), concrete silo (Argentina, Korea Wolsong), MACSTOR module, modular vault (Hungary KKÁT) | No | 384 CANDU bundles (DSC); 24,000 bundles (MACSTOR-400) | **~$0.4–0.6M (DSC); modules priced as civil works** | Canada, Korea, Romania, Argentina, Hungary |

**The single most important consequence for market sizing:** a US "cask" and a German "cask" are
neither price- nor volume-comparable.

- A German **CASTOR V/19** at €1.6–1.7M holds **19 PWR assemblies** → **~$92k per assembly**.
- A US **HI-STORM FW / MPC-37** system at ~$1.5M hardware holds **37 PWR assemblies** → **~$41k per assembly**.

The US canister-plus-overpack architecture is roughly **2.2× cheaper per assembly stored** than the
European metal-cask architecture. That is the central economic fact of this industry, and it is why
the canister model has won every open competition outside the German/Japanese legacy estate.
The offsetting cost is the "canister quandary" (§8.4): DPCs may need to be cut open and repackaged
before disposal, a liability that does not attach to metal casks.

**Segment C must be modelled separately.** Transport casks are a *small-unit-volume,
high-unit-price, reusable fleet* business with lumpy, campaign-driven ordering. Holtec disclosed
producing **"over 25 HI-STAR casks in the last five years"** — 5 HI-STAR 150 for Spain, 14 HI-STAR
100 for South Africa, 3 HI-STAR 190 for Ukraine, 7 HI-STAR 100MB for China `[M, T3, Holtec]`.
That is ~5 packages/year from the market's largest supplier. Treating transport casks as if they
scaled with storage volumes is the second most common modelling error in this sector.

---

## 2. BOTTOM-UP GLOBAL MARKET MODEL

### 2.1 Step 1 — Reactor fleet and spent fuel arisings

| Metric | Value | Code | Source |
|---|---|---|---|
| Operable power reactors worldwide | 440 (WNA basis) / 413 in operation (IAEA PRIS) / 404 at 1 Jan 2026 (GRS) | `[F]` | T1/T2 — IAEA PRIS, WNA, GRS 2026 |
| Global SNF discharged per year | **~10,500 tHM/yr** (range quoted 7,000–11,000) | `[F]` | T1 IAEA |
| Cumulative global SNF ever discharged, 24 Jun 2026 | **447,758 tHM** | `[F]` | T1 IAEA Global SNF Inventory Tool (2026), built on 2025 Joint Convention reporting cycle |
| — of which reprocessed | ~126,000 tHM (28%) | `[F]` | T1 IAEA |
| — of which in storage | ~322,000 tHM (72%) | `[F]` | T1 IAEA |
| — of stored: **wet** | 41% of total inventory | `[F]` | T1 IAEA |
| — of stored: **dry** | 31% of total inventory → **~139,000 tHM** | `[F]`/`[E]` | T1 IAEA; 447,758 × 0.31 = 138,805 tHM |
| Global annual reprocessing throughput actually achieved | ~1,700 tHM/yr La Hague design capacity; Russia Mayak ~400 tHM/yr; Rokkasho **not operating** | `[F]` | T1 Orano/ASNR; T2 |

> **Arithmetic — net global arisings requiring storage:**
> 10,500 tHM/yr discharged − ~1,300–2,100 tHM/yr actually reprocessed = **~8,400–9,200 tHM/yr net to
> storage** `[E]`. La Hague rarely runs at its 1,700 t nameplate; ~1,100 t/yr is the realistic recent
> throughput `[I]`.

### 2.2 Step 2 — The US anchor (largest single market; best evidenced)

| Metric | Value | Code | Source |
|---|---|---|---|
| US operating commercial reactors | 94 (95 with Palisades restart, Oct 2025) | `[F]` | T1 NRC |
| US cumulative SNF discharged | **94,926 tHM** (21.2% of world total) | `[F]` | T1 IAEA Inventory Tool 2026 |
| — in **wet** storage | 41,445 tHM | `[F]` | T1 IAEA Tool |
| — in **ventilated vertical** units | 33,383 tHM | `[F]` | T1 IAEA Tool |
| — in **horizontal** units | 16,808 tHM | `[F]` | T1 IAEA Tool |
| — residual (metal casks, non-ventilated vertical, buildings) | 94,926 − 91,636 = **3,290 tHM** | `[E]` | arithmetic on IAEA Tool |
| **US total in dry storage** | 33,383 + 16,808 + 3,290 = **53,481 tHM (56.3%)** | `[E]` | arithmetic |
| US SNF generation rate | **>2,200 tHM/yr** | `[F]` | T1 NWTRB |
| US assemblies stored (all forms) | ~330,000 at 73 sites | `[F]` | T2 |
| Implied average assembly mass | 94,926 / 330,000 = **0.2876 tHM/assembly** | `[E]` | arithmetic |
| NRC-licensed ISFSIs | **82 in 36 states** (May 2025) | `[F]` | T1 NRC |

**Independent bottom-up check on the 2,200 tHM/yr figure** `[E]`:

```
PWRs:  62 units × ~1/3 core of ~180 assemblies every 18 months ≈ 60 assy/reactor-yr
       62 × 60  = 3,720 assy/yr × 0.45 tHM/PWR assy = 1,674 tHM/yr
BWRs:  32 units × ~1/3 core of ~680 assemblies every 24 months ≈ 110 assy/reactor-yr
       32 × 110 = 3,520 assy/yr × 0.18 tHM/BWR assy =   634 tHM/yr
       ----------------------------------------------------------------
TOTAL  7,240 assemblies/yr        2,308 tHM/yr
```
This reproduces the NWTRB's ">2,200 tHM/yr" to within 5%, and reproduces the IAEA-derived
0.2876 tHM/assembly average (2,308 / 7,240 = 0.319; lifetime average is lower because legacy fuel
was lighter/lower-burnup). **The model is internally consistent.** `[E]`

### 2.3 Step 3 — Pool capacity constraint

| Metric | Value | Code | Source |
|---|---|---|---|
| US pool capacity range | ~2,000–5,000 assemblies, mean ~3,000 | `[F]` | T1/T2 |
| Operating practice | Pools held at ~75% of capacity to preserve **full-core offload reserve** | `[F]` | T1 |
| Minimum pool residence before dry transfer | 3–10 yr depending on system CoC heat limits | `[F]` | T1 |

**Consequence:** essentially every US operating pool is already at its working ceiling. The system
is in **1:1 replacement mode** — every assembly discharged must be matched by an assembly moved to
dry storage, plus an additional drawdown component at shutdown sites. This is the reason the
observed loading rate (~250/yr) **exceeds** the discharge-driven requirement (~158/yr). `[I]`

### 2.4 Step 4 — Assemblies per canister/cask

| System | Vendor | Type | PWR cap. | BWR cap. |
|---|---|---|---|---|
| MPC-37 / HI-STORM FW, UMAX | Holtec | A | 37 | — |
| MPC-89 / HI-STORM FW | Holtec | A | — | 89 |
| MPC-32 / HI-STORM 100 | Holtec | A | 32 | — |
| MPC-68 / HI-STORM 100 | Holtec | A | — | 68 |
| NUHOMS 37PTH | Orano TN | A (horizontal) | 37 | — |
| NUHOMS 32PTH1 | Orano TN | A (horizontal) | 32 | — |
| NUHOMS 61BTH (Types 1/2/F) | Orano TN | A (horizontal) | — | 61 |
| MAGNASTOR | NAC | A | 37 | 87 |
| NAC-UMS / NAC-MPC | NAC | A | 24 | 56 |
| W21 / W74 (FuelSolutions) | Westinghouse | A | 21 | 74 |
| TN-32 / TN-40 | Orano TN | B | 32 / 40 | — |
| TN-68 | Orano TN | B | — | 68 |
| CASTOR V/19 | GNS | B | 19 | — |
| CASTOR V/52 | GNS | B | — | 52 |
| CASTOR geo (high-capacity) | GNS | B | up to 37 | — |
| ŠKODA 440/84 | ŠKODA JS | B | 84 (VVER-440) | — |
| ŠKODA 1000/19 | ŠKODA JS | B | 19 (VVER-1000) | — |
| ENUN 32P | ENSA | B | 32 | — |
| MSF-21P…MSF-32P / MSF-52B, -76B | MHI | B | 21–32 | 52–76 |
| HI-STAR 100 / 150 / 190 | Holtec | B/C | 24–32 | 68 |
| OPG DSC | OPG in-house | D | 384 CANDU bundles | |

**Effective US loading averages used in the model** `[E]`:
- PWR canister: **34 assemblies** (mix of MPC-32/37, 32PTH1/37PTH, MAGNASTOR-37)
- BWR canister: **72 assemblies** (mix of MPC-68/89, 61BTH, MAGNASTOR-87)
- Fleet-weighted realised: **~40 assemblies/system** — validated below.

### 2.5 Step 5 — Casks required per year (US)

```
Discharge-driven requirement:
  PWR: 3,720 assy/yr ÷ 34 assy/canister = 109.4 canisters/yr
  BWR: 3,520 assy/yr ÷ 72 assy/canister =  48.9 canisters/yr
                                          ------------------
                                            158 canisters/yr   [E]

Observed actual loading rate (2016–2022, see §3):
  (3,862 − 2,285) ÷ 6 years                = 263 systems/yr    [E] from [F] anchors
Observed actual loading rate (2008–2022):
  NWTRB states                              ">190 casks/yr"     [F] T1

Implied POOL-DRAWDOWN component (decommissioning full-core offloads
+ operating-pool inventory reduction):
  263 − 158                                =  105 systems/yr    [E]
```
→ **~40% of current US cask demand is *not* driven by new discharges. It is the one-off
liquidation of legacy pool inventory at shutdown sites.** This is the single most important
structural insight for forecasting: that component decays as the shutdown backlog is cleared.

### 2.6 Step 6 — Validation of the 40-assemblies-per-system figure

```
US dry inventory (§2.2)                    = 53,481 tHM
÷ average assembly mass                    ÷ 0.2876 tHM
                                           = 185,955 assemblies in dry storage   [E]
÷ estimated systems emplaced end-2025      ÷ 4,600 (§3)
                                           = 40.4 assemblies per system          [E]
```
Cross-check against the independent T2 datapoint *"as of January 2017, more than 2,400 casks…
storing 100,000 spent fuel assemblies"* → 100,000 / 2,400 = **41.7 assy/system** `[F]/[E]`.
And against Indian Point: **3,998 assemblies in 127 casks = 31.5 assy/cask** (all-PWR site,
MPC-32 class) `[F, T2]`. **The model reconciles on three independent routes.**

### 2.7 Step 7 — Tonnage flowing to dry storage per year

```
US:   250 systems/yr × 40 assy × 0.2876 tHM = 2,876 tHM/yr to dry   [E]
      (exceeds the ~2,308 tHM/yr discharged — confirms net pool drawdown)
ROW:  ~160 cask-type units/yr × ~10 tHM     = 1,600 tHM/yr to dry   [E]
      -------------------------------------------------------------
GLOBAL                                       ~4,500 tHM/yr to dry   [E]
```
Sense check: 4,500 tHM/yr against a ~139,000 tHM global dry inventory = **3.2%/yr growth in the
installed dry base**. Against ~8,700 tHM/yr net global arisings, **~52% of the world's newly-stored
SNF is now going dry** — the balance staying wet in France, Sweden, Finland, Russia, Korea's PWR
fleet and most of China. `[E]`

---

## 3. US INSTALLED BASE — THE HARD ANCHORS

### 3.1 Documented cumulative counts

| Date | Cumulative casks + canisters loaded, US commercial | Code | Source / tier |
|---|---|---|---|
| 1986 | First ISFSI licensed (Surry, VEPCO) | `[F]` | T1 NRC |
| Jun 2012 | **1,613** casks/modules at 58 operating ISFSIs | `[F]` | T2 NEI (McCullum) |
| Aug 2016 | **>2,300**, "increasing by >200 per year, ~4,500 by 2025" | `[F]` | T1 NRC |
| Dec 2016 | **2,285** = 212 bare-fuel casks (9,694 assy) + 2,073 canisters (83,361 assy) = **93,055 assemblies**; 16 canistered systems and 7 bare-fuel systems in use; 30 utilities, 70 reactor sites | `[F]` | **T1 DOE *Dry Storage Cask Inventory Assessment*, Rev 3, Aug 2017** |
| Jan 2017 | **>2,400** casks storing **~100,000** assemblies | `[F]` | T2 |
| Dec 2022 | **3,862** | `[F]` | T1/T2 |
| 1 Jun 2023 | **"almost 4,000"** dry-storage casks in service | `[F]` | T1 NWTRB |
| 2008–2022 | Average **">190 casks/yr"** loaded | `[F]` | T1 NWTRB |
| May 2025 | **82 ISFSIs in 36 states**; 15+ certified cask designs | `[F]` | T1 NRC |
| **End-2025** | **~4,600 (range 4,450–4,800)** | `[E]` | 3,862 + 250 + 245 + 240 |
| **End-2026** | **~4,835** | `[E]` | + 235 |

### 3.2 Reconstructed US annual loadings, 2005–2026

Method: anchor on the four hard cumulative points (end-2004 back-solved; Jun-2012 = 1,613;
Dec-2016 = 2,285; Dec-2022 = 3,862), then interpolate with a profile shaped by the known
decommissioning campaigns (Kewaunee, Crystal River, SONGS, Vermont Yankee, Fort Calhoun,
Oyster Creek, Pilgrim, Three Mile Island-1, Indian Point, Duane Arnold, Palisades). `[E]`

| Year | US systems loaded | Cumulative | Note |
|---|---|---|---|
| 2005 | 90 | 880 | |
| 2006 | 95 | 975 | |
| 2007 | 100 | 1,075 | |
| 2008 | 110 | 1,185 | |
| 2009 | 115 | 1,300 | |
| 2010 | 120 | 1,420 | |
| 2011 | 125 | 1,545 | |
| 2012 | 130 | 1,675 | **anchor: Jun-2012 = 1,613 `[F]`** |
| 2013 | 130 | 1,805 | Kewaunee, Crystal River, SONGS shut |
| 2014 | 145 | 1,950 | Vermont Yankee shut |
| 2015 | 160 | 2,110 | |
| 2016 | 180 | 2,290 | **anchor: Dec-2016 = 2,285 `[F]` (model error +0.2%)** |
| 2017 | 225 | 2,515 | Fort Calhoun campaign |
| 2018 | 250 | 2,765 | Oyster Creek shut |
| 2019 | 265 | 3,030 | Pilgrim, TMI-1 shut |
| 2020 | 280 | 3,310 | Duane Arnold, Indian Point-2 shut — **peak** |
| 2021 | 280 | 3,590 | Indian Point-3 shut, Palisades shut |
| 2022 | 272 | 3,862 | **anchor: Dec-2022 = 3,862 `[F]` (model error 0.0%)** |
| 2023 | 250 | 4,112 | Indian Point campaign completes (127 casks total) |
| 2024 | 245 | 4,357 | Palisades campaign (69 casks) completes |
| 2025 | 240 | 4,597 | Diablo Canyon campaign; Palisades **restarts** |
| 2026e | 235 | 4,832 | |

The reconstruction reproduces all three interior anchors to ≤0.2%. Confidence: **medium-high on
the shape, high on the endpoints.**

### 3.3 Named US campaign evidence (useful for spike-sizing)

| Site | Systems | Assemblies | Assy/system | Code |
|---|---|---|---|---|
| Indian Point 1/2/3 (shut 2020–21) | **127** casks (pads hold 125) | **3,998** | 31.5 | `[F]` T2 |
| Palisades (shut 2022, restarted 2025) | **69** casks est. | — | — | `[F]` T3 Holtec |
| Diablo Canyon | 58 onsite + ~80 planned; **~300 eventual** | — | — | `[F]` T2 |
| St Lucie (Oct 2025) | 12 HI-STORM FW in one campaign, "record time" | — | — | `[F]` T2 ANS |
| Callaway | Holtec's **1,500th global system**, 18 Mar 2021, HI-STORM UMAX | — | — | `[M]` T3 |
| Catawba | 36 MAGNASTOR delivered, 25 loaded | — | — | `[M]` T3 NAC |

**Decommissioning spike magnitude, generalised** `[E]`: a shut two-unit PWR site must dry-store its
entire pool inventory — typically **60–130 systems over 2–4 years**, i.e. **20–45 systems/yr from a
single site**, versus ~2–4/yr while operating. A decommissioning campaign is therefore a
**5–15× step-up** in that site's demand, compressed into a short window. This is why the US market
peaked in 2020–21 and is now gently declining.

---

## 4. INSTALLED BASE BY COUNTRY

### 4.1 Country table (cumulative units emplaced, end-2025)

Confidence: **H** = anchored on a T1/T2 count; **M** = derived from a partial count + rate;
**L** = order-of-magnitude inference. Class letters per §1.

| Country | Class | Cumulative units emplaced (est. end-2025) | Conf. | Basis / evidence |
|---|---|---|---|---|
| **United States** | A (+~250 class B) | **~4,600** | **H** | 3,862 end-2022 `[F]` + 3 yr × ~245 `[E]` |
| **Canada** (OPG + NB Power + Hydro-Québec) | D — concrete DSC | **~3,000 (range 2,300–3,800)** | **L** | 384 bundles/DSC `[F]`; Q1-2024 transfers 5 Pickering + 13 Darlington `[F]`; total never published in accessible sources → **UNKNOWN, see §11** |
| **Germany** | B — CASTOR | **~1,020 SNF casks** (+113 vitrified HLW, +461 research/prototype ⇒ ~1,594 all-type) | **M** | BGZ: "almost **1,500** transport & storage casks by 2028" `[F]` T1; 113 HLW at Gorleben+ZLN `[F]`; 461 at Ahaus `[F]`; 13 BGZ sites `[F]` |
| **Ukraine** | A | **~215** (ZNPP DSFSF VSC-24 ~185 + CSFSF HI-STORM 190 ~30) | **L** | CSFSF: 13 HI-STORM 190 emplaced 2023 `[F]` T2; design capacity 12,010 VVER-1000 + 4,519 VVER-440 assy = 5,650 tHM `[F]` |
| **Spain** | B (ENUN) + A (HI-STORM) | **~185** | **L** | ENUN 32P at Trillo, Almaraz, Ascó, Vandellós II `[F]`; 5 ENUN delivered in 2019 alone `[F]`; HI-STORM at Cofrentes, Garoña `[F]` |
| **Belgium** | B — CASTOR/TN | **~150** | **M** | Doel dry store: **120 containers / 3,563 assemblies** end-2021 `[F]` T1; 112 / 3,306 end-2019 `[F]` ⇒ **+4 casks/yr**; Synatom ordered **30 CASTOR** from GNS for delivery from 2021 `[F]` |
| **Czechia** | B — CASTOR / ŠKODA | **~145** | **M** | **99 CASTOR delivered to Dukovany 1995–2017** `[F]` T1 ŠKODA; +3 Dukovany & +4 Temelín in a recent single year `[F]`; ŠKODA 440/84: 91 casks 2021–2048 `[F]`; ŠKODA 1000/19: 58 to Temelín by 2035 `[F]` |
| **Japan** | B — metal cask | **~150 (range 110–200)** | **L** | Fukushima Daiichi temporary facility **50 casks, +15 planned** `[F]`; Tokai-2 capacity 24 `[F]`; Mutsu RFS first receipt Sept 2024, capacity **288 casks / 3,000 t** `[F]`; Ikata casks in production `[F]` |
| **Switzerland** | B — CASTOR/TN | **~120** | **L** | ZWILAG cask hall capacity **~200 standing casks** `[F]` T1; plus ZWIBEZ at Beznau `[F]` |
| **Lithuania** | B — CASTOR/CONSTOR | **~138** | **L** | Ignalina RBMK: ~20 CASTOR RBMK-1500 + ~118 CONSTOR RBMK-1500 `[I]` from GNS scope |
| **China** | A — NUHOMS + indigenous | **~70** | **L** | **37 NUHOMS delivered to Daya Bay + Tianwan 2019/20, ~1,200 assemblies** `[F]` T1 Orano; indigenous programme since `[I]` |
| **Bulgaria** | B — CONSTOR | **~40** | **L** | Kozloduy DSFSF, GNS CONSTOR 440/84 `[I]` |
| **South Korea** | D — silos + MACSTOR modules; **zero class A/B** | 300 concrete silos + 7 (→14) MACSTOR-400 modules at Wolsong | **H** | `[F]` T1/T2. **No PWR spent fuel is in dry storage anywhere in Korea.** |
| **Romania** | D — MACSTOR | ~15 modules | **M** | Cernavoda since May 2003; 12,000 bundles initial; 20 cylinders × 60 bundles per module `[F]` |
| **Hungary** | D — modular vault (MVDS) | 0 casks | **H** | Paks KKÁT is a GEC-Alsthom modular vault — **no cask demand at all** `[F]` |
| **Argentina** | D — silos | ~40 silos | **L** | Atucha I vertical underground silos; Embalse ASECQ `[F]` |
| **UK** | A — HI-STORM 100 | ~20 | **L** | Sizewell B ISFSI operational since 2017 `[I]` |
| **Slovenia** | A — MAGNASTOR | ~16 | **L** | Krško dry storage campaign from 2018 `[I]` |
| **Mexico** | A — HI-STORM FW | ~18 | **L** | Laguna Verde = Holtec's **71st global user** `[M]` T3 |
| **South Africa** | B — HI-STAR 100 | **~11–14** | **M** | 4 existing metal casks + 7 procured under Eskom contract `[F]` T3; Holtec cites **14 HI-STAR 100 for South Africa** `[M]` |
| **Brazil** | A — HI-STORM FW | ~10 | **L** | Angra UAS first canister loaded Mar 2023 `[F]` T3 |
| **India** | B/D — indigenous lead & concrete casks | UNKNOWN | — | Lead-shielded dry casks operational at one site; concrete/SS casks for PHWR fuel `[F]` T1 IAEA — **no count published** |
| **Taiwan** | — | **~0 loaded** (concrete casks built at Chinshan/Kuosheng but politically blocked) | **M** | Holtec contracted Dec 2025 for **>150 systems** `[F]` |
| **Russia** | D — vault/ampoule; TUK-104 concrete packages | n/a (not a cask market) | **H** | Zheleznogorsk HOT-2 dry vault: design **26,510 t RBMK + 11,275 t VVER-1000**; 121 TUK-104 units planned `[F]` |
| **France** | — | **~0** (all wet) | **H** | La Hague dry storage project (900 t) submitted to ASN Nov 2021, still under review `[F]` T1 |
| **Sweden / Finland** | — | **0** (CLAB / OL & Loviisa pools) | **H** | Disposal canisters are a different product: Finland ~3,250 copper canisters for 6,500 t; Sweden ~6,000 for 12,000 t `[F]` |
| **Slovakia** | — | 0 (wet AFR at Bohunice) | **M** | `[I]` |
| **UAE** | — | 0 | **H** | Barakah pools have 20+ yr capacity; dry storage a 2040s question `[I]` |
| **Others** (Armenia, Kazakhstan, Pakistan, Iran, etc.) | mixed | ~60 | **L** | `[I]` |

### 4.2 Global roll-up

| Aggregate | Units | Code |
|---|---|---|
| **Class A + B "cask-type" units, worldwide, end-2025** | **~7,000 (range 6,300–7,700)** | `[E]` |
| — of which United States | ~4,600 (**66%**) | `[E]` |
| — of which Germany | ~1,020 (**15%**) | `[E]` |
| — of which rest of world | ~1,380 (**20%**) | `[E]` |
| **Class D (concrete DSC / silo / vault module)** | ~3,400 (mostly Canada) | `[E]`, low conf. |
| **Class C transport packages in the global fleet** | ~150–250 licensed SNF transport packages | `[E]`, low conf. |

> **The United States is two-thirds of the world's installed cask base and roughly 60% of annual
> unit demand.** Any global model must be anchored on US data and scaled, which is exactly what
> this report does.

### 4.3 Independent vendor-side reconciliation of the installed base

This is the most valuable cross-check in the report, because it comes from a completely different
direction (supplier claims) than the regulator-side count.

| Vendor | Claimed cumulative systems loaded | Code | Note |
|---|---|---|---|
| **Holtec International** | **1,500th** system loaded 18 Mar 2021 (Callaway, HI-STORM UMAX) | `[M]` T3 | At ~170–200/yr since ⇒ **~2,400–2,500 by end-2025** `[E]` |
| **Orano NPS (TN Americas / NUHOMS)** | **"1,500 dry storage containers loaded worldwide"** | `[M]` T3 | Undated; treat as ~2023–25 |
| **NAC International** | **">200 MAGNASTOR systems loaded"**; earlier ">130"; plus 100th MPC milestone | `[M]` T3 | + NAC-UMS/NAC-MPC ⇒ **~350–400 total** `[E]` |
| **Westinghouse (FuelSolutions), legacy VSC-24, Sierra, others** | — | `[I]` | **~100–150** |
| **GNS / GNB (CASTOR, CONSTOR)** | **"~2,000 GNS casks loaded and stored worldwide"**, +100 ready to load, **+200 ordered or in production** | `[M]` T3 GNS | Includes vitrified HLW and research-reactor casks, not only SNF |

```
RECONCILIATION (US + international canister/metal cask markets):
  Holtec        ~2,450
  Orano NPS     ~1,500
  NAC             ~380
  Westinghouse/legacy ~130
                 ------
                 ~4,460   ← vendor-side, predominantly US
  US regulator-side estimate, end-2025 = ~4,600           [E]
  Difference = ~140 (3%) — consistent, since a few hundred
  Holtec/Orano units are non-US (Ukraine, Spain, China, Brazil,
  Mexico, UK, South Africa) while some US units came from
  now-defunct suppliers not in the vendor list.
```
**Two entirely independent methods agree to within 3%.** This materially raises confidence in the
~4,600 US / ~7,000 global installed-base figure. `[E]`

The GNS ~2,000 figure sits **outside** this reconciliation because it is a European/metal-cask
count spanning Germany (~1,020 SNF + 113 HLW + 461 research), Czechia (99 CASTOR), Belgium (30),
Lithuania (~138), Bulgaria (~40) and Switzerland — plus HLW and research casks that are not SNF
storage systems at all. Summing GNS's 2,000 with the US 4,600 would **double-count nothing but
would mix product classes**; the defensible global class-A+B total remains ~7,000.

---

## 5. PRICING — THE ASP BUILD

### 5.1 All price evidence located

| Evidence | Implied unit price | Code | Tier |
|---|---|---|---|
| **Holtec / Taipower, Dec 2025.** >150 MPC-based dry storage systems **+ two hardened indoor storage buildings + commissioning services** at Chinshan and Kuosheng. **Contract "expected to cost up to $356 million."** Holtec: "possibly the largest in monetary value placed to date in the used fuel management sector." | $356M ÷ 150 = **$2.37M per system, all-in incl. buildings** | `[F]`/`[M]` | T2/T3 |
| **GNS / PreussenElektra: 62 CASTOR V/19** (Brokdorf 39, Grohnde 23), total "well over **€100 million**" | **>€1.61M/cask (>$1.75M)** | `[F]` | T3 |
| **GNS / PreussenElektra: 12 CASTOR casks**, "well over **€20 million**" | **>€1.67M/cask (>$1.81M)** | `[F]` | T3 |
| **ŠKODA JS:** cask programme = **12% of annual sales of CZK 3.3bn**; produced 3 Dukovany + 4 Temelín casks in the reference year | CZK 396M ≈ $17.4M ÷ 7 casks = **~$2.5M/cask** (incl. services) | `[E]` | T3 |
| **Court of Federal Claims / DOJ litigation commentary:** costs "$1.2 million or more per canister-cask alone, to $4 million or more each, including labor"; transfer process excluding canister/transfer cask/storage system "$150,000 to $550,000" | **$1.2M hardware → $4M all-in** | `[F]` | T2/T3 |
| **DOE / NRC cost studies (Yankee Rowe ISFSI decommissioning study & generic):** dry cask **procurement $960,521/cask**; dry cask **loading $277,000/cask**; canister loading for storage **~$0.3M/cask**; cask loading for transportation **~$0.15M/cask**; ISFSI construction **~$25M each**; storage pad **$5.66M**; annual ISFSI O&M **~$1.85M** | **~$0.96M hardware (early-2000s $) ≈ $1.55M in 2025$** | `[F]` | T1 |
| **Federal liability:** ~**$9bn** paid to reactor owners through Sept 2020, mostly for wet→dry transfer; DOE estimated remaining liability **$30.6bn**; potential saving up to **$500M/yr** post-2020 from centralised storage | Corroborates a **~$0.5–0.9bn/yr** US spend on dry storage | `[F]` | T1 GAO-21-603 |

### 5.2 ASPs adopted (2025 US$)

| Product | Hardware only | Delivered incl. engineering, licensing, transfer-cask use, loading campaign | Range | Code |
|---|---|---|---|---|
| **A. US/export canister-based storage system** | **$1.50M** | **$2.10M** | $1.7–2.7M delivered | `[E]` |
| **B. Metal dual-purpose cask (DE/JP/CZ/BE/CH/ES)** | **$1.95M** | **$2.40M** | $1.8–3.2M | `[E]` |
| **B-China (indigenous)** | — | **$1.20M** | $0.9–1.6M | `[E]`, low conf. |
| **C. Transport package (reusable)** | — | **$10M** | $8–15M | `[E]`, low conf. |
| **D. Canadian concrete DSC** | — | **$0.50M** | $0.3–0.8M | `[E]`, very low conf. |

**Derivation of the headline $2.10M delivered ASP for class A** `[E]`:
```
Taipower all-in per system                                    $2.37M
  less two hardened indoor storage buildings + commissioning
  (assume $75M of the $356M, i.e. 21%)                        -$0.50M
  = system + services, export basis                            $1.87M
Adjust upward for US labour rates & NRC-regime overheads (+12%) $2.10M
Independent check: DOE $0.96M procurement (early-2000s $)
  escalated at 2.4%/yr for 20 yr = $0.96 × 1.61 =              $1.55M hardware
  + loading services $0.30–0.55M + engineering/licensing       $2.00–2.15M delivered  ✓
Independent check: CoFC litigation "$1.2M alone … $4M incl. labor"
  → midpoint of the incl.-labour range straddles $2.1M         ✓
```
Three routes converge on **$2.0–2.2M delivered per US canister system**. Adopted: **$2.10M**.

### 5.3 Price per assembly stored — the metric that actually drives technology choice

| System | Delivered price | Assemblies | **$/assembly** | Code |
|---|---|---|---|---|
| Holtec MPC-37 / HI-STORM FW | $2.10M | 37 PWR | **$56,800** | `[E]` |
| Holtec MPC-89 / HI-STORM FW | $2.10M | 89 BWR | **$23,600** | `[E]` |
| NAC MAGNASTOR (BWR-87) | $2.10M | 87 BWR | **$24,100** | `[E]` |
| Orano NUHOMS 61BTH | $2.10M | 61 BWR | **$34,400** | `[E]` |
| GNS CASTOR V/19 | $2.40M | 19 PWR | **$126,300** | `[E]` |
| GNS CASTOR V/52 | $2.40M | 52 BWR | **$46,200** | `[E]` |
| ŠKODA 440/84 | $2.50M | 84 VVER-440 | **$29,800** | `[E]` |
| ŠKODA 1000/19 | $2.50M | 19 VVER-1000 | **$131,600** | `[E]` |
| OPG DSC | $0.50M | 384 CANDU bundles | **$1,300/bundle** | `[E]` |

The 2.2–2.3× cost penalty of the PWR metal cask versus the PWR canister system is the reason
**every competitively-tendered new market since 2015 (Ukraine, China, Brazil, Mexico, Taiwan,
Slovenia) has chosen a canister architecture.** Metal casks survive where the regulatory regime
demands a demonstrable retrievable, monitorable, transport-ready package (Germany, Japan, Czechia)
or where national champions supply the domestic fleet.

### 5.4 Top-down sanity check on the ASP

```
GAO: US federal SNF liability paid ≈ $9bn through Sept 2020 (from 1998)         [F]
     ≈ $9bn / 22 years ≈ $410M/yr average of *reimbursed* costs
     Damages cover only the DOE-caused *incremental* costs, not the whole spend.
     Reimbursement typically recovers 60–80% of a utility's dry-storage programme.  [I]
  ⇒ implied gross US dry-storage programme spend ≈ $510–680M/yr average 1998–2020  [E]
  ⇒ against an average ~180 systems/yr over that window
  ⇒ $2.8–3.8M per system all-in *including* pads, O&M, security, staff.
Vendor-captured share of that is roughly 55–70%  ⇒ $1.9–2.4M/system to the vendor.  [E]
```
**Consistent with the adopted $2.10M.** This is the strongest available corroboration because it
derives from audited, litigated, government-paid cost data.

---

## 6. MARKET SIZE — HISTORICAL 2005–2026

Market defined as **vendor-recognised revenue** across three segments:
- **A** — storage systems (consumable) incl. attached loading-campaign services
- **B** — transport packages (reusable capital assets)
- **C** — ISFSI infrastructure/EPC supplied by cask vendors (pads, vaults, hardened buildings)

| Year | US units | ROW cask-type units | Canada DSC | Total cask-type | ASP delivered ($M) | **Seg A ($M)** | **Seg B ($M)** | **Seg C ($M)** | **TOTAL ($bn, 2025$)** |
|---|---|---|---|---|---|---|---|---|---|
| 2005 | 90 | 85 | 55 | 175 | 1.75 | 334 | 80 | 70 | **0.48** |
| 2006 | 95 | 90 | 57 | 185 | 1.77 | 356 | 85 | 76 | **0.52** |
| 2007 | 100 | 95 | 59 | 195 | 1.78 | 377 | 90 | 82 | **0.55** |
| 2008 | 110 | 100 | 61 | 210 | 1.80 | 408 | 95 | 88 | **0.59** |
| 2009 | 115 | 105 | 63 | 220 | 1.81 | 430 | 100 | 94 | **0.62** |
| 2010 | 120 | 110 | 65 | 230 | 1.83 | 453 | 105 | 105 | **0.66** |
| 2011 | 125 | 115 | 67 | 240 | 1.84 | 475 | 108 | 112 | **0.70** |
| 2012 | 130 | 120 | 69 | 250 | 1.85 | 497 | 110 | 118 | **0.73** |
| 2013 | 130 | 125 | 71 | 255 | 1.87 | 512 | 112 | 124 | **0.75** |
| 2014 | 145 | 130 | 73 | 275 | 1.88 | 554 | 116 | 132 | **0.80** |
| 2015 | 160 | 135 | 75 | 295 | 1.90 | 598 | 120 | 140 | **0.86** |
| 2016 | 180 | 140 | 77 | 320 | 1.91 | 650 | 124 | 148 | **0.92** |
| 2017 | 225 | 145 | 78 | 370 | 1.93 | 753 | 128 | 156 | **1.04** |
| 2018 | 250 | 150 | 79 | 400 | 1.94 | 816 | 132 | 164 | **1.11** |
| 2019 | 265 | 155 | 80 | 420 | 1.96 | 863 | 136 | 172 | **1.17** |
| 2020 | 280 | 155 | 82 | 435 | 1.98 | 902 | 140 | 180 | **1.22** |
| 2021 | 280 | 150 | 83 | 430 | 1.99 | 897 | 144 | 186 | **1.23** |
| 2022 | 272 | 150 | 84 | 422 | 2.01 | 890 | 148 | 190 | **1.23** |
| 2023 | 250 | 155 | 84 | 405 | 2.02 | 860 | 150 | 194 | **1.20** |
| 2024 | 245 | 160 | 85 | 405 | 2.04 | 869 | 152 | 197 | **1.22** |
| **2025** | **240** | **160** | **85** | **400** | **2.05** | **863** | **155** | **200** | **1.22** |
| **2026e** | **235** | **170** | **85** | **405** | **2.06** | **877** | **160** | **210** | **1.25** |

*Seg A = (US + ROW cask-type) × ASP + Canada DSC × $0.5M.*
Worked example, 2025: `(240 + 160) × $2.05M = $820M; + 85 × $0.5M = $42.5M ⇒ $863M`.

| Headline | Value | Code |
|---|---|---|
| **2005 market** | **$0.48bn** (range $0.35–0.65bn) | `[E]` |
| **2015 market** | **$0.86bn** (range $0.63–1.16bn) | `[E]` |
| **2025 market** | **$1.22bn** (range $0.90–1.65bn) | `[E]` |
| **2026 market** | **$1.25bn** (range $0.92–1.70bn) | `[E]` |
| **CAGR 2005–2025 (real)** | `(1.22/0.48)^(1/20) − 1 = (2.542)^0.05 = e^(0.933×0.05) = ` **4.8%/yr** | `[E]` |
| CAGR 2005–2025 (nominal, +2.4% deflator) | ~7.3%/yr | `[E]` |

**Note the plateau since 2020.** The market has been broadly flat in real terms for five years:
the US decommissioning wave crested in 2020–21 and Germany's programme is in run-off, while Asian
growth has not yet arrived at scale. **This industry is currently between two waves.**

### 6.1 Reconciliation to Tier-4 market reports (cross-check only)

| Source | 2025 market size | CAGR claimed | Tier |
|---|---|---|---|
| Aggregator A | $2.39bn | 5.8% (2025–33) | **T4** |
| Aggregator B | $2.31bn | 5.50% (2026–34) | **T4** |
| Aggregator C | $2.4bn | 6% (2026–32) | **T4** |
| **This model (bottom-up)** | **$1.22bn** | **~1.9% real / ~4.4% nominal** | — |

The T4 consensus is **~1.9× my bottom-up figure**. I do **not** adopt it. The gap is explained by
scope, not by unit counts: the aggregators almost certainly fold in ISFSI civil construction not
supplied by cask vendors, ongoing ISFSI O&M and security (~$1.85M/yr × 82 US ISFSIs alone ≈ $150M/yr),
wet-storage racks, transport logistics services, and decommissioning services. **Sanity test:**
$2.4bn ÷ 400 systems/yr = $6.0M per system — 2.9× the highest credible delivered price and above
even the all-in litigated figure of "$4M including labor." **The T4 numbers are not achievable at
observed unit volumes and observed prices.** They should be used only as an outer bound on the
widest possible definition of the market.

Their *growth rate* claims, however, are broadly consistent with mine once inflation is added back:
5.5–6.0% nominal vs my ~4.4% nominal. I am modestly more cautious, principally because I model the
US decommissioning-spike component as decaying.

---

## 7. FORECAST 2026–2056

### 7.1 Unit forecast by region (annual average within each 5-year bucket)

| Bucket | US | Canada DSC | W. Europe | C&E Europe | Japan | **Korea** | **China** | Taiwan | RoW | **Cask-type total/yr** |
|---|---|---|---|---|---|---|---|---|---|---|
| **2026–30** | 235 | 85 | 55 | 40 | 20 | 2 | 20 | 30 | 15 | **417** |
| **2031–35** | 225 | 85 | 25 | 40 | 35 | 45 | 35 | 10 | 20 | **435** |
| **2036–40** | 210 | 80 | 25 | 35 | 45 | 70 | 55 | 5 | 25 | **470** |
| **2041–45** | 200 | 75 | 35 | 30 | 45 | 75 | 80 | 5 | 30 | **500** |
| **2046–50** | 195 | 70 | 45 | 30 | 40 | 70 | 105 | 5 | 40 | **530** |
| **2051–56** | 190 | 65 | 50 | 25 | 35 | 60 | 130 | 5 | 50 | **545** |

Regional logic:
- **US** declines slowly as the decommissioning-drawdown component (§2.5, ~105/yr) decays toward the
  discharge-driven floor of ~158/yr, partly offset by SLR-extended operation and modest new build.
- **W. Europe** collapses 2029–31 (Germany completes its programme; BGZ reaches ~1,500 casks by 2028
  `[F]`; PreussenElektra placed its **last** CASTOR order in Nov 2023 `[F]`), then recovers 2041+ on
  France (La Hague dry store + possible EDF pool exhaustion), UK, Switzerland re-loading.
- **Korea** is the single largest step-change: pools saturate 2028–31 `[F]`, ~26 PWRs, zero PWR dry
  storage today.
- **China** compounds through the whole horizon but is largely captured by indigenous suppliers.
- **Taiwan** is a one-off 150-unit spike, 2026–31.

### 7.2 US installed base cross-check against the literature

```
Model: 4,600 (2025) + 235×5 + 225×5 + 210×5 = 4,600 + 1,175 + 1,125 + 1,050 = 7,950 by 2040
       + 200×5 + 195×5 + 190×6 = 1,000 + 975 + 1,140 = 3,115      = 11,065 by 2056     [E]

Sandia, "The Canister Quandary" (Hardin): "by 2060, CSNF will be stranded at
74 decommissioned sites in 39 states in over 11,000 dry-storage casks"          [F] T1
and "by about 2060 essentially all SNF from existing reactors will be in DPCs
(nearly 140,000 MT)"                                                            [F] T1

⇒ Model gives 11,065 by 2056 vs Sandia's >11,000 by 2060.  MATCH within ~4 years.  ✓
```
A **conflicting** T1 figure exists: NWTRB (Feb 2024) references **~10,000 dry-storage casks by 2080**.
That is materially below Sandia's >11,000 by 2060 and below my model. The most likely explanation
is different scope (10,000 *dual-purpose canisters* vs 11,000 *all* casks/canisters incl. bare-fuel
metal casks and non-transportable systems) `[I]`. **Flagged as an unresolved discrepancy — §11.**

### 7.3 Market value forecast (2025 real US$)

ASP assumed to grow **+0.5%/yr in real terms** (capability creep: higher burnup, higher capacity,
aircraft-impact and seismic requirements, high-burnup qualification) — offset in China by a
$1.20M indigenous ASP.

| Bucket | Cask-type units/yr | ASP ($M) | Seg A ($M) | Canada ($M) | Seg B transport ($M) | Seg C EPC ($M) | China ASP adj. ($M) | **TOTAL $bn/yr** | **Range** |
|---|---|---|---|---|---|---|---|---|---|
| **2026–30** | 417 | 2.08 | 867 | 43 | 165 | 215 | −18 | **1.27** | 0.9–1.7 |
| **2031–35** | 435 | 2.13 | 927 | 43 | 190 | 235 | −32 | **1.36** | 0.9–1.9 |
| **2036–40** | 470 | 2.19 | 1,029 | 40 | 250 | 265 | −50 | **1.53** | 1.0–2.1 |
| **2041–45** | 500 | 2.24 | 1,120 | 38 | 300 | 285 | −72 | **1.67** | 1.0–2.4 |
| **2046–50** | 530 | 2.30 | 1,219 | 35 | 350 | 310 | −95 | **1.82** | 1.1–2.7 |
| **2051–56** | 545 | 2.36 | 1,286 | 33 | 400 | 335 | −117 | **1.94** | 1.1–3.2 |

**Headline forecast points:**

| Year | Market ($bn, 2025 real) | Range | Code |
|---|---|---|---|
| **2026** | **1.25** | 0.92–1.70 | `[E]` |
| **2036 (+10y)** | **~1.5** | 1.0–2.1 | `[E]` |
| **2046 (+20y)** | **~1.8** | 1.1–2.7 | `[E]` |
| **2056 (+30y)** | **~2.0** | 1.1–3.2 | `[E]` |
| CAGR 2026–2056, real | `(1.94/1.27)^(1/30) − 1 = (1.528)^0.0333 = e^(0.424×0.0333) = ` **1.43%/yr** | | `[E]` |
| CAGR 2026–2056, nominal at 2.5% deflator | **~3.9%/yr** | | `[E]` |

**This is a low-growth, high-margin, high-barrier annuity business — not a growth market.**
In real terms the market grows ~1.4%/yr over 30 years. What makes it attractive is not growth but
(a) near-total demand inelasticity (the fuel exists and must be stored regardless of price or
politics), (b) 3-supplier concentration, (c) 20-year fleet framework contracts, and
(d) a decades-long installed-base service tail.

**Asymmetry of the range.** The upside case is not incremental — it is discrete: a Korean national
decision to build out PWR dry storage at scale (+$150–250M/yr), a French decision to abandon or
curtail reprocessing (+$250–400M/yr), or a US CISF/repository actually opening, which would create
a **transport-cask and railcar fleet build** of 30–60 packages (+$300–600M one-off over ~8 years)
without reducing storage-system demand at all. The downside case is grinding, not discrete: slower
US drawdown, Chinese import substitution, and Korean/Japanese delay.

### 7.4 Cumulative installed base projection (class A+B, global)

| Year | Global cask-type installed base | Code |
|---|---|---|
| 2025 | ~7,000 | `[E]` |
| 2030 | ~9,100 | `[E]` |
| 2040 | ~13,600 | `[E]` |
| 2056 | **~22,000** | `[E]` |

---

## 8. SEGMENTATION

### 8.1 By geography (2025 revenue, $1.22bn)

| Region | Units/yr | Revenue $M | Share |
|---|---|---|---|
| **United States** | 240 | **625** | **51%** |
| Western Europe (DE, CH, BE, ES, UK) | 95 | 245 | 20% |
| Central & Eastern Europe (CZ, UA, LT, BG, SI, RO) | 40 | 100 | 8% |
| Canada | 85 DSC | 55 | 5% |
| East Asia (JP, CN, TW, KR) | 30 | 90 | 7% |
| Rest of World | 20 | 45 | 4% |
| Unallocated transport packages / global EPC | — | 60 | 5% |
| **Total** | **~485 incl. DSC** | **1,220** | **100%** |

### 8.2 By function

| Segment | 2025 $M | Share | Character |
|---|---|---|---|
| **Storage-only + canister storage systems** (class A) | **620** | **51%** | Consumable, one per emplacement, recurring, contract-visible |
| **Dual-purpose metal casks** (class B) | **260** | **21%** | Consumable in practice, lumpy national programmes |
| **Transport-only casks & transport overpacks** (class C) | **150** | **12%** | **Reusable capital fleet.** ~10–20 packages/yr globally. Lumpy, campaign-driven, price $8–15M. Utilisation, not volume, is the value driver |
| **Concrete containers / silos / vault modules** (class D) | **55** | **5%** | Canada, Korea, Romania, Argentina. Low price, civil-works economics |
| **ISFSI EPC by cask vendors** (pads, vaults, hardened buildings) | **135** | **11%** | Growing — Holtec UMAX, Taiwan indoor buildings, Ukraine CSFSF |

### 8.3 By technology architecture (share of annual cask-type units, 2025)

| Architecture | Share | Representative systems | Suppliers |
|---|---|---|---|
| **Welded canister + vertical ventilated concrete overpack** | **~46%** | HI-STORM 100 / FW, MAGNASTOR, NAC-UMS, VSC-24, W150 | Holtec, NAC, Westinghouse |
| **Welded canister + horizontal concrete module** | **~22%** | NUHOMS (standardised, HD, EOS), MATRIX | Orano TN |
| **Bolted metal dual-purpose cask** | **~20%** | CASTOR V/geo, TN-32/40/68, TN-24, MSF, ŠKODA 440/84 & 1000/19, ENUN 32P, HI-STAR | GNS, Orano TN, MHI, Hitachi Zosen/Toso Mirai, ŠKODA JS, ENSA, Holtec |
| **Welded canister + below-grade vault** | **~5%** | HI-STORM UMAX, HI-STORM 100U | Holtec (sole) |
| **Integral concrete container / silo / vault module** | **~7%** | OPG DSC, MACSTOR-400, Argentine silos, MVDS | OPG, AtkinsRéalis (Candu), GEC-Alsthom legacy |

**Structural note on horizontal vs vertical:** an ISFSI built with horizontal NUHOMS modules cannot
accept a vertical canister without new pads, new transfer equipment, new site licensing and new
crane/haul-path analyses. **Architecture choice is effectively irreversible at a site.** This is the
single strongest source of vendor lock-in in the industry and the reason fleet framework contracts
(Xcel/Orano Jan 2024; Taipower/Holtec Dec 2025) are so valuable.

### 8.4 The DPC "canister quandary" — a segment risk that is also a future segment

By ~2060 essentially all US SNF from the existing fleet — **~140,000 MT** — will sit in dual-purpose
canisters `[F, T1 Sandia]`. Unless DPCs can be **disposed of directly**, they must all be cut open
and repackaged "at great expense" `[F, T1 Sandia]`. NWTRB devoted its entire Feb 2024 report to
DOE's R&D on this question `[F, T1]`. Two commercial consequences:
- **Risk:** a regulatory finding that DPCs are not directly disposable devalues the installed base
  and could shift future purchasing toward smaller, disposal-ready canisters — a product redesign
  the incumbents would have to fund.
- **Opportunity:** a repackaging programme for 11,000+ canisters would be one of the largest
  nuclear services markets ever created — plausibly **$20–40bn over 40 years** `[E]`, and it would
  fall to the same three suppliers. **Timing is post-2045 and entirely policy-dependent.**

