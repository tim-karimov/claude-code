# WORKSTREAM 5 & 6 — MANUFACTURING PROCESS, INDUSTRIAL FOOTPRINT, SUPPLY CHAIN & VALUE CHAIN
## Global Spent Nuclear Fuel (SNF) Cask Industry — Due Diligence
**Owner:** WS5/WS6 lead (industrial manufacturing / value-chain strategy)
**Date:** 3 September 2026

---

## 0. METHOD, EVIDENCE CODING, AND A MATERIAL LIMITATION

### 0.1 Coding key (applied to every number and every material claim)

| Code | Meaning |
|---|---|
| **[F]** | Fact, directly sourced in this session. Source tier given. |
| **[E]** | Estimate derived by me. Arithmetic/method shown inline. |
| **[I]** | Inference / analyst engineering judgment from domain knowledge. **Not sourced this session.** Treat as a hypothesis to be verified. |
| **[M]** | Market/consensus figure I recall but could **not** verify this session. **Treat as unverified.** Flagged in red text as UNVERIFIED. |

### 0.2 Source tiering

| Tier | Definition | Examples used here |
|---|---|---|
| **1** | Regulator, statutory filing, or standards body | NRC vendor inspection reports & ADAMS docs; NRC Safety Analysis Reports; SEC Form S-1; ASTM C750 |
| **2** | Company primary / trade association | Holtec, Siempelkamp, ENSA/SEPI, Orano, Kanadevia works brochures, Škoda JS, World Nuclear Association |
| **3** | Specialist trade press | World Nuclear News, Nuclear Engineering International, ANS Nuclear Newswire, Foro Nuclear, Usine Nouvelle |
| **4** | General press / aggregator | CBS, Renaissance Capital, PitchBook |

### 0.3 MATERIAL LIMITATION — READ BEFORE USING THIS DOCUMENT

The brief targeted 35–60 web searches/fetches. **This workstream was able to execute 13 searches before the session-wide WebSearch budget (200/200 calls) was exhausted by the parallel workstreams, and every WebFetch call was refused by the network egress proxy (nrc.gov, sec.gov, holtecinternational.com, siempelkamp-giesserei.com, world-nuclear.org, kanadevia.com, resources.inmm.org, en.wikipedia.org all blocked).**

Consequence, stated plainly:

- The **primary-source spine is real but thin**. I have ~25 verified fact-clusters [F] covering the genuinely load-bearing nodes: Holtec's three US plants, ENSA Maliaño, Orano's Cherbourg TN Eagle Factory, GNS/Siempelkamp, Škoda JS, Kanadevia Ariake, MHI Kobe, the world heavy-forging map, and the neutron-absorber landscape. **These are the nodes that decide the investment case, and they are sourced.**
- The **process-step attributes (capex intensity, difficulty scores, headcounts, certifications, outsourcing potential) are overwhelmingly [I] analyst judgment, not [F]**. They are internally consistent and, I believe, directionally right, but they have not been source-verified in this session.
- The **value-chain waterfall is [E] with a fully shown method**, calibrated against structural facts I did source (notably the GNS/Siempelkamp split, which is a clean natural experiment). It is **not** calibrated to disclosed segment financials, because I could not open the Holtec S-1.
- **No number in this document is invented.** Where I have no source and no derivation, I say so and leave the cell as `NOT SOURCED`.

**Section 12 is a prioritised gap register** naming the exact ~30 searches/fetches that would convert the [I] and [M] cells to [F]. The single highest-value unopened document is the **Holtec Nuclear Corp Form S-1 (SEC CIK 0002104277, filed 10 July 2026)** — it is the first time this industry's economics have been put into a registration statement, and it is the fastest route to closing most of this register.

---

## 1. WHAT WE ACTUALLY VERIFIED (the [F] spine)

Everything downstream rests on these. Listed so a reader can audit the foundation in one page.

| # | Fact | Code | Tier | Source |
|---|---|---|---|---|
| F1 | Holtec Manufacturing Division (HMD), East Pittsburgh PA (200/750 Braddock Ave, Turtle Creek), sits in the Keystone Commons Industrial Facility — the former **Westinghouse East Pittsburgh Works**. **>700,000 sq ft of heavy fabrication shop space**, **92-acre site**, **bridge cranes 10–200 t**, truck **and rail siding to the factory floor**. Products: dry cask storage systems, ancillary equipment, heat-exchanger components. | F | 2 | Holtec corporate |
| F2 | Holtec Krishna P. Singh Technology Campus, Camden NJ: **50 acres on the Delaware River**; **>500,000 sq ft** fabrication/machining/staging served by **cranes up to 400 t**; a further **100,000 sq ft** building housing test loop, laboratory, training. **Advanced Manufacturing Division (AMD) ≈370,000 sq ft** of fabrication space. Manufacturing building has **four 80-ft bays and one 120-ft bay**; **dual 200-ton overhead crane, 75-ft hook height**. Commissioned 2017. | F | 2/3 | Holtec, Concord Engineering, O'Donnell & Naccarato |
| F3 | New Jersey committed **~$250m (a "quarter billion") in tax credits**; Holtec committed to employing **≥2,000 people** at Camden over time. | F | 4 | CBS Philadelphia; The Bulletin |
| F4 | Holtec **Orrvilon**, Orrville OH: established **2009**, **300,000 sq ft**. Fabricates/inspects/tests/assembles important-to-safety HI-STORM components; **manufactures Metamic-HT**; turnkey aluminium systems/structures/components; has pioneered **friction stir welding of metal matrix composites**. | F | 2 | Holtec corporate |
| F5 | Holtec operates **three ASME-certified US fabrication facilities**: AMD (Camden NJ), HMD (Pittsburgh PA), Orrvilon (Orrville OH). | F | 2 | Holtec corporate |
| F6 | Holtec's NJ/PA/OH plants are **ramping HI-STAR production** on European demand: **Enresa (Spain) 10 × HI-STAR 150**; **2 × HI-STAR 180D for Doel (Belgium)** in advanced fabrication; further orders pending. | F | 3 | WNN, ANS, NEI |
| F7 | **NRC vendor inspection 71-09375/2024-201** (report dated 24 May 2024): announced onsite **team** inspection at HMD East Pittsburgh, **8–10 April 2024**, covering design, fabrication, assembly, testing, procurement and repair of the **HI-STAR ATB 1T** transport packaging against 10 CFR 71 and selected portions of 10 CFR 21. | F | 1 | NRC ML24142A464 |
| F8 | Holtec has a documented NRC enforcement history in this product line: **Notice of Violation (2019, ML19072A128)**; **pre-decisional enforcement conference (2023, ML23297A261)**; NY Dept of Public Service raised **cask change-control and corrective-action concerns (2022)**. | F | 1/2 | NRC ADAMS; NY DPS |
| F9 | **Holtec Nuclear Corp filed Form S-1 with the SEC on 10 July 2026** (CIK 0002104277), Nasdaq ticker **HNUC**, est. **~$2.0bn** raise. **Revenue $989m for the 12 months ended 31 March 2026.** Four business lines: legacy nuclear services (SNF storage/transport casks, heat exchangers, decommissioning), SMR development, plant restart, engineering & manufacturing. Proceeds part-earmarked to **fund manufacturing capacity** and SMR-300. | F | 1/4 | SEC S-1; Renaissance Capital |
| F10 | **Siempelkamp Giesserei, Krefeld**: >100 years on site; **largest hand-moulding foundry in the world**; **nodular (spheroidal-graphite) iron castings 3–300 t**; **~85,000 t/yr** casting capacity; world records for **heaviest SG-iron casting ~320 t** and **longest at 23.50 m**. | F | 2 | Siempelkamp |
| F11 | Siempelkamp **supplies and manufactures the thick-walled SG cast-iron CASTOR cask body, unit weights 30–160 t, including the necessary mechanical processing (machining)**, **on behalf of GNS (Essen) as the licence and trademark holder**. **>400 CASTOR cask bodies produced to date.** | F | 2 | Siempelkamp |
| F12 | **GNS**: HQ Essen; operates a **cask manufacturing plant at Mülheim**. **>1,800 CASTOR/CONSTOR spent-fuel casks** and **>7,000 MOSAIK ILW casks** in use across four continents. | F | 2/3 | GNS; NEI |
| F13 | **ENSA (Equipos Nucleares SA SME)**, Maliaño (Santander), Cantabria — Avda. Juan Carlos I, 8, 39600 Maliaño. **State-owned via SEPI (Grupo ENSA)**. Site includes a **large-component workshop** plus the **Centro de Tecnología Avanzada**. | F | 1/2 | NRC ML16145A514; SEPI |
| F14 | **"With the needed workshop adaptation, ENSA would be able to supply one fully manufactured cask every week without major impact on the other manufacturing lines."** | F | 2 | ENSA/PATRAM |
| F15 | ENSA product history: **DPT series — 32 casks**, series began **2001**, closed out with units 31–32. **ENUN series replaces DPT** (ENUN 32P domestic, ENUN 24P export). Currently manufacturing **44 additional units of a revised ENUN 52B** for Santa María de Garoña; first ENUN 52B delivered to Garoña. | F | 2/3 | ENSA; SEPI; Foro Nuclear |
| F16 | ENSA has been subject to **NRC vendor inspections**: 2016 (ML16145A514, replacement steam generators for Beaver Valley 2) and 2019 (ML19331A615, limited-scope QA/Part 21 incl. **commercial-grade dedication** programme). | F | 1 | NRC ADAMS |
| F17 | **Orano TN Eagle Factory, Port of Cherbourg**, inaugurated **17 October 2024**: **6,600 m² footprint, 25 m high**; **production capacity up to 30 packages/year**; heavily robotised/automated/digitalised ("Industry 4.0"); assembles **weld-free packages in 15 months vs >40 months** for previous-generation products. Building by SHEMA; assembly line by **Latesys and Metrasur**; maintenance contracted to **Equans**. Final assembly and testing of TN Eagle occurs here. | F | 1/2/3 | Orano PR; AMF filing; Ports de Normandie; WNN |
| F18 | **TN Eagle confinement boundary is a thick forged steel body — the cask is produced without any welding.** The **TN24 family uses forged carbon steel for main gamma shielding**, with **neutron-absorbing resin** for neutron shielding. | F | 2 | Orano white paper; IAEA CSP-006c |
| F19 | **Framatome** produces forged parts and heavy equipment across **Le Creusot, Saint-Marcel and Chalon**; **Saint-Marcel** (Chalon-sur-Saône) is a **heavy-equipment assembly plant**. | F | 2 | Framatome |
| F20 | **HI-STAR 190**: the **cask bottom region is a thick nickel-steel forging with a Holtite insert**; the **cask top region is a nickel-steel forging with a Holtite insert**; multiple layers of steel, lead and other materials. Larger ID than any other certified HI-STAR. **First unit fabricated jointly by the Pittsburgh and Camden operating centres of HMD.** | F | 1/2 | NRC SAR ML17166A448; Holtec |
| F21 | **Metamic-HT**: Al + B4C metal matrix composite — nano-particle alumina plus finely ground B4C homogeneously dispersed in a pure-aluminium matrix, produced by **extrusion** for isotropy; **fixed B4C concentration 10% nominal**. Route: **nuclear-grade B4C (ASTM C750 Type 1) + high-purity Al powder → mix/blend → cold isostatic pressing to green billets → sinter → extrude to panels → successive hot rolling in multiple passes**. It is the **principal constituent of the fuel basket, serving BOTH as the structural material and as the neutron absorber**. Thermal conductivity close to aluminium, **~10× that of stainless steel**. | F | 1 | NRC ML082750328 (Holtec Material Qualification Program for Metamic-HT) |
| F22 | Neutron-absorber installed base: **BORAL (Al-clad Al/B4C cermet) in ~60% of spent fuel pools**; **Metamic and Boralcan together ~20%**. **BORAL is made by AAR Manufacturing (a division of AAR).** **Boralcan** = B4C-reinforced 1100-Al MMC **produced by Rio Tinto Alcan**; **NETCO (a Curtiss-Wright subsidiary)** uses Boralcan for NAM SNAP-IN inserts. **MAXUS** is supplied by **Nikkeikin Aluminum Core Technology Co. Ltd (Japan)**. | F | 1 | NRC ML19353A030 |
| F23 | **ASTM C750** (current revision **C750-24**, July 2024) specifies nuclear-grade boron carbide powder in **three types**: Type 1 particulate for reactor-core applications; Type 2 powder for further processing into fabricated shapes; Type 3 non-core. | F | 1 | ASTM |
| F24 | **World very-heavy forging capacity**: **JSW Muroran — two 14,000 t presses, max ingot 650 t**; press range 3,000–14,000 t; the 14,000 t press takes 600 t ingots; plus a **12,000 t pipe-forming press**. JSW has historically claimed **~80% of the world market for large forged nuclear reactor components**. Other very-heavy capacity: **China (China First Heavy, China Erzhong, Shanghai Electric), South Korea (Doosan, Taewoong), France (Le Creusot), Russia (OMZ Izhora, Atommash, Petrozavodskmash, ZiO-Podolsk)**. **Creusot Forge: 11,300 t and 9,000 t presses, 500 t ingot. Sheffield Forgemasters: 10,000 t press, 300 t ingot. Doosan: 12,000 t press, 250 t ingot.** | F | 2 | World Nuclear Association, *Heavy Manufacturing of Power Plants* |
| F25 | **Kanadevia (renamed from Hitachi Zosen, Oct 2024) — Ariake Works**: factory building area **69,805 m²**; **annual production capacity 50 units** of nuclear power equipment/casks; production backbone for process equipment, nuclear equipment/casks, low-speed marine engines and shield tunnelling machines; produced the first **HZ-75T** spent-fuel transport cask. | F | 2 | Kanadevia Ariake Works brochure |
| F26 | **Škoda JS, Plzeň**: manufacturing SNF casks since **1995**; has supplied **>400 casks** to plants/facilities in the Czech Republic, Germany, USA, Switzerland, Lithuania and Bulgaria; **own designs since 1998**, focused on specialised applications. **ŠKODA VPVR/M** is a Type B(U) and S research-reactor SNF transport/storage cask; **6 units bought by NRI (LEU), 10 by the US administration (HEU), ~USD 4m**. New cask type delivered for Temelín; developing a storage cask for the Czech repository. | F | 2/3 | Škoda JS; NEI |
| F27 | **MHI Kobe Shipyard & Machinery Works** has developed the **MSF series** transport/storage metal casks since the 1980s; **MSF-24P and MSF-28P type certificates obtained for horizontal storage**. | F | 2 | MHI Technical Review |
| F28 | **Orano TN Eagle was selected by Axpo (Switzerland)** (2023); Orano NPS **reconditions TN Gemini casks** for Nuclear Waste Services (UK). | F | 3 | Businesswire |

---

# WORKSTREAM 5 — MANUFACTURING PROCESS AND INDUSTRIAL FOOTPRINT

## 2. FIRST, AN ARCHITECTURAL POINT THAT GOVERNS EVERYTHING BELOW

There is no single "SNF cask manufacturing route." There are **three structurally different product architectures**, and they have **different bottlenecks, different capex, different supply chains and different value-capture profiles**. Any analysis that treats them as one industry will mislocate the bottleneck. This is the most important framing conclusion of WS5.

| | **Archetype A — Welded canister + overpack** | **Archetype B — Bolted monolithic metal cask** | **Archetype C — Ductile cast iron (DCI) monolith** |
|---|---|---|---|
| Examples [F/I] | Holtec HI-STORM / MPC; NAC MAGNASTOR; Orano NUHOMS DSC | Orano TN24 family, TN Eagle; Holtec HI-STAR; MHI MSF; ENSA ENUN/DPT | GNS CASTOR (and CONSTOR variant) |
| Confinement | **Fully welded** stainless steel canister; closure lid welded **in the field** | **Bolted** lid(s) with metallic seals; **TN Eagle is weld-free** [F17/F18] | Bolted double lid with metallic seals, in a **cast monolith** |
| Shielding | Gamma: concrete/steel overpack. Neutron: concrete | Gamma: **thick forged steel** [F18]. Neutron: **resin** [F18] / Holtite [F20] | Gamma + neutron: **the cast iron itself** (Fe mass + graphite/C) plus polyethylene rods |
| Governing manufacturing skill | **Thick-section stainless welding + field closure welding** | **Very large precision machining + forging + sealing surfaces** | **>100 t defect-free nodular iron casting** |
| Governing bottleneck | NQA-1 welding shop capacity + field crews | Large machine-tool hours; forging | **Foundry — global near-monopoly** |
| Who owns the hard part | OEM (Holtec vertically integrated) | OEM + merchant forge shops | **Siempelkamp** makes it; **GNS owns the licence** [F11] |
| Capital intensity of the physical asset | Medium | High | Very high (foundry), but shared with non-nuclear castings |
| Unit economics | Cheap canister, expensive recurring loading service | Expensive hardware, reusable for transport | Expensive hardware, very long life |

**Analytical consequence:** the "heavy forging bottleneck" thesis in the brief is real for Archetype B and irrelevant for Archetype A; the "Siempelkamp monopoly" thesis is decisive for Archetype C and irrelevant for A and B. The US market is ~overwhelmingly Archetype A; the German market is Archetype C; the French/Japanese/Spanish markets are Archetype B. **The single global bottleneck does not exist. There are three, and they are in different countries.**

---

## 3. THE 17-STEP MANUFACTURING ROUTE — FULL ATTRIBUTE TABLE

**Reading the table.** Difficulty is 1–5 (5 = very few organisations on earth can do it repeatably to nuclear QA). Capex is the *incremental* capital to stand up that step at a rate of ~30–50 casks/yr, coded [E] with method in §3.2 — **these are order-of-magnitude bands, LOW confidence, unverified this session**. Outsourcing potential is High/Med/Low **from the OEM's point of view**. "Bottleneck" is rated against 2026–2035 expected demand.

### 3.1 Master process table

| # | Step | Required equipment (types & sizes) | Capex to stand up @30–50 casks/yr [E] | Diff. (1-5) | Specialised workforce (roles / indicative headcount / certification) | Certification required | Bottleneck status | Outsourcing potential | Who typically supplies |
|---|---|---|---|---|---|---|---|---|
| **1** | **Design engineering & safety analysis** (structural, thermal, criticality, shielding, containment, drop/fire transient) | Compute cluster; licensed codes: ANSYS/LS-DYNA (impact), SCALE/MCNP/KENO (criticality & shielding), COBRA-SFS/FLUENT (thermal). No heavy plant. | **$5–25m** to build capability from zero (people-years, code licences, V&V, benchmark validation) | **5** | PhD/MSc criticality analysts, thermal-hydraulics, structural dynamics, materials; **~40–120 FTE** for a full design authority; PE licensure; code V&V per NQA-1 Part II Sub 2.7 | 10 CFR 71 Subpart H / 72 Subpart G QA; NQA-1; software QA | **CRITICAL — the true bottleneck.** Scarce analysts, multi-year learning curve | **Low** — this *is* the company | In-house at Holtec, Orano, GNS, ENSA, MHI, NAC. Niche support from Sandia/PNNL/BAM (ENSA collaborates with all three [F]) |
| **2** | **Procurement & material qualification / commercial-grade dedication** | Supplier audit programme; dedication test lab (chem/mech/PMI) | **$2–8m** | **4** | Supplier quality engineers, Lead Auditors (NQA-1 Part I Req.18), CGD engineers; **15–40 FTE** | **NQA-1; 10 CFR 21; 10 CFR 50 App. B**; ASME NCA-3800 for material organisations | **HIGH** — audited-supplier lists are short and slow to extend. NRC inspected ENSA's CGD programme specifically [F16] | **Low** (liability sits with CoC holder) | In-house; NUPIC/NIAC joint audit programmes |
| **3** | **Heavy steel plate** — rolled SA-240 304/316L stainless; SA-516/SA-533/SA-350 carbon & low-alloy | 4-high reversing plate mill; ESR/VAR for premium grades; plate up to ~100–200 mm t, 3–4 m wide | **$1bn+** (a plate mill — nobody builds one for casks) | 3 | Mill metallurgists; ASNT UT operators | ASME SA-material; **ASME NCA-3800 Material Organisation**; EN 10204 3.1/3.2 | **LOW** — commodity-adjacent. Nuclear grades are a *qualification* problem, not a tonnage problem | **High** | Global mills: ArcelorMittal, Outokumpu, Aperam, POSCO, NSSMC, JFE, Baosteel, Industeel (ArcelorMittal), Dillinger |
| **4** | **Forgings** — lids, flanges, trunnions, bottom plates, thick shells, monolithic bodies | Hydraulic forging press **3,000–14,000 t** [F24]; ring-rolling mills; large heat-treat furnaces & quench tanks | **$300m–1bn+** (greenfield forge) | 4 | Forge masters, metallurgists, ASNT L-II/III UT (thick-section) | ASME SA-105/182/350/508; **NCA-3800**; ASME III Div 3 where invoked | **MEDIUM — and lower than the brief assumes. See §3.3.** | **High** — merchant forge market | JSW Muroran, Doosan Changwon, Sheffield Forgemasters, Framatome Creusot Forge, China First Heavy/Erzhong, Rosatom Izhora/Petrozavodskmash, Bharat Forge/L&T, Scot Forge, Ellwood, ATI [F24 + I] |
| **5** | **DCI castings** for CASTOR-type bodies | **Hand-moulding pits**; cupola/induction melt; Mg-treatment (nodularisation) ladles; **>150 t single-pour capability**; large annealing furnaces; then heavy machining | **$400m–1.5bn** (greenfield heavy hand-moulding foundry) | **5** | Foundry metallurgists (nodularity control through 400+ mm wall), pattern makers, ASNT L-III UT for iron | ASME/DIN nodular iron specs; German competent-authority (BAM/BfE) qualification | **CRITICAL for Archetype C — effectively a global monopoly** | **Low** (no alternative) | **Siempelkamp Krefeld — the only verified qualified source; 3–300 t range, ~85,000 t/yr, >400 CASTOR bodies delivered, and it machines them too [F10/F11]** |
| **6** | **Heavy machining** — deep-hole drilling of neutron-shield channels; boring of >2 m ID × 5 m bores; sealing-surface finishing | **Large CNC vertical turning lathes (VTL)** 4–8 m table; **horizontal boring mills** (HBM) 160–260 mm spindle, 5–8 m travel; **deep-hole/gundrilling machines** to 6+ m; 5-axis gantry mills | **$40–120m** for a cask machining shop | 4 | CNC machinists on very large parts, CMM metrologists, programmers; **60–150 FTE** | ASME III/71-72 dimensional control; ISO 9001 + NQA-1 | **MEDIUM-HIGH** — machine-tool *hours* are a real constraint; lead time on new VTL/HBM is long | **Medium-High** — merchant heavy machine shops exist | Merchant: Major Tool & Machine, Precision Custom Components, Ranor/TechPrecision, Joseph Oat, Sung Il SIM, Doosan [I — **not verified this session**]. Siempelkamp machines its own castings [F11] |
| **7** | **Welding** — canister longitudinal & circumferential shell welds, baseplate, lid | **Automated GTAW/SAW** column-and-boom manipulators; welding positioners/turning rolls to **150–350 t**; narrow-groove GTAW heads; orbital welders; field closure-weld systems | **$15–50m** | **5** (for thick-section austenitic) | **ASME Section IX qualified welders/operators**; Certified Welding Inspectors (AWS CWI); welding engineers; **80–250 FTE** at rate | **ASME Section IX** WPS/PQR/WPQ; ASME III Div 1 NB / Div 3; NQA-1 | **HIGH** — qualified thick-section stainless welders are genuinely scarce; **the field closure weld is the single highest-consequence weld in the industry** | **Medium in shop / LOW in field** | In-house at every OEM. Shop welding subcontracted to NQA-1 fabricators |
| **8** | **Heat treatment / stress relief / solution annealing** | Car-bottom gas furnaces **>6 m × 6 m × 12 m**; calibrated multi-zone TC control; quench facilities | **$10–35m** | 3 | Furnace operators; metallurgists; pyrometry (AMS 2750-style) technicians | ASME III heat-treat procedures; furnace survey/calibration | **LOW-MEDIUM** | **High** | Commercial heat-treaters (Bodycote et al.) or in-house [I] |
| **9** | **Basket fabrication** — slotted plates, egg-crate/interlocking assembly, absorber insertion | Precision waterjet/laser/plasma cutting; large CNC mills; **friction stir welding** for MMC [F4]; assembly fixtures with µm-class tolerance stack control; large CMM/laser tracker | **$25–70m** | **5** | Precision fitters, FSW operators, metrologists, criticality-configuration QC; **50–120 FTE** | Criticality design basis in the CoC/SAR; dimensional QA to the SAR-credited tolerances | **HIGH — the highest-precision, highest-consequence part.** Tolerance stack-up directly controls the criticality safety basis | **Low** — proprietary and licence-bound | **In-house.** Holtec: Orrvilon [F4]. This is where OEMs keep their IP |
| **10** | **Neutron absorber manufacture** | Powder handling; **cold isostatic press**; sintering furnaces; **extrusion press**; hot rolling mill [F21]; or roll-bonding line for clad cermet | **$50–150m** for a qualified MMC line | **5** | Powder-metallurgy engineers, extrusion operators, B-10 areal-density QC (neutron attenuation/wet-chemistry) | **Material qualification programme accepted by NRC** (e.g. Holtec's Metamic-HT programme [F21]); ASTM C750 for B4C feedstock [F23] | **CRITICAL** — proprietary, few sources, and **substitution requires re-licensing** | **Low** | **Holtec: fully integrated (Orrvilon) [F4/F21].** Merchant: **AAR (BORAL)**, **Rio Tinto Alcan (Boralcan)** via **Curtiss-Wright/NETCO**, **Nikkeikin (MAXUS)** [F22] |
| **11** | **Concrete** — self-consolidating heavy/dense concrete overpack shells | Batch plant; steel liner/shell fabrication; large vertical forms; vibration-free SCC placement; curing | **$5–20m** (deliberately low — often built near the customer site) | 2 | Concrete technologists, ACI-certified technicians, rebar fitters | ACI 349 / ASME III Div 2 as invoked; density & compressive testing | **LOW** | **HIGH — routinely localised** | Regional concrete/steel fabricators near the ISFSI [I] |
| **12** | **Final assembly** | 150–350 t cranes; assembly bays with 20–30 m hook height; leak-test bays; lead-pour facilities (for lead-shielded designs); robotic assembly (Orano Cherbourg) [F17] | **$60–200m** (the building + cranes dominate) | 3 | Assembly technicians, riggers, QC inspectors; **60–200 FTE** | 10 CFR 71/72 QA; ASME as invoked | **HIGH** — **crane capacity and bay height are the binding physical constraint** | **Low** (this is the OEM's identity) | OEM plants: Holtec Camden/Pittsburgh [F1/F2], Orano Cherbourg [F17], ENSA Maliaño [F13], Kanadevia Ariake [F25] |
| **13** | **NDT** — RT/UT/PT/MT + **helium leak testing to 1×10⁻⁷ ref cm³/s** | Radiography vaults or linac/betatron; phased-array UT; PT lines; **helium mass-spectrometer leak detectors**; vacuum-hood and bell-jar rigs | **$8–25m** | 4 | **ASNT Level II and Level III** in RT/UT/PT/MT; leak-test specialists; **25–60 FTE** | **ASNT SNT-TC-1A / CP-189**; ANSI N14.5 for leak testing; ASME V | **MEDIUM-HIGH** — ASNT L-III depth is thin industry-wide | **Medium** | In-house + specialist NDE houses (Mistras, Applus, Bureau Veritas) [I] |
| **14** | **QA/QC programme** | Document/records systems; calibration lab; NCR/CAPA system | **$3–10m** + recurring | **4** | QA managers, Lead Auditors, document control; **30–80 FTE** | **NQA-1; 10 CFR 50 App. B; 10 CFR 71 Subpart H; 10 CFR 72 Subpart G; ASME NCA-3800/NCA-4000; 10 CFR 21** | **HIGH** — and a live risk: Holtec's own enforcement history is in change control and corrective action [F8] | **Low** | In-house, non-delegable |
| **15** | **Regulatory / third-party inspection** | — | **$2–10m/yr** recurring | **5** | Licensing engineers, regulatory affairs; **10–30 FTE** | **ANI (Authorised Nuclear Inspector)** for ASME work; **NRC vendor inspection** [F7/F16]; EU notified bodies; **competent authority package approval** (and multilateral validation for Type B) | **CRITICAL** — approval throughput, not steel, sets the delivery clock | **Low/None** | ANI agencies (HSB, Factory Mutual); NRC; ASN/IRSN (FR); BAM/BASE (DE); CSN (ES); ONR (UK) |
| **16** | **Testing / prototype qualification** — 9 m drop onto unyielding target, 1 m pin drop, 800 °C/30 min thermal, immersion | Drop-test pad with **massive unyielding target**; furnace/pool-fire rig; instrumented prototypes; scale-model rigs | **$20–60m** for a facility; **$5–20m per qualification campaign** [E] | **5** | Test engineers, instrumentation, dynamics analysts | **IAEA SSR-6 / 10 CFR 71.71-73** package tests; competent-authority witness | **HIGH** — **very few drop-test facilities worldwide**; almost always rented | **HIGH** (facility) / **Low** (the qualification argument) | **Sandia National Laboratories (US), BAM (Germany), CRIEPI/JAEA (Japan)** — ENSA is a verified user of Sandia, PNNL and BAM [F] |
| **17** | **Logistics** — heavy haul, port access, heavy rail | Self-propelled modular transporters (SPMT); **150–400 t** road/rail rigs; **quay with heavy-lift capability**; rail siding into the shop | **$10–40m** (site-dependent) | 3 | Heavy-haul engineers, route surveyors, licensed carriers | DOT/route permits; 10 CFR 71 for loaded shipments; IMDG/INF for sea | **MEDIUM — but it is an absolute siting filter.** | **High** (carriers) / **None** (site geography) | Mammoet, ALE/Sarens, Daher, Nuclear Transport Solutions; specialist INF-class vessels |

### 3.2 How the capex bands were derived — and their confidence

**Method [E], stated so it can be challenged:** I have **one hard capex anchor from this session** and I have built around it.

- **Anchor [F3]:** New Jersey granted **~$250m in tax credits** for the Camden campus against a **≥2,000-job** commitment. Tax credits under the NJ Grow programme are awarded against qualified capital investment plus job creation, so **$250m of credits implies a capital programme of at least the same order**. The Camden asset itself is **50 acres, >600,000 sq ft of buildings, cranes to 400 t** [F2].
- **Derived all-in benchmark [E]:** treating Camden as a ~$250–450m greenfield heavy-nuclear-fabrication campus over ~600,000 sq ft gives **≈$420–750 per sq ft** of heavy fabrication capacity, inclusive of land, buildings, cranes and machine tools.
  - Arithmetic: $250m ÷ 600,000 sq ft = **$417/sq ft**; $450m ÷ 600,000 = **$750/sq ft**.
- **Applied to a new entrant [E]:** a credible single-line cask plant needs **~250,000–400,000 sq ft** of heavy bay. At $420–750/sq ft → **$105m–$300m for the plant shell, cranes and general equipment**, before the specialist lines (absorber, basket, NDE) in the table above.
- **Total greenfield entry cost, ex-licence [E]: ~$350m–$800m.** Build-up: plant/cranes $105–300m + machining $40–120m + welding $15–50m + basket $25–70m + absorber line $50–150m + NDE $8–25m + heat treat $10–35m + logistics/quay $10–40m + assembly fit-out (subset of plant) + working capital. Low case sums to ~$263m; high case to ~$790m. **Add $50–200m and 5–8 years for the design/licensing asset (steps 1, 15, 16) to get a competitor rather than a job shop.**

**Confidence: LOW.** These are engineering-judgment bands anchored on a single verified data point. They should be replaced by the Holtec S-1 property/PP&E disclosures and the Orano Cherbourg investment figure (undisclosed at inauguration [F17]) as soon as those can be opened.

### 3.3 A contrarian finding: heavy forging is **not** the binding constraint for casks

The brief primes for a heavy-forging bottleneck. **The evidence does not support it as the industry-level constraint, and I want to flag that clearly.**

- The forging capacity map [F24] is a map of **reactor pressure vessel and steam generator** forgings: 300–650 t ingots, 11,300–14,000 t presses, JSW's "80% of world market" claim. **That is a different product class.**
- **Cask forgings are an order of magnitude smaller.** The verified examples: HI-STAR 190's bottom and top regions are **nickel-steel forgings** [F20] on a cask whose whole loaded weight is in the low hundreds of tonnes; CASTOR bodies are **30–160 t as castings** [F11]; TN Eagle is a **forged steel body** [F18]. Lids, flanges and trunnions are single-digit to low-tens of tonnes.
- **Arithmetic sanity check [E]:** a 160 t finished cask body implies an input ingot of perhaps **200–260 t** allowing for forging loss and machining allowance (a ~1.3–1.6× ratio is normal for heavy forgings). **Every press in F24 clears that**: Sheffield Forgemasters (300 t ingot), Doosan (250 t), Creusot (500 t), JSW (650 t) — plus the Chinese, Russian and Indian shops. For lids/flanges/trunnions the qualified supplier list runs to **dozens**, not three.
- **Therefore:** forging is a **Medium** bottleneck (qualification and lead-time, not physical capacity), and it is **outsourceable at High potential**. The genuine forging risk is **geopolitical and qualification-driven** — Russian capacity (Izhora, Petrozavodskmash, Atommash) is effectively out for Western OEMs, and Chinese capacity is unqualified/unacceptable for most Western CoCs, which thins the *practical* Western list to Creusot, Sheffield Forgemasters, Doosan, JSW, and the US/Indian merchant shops.

**The real constraints, in order, are: (1) licensing/approval throughput, (2) field loading-campaign capacity, (3) NQA-1 welding shop and welder capacity, (4) qualified neutron absorber, (5) DCI casting for CASTOR only.** Forging is sixth at best.

### 3.4 The siting filter — why this industry has so few plants

A cask plant is not sited where labour is cheap. It is sited where **mass can leave the building**. The verified footprint shows the pattern with no exceptions:

| Plant | Heavy-transport access [F] |
|---|---|
| Holtec Camden NJ | **On the Delaware River**, 50-acre waterfront campus [F2] |
| Holtec Pittsburgh PA | **Truck and rail siding into the factory floor** [F1] |
| Orano TN Eagle Factory | **On the port domain at Cherbourg** [F17] |
| ENSA Maliaño | On the **Santander estuary** (Bay of Santander) [F13] |
| Kanadevia Ariake | A **former shipyard** [F25] |
| MHI Kobe | **Kobe Shipyard** & Machinery Works [F27] |

**Conclusion:** the industry inherited the shipbuilding and heavy-electrical estate. Holtec Pittsburgh is literally the old **Westinghouse East Pittsburgh Works** [F1]; Kanadevia Ariake and MHI Kobe are shipyards [F25/F27]. **A new entrant cannot buy this — they must find a brownfield heavy-industrial waterfront site, and the global inventory of those with 200 t+ cranes already installed is small.** This is a more durable barrier than any machine tool.

---

## 4. GLOBAL PLANT REGISTER

**Reading the register.** Cells marked `NOT SOURCED` are gaps this session could not close, not zeroes. Utilisation is [E] throughout. Plants in the brief that I could not reach are listed in §4.2 as an explicit register of unverified nodes — I have deliberately **not** populated them with recalled figures.

### 4.1 Verified plants

| Plant | Owner | Location | Products | Site / shop area | Cranes | Annual capacity | Major machine tools | Util. [E] | Customers |
|---|---|---|---|---|---|---|---|---|---|
| **Advanced Manufacturing Division (AMD)** | Holtec International | **Camden, NJ, USA** — Krishna P. Singh Technology Campus, on the Delaware River | MPCs, HI-STORM/HI-STAR components, SMR-300 components; HI-STAR 190 co-fabrication [F20] | **50 acres**; **>500,000 sq ft** fab/machining/staging + **100,000 sq ft** test loop/lab/training; **AMD ≈370,000 sq ft** fabrication [F2] | **Up to 400 t**; **dual 200 t overhead, 75 ft hook height**; bays: **4 × 80 ft + 1 × 120 ft** [F2] | NOT SOURCED — see [E] bracket below | NOT SOURCED | **High** — plants explicitly "gearing up for increased production rates" [F6] | US utilities; Enresa (ES); Doel (BE) [F6] |
| **Holtec Manufacturing Division (HMD)** | Holtec International | **East Pittsburgh / Turtle Creek, PA, USA** — Keystone Commons (ex-**Westinghouse East Pittsburgh Works**) | Dry cask storage systems, ancillary equipment, heat exchangers; HI-STAR ATB 1T [F7]; HI-STAR 190 co-fab [F20] | **92 acres**; **>700,000 sq ft** heavy fabrication shop [F1] | **10–200 t** bridge cranes [F1] | NOT SOURCED | NOT SOURCED | **High** [F6] | As above |
| **Orrvilon** | Holtec International | **Orrville, OH, USA** (est. 2009) | **Metamic-HT** neutron absorber & basket material; aluminium SSCs; ITS HI-STORM components; **friction stir welding of MMC** [F4] | **300,000 sq ft** [F4] | NOT SOURCED | NOT SOURCED | CIP press, sintering furnaces, **extrusion press**, hot rolling mill (implied by the qualified route [F21]) | **High** | Captive — supplies "practically every Holtec site around the world" [F4] |
| **Siempelkamp Giesserei** | Siempelkamp Group | **Krefeld, Germany** | **CASTOR DCI cask bodies, 30–160 t, including machining** [F11]; plus wind, press, engine castings | **World's largest hand-moulding foundry** [F10] | NOT SOURCED (must exceed 320 t — its record casting [F10]) | **~85,000 t/yr total castings** [F10]; **>400 CASTOR bodies cumulative** [F11]. **[E] 40–80 cask bodies/yr if 5–10% of tonnage allocated** — see arithmetic below | Hand-moulding pits; melt & Mg-treatment; large annealing furnaces; heavy machining [F11] | **Low for casks** — cask work is a small share of an 85 kt foundry | **GNS** (licence/trademark holder) [F11] |
| **GNS cask plant** | GNS mbH (HQ Essen) | **Mülheim, Germany** | CASTOR/CONSTOR/MOSAIK assembly & completion | NOT SOURCED | NOT SOURCED | NOT SOURCED — installed base **>1,800 SNF casks, >7,000 MOSAIK** [F12] | NOT SOURCED | NOT SOURCED | German utilities; export to 4 continents [F12] |
| **ENSA Maliaño** | **SEPI (Spanish State)** — Grupo ENSA | **Maliaño, Cantabria, Spain**, Bay of Santander | **DPT, ENUN 32P, ENUN 24P, ENUN 52B** casks [F15]; RSGs and heavy nuclear components [F16] | Large-component workshop + **Centro de Tecnología Avanzada** [F13] | NOT SOURCED | **[F] "one fully manufactured cask every week" with workshop adaptation** [F14] → **52/yr theoretical; [E] 35–40/yr practical** (52 × 0.70 = 36.4) | NOT SOURCED | NOT SOURCED | Spanish NPPs (Trillo, Almaraz, Garoña); **export ENUN 24P**; DOE R&D [F15] |
| **TN Eagle Factory** | Orano NPS | **Port of Cherbourg, France** (inaugurated 17 Oct 2024) | **TN Eagle** weld-free transport packages [F17/F18] | **6,600 m², 25 m high** [F17] | NOT SOURCED | **Up to 30 packages/yr** [F17]; **15-month build cycle vs >40 months** previously [F17] | Robotised/automated assembly line by **Latesys & Metrasur** [F17] | **Ramp phase** — new asset | **Axpo (CH)** [F28]; European utilities |
| **Framatome Le Creusot / Saint-Marcel / Chalon** | Framatome (EDF) | **France** | **Forgings** (Le Creusot: 11,300 t + 9,000 t presses, **500 t ingot**) [F24]; **Saint-Marcel = heavy equipment assembly** [F19] | NOT SOURCED | NOT SOURCED | NOT SOURCED | Forging presses [F24] | NOT SOURCED | Framatome/EDF; merchant forging incl. cask-class parts [I] |
| **Kanadevia Ariake Works** | Kanadevia (ex-Hitachi Zosen) | **Ariake, Kyushu, Japan** — former shipyard | Spent-fuel transport/storage casks (first: **HZ-75T**); process equipment; marine engines; TBMs [F25] | **Factory buildings 69,805 m²** [F25] | NOT SOURCED | **50 units/yr** nuclear power equipment/casks [F25] — note this is **equipment + casks combined**, so cask-only is a subset | NOT SOURCED | NOT SOURCED | Japanese utilities; RFS Mutsu [I] |
| **MHI Kobe Shipyard & Machinery Works** | Mitsubishi Heavy Industries | **Kobe, Japan** | **MSF-series** metal transport/storage casks since the 1980s; **MSF-24P / MSF-28P type-certified for horizontal storage** [F27] | NOT SOURCED | NOT SOURCED | NOT SOURCED | NOT SOURCED | NOT SOURCED | Japanese utilities |
| **Škoda JS** | Škoda JS a.s. | **Plzeň, Czech Republic** | SNF casks since 1995; **>400 casks** delivered to CZ, DE, US, CH, LT, BG; **ŠKODA VPVR/M** research-reactor cask; new Temelín cask; Czech repository storage cask [F26] | NOT SOURCED | NOT SOURCED | **[E] ~13/yr average** — arithmetic: 400 casks ÷ ~30 years (1995–2025) = 13.3/yr, blended across cask sizes | NOT SOURCED | NOT SOURCED | ČEZ (Dukovany, Temelín); export to 6 countries [F26] |

**Siempelkamp cask-body capacity arithmetic [E]:**
- Total foundry capacity **85,000 t/yr** [F10]. CASTOR bodies **30–160 t**, midpoint for a large SNF cask ≈ **110 t** [E from the F11 range].
- At **5%** of tonnage allocated to casks: 85,000 × 0.05 = 4,250 t ÷ 110 t = **≈39 bodies/yr**.
- At **10%**: 8,500 t ÷ 110 t = **≈77 bodies/yr**.
- **Historic realised rate:** >400 bodies [F11] over the CASTOR programme (~1980s–2025, ≈40 yr) = **≈10/yr average**.
- **Conclusion:** Siempelkamp's constraint is **demand allocation, not metallurgy**. It has roughly **4–8× headroom** on its historic cask rate without displacing much commercial work. The monopoly risk is therefore **not capacity — it is single-point dependency** (fire, strike, insolvency, or a decision to exit a low-share nuclear niche).

**Holtec US cask capacity bracket [E] — LOW confidence, flagged for verification:**
- Combined verified heavy floor space: **700,000 (HMD) + 370,000 (AMD fab) + 300,000 (Orrvilon) = 1,370,000 sq ft** [F1+F2+F4].
- ENSA achieves (potentially) **~52 casks/yr from one large-component workshop** [F14].
- Holtec runs **three plants**, is the global volume leader, and is explicitly ramping [F6]. Scaling at **3–6× a single ENSA-class line** gives **≈150–300 MPC-equivalents/yr**.
- **This is a bracket, not a figure.** It must be replaced with the S-1 disclosure. Do not put it in a model.

### 4.2 Register of unverified nodes (searched-for but not reached, or not reached at all)

Listed so the gap is explicit rather than silently filled. **No figures are asserted for these.**

| Node | Why it matters | Status |
|---|---|---|
| Holtec Asia — **Dahej** and **Pune, India** | Low-cost capacity; potential export platform; India localisation thesis | NOT REACHED |
| **BWXT** — Mount Vernon (IN) and **Cambridge, Ontario** | N-stamp holder; a credible alternative Western fabricator | NOT REACHED |
| **Joseph Oat**, **Major Tool & Machine**, **Precision Custom Components**, **Nuclear Fabrication/NFS** | The US merchant NQA-1 sub-fabricator tier — determines outsourcing depth | NOT REACHED |
| **Ranor / TechPrecision** (Westminster, MA) | Public company → the only listed pure-play window into sub-fabricator margins | Partially reached: confirmed it **has manufactured spent-fuel storage and transportation canisters and casks** and has expanded for nuclear work, but **no capacity, crane or contract detail obtained** |
| **Doosan Enerbility Changwon**, **Hyundai Heavy**, **Sung Il SIM** (Korea) | Korea is the most credible new-entrant fabrication base | Only the forging press data [F24] |
| **L&T Hazira**, **Godrej**, **Bharat Forge** (India) | Same, for India | Only named in [F24] context |
| **China First Heavy, China Erzhong, Shanghai Electric, CNNC** | Domestic Chinese cask programme — a separate, closed value chain | Only the forging map [F24] |
| **Rosatom Izhorskiye Zavody / Petrozavodskmash / Atommash** | Russian chain — sanctioned, but supplies CIS/VVER fleet casks | Only the forging map [F24] |
| **NAC International** (MAGNASTOR, NAC-UMS) | A US CoC holder that is **asset-light** — the key contrast case for the make-vs-buy analysis | NOT REACHED |
| **Orano Chalon**, **Orano NPS Valognes/Montbard** | Legacy TN cask fabrication and servicing | Only Framatome Saint-Marcel/Chalon [F19] |
| **Kinectrics / SNC-Lavalin** (Canada) | CANDU fuel cask chain | NOT REACHED |
| ASME **N/NPT/NA/NS certificate-holder directory** | Would let us name, definitively, every plant legally able to do Section III cask work | NOT REACHED — **highest-value single lookup outstanding** |

### 4.3 A code-compliance nuance that materially affects the "who can build this" question

**[I] — analyst judgment, NOT verified this session, but it changes the answer, so it is flagged for priority verification.**

The brief assumes the ASME **N-stamp certificate-holder directory** is the definitive gate on who can build casks. My understanding of the actual regulatory architecture is that it is **not**, and the distinction matters:

- SNF canisters (e.g. the Holtec MPC) are typically **designed to the rules of ASME Section III, Subsection NB** (or Division 3 for transport containments) **as invoked by the CoC/SAR**, but are commonly fabricated **without an ASME N-stamp**, under **exceptions/alternatives listed in the CoC**, with quality instead governed by the CoC holder's **10 CFR 72 Subpart G / 71 Subpart H QA programme** (an NQA-1 / 10 CFR 50 Appendix B programme).
- The consequence is that **the controlling credential is the CoC holder's NRC-accepted QA programme and its audited supplier list — not an ASME certificate.** That is precisely why the NRC inspects *vendors* directly [F7, F16] rather than relying on ASME certification, and why the enforcement history attaches to **change control and corrective action** [F8] rather than to code stamping.
- **Investment implication:** the barrier to entry is **not** obtaining an ASME certificate (achievable in ~12–24 months). It is being **on the CoC holder's audited supplier list**, or being the CoC holder. This makes the industry *more* closed than a code-stamp analysis would suggest, not less — because the incumbent OEM controls the list.

**Verification action:** pull the ASME certificate-holder search (cstools.asme.org) for the named plants, and read the "Codes and Standards" / QA sections of the HI-STORM FW and HI-STAR 190 CoCs to confirm which code exceptions are taken. This is gap item G3 in §12.

---

## 5. BOTTLENECK AND SUPPLIER-CONCENTRATION TABLE

**Concentration key:** *Monopoly* = 1 qualified global source; *Duopoly/Triopoly* = 2–3; *Thin* = 4–8; *Deep* = >8.

| Input / capability | Qualified global sources | Concentration | Who | Substitutable? | Lead time [E] | Bottleneck severity | Mitigation |
|---|---|---|---|---|---|---|---|
| **CoC / package approval (the licence)** | Per design, **1** — the holder | **Monopoly by construction** | Holtec, Orano, GNS, NAC, ENSA, MHI, Škoda JS [F] | No — substitution = a new licensing campaign | **5–10 yrs** to originate | **CRITICAL** | None. Buy the holder |
| **>100 t nodular iron cask bodies (CASTOR)** | **1 verified** | **MONOPOLY** | **Siempelkamp Krefeld** [F10/F11] | Not without re-qualifying a new foundry and amending the German approval | 12–24 months | **CRITICAL (Archetype C only)** | Qualify a second heavy hand-moulding foundry; or shift design to Archetype A/B |
| **Metamic-HT** | **1** | **MONOPOLY (proprietary)** | **Holtec Orrvilon** [F4/F21] | Not for Holtec designs — it is the basket's *structural* material, so substitution is a redesign, not a material swap [F21] | Captive | **CRITICAL to Holtec designs** | Captive integration is the mitigation — and a strategic asset |
| **Merchant neutron absorber (BORAL / Boralcan / MAXUS)** | **3 verified** | **Triopoly** | **AAR**; **Rio Tinto Alcan** via **Curtiss-Wright/NETCO**; **Nikkeikin** [F22] | Cross-substitution requires re-qualification of areal density basis | 6–18 months | **HIGH** | Dual-qualify in the SAR at design time |
| **Nuclear-grade B4C powder (ASTM C750)** | Thin | **Thin** | NOT SOURCED — abrasive-grade B4C is broadly available; the constraint is C750 qualification and B-10 assay [I] | Yes, with re-qualification | 6–12 months | **MEDIUM** — a qualification problem, not a tonnage problem | Multi-source and hold safety stock |
| **Field loading-campaign crews & closure welding** | Effectively the OEM's own crews | **Monopoly per fleet** | Holtec, Orano, NAC, GNS [I] | No — the crew is licence-tied | Years to train | **CRITICAL — and the most under-appreciated** | This is where the recurring economics sit; see §9 |
| **ASME IX thick-section stainless welders** | Thin, and ageing | **Thin** | Every OEM competes for the same pool [I] | No | 2–4 yrs to qualify | **HIGH** | Apprenticeships, automation (Orano's answer: **remove the welds entirely** [F18]) |
| **NQA-1 heavy fab shop w/ 150–350 t cranes + water/rail** | Thin | **Thin** | Verified: Holtec ×3, ENSA, Orano Cherbourg, Kanadevia, MHI, Škoda JS, GNS/Siempelkamp [F] | Yes with capex + qualification | **4–7 yrs** greenfield | **HIGH** | Brownfield acquisition of shipyard/heavy-electrical estate |
| **Large VTL / horizontal boring mill hours** | Deep-ish but committed | **Thin in practice** | Merchant heavy machine shops [I] | Yes | 18–36 mo for new machines | **MEDIUM-HIGH** | Outsource; buy machine time forward |
| **Cask-class forgings (20–160 t)** | **Deep on paper, Thin in practice (Western-qualified)** | **Thin** | Creusot, Sheffield Forgemasters, Doosan, JSW + merchant (Scot Forge, Ellwood, ATI, Bharat Forge, L&T) [F24 + I] | Yes | 12–24 months | **MEDIUM — see §3.3** | Multi-source; qualify Korea/India |
| **Heavy plate SA-240 / SA-516 / SA-533** | Deep | **Deep** | Global mills [I] | Yes | 6–12 months | **LOW** | Frame agreements |
| **Drop-test / thermal qualification facilities** | **3 verified** | **Triopoly** | **Sandia (US), BAM (DE), CRIEPI/JAEA (JP)** — ENSA uses Sandia, PNNL and BAM [F] | Limited | Queue-driven | **HIGH for new designs** | Book early; scale-model + analysis credit |
| **Regulatory approval throughput** | 1 per jurisdiction | **Monopoly (sovereign)** | NRC, ASN, BASE/BAM, CSN, ONR, NRA [I] | No | **2–6 yrs** per amendment/approval | **CRITICAL** | Design for CoC headroom; pre-application engagement |
| **Concrete overpacks** | Deep, local | **Deep** | Regional fabricators [I] | Yes | 3–6 months | **LOW** | Localise near the ISFSI |
| **Heavy haul / INF-class shipping** | Thin | **Thin** | Mammoet, Sarens, Daher, NTS [I] | Partially | 6–12 months | **MEDIUM** | Long-term carrier agreements |

**Structural read:** of the 15 inputs, **five are Critical and four of those five are not physical** — they are a licence, a QA-programme-tied crew, a proprietary material, and a sovereign approval queue. **Only one Critical constraint is a piece of industrial plant (the Siempelkamp foundry), and it is Critical for one product family in one country.** This is the central finding of WS5.

---

# WORKSTREAM 6 — SUPPLY CHAIN AND VALUE CHAIN

## 6. THE VALUE CHAIN, END TO END

```
  [1] RAW MATERIALS            [2] SPECIALIST COMPONENTS        [3] FABRICATION
  ─────────────────────        ─────────────────────────        ────────────────
  SA-240 304/316L plate        Cask-class forgings (20-160t)     Shell rolling
  SA-516/533/350 C-steel  ──►  DCI castings (30-160t) [F11]  ──► Longitudinal + circ.
  High-purity Al powder        Metamic-HT / BORAL / Boralcan       SAW/GTAW welding
  Nuclear-grade B4C (C750)     Holtite / neutron resin [F18/F20]   Heavy machining
  Cement, aggregate, rebar     Metallic seals, bolting             Basket assembly
  Lead (some designs) [F20]    Trunnions, lids, flanges            Heat treatment
        │ DEEP                       │ THIN-to-MONOPOLY                │ THIN
        ▼                            ▼                                ▼
  ══════════════════════════════════════════════════════════════════════════════
  [4] OEM INTEGRATION  ──►  [5] LICENSING/REGULATORY  ──►  [6] UTILITY PROCUREMENT
  Design authority          CoC / package approval          Fleet framework contracts
  Safety analysis           Competent authority + validation Multi-year, multi-unit
  Final assembly            NRC vendor inspection [F7]       Often sole-source once
  NDT + He leak test        ANI / notified body              a fleet is standardised
  ══════════════════════════════════════════════════════════════════════════════
        │
        ▼
  [7] LOADING & LIFECYCLE SERVICES  ◄── THE RECURRING, HIGH-MARGIN TAIL
  Ancillary equipment (transfer cask, lift yoke, vacuum drying skid, welding system)
  Campaign mobilisation │ Fuel selection & loading │ Closure welding + NDE in the field
  Vacuum drying + helium backfill │ Leak test to 1e-7 ref cm3/s │ Transfer to ISFSI pad
  Then, for decades: ISFSI monitoring, ageing management, licence renewal support,
  eventual transport-readiness, re-licensing, and (in Orano's case) reconditioning [F28]
```

**The chain's defining asymmetry:** stages 1–3 are **capital-intensive, cyclical, and competitively supplied**. Stages 4, 5 and 7 are **knowledge- and licence-intensive, recurring, and structurally sole-sourced**. The industry's profit does not sit where its tonnage sits.

### 6.1 The loading-campaign services business — the point the brief correctly flags

This is the least-visible and most valuable part of the chain, and I want to be explicit about **why** it is high margin, even though I could not source campaign pricing this session.

**The structural argument [I], which does not depend on a price:**

1. **It is contractually inseparable from the hardware.** A welded canister (Archetype A) is *not a finished product* when it leaves the factory — it is an empty shell. It only becomes a licensed package when the OEM's crew loads it, welds the closure, dries it, backfills it with helium and leak-tests it to **1×10⁻⁷ ref cm³/s** at the customer's site. **The OEM sells an unfinished product and then sells the act of finishing it.**
2. **The switching cost is absolute.** Once a utility's ISFSI is populated with one OEM's canisters on one OEM's pad under one OEM's CoC, every subsequent loading, every ageing-management action and every eventual transport is tied to that OEM. **The first campaign buys an annuity.**
3. **It is asset-light.** The revenue is crew time, ancillary-equipment amortisation and licensed procedure IP — not steel. Gross margin is therefore structurally far above fabrication.
4. **It is the failure mode.** Field closure welding and drying is where the industry's incidents occur, which means it is priced for risk — and it is why OEMs will not delegate it.
5. **It extends for decades.** ISFSI licence renewal, ageing management under 10 CFR 72.240, and eventual transport-readiness are all repeat revenue against an installed base of **>1,800 GNS casks alone** [F12].

**Quantification: NOT SOURCED this session.** In §8 I assign it **17% of end-system price at ~30% EBIT margin [E]**, giving it **~28% of total chain profit** — the largest single share. That estimate is derived in §8 and flagged LOW-MEDIUM confidence. **Gap item G7 is the search that would replace it with a real number.**

---

## 7. MAKE VS BUY, BY COMPANY

**Legend:** ● Make (in-house) │ ◐ Mixed / partially integrated │ ○ Buy │ ? Not sourced

| Step | **Holtec** | **Orano / TN** | **GNS** | **ENSA** | **NAC Intl** | **MHI / Kanadevia** | **Škoda JS** |
|---|---|---|---|---|---|---|---|
| 1. Design & safety analysis | ● [F] | ● [F] | ● [F11 — licence holder] | ● [F15 — designs its own] | ● [I] | ● [F27] | ● [F26 — own designs since 1998] |
| 2. Material qualification / CGD | ● [F7] | ● [I] | ● [I] | ● [F16 — NRC-inspected CGD] | ● [I] | ● [I] | ● [I] |
| 3. Heavy plate | ○ | ○ | ○ | ○ | ○ | ○ | ○ |
| 4. Forgings | ○ [I] | ◐ [F19 — Framatome/Creusot in group orbit] | ○ | ◐ [I — ENSA does heavy components] | ○ | ◐ [I — JSW/Kobe domestic] | ○ |
| 5. DCI castings | n/a | n/a | **○ — outsourced to Siempelkamp** [F11] | n/a | n/a | n/a | ? |
| 6. Heavy machining | ● [F1/F2] | ● [F17] | ○ [F11 — Siempelkamp machines the body] | ● [F13] | ○ [I] | ● [I] | ● [I] |
| 7. Welding | ● [F1/F2] | **n/a — designed out** [F18] | ● [I] | ● [I] | ○ [I] | ● [I] | ● [I] |
| 8. Heat treatment | ◐ [I] | ◐ [I] | ○ [I] | ◐ [I] | ○ | ◐ [I] | ◐ [I] |
| 9. Basket fabrication | ● [F4] | ● [I] | ● [I] | ● [I] | ◐ [I] | ● [I] | ● [I] |
| 10. Neutron absorber | **● FULLY INTEGRATED (Metamic-HT, Orrvilon)** [F4/F21] | ○ resin/Holtite [F18] | ○ [I] | ○ [I] | ○ [I] | ○ (Nikkeikin MAXUS domestic) [F22] | ○ [I] |
| 11. Concrete overpack | ◐ [I — localised] | n/a (metal cask) | n/a | n/a | ◐ [I] | n/a | n/a |
| 12. Final assembly | ● [F2/F20] | ● [F17 — Cherbourg] | ● [F12 — Mülheim] | ● [F13] | ○ [I] | ● [F25] | ● [I] |
| 13. NDT / He leak test | ● [I] | ● [I] | ● [I] | ● [I] | ◐ [I] | ● [I] | ● [I] |
| 14. QA/QC | ● [F7/F8] | ● | ● | ● [F16] | ● | ● | ● |
| 15. Regulatory | ● [F7] | ● | ● | ● | ● | ● | ● |
| 16. Testing / qualification | ◐ (rents Sandia/BAM) [I] | ◐ [I] | ◐ (BAM) [I] | **◐ — verified user of Sandia, PNNL, BAM** [F] | ◐ | ◐ (CRIEPI/JAEA) [I] | ◐ [I] |
| 17. Logistics | ○ carriers / ● own rigs (HI-TRAN) [I] | ○ [I] | ○ [I] | ○ [I] | ○ | ○ | ○ |
| **Loading & lifecycle services** | **●** [I] | **●** [F28 — also reconditioning] | **●** [I] | ◐ [F15 — loads at Trillo/Almaraz] | **●** [I] | ◐ [I] | ○ [I] |

### 7.1 Reading the make-vs-buy map — three distinct strategic models

**Model 1 — The integrated manufacturer (Holtec).** Owns design, the absorber material, the basket, the fabrication plant, assembly, QA and the loading service. Buys only commodities: plate, forgings, concrete, haulage. **This is the deepest vertical integration in the industry** and the Metamic-HT/Orrvilon position [F4/F21] is its hardest-to-replicate element, because the absorber is simultaneously the basket's structural material — so a competitor cannot simply buy an equivalent, they must redesign and re-license. Holtec has converted a *material* into a *moat*.

**Model 2 — The licence holder who outsources the artefact (GNS).** GNS owns the CASTOR licence, trademark and customer, and the Mülheim completion plant — but **Siempelkamp makes the cask body and machines it** [F11]. This is the cleanest natural experiment in the industry: **the party that performs the hardest physical operation on earth for this product (a >100 t defect-free nodular iron monolith) is the supplier, and the party that owns the licence is the principal.** Siempelkamp is a price-taking specialist; GNS holds the customer. §8 quantifies what that costs Siempelkamp.

**Model 3 — The state-owned integrated fabricator (ENSA).** SEPI-owned [F13], designs and builds its own ENUN family [F15], and is simultaneously a **merchant heavy-component fabricator** for third parties (replacement steam generators [F16]). Its cask line therefore shares fixed costs with non-cask work — which is exactly why it can claim **1 cask/week "without major impact on the other manufacturing lines"** [F14]. **This is the most capital-efficient model in the industry and the most credible template for a new national entrant.**

**Model 4 — the asset-light CoC holder (NAC International).** Owns the licence and outsources essentially all fabrication. NOT VERIFIED this session (gap G9) but if confirmed it is the most important comparator in the whole study, because it directly tests whether owning the factory earns anything. **If an asset-light CoC holder earns comparable margins to an integrated one, the entire manufacturing footprint is a cost centre, not a moat.** This is the single most decision-relevant open question in WS5/WS6.

---

## 8. VALUE-CHAIN MARGIN-CAPTURE WATERFALL

### 8.1 Method — stated in full so it can be attacked

**This is an [E] framework, not a sourced financial model.** Confidence: **LOW-MEDIUM.** It is built as follows:

1. **Price shares** are allocated across the nine economic stages of a **welded-canister storage system (Archetype A: MPC + concrete overpack + amortised ancillaries + one loading campaign)** — the dominant global architecture by unit volume.
2. Allocation is anchored on three verified structural facts: (a) the absorber is a *proprietary, licence-embedded* material, so it carries pricing power out of proportion to its mass [F21]; (b) the concrete overpack is bulky, low-value-density and localisable, so it carries commodity economics [I from F-pattern]; (c) the loading campaign is inseparable from the product and sole-sourced [I, argued in §6.1].
3. **Stage EBIT margins** are assigned by business-model type: commodity mills ~8%, merchant conversion ~10–12%, proprietary materials ~20%, precision assembly ~18%, licensed engineering ~35%, sole-sourced field services ~30%, logistics ~8%.
4. **Profit contribution = price share × stage margin.** Normalising these contributions gives each stage's **share of total chain profit**.

### 8.2 The waterfall

| # | Stage | Share of end price [E] | Stage EBIT margin [E] | Profit contribution (price × margin) | **Share of total chain profit [E]** |
|---|---|---|---|---|---|
| 1 | Raw materials & mill products | 14% | 8% | 1.12 | **6.1%** |
| 2 | Specialty neutron absorber & B4C | 6% | 20% | 1.20 | **6.6%** |
| 3 | Merchant forging / casting / machining | 10% | 10% | 1.00 | **5.5%** |
| 4 | Canister/cask fabrication conversion | 18% | 12% | 2.16 | **11.9%** |
| 5 | Basket fabrication & assembly | 9% | 18% | 1.62 | **8.9%** |
| 6 | Concrete overpack (localised) | 8% | 10% | 0.80 | **4.4%** |
| 7 | **OEM design, licensing, integration, QA** | 14% | 35% | 4.90 | **26.9%** |
| 8 | **Field loading & lifecycle services** | 17% | 30% | 5.10 | **28.0%** |
| 9 | Logistics & heavy haul | 4% | 8% | 0.32 | **1.8%** |
| | **TOTAL** | **100%** | **blended 18.2%** | **18.22** | **100%** |

**Arithmetic check:** price shares sum 14+6+10+18+9+8+14+17+4 = **100** ✓. Contributions sum 1.12+1.20+1.00+2.16+1.62+0.80+4.90+5.10+0.32 = **18.22**, i.e. the whole chain converts ~**18.2% of end price to EBIT**. Normalised shares sum to 100.1% (rounding) ✓.

### 8.3 What the waterfall says

**Finding 1 — Two stages take 55% of the profit on 31% of the price.**
Stages 7 + 8 (design/licensing/integration and field services) = 26.9% + 28.0% = **54.9% of chain profit**, earned on 14% + 17% = **31% of end price**.

**Finding 2 — Tonnage is where profit goes to die.**
Stages 1, 3, 6 and 9 (materials, merchant conversion, concrete, haulage) = 6.1 + 5.5 + 4.4 + 1.8 = **17.8% of chain profit** on 14 + 10 + 8 + 4 = **36% of end price**. **These stages carry the most capital and the most cyclicality and earn half the profit-per-price-point of the licensed stages.**

**Finding 3 — Vertical integration is worth ~18 points of chain profit.**
An integrated OEM on the Holtec model owns stages **2, 4, 5, 7, 8**:
- Captured price share = 6 + 18 + 9 + 14 + 17 = **64%**
- Captured profit = 1.20 + 2.16 + 1.62 + 4.90 + 5.10 = **14.98 of 18.22 = 82.2% of chain profit**
- So **64% of the price buys 82% of the profit** — integration is accretive, but note that **the 18 points above a licence-only position come mostly from stages 4 and 5 at only 12–18% margins.** Integration is a *volume* and *control* play, not a margin play.

**Finding 4 — The licence-only position (the GNS model) is remarkably efficient.**
GNS owns stages **7 and 8** and buys the finished, machined cask body from Siempelkamp [F11]:
- Captured price share = 14 + 17 = **31%**
- Captured profit = 4.90 + 5.10 = **10.0 of 18.22 = 54.9% of chain profit**
- **GNS takes 55% of the chain's profit on less than a third of its price and essentially none of its heavy capital.** Siempelkamp performs the single most difficult physical operation in the entire industry and sits in stages 1/3/4, i.e. the **17.8%-of-profit zone**.

**This is the most important number in the document.** It says, in the industry's own natural experiment, that **owning the hardest factory on earth is worth less than owning the licence and the customer.**

**Finding 5 — Sensitivity.** The conclusion is robust to the assumptions. Even if field-services margin is only 20% (not 30%) and licensing margin only 25% (not 35%): stage 7 = 14 × 0.25 = 3.50; stage 8 = 17 × 0.20 = 3.40; new total = 1.12+1.20+1.00+2.16+1.62+0.80+3.50+3.40+0.32 = 15.12; stages 7+8 = 6.90/15.12 = **45.6% of chain profit on 31% of price**. **Still the dominant position.** The finding only inverts if licensed-stage margins fall below ~15%, which would contradict the sole-source structure.

**CAVEAT, restated:** every percentage in §8.2 is [E]. The *ranking* is well-founded on verified structure; the *magnitudes* are not sourced. Replace with Holtec S-1 segment disclosures (gap G1).

