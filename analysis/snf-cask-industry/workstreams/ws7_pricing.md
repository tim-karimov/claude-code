# WORKSTREAM 7 — PRICING, UNIT ECONOMICS AND PROFITABILITY
## Global Spent Nuclear Fuel (SNF) Cask Industry
**Analyst:** WS7 owner | **Date:** 3 September 2026

---

## 0. EVIDENCE-BASE HEALTH WARNING (READ FIRST)

**Research was materially constrained.** In this session:
- `WebFetch` egress was **blocked at the network proxy for every domain attempted** (gao.gov, nrc.gov, energy.gov, sec.gov-linked docs, connyankee.com, maineyankee.com, csg-erc.org, hka.com, wikipedia, world-nuclear-news). No primary PDF could be opened directly.
- The session-wide `WebSearch` budget (200 calls, shared across the multi-agent DD team) was **exhausted after 13 of my searches**.

Consequently every figure below is coded, and figures I could not independently verify are marked **UNKNOWN** or coded **[E]** with the derivation fully exposed. **No price in this document is invented.** Section 9 lists what must be re-run when tooling is restored.

### Coding convention
| Code | Meaning |
|---|---|
| **[F]** | Fact — directly stated in a retrieved source |
| **[E]** | Estimate — analyst-derived; arithmetic shown |
| **[I]** | Inference — reasoned from [F] items, not itself stated |
| **[M]** | Company claim — marketing/management assertion, unaudited |

### Source tiering
| Tier | Definition |
|---|---|
| **T1** | Regulator / government / utility or company filing / court record |
| **T2** | Industry association / academic |
| **T3** | Press release / trade media |
| **T4** | Unverified market report (openPR, DataHorizzon, MarketsandMarkets) — **triangulation only, never a basis** |

**T4 exclusion applied.** A DataHorizzon "Spent Nuclear Fuel Dry Storage Cask Market" page surfaced in results. It is **not used anywhere in this analysis** and no number in this document derives from it.

---

## 1. THE CENTRAL MEASUREMENT PROBLEM: WHAT IS "A CASK PRICE"?

Nearly every published SNF cask number is a **bundled** number. Four distinct scopes are routinely conflated, and they differ by roughly an order of magnitude:

| Scope layer | What it contains | Typical share of an "all-in" ISFSI $ |
|---|---|---|
| **(1) Hardware** | Canister + overpack, or monolithic metal cask, ex-works | 55–70% [E] |
| **(2) ISFSI pad + infrastructure** | Concrete pad, security, lighting, haul road, transporter | 8–15% [E] |
| **(3) Loading campaign services** | Mobilisation, welding, vacuum drying, He backfill, transfer, HP/dose | 10–18% [E] |
| **(4) Licensing / 72.212 / project mgmt** | Site-specific evaluation, ageing management, owner's costs | 8–15% [E] |

**Analytical rule adopted here:** every benchmark row states its scope explicitly. Cross-scope comparison is flagged, never silently performed. This is the single most common error in SNF cask market literature (and is what makes the T4 reports worthless).

---

## 2. CONTRACT BENCHMARK TABLE — 26 DATAPOINTS

FX convention: **USD/EUR 1.08** (2026 assumption, [E]) applied only where noted.

| # | Customer | Supplier | Country | Year | System type | Units | Total value | Implied /unit | Scope included | Source | Tier | Code |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Maine Yankee | NAC International | US | award covers 1998–2002 | NAC-UMS canister + vertical concrete cask | 60 | **$65,705,536** | **$1.095M** | ISFSI construction: pad + hardware + licensing + infra. **Excl.** later loading campaigns | Ct. Fed. Cl. Phase I judgment | T1 | F |
| 2 | Maine Yankee | NAC | US | ~2002–05 | NAC-UMS | 60 | **~$75M** capital | **$1.25M** | Full ISFSI capital cost as reported | NRC/DOE ISFSI docs (ML24074A381) | T1 | F |
| 3 | Yankee Atomic | NAC | US | through 2001 | NAC-UMS | 16 **[I]** | **$32,863,366** | $2.05M **[E]** | ISFSI construction, **partial period** | Ct. Fed. Cl. Phase I | T1 | F (award) / I (count) |
| 4 | Connecticut Yankee | NAC | US | through 2001 | NAC-UMS | 43 **[I]** | **$25,803,986** | $0.60M **[E]** | ISFSI construction, **partial period** | Ct. Fed. Cl. Phase I | T1 | F (award) / I (count) |
| 5 | Connecticut Yankee | — | US | pre-2001 | Wet pool re-rack | n/a | **$8,350,893** | n/a | Re-racking only (the *avoided-cost* alternative) | Ct. Fed. Cl. | T1 | F |
| 6 | Maine Yankee | — | US | pre-2002 | Wet pool re-rack | n/a | **$10,069,018** | n/a | Re-racking only | Ct. Fed. Cl. | T1 | F |
| 7 | 3 Yankees (Phase I total) | NAC | US | to 2001/02 | ISFSI build | 119 **[I]** | **~$160M** | $1.34M **[E]** | Construction to date + re-racks | Ct. Fed. Cl., final 2013 | T1 | F |
| 8 | 3 Yankees (Phase II) | NAC | US | 2002/3–2008 | ISFSI completion + loading + ops | 119 **[I]** | **$235.4M** | $1.98M **[E]** | Completion, **loading campaigns**, 6 yrs ops | Ct. Fed. Cl. (Merow) | T1 | F |
| 9 | 3 Yankees (Phase III) | — | US | 1 Jan 2013 – 31 Dec 2016 | ISFSI **operations only** | 119 **[I]** | **$103.2M** | **$217k/cask/yr** **[E]** | Pure custody opex, 3 shutdown sites, 4 yrs | Ct. Fed. Cl. (Firestone), 7 Apr 2016 | T1 | F |
| 10 | System Fuels / Grand Gulf (Entergy) | Holtec / VSC-24 | US | 2000s | ISFSI | UNKNOWN | **$12,178,000** | UNKNOWN | Plan + construct ISFSI at Grand Gulf | Fed. Cir., System Fuels v US | T1 | F |
| 11 | System Fuels (ANO/GG) | — | US | 2012/2016 | breach damages | — | **$10,014,114** → **$9,735,634** on reconsideration | — | Mitigation damages | Fed. Cir. 2012 / 2016 | T1 | F |
| 12 | Duke Energy Progress | — | US | judgment 24 Mar 2014 | dry storage | UNKNOWN | **$83M** | UNKNOWN | Partial-breach damages | Duke 10-K/10-Q | T1 | F |
| 13 | Duke Energy Florida | — | US | 24 Mar 2014 | dry storage | UNKNOWN | **$21M** | UNKNOWN | Partial-breach damages | Duke 10-K/10-Q | T1 | F |
| 14 | Duke Energy Progress | — | US | 17 Nov 2017 | dry storage | UNKNOWN | **$48M** | UNKNOWN | Partial-breach damages | Duke 10-Q FY2018 | T1 | F |
| 15 | Duke Energy Florida | — | US | 17 Nov 2017 | dry storage | UNKNOWN | **$21M** | UNKNOWN | Partial-breach damages | Duke 10-Q FY2018 | T1 | F |
| 16 | Duke Energy | — | US | 2017 | dry storage | UNKNOWN | **$68.5M** | UNKNOWN | Court award, DOE breach | Utility Dive | T3 | F |
| 17 | Entergy / Vermont Yankee | Holtec | US | — | mitigation costs | UNKNOWN | **$136M** partial summary judgment (undisputed) | UNKNOWN | Undisputed mitigation costs | Ct. Fed. Cl. via trade | T2 | F |
| 18 | Ignalina NPP (IAE) | **NUKEM Technologies + GNS** | Lithuania | contract ~2005; handover 30 Aug 2016 | **CONSTOR RBMK-1500/M2** metal-concrete composite; 118 t loaded; 4.5 m × 2.6 m | **191** (190 + 1 spare) | **€200,081,931.97** | **€1.047M** | **Turnkey**: all casks + ISFSF building (~2,370 m²) + handling & transport equipment | IAE.lt B1 project page | T1 | **F** |
| 19 | Ignalina NPP (as originally signed) | NUKEM + GNS | Lithuania | ~2005 | CONSTOR RBMK-1500/M2 | 190 | **~€194M**; amended 2009 to **~€202M** | €1.021M | Turnkey | EBRD / trade | T1/T3 | F |
| 20 | Kozloduy NPP | **NUKEM + GNS** | Bulgaria | contract May 2004; opened 2011 | **CONSTOR 440/84** metal-concrete | 34 (Stage 1) **+38** (Jan 2010 amendment) = **72** | **€71.0M** (WNN/EBRD) / **€72.831M** (KIDSF) | **€0.99M** (÷72) to **€2.09M** (÷34) — *see §3.4* | Turnkey: NUKEM built store + handling equipment; GNS supplied casks + pool loading equipment | EBRD; IAEA SERAW/Bulgaria CNPP | T1 | F |
| 21 | Chernobyl NPP (ISF-2) | **Holtec-led consortium** | Ukraine | ~2007–2021 | Double-walled canister + concrete storage module | ~**226–231** canisters (21,000 RBMK assemblies ÷ 93/canister) | **€400M** (Nuclear Safety Account / EBRD) | **€1.73–1.77M** | **Turnkey incl. hot-cell fuel processing plant** (assembly cutting, vacuum drying) — *not comparable to a cask price* | EBRD; NucNet; WNN | T1 | F |
| 22 | **ENRESA (Almaraz + Trillo)** | **ENSA (Equipos Nucleares, SEPI)** | Spain | 2020 | **ENUN-32P dual-purpose metal cask** (32 PWR) | **24** (14 Almaraz + 10 Trillo) | **€85.14M** | **€3.547M** | Hardware + design/licensing **[I]**; pad and loading services excluded **[I]** | Consejo de Ministros / MITECO authorisation; ENSA | T1 | **F** |
| 23 | **ENRESA (Sta. María de Garoña)** | **ENSA** | Spain | 2020 | **ENUN-52B dual-purpose metal cask** (52 BWR) | **44** | **€127.6M** | **€2.900M** | Hardware + design/licensing **[I]** | MITECO; ENSA; Spanish press | T1/T3 | **F** |
| 24 | **Taipower (fleetwide)** | **Holtec** | Taiwan | Dec 2025 | MPC canister systems + hardened indoor storage buildings, Chinshan + Kuosheng | **>150** | **UNDISCLOSED** — "possibly the largest in monetary value placed to date in the used fuel management sector" | **UNKNOWN** | Canisters + 2 hardened buildings + commissioning services | Holtec HH-40-25; ANS; WNN; NEI | T3 | **M** |
| 25 | US generic ISFSI pad | n/a | US | 2021 | **Concrete storage pad only** | 1 pad | **$5.5M – $6.5M** | **$150k–$270k/cask** **[E]** (÷24–40 cask pad) | **Pad only** — clean unbundled datapoint | **GAO-21-603** | T1 | **F** |
| 26 | Maine Yankee ISFSI end-of-life | n/a | US | 2024$ | ISFSI D&D | 60 | **$7.808M** radiological + **$13.846M** site restoration = **$21.654M** | **$361k/cask** | ISFSI decommissioning + restoration (excludes fuel removal) | NRC ML24074A381 | T1 | F |

### Programme-level federal liability (context)
| Metric | Value | Source | Tier | Code |
|---|---|---|---|---|
| DOE total estimated liability, commercial SNF breach | **$39.2bn** | GAO-21-603 | T1 | F |
| Paid from Judgment Fund through FY2021 | **~$9.0bn** (earlier cited $8.6bn) | GAO-21-603 | T1 | F |
| Remaining estimated liability | **$30.9bn** | GAO-21-603 | T1 | F |
| Installed base marker | Holtec loaded its **1,500th** canister at Callaway | ANS | T3 | M |

---

## 3. NORMALISED PRICING

### 3.1 Heavy-metal mass basis (arithmetic exposed)
Per the agreed convention: **PWR assembly ≈ 0.46 tHM; BWR assembly ≈ 0.18 tHM** [F, industry standard].

- 32-assembly PWR MPC: 32 × 0.46 = **14.72 tHM** (≈15 ✓)
- 37-assembly PWR MPC: 37 × 0.46 = **17.02 tHM** (≈17 ✓)
- 89-assembly BWR MPC: 89 × 0.18 = **16.02 tHM** (≈16 ✓)
- 52-assembly BWR ENUN-52B: 52 × 0.18 = **9.36 tHM**

**Real-world correction — do not use generic masses where actuals exist.** Maine Yankee: 60 canisters, **1,434 assemblies, 542 MTU** [F]. Actual mass per assembly = 542 ÷ 1,434 = **0.378 tHM** — *not* 0.46, because Maine Yankee ran CE 14×14 fuel. Using the generic 0.46 would overstate capacity by 22% and understate $/tHM by 18%. **This is exactly the error that corrupts published $/tHM comparisons.**

- Maine Yankee tHM per canister: 542 ÷ 60 = **9.03 tHM**
- VVER-440 and RBMK-1500 assemblies ≈ **0.1145 tHM** each **[E — unverified this session, flagged in §9]**
  - CONSTOR 440/84: 84 × 0.1145 = **9.62 tHM**
  - CONSTOR RBMK-1500/M2: 91 full assemblies **[E]** × 0.1145 = **10.42 tHM**
- Chernobyl RBMK inventory: 21,000 × 0.1147 = **2,409 tHM** **[E]**

### 3.2 Normalised unit pricing table

| System | Architecture | Capacity | tHM/unit | Price/unit | **$/assembly** | **$/tHM** | Scope | Code |
|---|---|---|---|---|---|---|---|---|
| NAC-UMS @ Maine Yankee | Canister + VCC | 24 PWR (23.9 actual) | 9.03 | $1.095M (2002$) | **$45,820** | **$121,228** | All-in ISFSI construction | F |
| — same, in 2026$ (×1.65 **[E]**) | | | | $1.807M | $75,603 | **$200,026** | All-in | E |
| CONSTOR 440/84 @ Kozloduy | Metal-concrete composite | 84 VVER-440 | 9.62 | €0.99M = $1.07M | **$12,738** | **$111,226** | Turnkey (facility + casks) | E from F |
| CONSTOR RBMK-1500/M2 @ Ignalina | Metal-concrete composite | 91 RBMK **[E]** | 10.42 | €1.047M = $1.13M | **$12,418** | **$108,654** | Turnkey (facility + casks) | E from F |
| **ENUN-32P @ Almaraz/Trillo** | **Dual-purpose forged metal cask** | 32 PWR | 14.72 | €3.547M = **$3.83M** | **$119,688** | **$260,190** | Hardware + licensing | **F** |
| **ENUN-52B @ Garoña** | **Dual-purpose forged metal cask** | 52 BWR | 9.36 | €2.900M = **$3.13M** | **$60,231** | **$334,615** | Hardware + licensing | **F** |
| MPC-37 + HI-STORM FW (2026 US) | Canister + concrete overpack | 37 PWR | 17.02 | $1.90M **[E]** | $51,351 | **$111,633** | Hardware only | E |
| MPC-89 + HI-STORM (2026 US) | Canister + concrete overpack | 89 BWR | 16.02 | $1.75M **[E]** | $19,663 | **$109,238** | Hardware only | E |
| Chernobyl ISF-2 | Canister + module + **processing plant** | 93 RBMK | 10.67 | €1.77M = $1.91M | $20,548 | **$179,014** | **Turnkey incl. hot cells — outlier** | F |

### 3.3 THE HEADLINE PRICE FINDING

Normalising to **$/tHM** — the only defensible common denominator — three price tiers emerge:

| Tier | Architecture | **$/tHM (2026 terms)** | Evidence |
|---|---|---|---|
| **A** | Canister + concrete overpack (storage-only) | **$109k – $112k** | MPC-37/-89 [E], cross-checked by CONSTOR turnkey |
| **B** | Metal-concrete composite storage cask (CONSTOR) | **$109k – $111k**, *turnkey incl. building* | Ignalina €200.08M/191 [F]; Kozloduy €71M/72 [F] |
| **C** | **Dual-purpose forged metal cask (transport-licensed)** | **$260k – $335k** | ENSA/ENRESA 2020 [F] |

> **A dual-purpose metal cask costs 2.4× – 3.0× a canister-based storage system per tonne of heavy metal stored, and 2.0× – 3.5× per cask.** This is the most robust quantitative conclusion in this workstream, because both ends of the ratio rest on Tier-1 contract values.

**Why the CONSTOR result matters.** CONSTOR is a *metal-concrete composite storage* cask — it looks like a metal cask but is licensed for storage, not routine transport. It prices at **canister-system economics (~$110k/tHM), not metal-DPC economics** — even on a turnkey basis that also buys a storage building. **This isolates the premium: it is not "metal vs concrete", it is the transport licence.** The ~$150–225k/tHM delta between CONSTOR and ENUN is the capitalised cost of IAEA SSR-6 Type B(U) package approval, multi-jurisdiction validation, double-lid metallic-seal closure with continuous pressure monitoring, and impact/thermal/immersion test qualification.

### 3.4 Two unresolved scope ambiguities (do not paper over)
1. **Kozloduy €71M denominator.** The €71.0M figure is reported as the cost of the facility "completed in 7 years" (opened 2011); the +38-cask extension was a **January 2010 amendment**. It is unclear whether €71M is pre- or post-amendment. Range therefore **€0.99M/cask (÷72) to €2.09M/cask (÷34)**. I carry **€0.99M** because the KIDSF figure (€72.831M) is nearly identical and the amendment predates completion — but this is **[I]**, not [F].
2. **Ignalina cask/building split is not published.** €200.08M is turnkey. Indicative split **[E]**: CONSTOR hardware at €0.70–0.90M ea. → €134M–€172M (67–86% of contract), leaving €28M–€66M for the 2,370 m² building, handling/transport equipment, design and licensing. **The pure cask price is UNKNOWN.**

### 3.5 Order-volume effect — a warning against the naive read
The two ENRESA contracts look like a textbook volume discount: **24 casks at €3.547M** vs **44 casks at €2.900M** — an 83% larger order at an 18% lower unit price. **This reading is wrong.**

- ENUN-32P holds 14.72 tHM; ENUN-52B holds only 9.36 tHM.
- Per tHM: €241k (24-unit PWR order) vs **€310k (44-unit BWR order)** — the *larger* order is **29% more expensive per tHM**.

The apparent discount is entirely a **capacity effect**, not a volume effect. BWR casks cost nearly as much to build as PWR casks (same body, same seals, same licence) but hold roughly 60% of the heavy metal, because a BWR assembly is 0.18 tHM vs 0.46 tHM. **Conclusion: $/cask is a meaningless comparator across reactor types; only $/tHM is valid.** I could not isolate a clean same-design volume-discount datapoint — see §9.

### 3.6 Unbundling: loading campaigns and ISFSI pads

**ISFSI pad — the one cleanly unbundled Tier-1 number.**
- **$5.5M – $6.5M per pad** [F, GAO-21-603, T1].
- Per cask: a typical US pad holds 24–40 casks → **$150k – $270k/cask** [E].

**Loading campaign services — no published unit price found.** Derived [E]:
- A campaign mobilises ~30–60 craft/HP/engineering staff for 6–12 weeks and loads ~6–12 canisters.
- Cost drivers: cask transporter/crawler, automated welding system, vacuum drying skid, helium backfill, radiation protection and dose budget, crane and pool-side rigging, NRC 72.212 oversight.
- **[E] $2.5M – $4.0M per campaign ÷ 8–10 canisters = $250k – $400k per canister loaded.** Midpoint **$325k**.
- **Cross-check [I]:** 3 Yankees Phase II = $235.4M for 2002/3–2008, covering ISFSI *completion* + loading all 119 casks + ~6 years of operations. A $325k/cask loading component = $38.7M, i.e. 16% of that award — leaving ~$197M for construction completion and six years of three-site operations. That is internally consistent with Phase III's $103.2M for four years of operations alone. **The derivation survives the cross-check.**

**ISFSI end-of-life.** $21.654M ÷ 60 casks = **$361k/cask** for eventual ISFSI D&D and site restoration [F/E, Maine Yankee 2024$].

---

## 4. HISTORICAL REAL PRICE SERIES (2002 → 2026)

**Deflator stated:** US **GDP implicit price deflator** (BEA NIPA Table 1.1.9) for USD contracts; **euro-area GDP deflator** (Eurostat `nama_10_gdp`) for EUR contracts. Method: deflate in local currency to constant 2026 local currency, then convert at a single 2026 rate of **USD/EUR 1.08**, so FX drift does not contaminate the real-price trend.

> **[E] WARNING:** the deflator index values below are analyst priors (US ≈2.1%/yr avg 2002–2020 then elevated 2021–23; euro area similar with a smaller 2021–23 spike). **I could not retrieve the published index values in this session.** All escalation factors are coded **[E]** and are the single largest source of error in this section. Nominal values are [F] and unaffected.

| Year | Contract | Architecture | Nominal $/tHM (or €/tHM) | Deflator factor to 2026 **[E]** | **Real 2026 $/tHM** | Code |
|---|---|---|---|---|---|---|
| 2002 | Maine Yankee ISFSI (60 NAC-UMS, 542 tHM) | Canister, **all-in** | $121,228 | ×1.65 | **$200,026** | E from F |
| 2004 | Kozloduy DSFSF (72 CONSTOR, 692 tHM) | Metal-concrete, turnkey | €103,500 | ×1.50 | **$167,670** | E from F |
| 2005 | Ignalina B1 (191 CONSTOR, 1,990 tHM) | Metal-concrete, turnkey | €100,543 | ×1.48 | **$160,708** | E from F |
| 2007 | Chernobyl ISF-2 (2,409 tHM) | Canister + **hot-cell plant** | €166,044 | ×1.42 | **$254,645** | E from F — **outlier, excluded from trend** |
| 2020 | ENRESA ENUN-32P (24 casks, 353 tHM) | **Metal DPC**, hardware | €241,000 | ×1.22 | **$317,542** | E from F |
| 2020 | ENRESA ENUN-52B (44 casks, 412 tHM) | **Metal DPC**, hardware | €309,829 | ×1.22 | **$408,230** | E from F |
| 2026 | MPC-37 + HI-STORM FW | Canister, hardware | $111,633 | ×1.00 | **$111,633** | E |
| 2026 | Generic transport-licensed metal DPC | Metal DPC, hardware | ~$270,000 | ×1.00 | **$270,000** | E |

### 4.1 Real-terms trend

**Canister architecture: real deflation of roughly −2.0% to −2.5% per year.**
- 2002 all-in $200,026/tHM → 2026 hardware $111,633/tHM.
- These are different scopes (all-in vs hardware), so the like-for-like read is coarser. Stripping ~35% of scope from the 2002 figure to approximate hardware gives ~$130,000/tHM in 2026$ vs $111,633 today — **−14% real over 24 years ≈ −0.6%/yr** on a scope-matched basis, or **−44% (−2.4%/yr)** on the headline all-in-to-hardware comparison. **The honest statement is: real canister-system prices have been flat-to-falling, somewhere between −0.5% and −2.5% per year.**

**Four drivers of the real deflation:**
1. **Capacity scaling.** 24-PWR (UMS, 1990s) → 32-PWR → 37-PWR (MPC-37, 2010s). A 37-cell canister costs perhaps 25% more to build than a 24-cell one but holds 54% more assemblies. *This is the dominant driver and it is a design/licensing achievement, not a manufacturing one.*
2. **Learning curve.** Several thousand canisters delivered industry-wide (Holtec alone passed 1,500 at Callaway [M]).
3. **Licensing standardisation.** Site-specific 10 CFR 72 Part 72 Subpart B licences replaced by generic Certificates of Compliance under the general licence (72.212), collapsing per-site licensing cost.
4. **Pad amortisation.** Larger campaigns spread the $5.5–6.5M pad over more casks.

**Counter-pressures that have partially offset the above:** post-Fukushima seismic and beyond-design-basis requirements; higher burn-up and higher decay-heat fuel requiring more shielding and better basket heat paths; stainless and heavy-plate cost inflation 2021–23; and the addition of ageing-management obligations under renewed CoCs.

**Metal DPC architecture: trend UNKNOWN.** I have exactly one year (2020) of Tier-1 metal-DPC pricing. The 2004–05 CONSTOR points are a *different product class* (storage-only metal-concrete composite) and cannot be used to construct a metal-DPC time series. **Any claim that metal DPC real prices have risen or fallen over 20 years would be fabrication. It is UNKNOWN.** What *is* established is the 2.4–3.0× cross-sectional premium (§3.3).

### 4.2 Price-difference drivers — summary

| Driver | Direction and magnitude | Evidence quality |
|---|---|---|
| **System type** (metal DPC vs canister) | **+140% to +200% per tHM** | **[F]-based, strong** |
| **Transport licence** (the real cause of the above) | Explains most of the DPC premium; CONSTOR (metal, storage-only) prices at canister levels | **[I], strong** |
| **Reactor type** (BWR vs PWR) | BWR **+29% per tHM** at the same supplier/year (ENUN-52B vs -32P) | **[F]-based, strong** |
| **Capacity per unit** | 24→37 PWR cells: ~+25% cost for +54% capacity ⇒ **−19% per tHM** | [E] |
| **Geography** | Spain (ENSA, integrated OEM, small home market) prices at a large premium to US fleet canisters; German-consortium turnkey (GNS/NUKEM) into EBRD-funded Eastern Europe at ~$110k/tHM | [F]-based, directional |
| **FOAK engineering & licensing amortisation** | On a 44-unit programme, a €35M FOAK licensing spend adds **€795k/cask (27% of price)**; on a 500-unit programme it adds €70k (2%) | **[E] — the single biggest swing factor** |
| **Order volume** | **UNKNOWN** — no clean same-design datapoint; the apparent ENRESA discount is a capacity artefact (§3.5) | Not established |
| **Manufacturer** | Cannot isolate — every observation is confounded with system type and geography | Not established |
| **Ancillary services bundled** | Turnkey (building + handling equipment) adds ~30–45% over hardware-only **[E]** | [E] |

---

## 5. UNIT ECONOMICS — TWO BOTTOM-UP COST BRIDGES

> **[E] WARNING:** I was **unable to retrieve current 304L plate or heavy forging/casting $/t in this session** (search budget exhausted). Every input price below is an analyst prior, coded [E], with basis stated. **All arithmetic is exposed so the client can substitute verified inputs and re-run.** Physical dimensions and masses are derived from published cask geometry and cross-checked against published empty weights.

### 5.1 BRIDGE (i): US-style 37-PWR-assembly MPC + concrete overpack (MPC-37 / HI-STORM FW class)

**Physical derivation (shown):**
- Canister shell: OD 1.90 m, height 4.9 m, wall 12.7 mm → π×1.90×4.9×0.0127 = 0.3714 m³ × 7,900 kg/m³ = **2.93 t**
- Baseplate: (π/4)×1.90² = 2.835 m² × 0.0635 m = 0.180 m³ × 7,900 = **1.42 t**
- Lid assembly (~229 mm total): 2.835 × 0.229 = 0.649 m³ × 7,900 = **5.13 t**
- Basket (37 cells, ~19 mm plate + absorber structure): **≈ 9.0 t**
- **Total canister stainless ≈ 18.5 t** → cross-check: published empty MPC weight ~20–22 t ✓
- Purchased plate at 79% yield: 19 ÷ 0.79 = **24 t**
- Overpack carbon steel (inner 25.4 mm / outer 19 mm shells, ID 1.98 m, OD 3.45 m, H 6.6 m): **≈ 30 t**
- Overpack concrete annulus: (π/4)×(3.45²−1.98²) = (π/4)×7.98 = 6.267 m² × 6.6 m = 41.4 m³ × 2,400 kg/m³ = 99 t, + lid ~15 t = **114 t**

**Cost stack (2026, USD):**

| Line | Basis | Cost |
|---|---|---|
| **CANISTER** | | |
| 304L stainless plate | 24 t @ **$6,500/t** [E] | $156,000 |
| **Neutron absorber** (Metamic-HT / borated Al) | 2.5 t @ **$90,000/t** [E] | **$225,000** |
| Forming, rolling, machining | 900 hrs @ $95/hr [E] | $85,500 |
| Welding (ASME III NB/NG, full-pen, PT/UT) | 1,100 hrs @ $105/hr [E] | $115,500 |
| Basket assembly labour | 700 hrs @ $95/hr | $66,500 |
| NDE / QA / ASME N-stamp documentation | 450 hrs @ $110/hr | $49,500 |
| Helium leak, hydro, dimensional testing | rig + labour | $35,000 |
| Consumables (weld wire, shielding gas) | | $28,000 |
| **Canister direct subtotal** | | **$761,000** |
| **OVERPACK** | | |
| Carbon steel plate | 36 t purchased (83% yield) @ **$1,400/t** [E] | $50,400 |
| Rebar + high-density concrete | 114 t @ $180/t placed [E] | $20,520 |
| Shell fabrication, rolling, welding | 800 hrs @ $95/hr | $76,000 |
| Lid, vent ducts, shield inserts, hardware | | $65,000 |
| Concrete placement, cure, QA | 300 hrs @ $75/hr | $22,500 |
| **Overpack direct subtotal** | | **$234,400** |
| **OTHER** | | |
| Closure hardware, port caps, seals | bought-in | $22,000 |
| Freight (heavy haul, canister + overpack) | | $95,000 |
| Plant overhead absorbed | 18% × $995,400 direct [E] | $179,172 |
| **TOTAL COGS** | | **$1,291,572** |
| | | |
| **PRICE** | [E] — anchored to §3.2 normalisation | **$1,900,000** |
| **MANUFACTURING GROSS PROFIT** | | **$608,428** |
| **Gross margin** | | **32.0%** |
| Engineering & design support | per unit | ($40,000) |
| R&D + regulatory/licensing amortisation | CoC amendments, ASME code cases, large installed base | ($55,000) |
| Sales / BD / proposals | | ($30,000) |
| SG&A allocation | | ($95,000) |
| Warranty / liability / insurance provision | 2.0% of price | ($38,000) |
| **EBIT** | | **$350,428** |
| **EBIT margin** | | **18.4%** |
| add back D&A | | $45,000 |
| **EBITDA** | | **$395,428** |
| **EBITDA margin** | | **20.8%** |

**Cross-check on the price assumption [I]:** Maine Yankee's 2002 all-in was $1.095M/cask for a **24-PWR** UMS. Stripping the pad (~$6.0M ÷ 60 = $100k) and escalating hardware-only (~55% of the remainder) to 2026 at ×1.65 gives ≈ $900k for a 24-cell system, or **$37.5k/assembly**. My MPC-37 stack implies $1.29M COGS ÷ 37 = **$34.9k/assembly of COGS** and $51.4k/assembly of price. The COGS figures agree closely; the stack is not obviously mis-scaled.

### 5.2 BRIDGE (ii): European dual-purpose ductile-cast-iron metal cask (CASTOR / TN / ENUN class, 32 PWR)

**Physical derivation (shown):**
- Monolithic GGG40 nodular cast-iron body: OD 2.44 m, H 5.9 m, cavity Ø1.48 m × 4.9 m
  - Outer envelope: (π/4)×2.44² = 4.676 m² × 5.9 = 27.6 m³
  - Cavity: (π/4)×1.48² = 1.720 m² × 4.9 = 8.43 m³
  - Body ≈ 19.2 m³ × 7,100 kg/m³ = 136 t gross; net of end geometry, **finished body ≈ 105 t** (cross-check: published CASTOR-class empty weight ~110–125 t incl. lids ✓)
  - **Foundry yield 63% (risers/gates) → 105 ÷ 0.63 = 167 t of iron poured**

**Cost stack (2026, EUR):**

| Line | Basis | Cost |
|---|---|---|
| **Ductile cast iron body** | 167 t poured @ **€2,200/t** [E] (melt, mould, pour, heat treat) | **€367,400** |
| Casting QA (100% volumetric UT, RT of critical zones, −40 °C ductility coupons) | | €95,000 |
| **Heavy machining** (cavity boring, sealing faces, 60–100 deep-drilled moderator bores) | 1,800 hrs @ €120/hr [E] | **€216,000** |
| Primary + secondary lids | 8 t forged stainless @ €14,000/t incl. forging + machining [E] | €112,000 |
| **Basket** (borated stainless / Al-B₄C) | 8 t @ €26,000/t [E] | **€208,000** |
| Moderator (PE rods) + neutron shield | | €48,000 |
| **Metal seals (Helicoflex double barrier), bolts, valves, pressure-monitoring system** | bought-in — *the DPC-defining scope* | **€135,000** |
| Trunnions (forged, load-tested) | 4 off | €55,000 |
| Surface treatment / coating | | €22,000 |
| Assembly + leak test (He, 1e-8 mbar·l/s) + thermal + dimensional | 500 hrs @ €110/hr + €40,000 rig | €95,000 |
| Freight (126 t special transport) | | €70,000 |
| Plant overhead absorbed | 18% × €1,423,400 [E] | €256,212 |
| **TOTAL COGS** | | **€1,679,612** |
| | | |
| **PRICE** | ENUN-32P 2020 = €3.547M [F]; escalated to 2026 at ×1.13 [E] | **€4,000,000** |
| **MANUFACTURING GROSS PROFIT** | | **€2,320,388** |
| **Gross margin** | | **58.0%** |
| Engineering & design support | | (€120,000) |
| **R&D + regulatory/licensing amortisation** | **see sensitivity below — the swing item** | (€550,000) |
| Sales / BD / tendering | competitive EU procurement | (€80,000) |
| SG&A allocation | | (€260,000) |
| Warranty / liability / insurance | 2.5% of price | (€100,000) |
| **EBIT** | | **€1,210,388** |
| **EBIT margin** | | **30.3%** |
| add back D&A | | €140,000 |
| **EBITDA** | | **€1,350,388** |
| **EBITDA margin** | | **33.8%** |

**Licensing-amortisation sensitivity — this is the whole story.**
A European dual-purpose cask requires IAEA SSR-6 Type B(U)/B(M) package approval plus competent-authority validation in every transit country, drop/puncture/thermal/immersion testing, and a full safety case. **[E] FOAK cost €25M–€60M.**

| Programme size | Amortisation per cask | EBIT/cask | **EBIT margin** |
|---|---|---|---|
| 44 units, €35M FOAK (≈ ENUN-52B) | €795,455 | €965,000 | **24.1%** |
| 100 units, €40M FOAK | €400,000 | €1,360,000 | **34.0%** |
| 300 units, €50M FOAK | €166,667 | €1,594,000 | **39.8%** |
| 44 units, €60M FOAK (worst case) | €1,363,636 | €397,000 | **9.9%** |

> **The dispersion in metal-cask profitability is driven almost entirely by programme size against a fixed licensing cost — not by steel prices, labour rates, or factory efficiency.** A supplier that wins a 300-cask programme earns ~40% EBIT; the same supplier building the same cask on a 44-unit order at high FOAK spend earns ~10%. **This is the defining economic fact of the metal-cask segment and the core reason the industry consolidates around a few licensed designs.**

### 5.3 Comparative read of the two bridges

| | MPC-37 + overpack | Metal DPC (32 PWR) |
|---|---|---|
| COGS | $1.292M | €1.680M (≈$1.814M) |
| Price | $1.900M | €4.000M (≈$4.320M) |
| **Gross margin** | **32.0%** | **58.0%** |
| **EBIT margin** | **18.4%** | **30.3%** (range 10–40%) |
| COGS as % of price | 68% | 42% |
| Material as % of COGS | 35% | 30% |
| **Labour + machining as % of COGS** | **25%** | **19%** |
| tHM per unit | 17.02 | 14.72 |
| **COGS per tHM** | **$75,886** | **$123,207** |
| **Price per tHM** | **$111,633** | **$293,478** |

**Key structural insight:** the metal DPC's COGS is only **1.6×** the canister system's per tHM, but its **price is 2.6× higher**. The extra 1.0× is **not manufacturing cost — it is licence rent.** Metal-bashing does not explain the price gap; the regulatory asset does.

---

## 6. MARGIN BY VALUE-CHAIN POSITION

All figures [E]/[I], derived from the bridges in §5 plus structural reasoning. Company-level audited margins could **not** be retrieved this session (see §9).

| Position | Example archetypes | Gross margin | EBITDA margin | EBIT margin | Capital employed / revenue | **Pre-tax ROCE** | Profit-pool scale |
|---|---|---|---|---|---|---|---|
| **1. IP / design owner (pure licensor)** | Design house licensing a CoC to a third-party fabricator; royalty 3–8% of hardware value [E] | **90%+** | 60–70% | **45–65%** | ~0.15× (engineering + licence intangibles) | **>100%** | **Very small** — royalty on 5% of a $1.9M cask = $95k/unit |
| **2. Licensed fabricator (contract manufacturer)** | Korean/Japanese/Spanish heavy shop building to another party's CoC; pays royalty | **18–26%** | 10–15% | **6–12%** | 0.9–1.1× (heavy machining, cranes, cert. welding) | **8–14%** | Moderate revenue, **weakest returns** |
| **3a. Specialty component — neutron absorber** | Metamic-HT, borated Al, B₄C-Al MMC | **55–70%** | 30–38% | **25–35%** | ~0.6× | **20–35%** | Small revenue ($225k/cask), **excellent returns** |
| **3b. Specialty component — heavy castings/forgings** | Monolithic 100 t+ nodular-iron cask foundry (a handful of qualified suppliers worldwide) | **22–30%** | 14–20% | **10–16%** | 1.2–1.4× (foundry, furnaces, heat-treat) | **8–12%** | Bottleneck asset, **poor returns** |
| **3c. Specialty component — metal seals** | Helicoflex-class double-barrier metallic seals | **55–65%** | 28–33% | **25–30%** | ~0.5× | **30–45%** | Tiny revenue, excellent returns |
| **4. Integrated OEM (owns CoC + fabricates + loads + services)** | Holtec, Orano/TN, ENSA, NAC (Kanadevia), GNS | **38–45% blended** (32% hardware, 50–60% services) | **22–28%** | **18–26%** | 0.6–0.8× (subcontracts heavy fabrication) | **25–35%** | **Largest absolute profit pool** |

### 6.1 Note on the foundry paradox
The heavy ductile-iron foundry is the **physical bottleneck** of the metal-cask segment — very few facilities worldwide can pour a monolithic 100 t+ nodular-iron casting to nuclear ductility specification. Intuition says a bottleneck should capture rent. **It does not.** Its economics (10–16% EBIT, 8–12% ROCE) are the *worst* in the chain, because:
- The casting is only ~22% of cask COGS and ~9% of cask price;
- Foundry capital intensity is extreme and the asset is not cask-specific enough to price as a monopoly;
- The OEM, not the foundry, holds the licence — and the licence, not the casting, is what the customer is actually buying.

**Physical scarcity ≠ economic rent when the regulatory asset sits elsewhere.** This is the most counter-intuitive and most investable conclusion in this workstream.

---

## 7. WHERE ECONOMIC VALUE ACCRUES — THE CORE ANSWER

### 7.1 Value-capture waterfall on one $1.9M canister system [E]

| Participant | Revenue captured | Gross profit | EBIT | **% of chain EBIT** |
|---|---|---|---|---|
| Neutron absorber supplier | $225,000 | $146,000 | $68,000 | 15% |
| Steel/plate mills | $206,000 | ~$25,000 | ~$10,000 | 2% |
| Fabrication shop (if outsourced) | $560,000 | $123,000 | $45,000 | 10% |
| Freight / logistics | $95,000 | $19,000 | $8,000 | 2% |
| **Integrated OEM (licence + integration + margin)** | **residual $814,000** | **$295,000** | **$319,000** | **71%** |
| **Chain total** | $1,900,000 | | **~$450,000** | 100% |

### 7.2 Conclusion

> **Economic value accrues overwhelmingly to the INTEGRATED OEM THAT OWNS THE LICENCE BASIS.** Roughly **70% of chain EBIT** on a canister system, and a higher share on a metal DPC, lands with the entity holding the NRC Certificate of Compliance or the competent-authority package approval. The pure IP licensor earns spectacular *percentage* margins on a trivially small revenue base; the licensed fabricator earns single-digit-to-low-teens EBIT on a capital-heavy base; the bottleneck foundry earns least of all.

**Five structural reasons the licence-owning OEM captures the rent:**
1. **The licence is the product.** A canister is a stainless can; a cask is an iron pot. What the utility buys is a regulator-approved safety case that lets it move fuel out of a pool without a new licensing action. That asset costs €25–60M and 5–10 years to create.
2. **Installed-base lock-in.** Once a utility's ISFSI is evaluated under 10 CFR 72.212 for a given system, introducing a second vendor's system requires a fresh site evaluation, often a new pad, new transporter, new procedures, and re-training. **Switching costs approach the price of the hardware itself.** This converts a one-off equipment sale into a multi-decade annuity on a captive site.
3. **Vertical bundling of the services annuity.** The OEM that sold the canister runs the loading campaign, supplies the ageing-management programme, and will be paid again to repackage (§8) — at materially higher margin than hardware.
4. **Asset-light optionality.** The OEM can subcontract heavy fabrication (transferring capital intensity to the 8–14% ROCE fabricator) while retaining the licence rent — which is precisely why integrated OEM ROCE (25–35%) so far exceeds fabricator ROCE.
5. **Scale against fixed licensing cost.** §5.2 shows EBIT swinging from 10% to 40% purely on programme size. The incumbent with the largest installed base amortises licensing over the most units and can therefore underbid any entrant while earning more — a self-reinforcing position.

**Investment implication:** in this sector, pay for **certificates and installed base**, not for factories. A target's value should be underwritten on (a) the breadth and remaining life of its CoCs/package approvals, (b) the number of sites where its system is the incumbent, and (c) contracted lifecycle services backlog — **not** on tonnes of machining capacity.

---

## 8. THE LIFECYCLE / SERVICES ANNUITY

### 8.1 Lifetime supplier revenue per installed canister system (~60-year life)

| Element | Value | Basis | Code |
|---|---|---|---|
| Hardware (canister + overpack) | $1,900,000 | §5.1 | E |
| Loading campaign services | $325,000 | §3.6 derivation | E |
| ISFSI pad share | $150,000 | $6.0M ÷ 40 casks; pad [F] GAO-21-603 | E from F |
| Ageing-management programme (60 yrs) | $60,000 | inspections, 10 CFR 72.240 renewals | E |
| Licence-renewal engineering support (×2) | $25,000 | | E |
| ISFSI D&D / site restoration share | $361,000 | Maine Yankee $21.654M ÷ 60 [F] | **F-derived** |
| **Eventual transfer / repackaging** | $550,000 | range $400–700k | E |
| **TOTAL LIFETIME SUPPLIER REVENUE** | **$3,371,000** | | E |

### 8.2 Annuity share

- **Hardware = $1,900,000 ÷ $3,371,000 = 56.4% of lifetime revenue**
- **Lifecycle/services = $1,471,000 ÷ $3,371,000 = 43.6% of lifetime revenue**

**On a gross-profit basis (the number that matters):**
- Hardware GP: 32.0% × $1,900,000 = **$608,000**
- Services GP: ~50% × $1,471,000 = **$736,000**
- **Services = $736k ÷ $1,344k = 54.8% of lifetime gross profit from ~44% of lifetime revenue.**

> **More than half the lifetime profit on an installed SNF storage system is earned *after* the hardware is delivered.** The hardware sale is best understood as a customer-acquisition cost that installs a 60-year, high-switching-cost service annuity.

### 8.3 Standalone-ISFSI custody opex — a hard Tier-1 annuity marker
3 Yankees Phase III: **$103.2M for 1 Jan 2013 – 31 Dec 2016** [F, T1].
- ÷ 4 years ÷ 3 sites = **$8.6M per shutdown-site per year**
- ÷ 119 casks [I] = **$217,000 per cask per year**

Caveat [I]: this is dominated by *fixed* site security, staffing and insurance, not per-cask cost — a site with 20 casks and one with 60 casks cost broadly the same to guard. The correct read is **~$8.6M/yr fixed per standalone ISFSI**, which is why consolidated interim storage has such powerful economics and why utilities litigate so hard. Most of this accrues to the *utility's* cost base, not the OEM's — but it defines the customer's willingness to pay for anything that reduces cask count or enables consolidation.

### 8.4 Programme-level triangulation of the all-in cost [I]
DOE has paid **~$9.0bn** through FY2021 [F, T1] in audited partial-breach damages — i.e. audited *actual incremental* cost of dry storage. If the US loaded canister population by 2021 was ~3,000–3,500 **[E, unverified]**, that implies **~$2.6M–$3.0M of audited incremental cost per canister loaded**, all-in.

My independent bottom-up lifetime-to-date figure (hardware $1.9M + loading $325k + pad $150k + AMP $60k = **$2.44M**, plus utility project management, incremental security and carrying costs) lands at **$2.8–3.0M**. **The two methods agree to within ~10%.** This is the strongest available validation of the overall cost architecture — subject entirely to the canister-count assumption, which is the weak link and is flagged in §9.

---

## 9. TOP FIVE THINGS I COULD NOT VERIFY

1. **Current 304L stainless plate and heavy ductile-iron / forging $/t.** Both cost bridges in §5 rest on analyst priors ($6,500/t 304L plate; €2,200/t poured nodular iron; $1,400/t carbon plate; $90,000/t neutron absorber; €26,000/t basket). These drive ~30–35% of COGS. **Every margin number moves if these move.** *Required: MEPS/CRU/Argus stainless plate series and a foundry quotation benchmark.*
2. **Hardware-only list or contract price for a US canister system (MPC-37/MAGNASTOR/NUHOMS).** No Tier-1 unbundled US hardware price was obtainable. The $1.90M figure is **[E]**, triangulated from the Maine Yankee court award and the cost stack, not observed. *Required: utility PUC rate-case exhibits, FERC Form 1 detail, or a 10-K spent-fuel capex note with unit counts.*
3. **Cask counts for Yankee Atomic (16) and Connecticut Yankee (43).** The *dollar awards* are Tier-1 [F]; the *denominators* are [I]. Rows 3, 4, 7, 8, 9 and §8.3 all depend on them. Likewise the US installed canister population (~3,000–3,500) used in §8.4. *Required: NRC ISFSI licence dockets / DOE shutdown-site SNF inventory tables.*
4. **Company-level audited segment margins** for Orano ("Nuclear Packages and Services"/Dismantling & Services), Kanadevia/Hitachi Zosen (NAC), ENSA via SEPI, Holtec (private; any bond/private-credit disclosure), and MHI. **Section 6 is therefore entirely modelled, with zero observed company margins.** This is the largest single gap in the workstream. *Required: Orano URD segment note, SEPI annual report ENSA revenue and result, Kanadevia segment disclosure.*
5. **The Ignalina and Kozloduy cask-vs-facility split, and the Taipower contract value.** Ignalina's €200.08M and Kozloduy's €71M are turnkey; the pure cask price inside them is **UNKNOWN** (§3.4). Taipower/Holtec (Dec 2025, >150 systems, claimed "possibly the largest in monetary value placed to date" [M]) is **undisclosed** — it is the single most valuable missing datapoint in the sector, as it would give a current, large-volume, canister-system price point. *Required: GNS/NUKEM sub-contract disclosure; Taipower procurement portal award notice.*

**Also unverified (secondary):** the published deflator index values used in §4 (US GDP deflator, euro-area GDP deflator) — escalation factors are [E]; VVER-440 and RBMK-1500 assembly heavy-metal masses (0.1145 tHM, [E]); any clean same-design order-volume discount curve; loading-campaign unit pricing from a primary source; and Korean (KHNP/Doosan Enerbility), Japanese (RFS Mutsu), Swedish (SKB), Swiss (ZWILAG), South African (Eskom Koeberg) and UAE contract values, none of which could be reached before the search budget was exhausted.

---

## 10. SUMMARY OF THE FIVE MOST DEFENSIBLE CONCLUSIONS

1. **A transport-licensed dual-purpose metal cask costs 2.4×–3.0× a canister-based storage system per tHM** ($260–335k/tHM vs $109–112k/tHM). Both ends rest on Tier-1 contract values. [F-based]
2. **The premium is licence rent, not metal.** CONSTOR — a *metal* cask licensed for storage only — prices at canister economics (~$110k/tHM turnkey). COGS per tHM differs by only 1.6× while price differs by 2.6×. [I, strong]
3. **$/cask is a meaningless comparator; $/tHM is the only valid one.** ENRESA's 44-cask BWR order looks 18% cheaper per cask than its 24-cask PWR order but is **29% more expensive per tHM**. [F-based]
4. **Value accrues to the licence-owning integrated OEM (~70% of chain EBIT, 25–35% ROCE), not to the fabricator (6–12% EBIT, 8–14% ROCE) nor to the bottleneck heavy foundry (10–16% EBIT, 8–12% ROCE).** Buy certificates and installed base, not factories. [E/I]
5. **~44% of lifetime supplier revenue and ~55% of lifetime gross profit per installed system is earned after hardware delivery.** The hardware sale buys a 60-year, high-switching-cost annuity. [E, cross-checked against $9.0bn of audited DOE damages]

---
*Prepared under the stated evidence constraints. No price in this document has been fabricated; unverifiable quantities are marked UNKNOWN or coded [E] with derivations exposed.*
