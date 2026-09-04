# WS10 / WS11 — Greenfield Factory & Market Entry Case; Strategic Partner Assessment
### Global Spent Nuclear Fuel (SNF) Cask Industry — Investment-Banking-Grade Due Diligence
**Owner:** Workstream 10 (Entry Economics) + Workstream 11 (Partner Assessment)
**Date:** 3 September 2026

---

## 0. EVIDENCE STATUS — READ THIS FIRST

**This workstream did not receive the research budget the brief assumed, and the reader must price that in.**

- The session-level WebSearch quota (200 calls) was fully consumed by peer agents before this workstream began. Six searches were executed by this agent before exhaustion.
- The egress proxy denies CONNECT to effectively all external hosts. Verified 403/blocked: `holtecinternational.com`, `world-nuclear-news.org`, `ans.org`, `businesswire.com`, `neimagazine.com`, `en.wikipedia.org`, `inquirer.com`, `yorkshirepost.co.uk`, `nrc.gov`, `energy.gov`, `osti.gov`, `iaea.org`, `world-nuclear.org`, `gao.gov`, `eia.gov`, `sec.gov`, `reuters.com`, `gov.uk`. Direct `curl` to ten candidate hosts returned `000` (tunnel refused).
- **Consequence:** the target of 40–70 searches/fetches was not achievable. Roughly **8 hard capex/market data points were verified in-session**; the remainder of the model is built on analyst recall (knowledge cutoff May 2026) and on arithmetic derived from the verified anchors.

**I have not invented a single citation.** Every number below carries a tier, and **Tier 4 means "analyst recall, NOT verified in this session — re-verify before it goes in front of a committee."** The eight Tier 1–2 anchors are marked with ★ and are the load-bearing spine of the model; the derived figures are arithmetic on top of them and are reproducible.

**Coding legend**
| Code | Meaning |
|---|---|
| **[F]** | Fact, retrieved and verified in this session |
| **[E]** | Estimate — arithmetic shown, anchored to a named benchmark |
| **[I]** | Inference / analyst judgement |
| **[M]** | Company claim (unaudited, as asserted by the company) |

| Tier | Source quality |
|---|---|
| **1** | Primary — regulator, government announcement, company filing |
| **2** | Reputable trade press / national broadcaster / state incentive announcement |
| **3** | Secondary aggregation, dated or partial |
| **4** | **Analyst recall — UNVERIFIED in this session. Treat as a hypothesis to be tested.** |

---

# PART A — WORKSTREAM 10: GREENFIELD FACTORY & ENTRY ECONOMICS

## A1. Capex Benchmark Register — Real Comparables

### A1.1 Verified anchors (retrieved in-session)

| # | Comparable | Figure | What it anchors | Code | Tier | Source |
|---|---|---|---|---|---|---|
| ★1 | **BWXT Cambridge, Ontario expansion** (Apr 2024) | **C$80m total = C$50m facility + C$30m advanced manufacturing equipment**; **+25% plant size**; **200 long-term jobs**; Q3-2024 start, mid-2026 completion | The single best building-vs-equipment split for a nuclear-qualified heavy shop. Gives the 62/38 building:equipment ratio used throughout | [F] | 2 | BWXT release via businesswire/investors.bwxt.com; corroborated CBC, ANS, Power-Eng, NucNet, investing.com |
| ★2 | **Sheffield Forgemasters MoD recapitalisation** | **Up to £400m over 10 yrs** across a **64-acre** site; scope later raised to **£900m → £1.3bn**; **13,000-tonne forging press** shipped from Japan (delivered Mar 2022, commissioning 2025); **Vinci construction contract >£70m** for a **144,000 sq ft new forge building**; MoD acquired the company for **£2.56m** | Heavy-forging recapitalisation benchmark; and the £70m ÷ 144k sq ft building rate | [F] | 2 | Yorkshire Post, The Star, TheManufacturer, insidermedia, E&T |
| ★3 | **Rolls-Royce SMR "Pioneer Works", Derby** | **£12m**; non-nuclear; precision assembly, welding, testing; **~40 skilled roles**; opens Q4-2026; operates alongside "EXPERI" at Sheffield AMRC | Cost of a *pilot / process-development cell* — the minimum viable capability-building spend | [F] | 2 | TheManufacturer, Rolls-Royce SMR press, WNN, NIAUK, energyvoice |
| ★4 | **Holtec Asia, Dahej (Gujarat), India** | Site **36,800 m²**; manufacturing floor **6,300 m² at start-up (Apr 2017) → 13,700 m² (2025)**; product = HI-MAX / HI-KOOL air-cooled condensers (non-nuclear) | Footprint of a real Holtec heavy-fabrication plant; note it is **non-nuclear** today — important for the "can it be converted" question | [F]/[M] | 2 | Holtec Asia pages, chemindigest, ThePrint |
| ★5 | **Holtec global manufacturing footprint** | **4 plants (3 US, 1 India), ~1.5m sq ft (~139,000 m²)** of floor space; Camden + Pittsburgh together produce **~1,000 pieces of heavy equipment / weldments per year** | The incumbent's scale — the denominator for any share-of-market test | [M] | 2 | Holtec corporate |
| ★6 | **Holtec Camden "gigafactory" / SMR plan** | **$7.4bn** plan for up to four SMRs plus a "supersize" reactor factory in NJ | Order of magnitude of the *reactor* ambition (not cask); useful only as an upper bound | [M] | 3 | Philadelphia Inquirer (headline retrieved; article body blocked) |
| ★7 | **Holtec Turtle Creek (Pittsburgh)** | Plant expanded; **hiring 500 over 3–5 years** | Headcount scale of a heavy cask/component shop | [M] | 3 | nuclearstreet trade forum |
| ★8 | **ENSA (Maliaño, Spain)** | Spanish ATI dry-storage container supply **valued at €212m over a 5-year execution period**; facility upgraded from **900 t to 1,300 t crane capacity** plus radiographic testing capacity | **The single most valuable demand anchor in this workstream** — a national fleet's cask spend, and the crane class required | [F] | 2 | cantabriaeconomica, radiocamargo (CSN/ENSA reporting) |
| ★9 | **Holtec–India 10 CFR Part 810 authorisation** (Mar 2025) | US DOE approved Holtec to transfer SMR technology to **Tata Consulting Engineers and Larsen & Toubro** | Proof that Part 810 specific authorisation is obtainable, and the realistic timeline/structure for licensed manufacture in a non-general-authorisation country | [F] | 2 | Business Standard |
| ★10 | **GE Hitachi ↔ ENSA** | Key component manufacturing agreement signed | Evidence ENSA operates as a contract manufacturer to others' designs — the Model B/C archetype | [F] | 2 | GE press release |

### A1.2 Derived unit rates from the verified anchors

**Building cost per m² (the largest single swing factor in the whole model):**

- *From ★2 (Forgemasters):* £70m ÷ 144,000 sq ft = **£486/sq ft**. At £1 = $1.27 → **$617/sq ft = $6,640/m²**. This carries a 13,000 t press foundation, so it is an **upper bound**. [E], Tier 2 anchor.
- *From ★1 (BWXT):* C$50m of facility spend for a 25% expansion. Cambridge's existing plant is taken at ~300,000 sq ft [I, Tier 4 — **this is an assumed denominator and is assumption #2 in the risk list**], so +25% ≈ 75,000 sq ft. C$50m ÷ 75,000 = **C$667/sq ft = US$490/sq ft = US$5,270/m²** at C$1=US$0.735. [E].
- **Adopted base rates:** heavy crane-served nuclear bay **$4,800/m²** (below both anchors, since cask assembly is less demanding than forging or reactor-component work); support/office/QA space **$2,200/m²**. [E], anchored to ★1/★2.

**Building : equipment ratio** — from ★1: C$50m : C$30m = **62 : 38**. Used as a cross-check on the bottom-up equipment list below. [E].

### A1.3 Machine tool and equipment register

**⚠ Tier 4 throughout this table — these are analyst recall of market price ranges and were NOT verifiable in this session.** They are presented because the model needs a bottom-up build, and because the total reconciles to the ★1 building:equipment ratio (see A1.4). Each line must be re-quoted from OEMs (Toshiba/Shibaura, Doosan Machine Tools, SNK, Waldrich Coburg, Ingersoll, TOS Varnsdorf, Konecranes, Ipsen/Seco Warwick, Polysoude, Pandjiris, Bodycote) before FID.

| Equipment | Spec relevant to cask fabrication | Unit cost (USD) | Code/Tier |
|---|---|---|---|
| CNC vertical turning lathe (VTL) | >4 m table, 5–6 m swing; turns cask body / overpack shells | $3.0–6.0m | [E] 4 |
| Floor-type horizontal boring mill | 200 mm spindle, 8–12 m X travel; lid seating, trunnion bores | $2.5–5.0m | [E] 4 |
| Deep-hole drilling machine | 4–6 m depth; neutron-shield / cooling channels in monolithic bodies | $1.5–3.0m | [E] 4 |
| 5-axis gantry mill | Lid, trunnion, impact-limiter interfaces | $3.0–5.0m | [E] 4 |
| Shop crane, 300 t double-girder | 30 m span, ~20 m hook height. **★8 confirms 1,300 t class exists at ENSA** | $2.5–4.0m installed (+ building structural premium, in building cost) | [E] 4 |
| Stress-relief / PWHT car-bottom furnace | ~8 × 6 × 6 m, 700 °C, calibrated survey | $2.0–4.0m | [E] 4 |
| Automated narrow-gap GTAW / hot-wire cladding cell | Canister longitudinal + circumferential seams, corrosion-resistant cladding | $1.5–3.0m each | [E] 4 |
| SAW column-and-boom welding station | Overpack shells, baseplates | $0.6–1.2m each | [E] 4 |
| Helium mass-spectrometer leak test system + vacuum chamber | Confinement boundary acceptance to 10⁻⁷ ref cm³/s | $0.5–1.5m | [E] 4 |
| RT vault (linac/betatron) + phased-array UT suite | Vault civil works dominate | $2.0–5.0m | [E] 4 |
| Neutron-shield mixing/pour plant (borated resin or concrete) | Overpack shielding | $1.0–2.0m | [E] 4 |
| Blast / coat / paint booth, large-component | ~15 m component length | $1.5–3.0m | [E] 4 |
| Large-volume metrology (laser tracker + large CMM) | ASME III dimensional control | $0.5–1.0m | [E] 4 |
| Heavy transport (SPMT, rail spur, load-out pad) | 150 t+ finished units | $2.0–5.0m | [E] 4 |

### A1.4 Equipment package by plant scale, and reconciliation

| Scale (units/yr) | Machine package | Reconciliation vs ★1 ratio |
|---|---|---|
| 10 | 1 VTL, 1 HBM, 1 DHD, 1 GTAW cell, 2×150 t cranes, 1 furnace, basic NDE + He leak → **$28m** [E] | Building $33m : Equip $28m = 54:46. Equipment-heavy because civil works don't scale down proportionally |
| 25 | 2 VTL, 2 HBM, 1 DHD, 2 GTAW + 1 SAW, 2×250 t + 1×150 t cranes, 2 furnaces, RT vault, 2 He leak → **$52m** [E] | $66m : $52m = 56:44 |
| 50 | Two parallel lines; adds gantry mill, 2nd RT capability, 2nd load-out → **$88m** [E] | $116m : $88m = 57:43 |
| 100 | Four lines; full duplication + automation/robotics → **$150m** [E] | $199m : $150m = 57:43 |

*Reconciliation note:* ★1's 62:38 is for an **incremental** expansion of an existing site (it inherits site works, utilities, load-out, cranes on the old bay). A greenfield skews more toward equipment. 57:43 vs 62:38 is a sensible, defensible divergence, and the fact the bottom-up list lands close to the only verified split is the strongest internal validation available. [I].

### A1.5 Full capex stack by scale (plant only, pre-model-specific)

Line items in $m. Land assumes an industrial site with rail access.

| Line | 10/yr | 25/yr | 50/yr | 100/yr | Basis |
|---|---|---|---|---|---|
| Heavy bay area (m²) | 6,000 | 12,000 | 21,000 | 36,000 | [E] from ★4 (Dahej 13,700 m² supports serious heavy fab) |
| Support/office area (m²) | 2,000 | 4,000 | 7,000 | 12,000 | [E] |
| Land acquisition | 5 | 6 | 8 | 10 | [E] 4 |
| Site works, utilities, rail/heavy road, load-out | 10 | 12 | 16 | 22 | [E] 4 |
| Heavy bay building @ $4,800/m² | 28.8 | 57.6 | 100.8 | 172.8 | [E] from ★1/★2 |
| Support building @ $2,200/m² | 4.4 | 8.8 | 15.4 | 26.4 | [E] |
| Machinery & equipment | 28 | 52 | 88 | 150 | [E] A1.4 |
| IT / ERP / PLM / commissioning / spares | 4 | 6 | 9 | 14 | [E] 4 |
| **Subtotal** | **80.2** | **142.4** | **237.2** | **395.2** | |
| Contingency @ 15% | 12.0 | 21.4 | 35.6 | 59.3 | [E] |
| **PLANT CAPEX** | **$92m** | **$164m** | **$273m** | **$454m** | |

**Scale-exponent validation:** ln(454/92) ÷ ln(10) = 1.596 ÷ 2.303 = **0.69**. The classical chemical/process-plant six-tenths rule is 0.6–0.7. The bottom-up build independently reproduces the textbook exponent — a meaningful sanity check that the capex curve is not arbitrary. [E]/[I].

### A1.6 Nuclear QA, certification and regulatory cost

**⚠ Tier 4 — could not be verified in-session; ASME and NRC fee schedules were blocked.**

| Item | Cost | Duration | Code/Tier |
|---|---|---|---|
| NQA-1 quality programme establishment (procedures, audits, training, document control, commercial-grade dedication) | $1.5–3.0m | 12–18 mo | [E] 4 |
| ASME Section III **N / NPT Certificate of Authorization** — first-time holder: programme build, qualified personnel, demonstration item, Authorized Inspection Agency engagement, ASME survey | $4–10m all-in (ASME's own fees are a small fraction; personnel + demonstration article dominate) | **18–36 months** | [E] 4 |
| National regulator vendor QA approval (NRC 10 CFR 50 App. B / Part 71 Subpart H vendor inspection; or CSN, ASN, BASE, CNSC equivalent) | $1–3m | 9–18 mo | [E] 4 |
| ASME IX welder & procedure qualification programme (WPS/PQR library for the design) | $1–2m | 6–12 mo | [E] 4 |
| **Total QA/certification** | **$9m (10/yr) → $14m (100/yr)** | **~30 months, largely in parallel with construction** | [E] |

**Critical structural point:** this cost is **almost entirely scale-independent**. It is a fixed toll on entry. At 10 units/yr it is $0.9m per annual unit of capacity; at 100 units/yr, $0.14m. This is the first of three fixed tolls that make small plants uneconomic. [I].

### A1.7 Workforce cost benchmarks

**⚠ Tier 4 — salary sources were not reachable. These are recall ranges and must be re-benchmarked.**

Fully-loaded annual cost (salary × ~1.4 for benefits, payroll tax, overhead):

| Role | US | Western EU | Korea | India | Middle East (expat-heavy) |
|---|---|---|---|---|---|
| ASME IX certified welder (nuclear) | $95–130k | $70–95k | $55–75k | $12–20k | $60–90k |
| ASNT Level III (RT/UT/PT/MT) | $160–210k | $120–160k | $90–120k | $30–45k | $110–150k |
| Nuclear QA engineer | $130–175k | $100–140k | $75–105k | $25–40k | $95–135k |
| Design/licensing engineer (ASME III, criticality/thermal) | $150–200k | $115–155k | $85–115k | $30–50k | $110–150k |
| Manufacturing/production operator | $70–95k | $55–75k | $40–55k | $8–14k | $40–65k |
| **Blended indirect (fixed) cost/head used in model** | **$145k** | $115k | $85k | $38k | $105k |

Model is built on the **US/W-EU $145k blended indirect** figure. An India-located plant would cut fixed staff cost by ~74%, which is the single most powerful lever in the entire model — see sensitivity in A7. [E]/[I].

---

## A2. Capex vs Capacity Curve — All Three Models

### A2.1 Model-specific development / IP cost (scale-independent — this is the crux)

| Component | Model A (Independent OEM) | Model B (Licensed mfr) | Model C (OEM JV) | Code/Tier |
|---|---|---|---|---|
| Design development: structural, thermal, criticality, shielding, containment analysis; ASME III design report; full drawing set | $45m | — | — | [E] 4 |
| Design localisation / adaptation engineering (fuel types, seismic, climate, national codes) | — | $8m | $10m | [E] 4 |
| IP licence — upfront fee | — | $22m | $0 cash (contributed as partner equity, valued ~$60m) | [E] 4 |
| Regulatory: CoC application (Part 71 + 72 equivalent), review fees, RAI cycles, hearings | $12m | $5m (amendment/site-specific only) | $6m | [E] 4 |
| FOAK prototype fabrication + qualification testing (9 m drop, puncture, 800 °C thermal, immersion) | $22m | $6m (demonstration article only) | $6m | [E] 4 |
| **Total model-specific, cash** | **$79m** | **$41m** | **$22m** | |
| **Time to first commercial unit** | **6–7 yrs** | **~4 yrs** | **~3 yrs** | [I] |

**This table is the heart of Workstream 10.** The $79m Model A development cost does not fall when the plant is small — so a 10/yr independent OEM carries $7.9m of development capital per annual unit of capacity, versus $0.79m at 100/yr. Independent IP development is only rational at very large scale, and no non-US market offers that scale.

### A2.2 Working capital — modelled explicitly (the brief's flag is well-placed)

Cask manufacturing is one of the most working-capital-intensive discrete-manufacturing businesses in existence.

**Cycle:** forging/casting procurement lead **6–9 months** → in-house machining/welding/assembly **4–6 months** → NDE, He leak, acceptance, ship **1 month**. **Order-to-cash ≈ 15 months.** [E], Tier 4.

At the 50/yr scale (variable cost $1.40m/unit → $70m/yr of variable COGS; revenue $115–120m):

| Component | Calculation | $m |
|---|---|---|
| WIP | $70m × (15/12) × 55% avg completion | 48.1 |
| Raw material & bought-in forging stock | 2 months of $70m | 11.7 |
| Receivables | 60 days on $118m | 19.4 |
| Payables | (75 days on $70m) | (14.4) |
| **Customer progress payments / advances** | recovering ~50% of WIP | **(24.0)** |
| **Net working capital** | | **$40.8m ≈ 35% of revenue** |

**Scaled linearly at $0.82m per unit of annual capacity:** 10/yr → **$8m**; 25/yr → **$21m**; 50/yr → **$41m**; 100/yr → **$82m**. [E].

**⚠ The progress-payment assumption is assumption #5 in the risk list.** If a competitive tender forces payment-on-delivery terms (common where utilities hold the whip hand), NWC rises to ~$65m at 50/yr — **54% of revenue** — and returns fall by roughly 350 bps of ROIC. Contract structure is worth more to this business than 20% off the machine tools.

### A2.3 Total invested capital — the capex vs capacity curve

All figures $m. IC = plant capex + QA/certification + model-specific + net working capital.

| Scale | Plant | QA/cert | **Model A** dev | **Model B** licence | **Model C** cash | NWC | **IC (A)** | **IC (B)** | **IC (C, greenfield)** |
|---|---|---|---|---|---|---|---|---|---|
| 10/yr | 92 | 9 | 79 | 41 | 22 | 8 | **188** | **150** | **131** |
| 25/yr | 164 | 11 | 79 | 41 | 22 | 21 | **275** | **237** | **218** |
| 50/yr | 273 | 12 | 79 | 41 | 22 | 41 | **405** | **367** | **348** |
| 100/yr | 454 | 14 | 79 | 41 | 22 | 82 | **629** | **591** | **572** |

**Capex intensity (IC per annual unit of capacity), Model A:** 10/yr $18.8m → 25/yr $11.0m → 50/yr $8.1m → 100/yr $6.3m. A 3× improvement from 10 to 100.

### A2.4 Model C variant — BROWNFIELD (the realistic vehicle)

A JV hosted inside an existing certified heavy-fabrication shop (Doosan Changwon, L&T Hazira, ENSA Maliaño, Škoda Plzeň, a naval shipyard) inherits the building, the cranes, the load-out, the utilities and often the ASME N-stamp itself.

- **Plant capex reduced ~55%** (new machine tools, cell fit-out, NDE, clean areas, crane upgrades only) [E], Tier 4
- **QA/cert reduced to ~$5m** if the host already holds N/NPT and NQA-1 [E]

| Scale | Plant (brownfield) | QA/cert | Model-specific | NWC | **IC (C-brownfield)** |
|---|---|---|---|---|---|
| 10/yr | 41 | 5 | 22 | 8 | **$76m** |
| 25/yr | 74 | 5 | 22 | 21 | **$122m** |
| 50/yr | 123 | 5 | 22 | 41 | **$191m** |
| 100/yr | 204 | 6 | 22 | 82 | **$314m** |

**Brownfield cuts invested capital by 44–55% versus greenfield Model A at every scale.** This is the most important single finding of Workstream 10.

---

## A3. Unit Economics and Operating Model

### A3.1 Reference product and price

**Reference unit = one complete dual-purpose storage system** (canister + storage overpack; or one metal DPC body + lid set).

| Architecture | ASP | Code/Tier |
|---|---|---|
| Canister-based (MPC + concrete/steel overpack), US/Holtec/NAC style | $2.0–2.4m | [E] 4 |
| Metal dual-purpose cask (CASTOR / TN / ENUN style, ductile iron or forged steel) | $2.8–3.4m | [E] 4 |
| Transport-only cask (Type B(U)F) | $3–8m | [E] 4 |

**Triangulation against ★8 (the only verified price-adjacent data point):** ENSA €212m ÷ 5 yrs = €42.4m/yr. If Spain's 7-reactor fleet is generating ~17 casks/yr (see A5), implied ASP ≈ **€2.5m ≈ $2.7m**. This sits between the canister and metal-cask ranges — consistent with a Spanish programme mixing ENUN metal casks and canister systems, and it validates the $2.2–3.0m band. [E], anchored to ★8. **This is the only external validation of ASP available and it rests on one contract; ASP is risk #1.**

**Model ASPs adopted:** Model A $2.40m (owns IP, captures design rent) · Model B $2.30m (5% discount; licensee sells a proven certified design, so the discount should be modest) · Model C $2.30m.

### A3.2 Variable cost per unit

| Element | $m | % of $2.40m ASP | Basis |
|---|---|---|---|
| Materials & bought-in forgings (SS plate, ductile iron/carbon forgings, Metamic/Boral neutron absorber, seals, bolting) | 0.95 | 40% | [E] 4 |
| Direct labour (~3,200 hrs @ $75/hr loaded) | 0.24 | 10% | [E], from A1.7 |
| Subcontract: heat treat, coating, specialist NDE, outbound heavy transport | 0.16 | 7% | [E] 4 |
| Consumables, weld wire, gases, energy | 0.05 | 2% | [E] 4 |
| **Total variable cost** | **1.40** | **58%** | |

| Model | ASP | Variable | Royalty | **Contribution/unit** | **Margin** |
|---|---|---|---|---|---|
| **A** — Independent OEM | 2.40 | 1.40 | — | **$1.000m** | 41.7% |
| **B** — Licensed mfr | 2.30 | 1.40 | 5.0% = 0.115 | **$0.785m** | 34.1% |
| **C** — OEM JV | 2.30 | 1.40 | 3.0% = 0.069 | **$0.831m** | 36.1% |

### A3.3 Fixed cash costs and headcount

Direct production labour sits in variable cost; the headcount below is **indirect only**.

| Scale | Indirect heads | Payroll @$145k | Plant overhead (maint, utilities base, insurance, property) | QA/cert maintenance | Sustaining eng | SG&A / BD / bid costs | **Total fixed (Model A)** |
|---|---|---|---|---|---|---|---|
| 10/yr | 45 | 6.5 | 3.5 | 1.2 | 2.0 | 2.8 | **$16.0m** |
| 25/yr | 70 | 10.2 | 5.5 | 1.5 | 2.5 | 4.0 | **$23.7m** |
| 50/yr | 105 | 15.2 | 9.0 | 1.8 | 3.0 | 5.5 | **$34.5m** |
| 100/yr | 165 | 23.9 | 15.0 | 2.2 | 4.0 | 8.5 | **$53.6m** |

*Cross-check vs ★1:* BWXT added **200 jobs** for a 25% capacity expansion of an existing plant. A 50/yr greenfield here carries ~105 indirect + ~240 direct = **345 total** — the same order of magnitude. ★7 (Holtec Turtle Creek hiring 500) brackets the 100/yr case (~430 direct + 165 indirect = 595). Headcount build is consistent with both verified anchors. [E]/[I].

**Model B and C carry lower fixed costs** — no design authority, no licensing organisation, minimal sustaining engineering:

| Scale | **Fixed (Model B)** | **Fixed (Model C greenfield)** | **Fixed (Model C brownfield — shares host overhead)** |
|---|---|---|---|
| 10/yr | $12.3m | $12.8m | $9.5m |
| 25/yr | $18.8m | $19.4m | $17.5m |
| 50/yr | $27.4m | $28.2m | $25.0m |
| 100/yr | $43.3m | $44.4m | $40.0m |

### A3.4 Depreciation & amortisation

Buildings 30 yr, equipment 12 yr, QA/cert 10 yr, development/licence 15 yr.

| Scale | Plant D&A | + Model A dev amort ($79m/15) | + Model B licence amort ($41m/15) | + Model C amort ($22m/15) |
|---|---|---|---|---|
| 10/yr | 6.0 | 11.3 | 8.7 | 7.5 |
| 25/yr | 10.0 | 15.3 | 12.7 | 11.5 |
| 50/yr | 16.0 | 21.3 | 18.7 | 17.5 |
| 100/yr | 26.0 | 31.3 | 28.7 | 27.5 |

---

## A4. Full P&L and Returns — Models A / B / C × Four Scales

**At 100% utilisation. Tax 25%. WACC 10% (developed-market industrial, contracted demand; 12% merchant — see A7).**

### MODEL A — Independent OEM (own design, own CoC, own plant)

| $m | 10/yr | 25/yr | 50/yr | 100/yr |
|---|---|---|---|---|
| Revenue (@$2.40m) | 24.0 | 60.0 | 120.0 | 240.0 |
| Variable cost | (14.0) | (35.0) | (70.0) | (140.0) |
| **Contribution** | **10.0** | **25.0** | **50.0** | **100.0** |
| Fixed cash costs | (16.0) | (23.7) | (34.5) | (53.6) |
| **EBITDA** | **(6.0)** | **1.3** | **15.5** | **46.4** |
| EBITDA margin | (25.0)% | 2.2% | 12.9% | 19.3% |
| D&A | (11.3) | (15.3) | (21.3) | (31.3) |
| **EBIT** | **(17.3)** | **(14.0)** | **(5.8)** | **15.1** |
| NOPAT (25% tax) | (17.3) | (14.0) | (5.8) | 11.3 |
| Invested capital | 188 | 275 | 405 | 629 |
| **ROIC** | **neg** | **neg** | **neg** | **1.8%** |
| **Break-even volume** (fixed ÷ contribution) | 16.0 units | 23.7 units | 34.5 units | 53.6 units |
| **Utilisation required to break even (EBITDA)** | **160% — IMPOSSIBLE** | **95%** | **69%** | **54%** |

### MODEL B — Licensed manufacturer (licence a certified design, manufacture locally)

| $m | 10/yr | 25/yr | 50/yr | 100/yr |
|---|---|---|---|---|
| Revenue (@$2.30m) | 23.0 | 57.5 | 115.0 | 230.0 |
| Variable + royalty | (15.2) | (37.9) | (75.8) | (151.5) |
| **Contribution** | **7.9** | **19.6** | **39.3** | **78.5** |
| Fixed cash costs | (12.3) | (18.8) | (27.4) | (43.3) |
| **EBITDA** | **(4.4)** | **0.8** | **11.9** | **35.2** |
| EBITDA margin | (19.1)% | 1.4% | 10.3% | 15.3% |
| D&A | (8.7) | (12.7) | (18.7) | (28.7) |
| **EBIT** | **(13.1)** | **(11.9)** | **(6.8)** | **6.5** |
| NOPAT | (13.1) | (11.9) | (6.8) | 4.9 |
| Invested capital | 150 | 237 | 367 | 591 |
| **ROIC** | **neg** | **neg** | **neg** | **0.8%** |
| **Break-even volume** | 15.7 units | 23.9 units | 34.9 units | 55.2 units |
| **Utilisation required** | **157% — IMPOSSIBLE** | **96%** | **70%** | **55%** |

### MODEL C — OEM JV, GREENFIELD

| $m | 10/yr | 25/yr | 50/yr | 100/yr |
|---|---|---|---|---|
| Revenue (@$2.30m) | 23.0 | 57.5 | 115.0 | 230.0 |
| Variable + 3% royalty | (14.7) | (36.7) | (73.5) | (146.9) |
| **Contribution** | **8.3** | **20.8** | **41.6** | **83.1** |
| Fixed cash costs | (12.8) | (19.4) | (28.2) | (44.4) |
| **EBITDA** | **(4.5)** | **1.4** | **13.4** | **38.7** |
| D&A | (7.5) | (11.5) | (17.5) | (27.5) |
| **EBIT** | **(12.0)** | **(10.1)** | **(4.1)** | **11.2** |
| Invested capital | 131 | 218 | 348 | 572 |
| **ROIC** | neg | neg | neg | **1.5%** |
| **Utilisation required** | 154% | 93% | 68% | 53% |

### MODEL C-BF — OEM JV, BROWNFIELD (host contributes existing certified shop)

| $m | 10/yr | 25/yr | 50/yr | 100/yr |
|---|---|---|---|---|
| Revenue (@$2.30m) | 23.0 | 57.5 | 115.0 | 230.0 |
| **Contribution** | 8.3 | 20.8 | 41.6 | 83.1 |
| Fixed cash costs | (9.5) | (17.5) | (25.0) | (40.0) |
| **EBITDA** | **(1.2)** | **3.3** | **16.6** | **43.1** |
| EBITDA margin | (5.2)% | 5.7% | 14.4% | 18.7% |
| D&A | (4.5) | (7.0) | (11.0) | (17.5) |
| **EBIT** | **(5.7)** | **(3.7)** | **5.6** | **25.6** |
| NOPAT | (5.7) | (3.7) | 4.2 | 19.2 |
| Invested capital | 76 | 122 | 191 | 314 |
| **ROIC** | neg | neg | **2.2%** | **6.1%** |
| **Break-even volume** | 11.4 units | 21.1 units | 30.1 units | 48.1 units |
| **Utilisation required** | **114% — impossible** | **84%** | **60%** | **48%** |

### A4.1 NPV and payback

20-year operating life, WACC 10%, maintenance capex 3% of plant capex p.a., capital deployed over Y0–Y3 (C-BF: Y0–Y2).

| Case | Steady FCF ($m/yr) | PV of FCF ($m) | IC ($m) | **NPV ($m)** | **Payback from FID** |
|---|---|---|---|---|---|
| A @ 50/yr | 15.5 − 0 tax − 8.2 maint = **7.3** | 47 | 405 | **(358)** | never |
| A @ 100/yr | 46.4 − 3.8 − 13.6 = **29.0** | 185 | 629 | **(444)** | >25 yrs |
| B @ 100/yr | 35.2 − 1.6 − 13.6 = **20.0** | 128 | 591 | **(463)** | never |
| C-BF @ 50/yr | 16.6 − 1.4 − 3.7 = **11.5** | 74 | 191 | **(117)** | ~19 yrs |
| C-BF @ 100/yr | 43.1 − 6.4 − 6.1 = **30.6** | 196 | 314 | **(118)** | ~13 yrs |
| **C-BF @ 50/yr, PREMIUM metal-cask ASP $3.00m** | contribution $1.51m/u → EBITDA **50.5**; −9.9 tax −3.7 maint = **36.9** | 236 | 210 | **+26** | **~8.5 yrs** |
| **C-BF @ 40/yr, premium ASP $3.00m** | EBITDA 60.4−25.0*... = **35.4**; −6.4 −3.2 = **25.8** | 165 | 172 | **(7)** | ~11 yrs |

*(annuity factor 20 yr @10% = 8.514, discounted back 3 yrs ×0.7513 → 6.396; C-BF back 2 yrs ×0.8264 → 7.036)*

**The result is stark and should not be softened: on base-case pricing, every model at every scale destroys value at a 10% WACC.** Only one corner of the space clears the hurdle — brownfield + licensed/JV design + **metal-DPC premium pricing (~$3.0m/unit)** + **≥45–50 units/yr**.

---

## A5. Minimum Efficient Scale — and its Defence

### A5.1 MES definition

MES = the smallest capacity at which the plant (a) generates positive EBIT at ≤80% utilisation and (b) earns a NOPAT/IC return within 300 bps of a 10% WACC.

| Model | EBIT-positive at | MES (full definition) | Verdict |
|---|---|---|---|
| A — Independent OEM | ~85/yr | **>100/yr** | **Not viable in any market outside the US and China** |
| B — Licensed mfr, base ASP | ~93/yr | **>100/yr** | Not viable at base pricing |
| B — Licensed mfr, premium ASP $3.0m | ~48/yr | ~60/yr | Marginal |
| C — JV greenfield | ~78/yr | >100/yr | Not viable |
| **C-BF — JV brownfield, base ASP** | **~43/yr** | ~65/yr | Marginal |
| **C-BF — JV brownfield, premium ASP $3.0m** | **~24/yr** | **~45/yr** | **Viable — the only viable configuration** |

### **MES = 45–50 units/yr, and only in the brownfield / licensed-design / premium-product configuration.**

### A5.2 Defence of the MES

Three scale-independent fixed tolls set the floor. None of them can be shrunk by building a smaller plant:

1. **Nuclear QA and certification — $9–14m and 30 months.** An N-stamp costs the same whether you build 5 casks or 500. At 10/yr this is 90c of capital per annual unit; at 100/yr, 14c.
2. **Design/IP access — $79m (own) or $41m (licensed) or $22m (JV).** Entirely scale-invariant. This is why Model A's MES is off the chart: $79m amortised over 10 units/yr is $7.9m of capital per unit of annual capacity, versus a total plant capex of $9.2m per unit. The IP costs almost as much as the factory.
3. **Fixed organisational overhead — a nuclear licensee cannot run on a skeleton crew.** You need a QA organisation, an Authorized Nuclear Inspector interface, ASNT Level IIIs, configuration management and a document-control function whether you ship 10 or 100. The 45-head floor at 10/yr costs $16m against only $10m of contribution — the plant is structurally loss-making before a single cask ships.

**The empirical test is the strongest part of the defence.** Look at which countries actually manufacture SNF casks domestically: the US, France, Germany, Japan, Korea, China, Russia — every one with a fleet of 25+ reactors or a state-directed programme. The single apparent counter-example, **Spain (7 reactors, ENSA)**, is precisely the exception the model predicts: ENSA is a **pre-existing state-owned heavy shop** (★8: 1,300 t crane) whose overhead is absorbed across ITER vessels, GE Hitachi RPV components (★10), Westinghouse work and steam generators. Casks are a marginal product line on a shared cost base — i.e. **ENSA is a Model C-brownfield plant, not a greenfield one.** The theory and the observed industrial map agree.

### A5.3 Does the addressable market even support 100/yr? (the brief's test)

| Segment | Reactors | Casks/yr @1.6 | Accessible to a new entrant? |
|---|---|---|---|
| USA | ~94 | ~150 | **No** — Holtec/Orano TN/NAC entrenched; NRC CoC barrier; Part 810 irrelevant but incumbency total |
| China | ~58 operating | ~93 | **No** — indigenous/state-closed |
| Russia + VVER client states under Rosatom | ~36 + | ~58 | **No** — sanctions |
| France | 57 | ~91 | **No** — Orano/EDF closed loop; and France reprocesses, materially reducing DPC demand |
| Japan | 33 licensed (~14 operating) | ~22–53 | Partly — MHI/Kanadevia/Mutsu RFS incumbency |
| Korea | 26 | ~42 | Partly — KORAD/Doosan domestic preference |
| **Genuinely open market** (rest of Europe, Ukraine, Taiwan, Brazil, S. Africa, Mexico, India, Middle East newbuild, decommissioning backlogs) | ~90–110 | **~145–175** | Yes |

A new entrant realistically wins **15–20% of the genuinely open market = 22–35 casks/yr**, rising to perhaps 45–55/yr with a captive domestic anchor. [E]/[I], Tier 4.

> **Conclusion: a 100/yr plant would require >35% of the entire global open market against four entrenched incumbents with spare capacity (★5: Holtec alone runs ~1.5m sq ft producing ~1,000 heavy weldments/yr). It is not a credible plan.** 50/yr is the defensible ceiling. And since MES is 45–50/yr, **the viable window is a single point: ~50 units/yr.** There is no comfortable operating range. This is a business with essentially no margin for demand error.

---

## A6. The Captive Demand Case — The Threshold

### A6.1 Cask generation rate per reactor

- A 1,000 MWe PWR discharges ~20–25 tHM/yr ≈ **50–60 assemblies/yr**. A modern high-capacity canister holds **32–37 PWR assemblies** → **~1.5–1.8 casks/reactor-yr**. [E], Tier 4.
- A BWR discharges ~150 assemblies/yr; canisters hold 68–89 → **~1.9 casks/reactor-yr**. [E], Tier 4.
- **Steady-state model rate: 1.6 casks/reactor-yr.**

**Validation against ★8 (verified):** Spain, 7 reactors, €212m ÷ 5 yrs = €42.4m/yr ÷ ~€2.5m/cask ≈ **17 casks/yr = 2.4 casks/reactor-yr.** Higher than 1.6 because Spain is simultaneously clearing pool backlog and closing plants. **Steady state 1.5–1.8; backlog-clearing / decommissioning 2.0–2.5.** The one hard data point available brackets the model rate correctly. [E].

### A6.2 The threshold

Fleet size needed to fill a plant:

| Plant scale | Steady state @1.6/reactor-yr | Backlog-clearing @2.3/reactor-yr |
|---|---|---|
| 10/yr | 6 reactors | 4 reactors |
| 25/yr | 16 reactors | 11 reactors |
| **50/yr (MES)** | **31 reactors** | **22 reactors** |
| 100/yr | 63 reactors | 43 reactors |

### **THRESHOLD ANSWER**

> **A domestic fleet must reach ~25–31 operating reactors to justify greenfield local cask manufacturing on captive demand alone.**
> **With a pool backlog or an active decommissioning programme to clear, the threshold falls to ~20–22 reactors.**
> **With a brownfield host absorbing overhead AND premium metal-cask pricing, it falls to ~15–17 reactors (the ~24/yr EBIT-positive point) — but that is the absolute floor, and it requires the host shop to already exist and already hold the certifications.**
> **Below ~15 reactors, local manufacture cannot be justified on economics. Import, or take a fabrication-only subcontract role inside someone else's supply chain.**

**Corollary for policymakers and sponsors:** below the threshold, the arguments for local manufacture are industrial-policy arguments (sovereignty, jobs, supply security, offset obligations), not investment arguments. They may still be good arguments — but they should be priced and funded as such, and the NPV table in A4.1 is the size of the subsidy required. At 25/yr brownfield, the NPV gap to a 10% WACC is roughly **$110–150m** — that is the honest cost of a sovereign cask capability at sub-threshold fleet size.

---

## A7. Sensitivities

Base = Model C-BF @ 50/yr, ASP $2.30m, NPV −$117m.

| Lever | Change | ΔNPV ($m) | New NPV |
|---|---|---|---|
| **ASP** | +$0.70m/unit (metal-cask premium) | **+143** | **+26** |
| ASP | −15% | (110) | (227) |
| **Location — plant in India** (fixed staff cost −74%, direct labour −60%) | | **+118** | **+1** |
| Building cost $4,800 → $3,200/m² | −33% | +37 | (80) |
| Progress payments not obtainable (NWC 35% → 54% of rev) | | (24) | (141) |
| Royalty 3% → 6% | | (22) | (139) |
| Utilisation 100% → 75% | | (74) | (191) |
| WACC 10% → 12% | | +18 (less negative, shorter PV tail) | (99) |
| Add loading/transfer **services** revenue (see A8) at $0.4m/cask, 60% margin | | **+77** | **(40)** |

**The three levers that matter are, in order: (1) product/price positioning, (2) labour geography, (3) capturing the services annuity.** Machine tool prices and building costs — the things a capex model usually obsesses over — are second-order.

## A8. Where the money actually is

The model above proves a negative worth stating plainly: **fabricating casks is a low-return metal-bashing business carrying nuclear-grade overheads.** The incumbents do not earn their returns on fabrication. They earn them on:

1. **The CoC / design certificate rent** — the licence holder captures margin on every unit anyone builds, with zero marginal capital. This is why Model A's development cost is worth $79m to *someone* — just not to a new entrant at sub-scale.
2. **Loading and transfer services** — cask loading campaigns, transfer casks, site operations, welding services. Higher margin, lower capital, recurring. ★8's ENSA contract and the Holtec model both bundle this.
3. **The long-tail annuity** — ISFSI monitoring, ageing management, licence renewal at 40/60 years, eventual repackaging for transport or disposal. Decades of revenue with no factory.

**Strategic implication: enter for the services and the licence position, and treat the factory as the cost of admission — not the other way round.** Sensitivity A7 shows services alone close a third of the NPV gap.

---

## A9. Timeline — Gantt (quarters from FID)

| Workstream | Model A | Model B | Model C-BF |
|---|---|---|---|
| Site selection, permits, EIA | Q1–Q4 | Q1–Q3 | Q1–Q2 (host site) |
| JV / licence negotiation & definitive docs | — | Q1–Q5 | Q1–Q3 |
| Export authorisation (Part 810 / BAFA / IEF) | — | Q3–Q8 | Q2–Q7 |
| Design development & analysis | Q3–Q17 | — | — |
| Design localisation engineering | — | Q5–Q12 | Q4–Q10 |
| Construction / fit-out | Q5–Q17 | Q4–Q13 | Q3–Q9 |
| Equipment procurement & install (long-lead: VTL, furnace, cranes 12–18 mo) | Q7–Q19 | Q6–Q15 | Q4–Q11 |
| NQA-1 programme build | Q9–Q17 | Q6–Q13 | Q3–Q7 |
| ASME N/NPT certification (18–36 mo) | Q11–Q22 | Q8–Q18 | Q5–Q11 (or inherited) |
| Regulator vendor QA approval | Q15–Q21 | Q12–Q17 | Q8–Q12 |
| CoC application & review | Q13–Q25 | Q13–Q17 (amendment) | Q9–Q13 |
| Welder/procedure qualification | Q17–Q22 | Q13–Q17 | Q9–Q12 |
| FOAK fabrication & qualification testing | Q21–Q27 | Q16–Q19 | Q11–Q13 |
| **First commercial delivery** | **Q27 (~Yr 7)** | **Q19 (~Yr 5)** | **Q13 (~Yr 3.25)** |
| Ramp to 50% capacity | Q27–Q35 | Q19–Q27 | Q13–Q19 |
| **Ramp to full capacity** | **Q40 (Yr 10)** | **Q31 (Yr 8)** | **Q23 (Yr 6)** |

**Critical path is not construction — it is certification.** In Model A the CoC review (Q13–Q25) and in Model B/C the ASME N-stamp gate the first delivery. Building the shed is the easy part. Every quarter of certification delay costs ~$6m of carried IC at 50/yr.

---

# PART B — WORKSTREAM 11: STRATEGIC PARTNER ASSESSMENT

## B1. Scorecard weights and their justification

| # | Criterion | Weight | Justification |
|---|---|---|---|
| 1 | Technology quality / design maturity | 12% | Determines product competitiveness, but designs are broadly mature across the field — differentiation is real but not decisive |
| 2 | Product breadth (storage / transport / dual-purpose) | 8% | Breadth adds optionality; a single good DPC design is sufficient to enter |
| 3 | **Regulatory approvals by jurisdiction** | **15%** | **Highest weight.** The licence is the asset. A CoC/design approval takes 3–5 years and $12–50m to originate and is the one thing capital cannot buy quickly. It is the true barrier to entry |
| 4 | Installed base / delivery track record | 10% | Utilities and regulators are intensely reference-driven; a design with 500 units in service licenses far faster than one with 5 |
| 5 | **Demonstrated willingness to license IP** | **12%** | Second-highest. Models B and C do not exist without a willing licensor. A perfect partner who will not license is worth zero |
| 6 | History of JVs / localisation record | 8% | Past behaviour predicts deal deliverability and post-close friction |
| 7 | Manufacturing know-how transferability | 7% | Process know-how (weld procedures, casting practice) transfers hard; a partner who has done it before de-risks ramp-up |
| 8 | Financial strength / bankability | 8% | Casks carry 15-month working capital cycles and 40-year warranty tails; a weak counterparty is a real risk |
| 9 | Reactor-type compatibility breadth (PWR/BWR/VVER/CANDU/AGR) | 5% | Matters only if target markets are heterogeneous |
| 10 | Strategic fit / alignment of interest | 7% | Does the partner see us as a channel or as a future competitor? |
| 11 | **Conflicts (inverse-scored: 5 = clean)** — exclusivity, geopolitics, export control, sanctions, state ownership | 8% | Scored, but note B4: conflicts operate as a **veto**, not a deduction. A score of 1 here overrides the total |
| | **Total** | **100%** | |

## B2. Weighted scorecard

Scores 1–5. **All scores are [I], Tier 4 analyst judgement — evidence notes marked ★ are the only ones verified in-session.**

| Partner | 1 Tech (12) | 2 Breadth (8) | 3 Reg (15) | 4 Base (10) | 5 Licence-willing (12) | 6 JV (8) | 7 Mfg (7) | 8 Fin (8) | 9 Reactor (5) | 10 Fit (7) | 11 Conflict (8) | **TOTAL** | Rank |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Orano TN** (FR) | 5 | 5 | 5 | 5 | 3 | 4 | 4 | 4 | 5 | 4 | 3 | **4.30** | **1** |
| **Holtec Intl** (US) | 5 | 5 | 5 | 5 | 3 | 3 | 5 | 4 | 5 | 3 | 3 | **4.22** | **2** |
| **NAC International** (US/Kanadevia) | 4 | 4 | 4 | 3 | 5 | 4 | 3 | 3 | 4 | 5 | 4 | **3.94** | **3** |
| **GNS / Siempelkamp** (DE) | 5 | 4 | 4 | 4 | 3 | 2 | 5 | 3 | 4 | 5 | 4 | **3.90** | **4** |
| **Kanadevia (Hitachi Zosen)** (JP) | 4 | 4 | 3 | 3 | 4 | 4 | 5 | 3 | 3 | 4 | 4 | **3.69** | 5 |
| **ENSA** (ES) | 3 | 3 | 3 | 2 | 4 | 4 | 5 | 3 | 3 | 4 | 4 | **3.39** | 6= |
| **Doosan Enerbility** (KR) | 2 | 2 | 2 | 2 | 5 | 5 | 5 | 4 | 3 | 5 | 4 | **3.39** | 6= |
| ~~Rosatom / TVEL~~ (RU) | 4 | 4 | 3 | 4 | 4 | 3 | 5 | 4 | 3 | 1 | 1 | **3.34** | **VETO** |
| **MHI** (JP) | 4 | 3 | 3 | 3 | 2 | 4 | 5 | 5 | 3 | 2 | 3 | **3.31** | 8 |
| **Škoda JS** (CZ) | 3 | 3 | 3 | 3 | 4 | 3 | 4 | 2 | 2 | 4 | 3 | **3.13** | 9 |
| **Larsen & Toubro** (IN) | 1 | 1 | 2 | 1 | 5 | 5 | 5 | 4 | 2 | 5 | 3 | **2.96** | 10 |
| ~~CNNC / CGN~~ (CN) | 4 | 4 | 2 | 4 | 2 | 2 | 5 | 5 | 3 | 1 | 1 | **2.95** | **VETO** |
| **Framatome** (FR) | 2 | 1 | 3 | 1 | 3 | 4 | 5 | 4 | 3 | 3 | 3 | **2.82** | 11 |
| **BWXT** (US/CA) | 2 | 1 | 2 | 1 | 3 | 4 | 5 | 5 | 2 | 3 | 4 | **2.78** | 12 |
| **Westinghouse** (US/Brookfield-Cameco) | 2 | 2 | 3 | 2 | 3 | 4 | 3 | 3 | 4 | 2 | 3 | **2.76** | 13 |
| **Japan Steel Works** (JP) | 1 | 1 | 1 | 1 | 4 | 3 | 5 | 3 | 2 | 4 | 4 | **2.46** | 14 |

*Worked example (Orano TN):* 0.12(5)+0.08(5)+0.15(5)+0.10(5)+0.12(3)+0.08(4)+0.07(4)+0.08(4)+0.05(5)+0.07(4)+0.08(3) = 0.60+0.40+0.75+0.50+0.36+0.32+0.28+0.32+0.25+0.28+0.24 = **4.30**

### Evidence notes (one line per material cell)

| Partner | Key evidence |
|---|---|
| **Orano TN** | TN-24/TN-32/TN-G3/TN Eagle + NUHOMS via TN Americas; largest global transport-cask franchise; NRC CoCs + ASN + IAEA competent-authority approvals; ~90% French state-owned (APE/CEA) → FDI screening; balance sheet carrying Georges Besse II / La Hague capex; Niger asset loss. ★ TN Eagle selected by Axpo (Switzerland) — verified in-session |
| **Holtec** | HI-STORM / HI-STAR / MPC / HI-STORM UMAX; largest installed base; ★ ~1.5m sq ft across 4 plants, ~1,000 heavy weldments/yr; ★ $400m DOE grant (Palisades SMR); ★ Part 810 authorisation for India with TCE and L&T (Mar 2025) — proves it will do structured tech transfer, but historically builds **its own** plants (★ Dahej) rather than licensing. Would compete with a licensee's ambitions |
| **NAC International** | MAGNASTOR / NAC-UMS / NAC-STC; **asset-light by design — licenses technology and uses subcontract fabricators**, which is direct proof the Model B/C structure works commercially. Owned by Kanadevia (consent required). Mid-tier installed base. US-origin → Part 810/Part 110 apply |
| **GNS / Siempelkamp** | CASTOR family — the reference metal DPC; Siempelkamp ductile-cast-iron capability is close to unique globally; strong German/Swiss/Lithuanian approvals but thin NRC portfolio; owned by German utilities (E.ON/RWE/EnBW/Vattenfall). **The German phase-out is closing its home market — this makes GNS a structurally motivated seller and the highest-upside negotiation in the set** |
| **Kanadevia (Hitachi Zosen)** | HDP metal casks; Mutsu RFS interim storage supply; owns NAC (so a two-for-one route to both IP and fabrication); strong casting/heavy fab |
| **ENSA** | ★ €212m/5yr Spanish ATI cask programme; ★ 1,300 t crane; own ENUN 32P/52B designs licensed by CSN; ★ GE Hitachi component manufacturing agreement (capacity commitment to watch); SEPI state-owned. **Best pure manufacturing partner in Europe; weak as an IP source** |
| **Doosan Enerbility** | Changwon forging complex (17,000 t press class); archetypal licensed manufacturer — NuScale, X-energy, TerraPower work; **no cask IP of its own**; extremely high willingness, zero technology to contribute |
| **Škoda JS** | Škoda 440/84 and 1000/19 VVER casks; bought back from Gazprombank by ČEZ in 2022 (sanctions clean-up completed); **the natural VVER-market partner**; small balance sheet |
| **L&T** | Hazira heavy engineering, ASME N-stamp holder, very large shop; ★ named in Holtec's Part 810 authorisation; no cask IP; ideal low-cost fabrication host (see A7 — India location adds ~$118m of NPV) |
| **BWXT** | ★ C$80m Cambridge expansion, 200 jobs, ASME N-stamps, world-class nuclear manufacturing — **but no cask IP**. A fabrication partner, never an IP partner |
| **Rosatom** | TUK-141/TUK-146 casks, real capability — **excluded on sanctions regardless of score** |
| **CNNC / CGN** | Indigenous cask capability at scale — **excluded**: CGN on the US Entity List (2019); bilateral technology-transfer restrictions in both directions |

## B3. Obtainability-adjusted ranking — the ranking that should drive strategy

The raw scorecard ranks *capability*. It does not answer the question the sponsor is actually asking, which is *"who will do a deal with me?"* Multiplying the total by the licensing-willingness score ÷ 5 gives a deliverability-adjusted view:

| Rank | Partner | Raw | × willingness | **Adjusted** |
|---|---|---|---|---|
| **1** | **NAC International** | 3.94 | ×1.00 | **3.94** |
| **2** | **Doosan Enerbility** | 3.39 | ×1.00 | **3.39** |
| **3** | **Kanadevia (Hitachi Zosen)** | 3.69 | ×0.80 | **2.95** |
| **4** | **ENSA** | 3.39 | ×0.80 | **2.71** |
| 5 | Orano TN | 4.30 | ×0.60 | 2.58 |
| 6 | Holtec | 4.22 | ×0.60 | 2.53 |
| 7 | GNS | 3.90 | ×0.60 | 2.34 |
| 8 | L&T | 2.96 | ×1.00 | 2.96 |

> **The central WS11 recommendation: do not look for one partner. The two best-scoring firms (Orano TN, Holtec) are the two least likely to license, because for them a licensee is a future competitor. The right structure is a TWO-PARTY deal — an IP licensor that wants to be asset-light (NAC, or GNS as a motivated seller) paired with a heavy-fabrication host that has capacity, certifications and cost advantage but no IP (Doosan, L&T, ENSA).** This is also exactly the Model C-brownfield configuration that A5 identified as the only value-creating one. The economics and the partner analysis converge on the same answer.

## B4. Hard constraints — these are vetoes, not score deductions

| Constraint | Who it binds | Effect |
|---|---|---|
| **10 CFR Part 810** (DOE) | Holtec, NAC, Westinghouse, BWXT — any US-origin design/assistance | Specific authorisation needed outside general-authorisation countries. ★ **Verified precedent: Holtec authorised for India with TCE and L&T, Mar 2025.** Budget **6–18 months** and put it on the critical path (see A9) |
| **10 CFR Part 110** (NRC) | Export of the hardware itself | Separate from 810; needed for physical cask export |
| **French state influence / IEF FDI screening** | Orano TN, Framatome | Nuclear is a protected sector; ~90% state ownership means the counterparty is the French state. Long approval, political optionality against you |
| **German export control (BAFA) + utility ownership** | GNS / Siempelkamp | CASTOR technology export needs BAFA approval; four utility shareholders make decision-making slow. Offsetting: a closing home market makes them willing |
| **Sanctions** | Rosatom and all subsidiaries | **Absolute veto** for any Western-linked sponsor or lender, irrespective of the 3.34 score |
| **US Entity List + PRC export controls** | CGN (listed 2019), CNNC | **Absolute veto**; also blocks Chinese equipment in a US/EU-facing supply chain |
| **NSG dual-use (Part 2) controls** | All | Cask designs are generally not NSG Trigger List but several components and the design data fall under dual-use control |
| **Existing exclusivity / capacity locks** | Orano TN ↔ EDF; Holtec ↔ Ukraine CSFSF; GNS ↔ German utilities; ★ **ENSA ↔ GE Hitachi component agreement**; NAC ↔ Kanadevia parent consent | Diligence each before term sheet. ENSA's GEH commitment in particular may consume the very capacity a JV would need |
| **Nuclear liability regimes** | All, in target market | India's CLNDA supplier-liability provision is a live deal-breaker for US and French suppliers and must be resolved before any India-sited structure |

## B5. Indicative deal structures — top four

**Royalty benchmark:** full design + CoC transfer **5–8%** of net hardware sales plus upfront; component/fabrication-only licence **2–4%**; JV where IP is contributed as equity **2–3.5%** on top of the equity return. [E], Tier 4 — must be re-benchmarked against the WS9 precedent set.

### Deal 1 — NAC International: technology licence (Model B) — **RECOMMENDED FIRST APPROACH**
- **Structure:** territory-exclusive manufacturing and sales licence for MAGNASTOR/UMS-class designs. No equity.
- **Consideration:** **$18–25m upfront**, **4.5–6.0% running royalty** on net hardware revenue, minimum annual royalty from Yr 5 to protect the licensor.
- **IP:** licensee gets the ASME III design report, drawings, WPS/PQR library and CoC amendment support. Design authority stays with NAC. **Design-basis and calculation-package escrow** released on NAC insolvency or change of control.
- **Term:** 15 years + 10-year extension at 75% royalty. Territory exclusivity for 7 years subject to minimum volumes.
- **Governance:** joint technical committee; NAC approval on design changes; NAC audit rights.
- **Exit:** licence assignable with consent; step-in rights for the licensor on quality failure.
- **Conditions:** ★ DOE Part 810 specific authorisation; Kanadevia parent consent.
- **Why first:** highest obtainability score, lowest capital, cleanest IP, and NAC's own business model already depends on subcontract fabrication.

### Deal 2 — GNS / Siempelkamp: JV (Model C) — **HIGHEST UPSIDE**
- **Structure:** **60 / 40** JV (local sponsor / GNS). Brownfield, hosted in a partner heavy shop.
- **Contributions:** GNS contributes the CASTOR design licence + ductile-iron casting know-how + qualified personnel, valued at **€55–70m** for equity. Local sponsor contributes site, building, working capital and market access.
- **Royalty:** **2.5–3.5%** on top of the equity return (below Deal 1 because IP is equitised).
- **Governance:** 3/2 board; reserved matters = IP licensing to third parties, capex >€10m, change of design authority. GNS holds a technology veto.
- **Exclusivity:** 7 years in territory; GNS retains Germany and existing contracts.
- **Exit:** put/call at **8× trailing EBITDA** after Yr 7; tag/drag standard; GNS ROFR.
- **Conditions:** BAFA export approval; consent from four German utility shareholders (the hardest gate).
- **Why:** GNS holds the only genuine metal-DPC casting franchise, and metal-cask pricing (~$3.0m) is the **single assumption that flips the project NPV positive** (A7). This deal buys the product positioning the model needs.

### Deal 3 — Orano TN: minority-partner JV (Model C)
- **Structure:** **51 / 49** (local / Orano). Orano contributes TN design, transport licensing competence, and back-end services pull-through.
- **Royalty:** 3–4%; Orano takes an **exclusive right to supply transport and loading services** into the territory — this is how Orano makes the deal worth doing, and it is also how the sponsor gives away the services annuity identified in A8. **Negotiate hard here: cap Orano's services exclusivity at transport only and retain loading/site services.**
- **Governance:** 3/2 local; Orano veto on design and on nuclear-safety matters.
- **Conditions:** French IEF FDI decree; APE/CEA sign-off. Assume 12–18 months.
- **Assessment:** best technology and licence portfolio in the set; lowest deliverability and the most value leakage to the partner.

### Deal 4 — Doosan Enerbility or L&T: fabrication-only JV (host for Deal 1 or 2)
- **Structure:** **70 / 30** (sponsor / fabricator). Not an IP deal — this is the *host* for the design obtained under Deal 1 or 2.
- **Contributions:** fabricator contributes bay space, cranes, machine tools, existing ASME N-stamp and NQA-1 programme, and the workforce; sponsor contributes the licensed design, working capital and offtake.
- **Commercials:** cost-plus tolling at 12–15% margin, or equity participation.
- **Why:** delivers the 55% capex reduction and (in India) the ~$118m NPV uplift that A7 quantifies. ★ L&T is already inside Holtec's Part 810 perimeter, which materially de-risks the export-control path.
- **Watch:** India's CLNDA supplier liability; capacity already committed elsewhere.

---

## C. CONCLUSIONS

1. **Greenfield independent entry (Model A) is not investable.** MES >100 units/yr; NPV −$358m at 50/yr. The $79m scale-invariant development cost is nearly as large as the plant capex per unit of capacity at small scale.
2. **The only value-creating configuration is Model C-brownfield: a licensed or JV design, in an existing certified heavy shop, at ~50 units/yr, selling premium metal dual-purpose casks.** NPV **+$26m** at a 10% WACC — thin, and dependent on the ASP assumption.
3. **MES = 45–50 units/yr**, defended by three scale-invariant tolls (certification, IP, minimum QA organisation) and validated against the observed global map of who actually manufactures casks.
4. **Captive-demand threshold: ~25–31 reactors** (steady state), **~20–22** with a backlog, **~15–17** absolute floor with a brownfield host and premium pricing. Spain/ENSA is the exception that proves the rule — a shared-overhead brownfield, not a greenfield.
5. **A 100/yr plant exceeds the addressable market.** It would need >35% of the global open market against four incumbents with spare capacity.
6. **Partner strategy: two parties, not one.** NAC International (IP, asset-light, willing) or GNS (motivated by a closing home market, and holder of the metal-cask franchise that fixes the pricing assumption), paired with Doosan / L&T / ENSA as fabrication host.
7. **Enter for the licence position and the services annuity, not for the factory.** The factory does not earn its cost of capital. The 40-year services tail does.

## D. THE FIVE ASSUMPTIONS MOST LIKELY TO BE WRONG

| # | Assumption | Value | Why it may be wrong | Impact if wrong |
|---|---|---|---|---|
| **1** | **ASP $2.30m per system** | Drives all revenue | Triangulated from **one** contract (★8) via an assumed cask count. Could be ±30%. Competitive tendering against amortised incumbents could push it below $2.0m | ±$110–143m NPV. **Flips the entire investment case in either direction.** Kill-or-proceed variable |
| **2** | **Building cost $4,800/m²** | 38–44% of plant capex | Derived from ★1 by dividing C$50m by an **assumed** 300,000 sq ft baseline for BWXT Cambridge. If the plant is 500,000 sq ft, the rate collapses to ~$3,150/m² | ±$37m NPV; ±$60m capex at 100/yr. **The assumed denominator is unverified and is the weakest link in the capex build** |
| **3** | **1.6 casks per reactor-year** | Drives the captive threshold and market size | Sensitive to burnup, canister capacity, pool policy, and — critically — whether a repository or consolidated interim storage changes demand. Higher-capacity canisters would cut unit demand ~20% | Threshold moves from 31 reactors to 25 or 39. Could invalidate the entire market-size test |
| **4** | **Model A development + licensing at $79m** | Sets MES for the independent route | Could be 2× if a regulator demands full-scale drop and thermal testing on multiple prototypes, or half if an existing design family is adapted rather than originated | MES for Model A moves from >100/yr to 60/yr (if low) — which would make independent entry arguable in a large captive market |
| **5** | **Working capital 35% of revenue, net of ~50% progress-payment recovery** | 10–13% of IC | Utilities in competitive tenders frequently refuse milestone payments. Unrecovered, NWC is ~54% of revenue | −$24m NPV, −350 bps ROIC. **Contract payment terms are worth more than any procurement saving in this business** |

**Honourable mention (arguably #1 in reality):** *that any incumbent will license at all.* The whole Model B/C thesis rests on it, and the observed behaviour of the two highest-scoring partners — Holtec building its own plants (★4, ★5) and Orano operating a closed loop with EDF — suggests they may decline at any price. If NAC and GNS both decline, there is no deal, and Model A's numbers say do not proceed alone.

---

## E. RECOMMENDED NEXT STEPS (evidence gaps to close before IC)

Because of the research constraint in §0, the following must be verified before this model is committee-ready. In priority order:

1. **BWXT Cambridge existing plant floor area** — closes assumption #2 and re-bases the entire building-cost curve.
2. **Actual cask ASPs** — obtain 3–5 real contract awards (Spanish ENRESA/ENSA tender documents, US utility filings, Swiss/Axpo procurement, Ukrainian CSFSF) to replace the single ★8 triangulation.
3. **ASME N-stamp cost and duration** — from an AIA (Hartford Steam Boiler, Bureau Veritas) or a recent first-time certificate holder.
4. **Machine tool quotations** — budgetary quotes for the A1.3 list; converts the largest Tier 4 block to Tier 1.
5. **Casks-per-reactor-year** — from national SNF inventory reports (US GC-859, national waste-management-organisation filings).
6. **Royalty precedent set** — coordinate with WS9; the 4.5–6% assumption is currently unanchored.
7. **Partner willingness** — discreet market soundings of NAC and GNS. This is a binary that no amount of desk research resolves.

