# WORKSTREAM 2 — COMPETITIVE LANDSCAPE AND COMPANY ANALYSIS
## Global Spent Nuclear Fuel (SNF) Cask Industry

**Analyst:** WS2 (Industrials/Nuclear)
**Date of research:** 3 September 2026
**Status:** SUBSTANTIALLY COMPLETE — with a material research-tooling constraint disclosed below.

---

## 0. RESEARCH CONSTRAINT — READ FIRST (affects confidence grading throughout)

This workstream was executed under two hard tooling limits that the reader must weigh when
using the numbers below:

1. **WebFetch was blocked network-wide by the environment's egress proxy.** Every attempt to
   retrieve a primary document directly returned `EGRESS_BLOCKED`. Domains confirmed blocked
   include: `www.nrc.gov`, `www.ecfr.gov`, `www.sec.gov`, `www.federalregister.gov`,
   `holtecinternational.com`, `www.orano.group`, `en.wikipedia.org`, `resources.inmm.org`,
   `www.osti.gov`, `curie.pnnl.gov`, `www.world-nuclear-news.org`. **I therefore could not read
   a single primary document end-to-end.**
2. **The session-wide WebSearch budget (200 calls, shared across all agents in this
   due-diligence) was exhausted** partway through this workstream.

**Consequence:** facts below marked [F] are facts *as reported in search-engine extracts of*
the cited primary source (SEC S-1, Bundesanzeiger accounts, company registries, regulator
notices), not facts I verified by reading the source document. They are one degree removed
from primary. Before any investment committee use, the items in §9 (Top Unverified Items)
and every [E] must be re-derived from the actual filings. I have flagged UNKNOWN aggressively
rather than filling gaps with plausible numbers.

**Coding key:** [F] fact w/ source · [E] estimate w/ method+arithmetic shown · [I] inference ·
[M] manufacturer/marketing claim — NOT verified.
**Source tiering:** T1 regulator/govt/utility/company filing · T2 association/academic/credible
industry press · T3 press release/trade media · T4 unverified market report/aggregator.

---

## 1. EXECUTIVE FINDING — WHO CONTROLS THE MARKET

The SNF cask industry is a **licence-and-approval oligopoly, not a manufacturing oligopoly.**
Five firms control essentially all of the Western commercial market — Holtec, Orano TN, GNS,
NAC and (regionally) ENSA — plus three state-captive national champions (CNNC/China,
Rosatom/Russia, and an emerging Doosan–KHNP axis in Korea) that are closed to Western entrants.

The scarce asset is **not steel-forming capacity**. It is (a) a Certificate of Compliance /
package approval in the relevant jurisdiction, (b) a licensed criticality-and-thermal design
basis, and (c) a loading-campaign services organisation that a utility will let onto its site.
Fabrication itself is a commodity bought from a small pool of heavy-pressure-vessel shops
(Kanadevia Ariake, Siempelkamp Giesserei, ENSA Maliaño, Joseph Oat, Škoda JS, Kobe Steel,
L&T, Xi'an Nuclear Equipment).

**Holtec is the outlier: it is the only Tier-1 player that is genuinely vertically
integrated AND holds the licences.** That combination is the single most important structural
fact in this industry and is the core of the asset-light-vs-integrated answer in §6.

---

## 2. FULL COMPETITOR MATRIX

Abbreviations: DPC = dual-purpose cask; MPC = multi-purpose canister; ISFSI = independent
spent fuel storage installation. "Cask rev." = estimated cask-related revenue.

| # | Company | Country | Ownership | Key Products | Technologies | Installed Base | Annual Capacity | Key Customers | Main Markets | Market Share | Mfg Model | IP Ownership | Est. Cask Revenue | Est. Margin |
|---|---------|---------|-----------|--------------|--------------|----------------|-----------------|---------------|--------------|------------|-----------|--------------|-------------------|-------------|
| 1 | **Holtec International** (IPO vehicle: Holtec Nuclear Corp, CIK 0002104277) | USA (Camden/Jupiter FL) | Private; founder-controlled (Krishna P. Singh); S-1 filed 10 Jul 2026 [F,T1] | HI-STORM 100 / FW / UMAX; HI-STAR 100 / 150 / 190; HI-TRAC transfer casks; MPC-24/32/32ML/37/37P/44/68/68F/89; HI-STORE CISF; double-wall canister; HH-40/20 transport cask (India) | Welded-lid stainless MPC in ventilated concrete or metal overpack; underground VVM (UMAX); Metamic-HT neutron absorber [M] | Deployed at **81 US operating + decommissioned plants** and **73 plants internationally** (S-1, to 31-Mar-26) [F,T1]; at **70 of 94 operating US reactors** as of 30-Jun-26 [F,T1] | UNKNOWN in units. 3 US plants: Camden NJ (2 plants), Turtle Creek PA ~450k sq ft, Orrville OH (Orrvilon) 350k sq ft; + Dahej India 36,800 m² [F,T3] | NextEra (St. Lucie), PG&E (Diablo Canyon), SCE (SONGS), Enresa/Spain (6 reactors, 4 sites), Iberdrola (Cofrentes), Eletronuclear (Angra 1&2), SSE Chornobyl ISF-2, NPCIL India (Kudankulam) | US (dominant), Spain, Ukraine, Brazil, India, UK, C. Europe | **~74% of US 2025 loadings** [F,T1 — derived, see §5]; **~75% of US market** per company/NEI [F/M,T1] | **INTEGRATED** — owns and operates its own heavy fabrication [F,T3] | **Owns 100%** of its CoCs and designs | **$230–290M, mid $260M** [E] — see §7 | **~30–35% gross** [E] (group gross operating profit 34.6% FY25 [F,T1]) |
| 2 | **Orano NPS / Orano TN / TN Americas / TN International** | France (Montigny-le-Bretonneux; Cherbourg; Columbia MD; Kernersville NC) | Orano SA ~90% French State (APE + CEA); JNFL 4.83%, MHI 4.83% since Feb 2018 [F,T3] | NUHOMS HSM / HSM-H / **EOS** / **MATRIX**; TN-32/32A/32B, TN-40, TN-68, TN-24; **TN Eagle**; TN Gemini; NUHOMS 24P/52B/61BT/32PT/24PHB/24PTH/32PTH1/37PTH/61BTH/69BTH | Horizontal concrete storage module + welded DSC (unique in industry); bolted-lid forged metal DPC (TN-series); two-tier MATRIX cuts ISFSI footprint ~45% [M,T3] | Largest legacy US base after Holtec; CoC 1004 (NUHOMS, 1995), 1021 (TN-32, 2000), 1042 (EOS, 2017) [F,T1]. Exact cumulative unit count **UNKNOWN** | Cherbourg TN Eagle Factory: **up to 30 packages/yr** [F,T3]; TN Fabrication Kernersville NC (acq. Jan 2013) — capacity UNKNOWN | Xcel Energy (Monticello, Prairie Island — fleet contract Jan-24), Evergy (Wolf Creek), Axpo (CH), Nuclear Waste Services (UK), EDF/Cyclife, Japanese utilities via TN Tokyo | US, France, Japan, Switzerland, UK, Germany, Belgium | **~20% of US 2025 loadings** [E, §5]; #2 globally | **HYBRID — mostly asset-light, now re-integrating.** Historically design/licence + subcontract; Cherbourg (2024) and Kernersville (2013) are deliberate re-integration [I] | **Owns** NUHOMS + TN designs (inherited Nutech→VECTRA→Transnuclear→AREVA→Orano) | **€200–260M (~$220–285M)** [E] — see §7 | UNKNOWN. Orano group Back End is high-margin but blended with recycling |
| 3 | **GNS Gesellschaft für Nuklear-Service mbH** (+ subsidiary **GNB**) | Germany (Essen) | **Utility-owned consortium:** PreussenElektra (E.ON) 48%, RWE 28%, EnBW 18.5%, Vattenfall 5.5% [F,T2] | **CASTOR** V/19, V/52, X/28F, 440/84, 440/84 mvK, **CASTOR geo** (geo24B); **CONSTOR**; MOSAIK; ancillaries | **Monolithic ductile cast-iron (spheroidal graphite) cask body** — the defining European technology, structurally different from the US welded-canister paradigm | **>1,400 CASTOR casks loaded in Germany; >1,800 GNS casks loaded worldwide** [F/M,T3] — the largest *bolted metal DPC* installed base on earth | UNKNOWN. Casting capacity is Siempelkamp's: 3 t to >300 t castings [F,T3] | PreussenElektra, RWE, EnBW, Vattenfall (its own shareholders), **Electrabel/Synatom (Doel, BE)**, Swiss operators, Czech (via Škoda licence), Japan | Germany (declining fast), Belgium, Switzerland, Czechia, Japan | ~12% of global cask revenue [E, §7]; dominant in DE/BE/CH | **ASSET-LIGHT (design/licence owner).** **Siempelkamp Giesserei manufactures the cast-iron bodies on GNS's behalf; GNS is the licence and trademark holder** [F,T3] | **Owns** CASTOR/CONSTOR IP and trademarks; licenses out (Škoda JS) | **~€130M (~$140M)** [E] — "Projects/Container Manufacturing" segment was €131.4M in 2022 [F,T1] | UNKNOWN — utility-owned, likely run near cost-recovery for shareholders [I] |
| 4 | **NAC International Inc.** | USA (Norcross/Peachtree Corners, GA) | 100% **Kanadevia Corp** (ex-Hitachi Zosen) via Hitz Holdings USA; bought from USEC for **$45M**, closed spring 2013 [F,T3]. Prior: Pinnacle West → USEC | **MAGNASTOR** (CoC 1031); **NAC-UMS** Universal Storage System; **NAC-MPC** (CoC 1025); **NAC-STC** transport cask; NAC-LWT; **OPTIMUS-L / OPTIMUS-H**; MSO (Korean metal storage overpack, w/ Doosan) | High-capacity vertical concrete storage (MAGNASTOR, 37 PWR); legacy transport casks; consulting/fuel-management software | **236 MAGNASTOR systems loaded** (Nov 2024) [F,T3]; plus NAC-UMS and NAC-MPC fleets (Maine Yankee, Yankee Rowe, CT Yankee, Palo Verde) — exact counts UNKNOWN | **Kanadevia Ariake Works: 120 canisters (~50 casks) per year** [F,T2] — this is NAC's primary plant, in Japan | ZionSolutions, TMI-1 & TMI-2 (EnergySolutions), Palo Verde/APS, Maine Yankee, **CGNPC-URC (China)**, **CNNC Everclean/CNEIC (China)**, KHNP (via Doosan) | US (#3), China (transport casks), Korea (design), Canada (via Niagara Energy Products) | **~6% of US 2025 loadings** [E, §5] | **ASSET-LIGHT — CONFIRMED.** "Ariake Works is Kanadevia's largest and most advanced fabrication facility and **NAC's primary manufacturer of NAC products**" [F,T2]. NAC owns no heavy fabrication of its own | **Owns** MAGNASTOR (US patent), UMS, MPC, STC, OPTIMUS designs and CoCs | **$120–180M, mid $150M** [E] — see §7 | UNKNOWN. Kanadevia does not disclose NAC separately |
| 5 | **Equipos Nucleares SA SME (ENSA)** | Spain (Maliaño, Cantabria) | **100% SEPI** (Spanish State industrial holding) [F,T1] | **ENUN 24P, ENUN 32P, ENUN 52B**; DPT; plus contract fabrication of others' designs | Bolted-lid forged metal DPC of own design; also a merchant heavy-pressure-vessel fabricator (RPVs, steam generators) | ENUN 52B first delivered to **Garoña NPP**; first **ENUN 24P shipped to China** [F,T1 SEPI]. Fleet count UNKNOWN | UNKNOWN in casks. Maliaño is a full heavy-nuclear-fabrication yard | Nuclenor (Garoña), Enresa, Chinese customer (ENUN 24P), **Holtec (as consortium partner)** | Spain, China, export fabrication | ~4% of global cask revenue [E, §7] | **INTEGRATED FABRICATOR that also owns designs** — the hybrid case. It is simultaneously a *competitor* (ENUN family) and a *supplier/consortium partner* to Holtec | **Owns** ENUN family; fabricates third-party IP under contract | **~€40–50M (~$45–55M)** [E] — see §7 | **NEGATIVE.** Group result **−€7.4M (2024)**, **−€30.8M (2023)** on 2024 sales of **€90.18M** [F,T1] |
| 6 | **Mitsubishi Heavy Industries (MHI)** | Japan | Listed (TSE 7011). Holds **4.83% of Orano** [F,T3] | **MSF-series** dual-purpose transport & storage casks | Boron-containing aluminium alloy basket via **powder metallurgy**; forged low-alloy steel body shell; double-lid metallic gasket closure; epoxy-resin neutron shield [F,T2] | Japanese PWR utilities. Unit count **UNKNOWN** | UNKNOWN | Japanese PWR utilities (Kansai, Kyushu, Shikoku); RFS Mutsu linkage **UNVERIFIED** | Japan only | UNKNOWN; small globally | **INTEGRATED** (MHI heavy machinery works) [I] | **Owns** MSF design | UNKNOWN | UNKNOWN |
| 7 | **Kanadevia Corp** (ex-Hitachi Zosen) | Japan (Osaka) | Listed (TSE 7004) | Cask fabrication (own + NAC's); parent of NAC | Heavy fabrication; >30 yrs in transport/storage cask manufacture [F,T3] | Has fabricated NAC systems since the 1980s [F,T3] | **Ariake Works: 120 canisters / ~50 casks per year** [F,T2] | NAC (captive), Japanese utilities | Japan, US (via NAC), China | See NAC | **INTEGRATED MANUFACTURER (contract fabricator + licence owner via NAC)** | Owns NAC's IP through the corporate chain | Group FY2025 rev **¥610.5bn**; Decarbonization segment **¥70.45bn** (FY25) vs ¥55.55bn (FY24) [F,T1] — cask share UNKNOWN | Group net income ¥22.1bn FY25 [F,T1] |
| 8 | **Kobe Steel (Kobelco)** | Japan | Listed (TSE 5406) | Forged cask bodies; JV cask sales via **Transnuclear Ltd / TN Tokyo** | **420 t maximum ingot forging press** [M,T1 company]; forged carbon-steel cylindrical/base gamma shield | **>250 large forged casks delivered worldwide** for transport & storage [M,T1 company] | UNKNOWN | Orano (JV partner), Japanese utilities, reprocessing facilities | Japan, export forgings | UNKNOWN | **INTEGRATED FORGER** — the key upstream chokepoint for bolted metal DPCs | Forging know-how; cask design IP sits with JV/Orano | UNKNOWN | UNKNOWN |
| 9 | **Transnuclear Ltd (TN Tokyo)** | Japan | **50/50 JV: Orano NPS × Kobe Steel** [F,T1 Kobelco] | Transport/storage cask manufacture & sale; transport logistics | Orano TN designs, Japanese fabrication | UNKNOWN | UNKNOWN | Japanese utilities, research institutes, transport companies | Japan | UNKNOWN | JV — **integrated within Japan** | Licensed Orano IP | UNKNOWN | UNKNOWN |
| 10 | **Doosan Enerbility** | South Korea (Changwon) | Listed; Doosan Group | Korean SNF dry storage system (design phase); **MSO** metal storage overpack (co-developed w/ NAC) | Licensed/co-developed from NAC; US NRC design approval obtained Jan 2023 [F,T3] | Zero loaded (pre-commercial) | Changwon is one of the world's largest nuclear forging/fabrication complexes; plans **>140 Korean SME subcontractors** [F,T3] | **KHNP** — won comprehensive design service contract for SNF dry storage via **international competitive bidding** (Nov 2023), design due 2027 [F,T3] | Korea (captive), potential export | ~0% today; strategically important | **INTEGRATED MANUFACTURER acquiring licensed IP** | Co-developed MSO with NAC; underlying IP shared/licensed [I] | <$30M today [E] | UNKNOWN |
| 11 | **CNNC group** (incl. CNNC Everclean, China Nuclear Power Engineering Co, Xi'an Nuclear Equipment Co) | China | State-owned | **"Longzhou-CNSC"** 100 t transport cask, 21 assemblies (first domestically designed) [F,T3]; Qinshan dry storage | Indigenous transport cask; concrete dry storage at Qinshan | Only operating Chinese dry storage is **Qinshan**, being expanded [F,T2] | **Xi'an Nuclear Equipment Co licensed by NNSA (2017) to manufacture used-fuel transport casks** [F,T3] | CNNC/CGN fleets (captive) | China (closed) | ~8% of global revenue [E, §7] | **INTEGRATED, state-directed** | Indigenous + reverse-engineered [I] | UNKNOWN; [E] $60–100M | UNKNOWN |
| 12 | **Rosatom / TVEL / Sosny** | Russia | State-owned | **TUK-141O** (100 t, 18 VVER-1000 assemblies in removable canister, 36 kW, licensed 2015, safety case approved Feb 2017) [F,T3]; TUK-19; research-reactor casks (JSC SIF Sosny) | Removable-canister metal transport cask | Russian + exported VVER fleets. Counts UNKNOWN | UNKNOWN | Rosenergoatom; VVER export customers (Hungary, Slovakia, Bulgaria, Finland historically) | Russia + VVER world (closed to West post-2022) | ~6% of global revenue [E, §7] | **INTEGRATED, state-directed.** Izhorskiye Zavody/OMZ role **UNVERIFIED** | State-owned IP | UNKNOWN; [E] $50–90M | UNKNOWN |
| 13 | **Škoda JS a.s.** | Czechia (Plzeň) | **ČEZ** (acquired 2022, from Rosatom/OMZ) | **CASTOR 440/84 M** (under GNS licence); **ŠKODA 440/84** (own design, first supplied 2021); repository storage cask (in development) | Ductile cast iron body (GNS-derived); **own-design fuel basket**; VVER-440 specialist | **99 transport & storage casks delivered 1995–2017 under GNS licence** [F,T1 company]; own-design casks from 2021 | UNKNOWN | **ČEZ** (Dukovany, Temelín ISFSIs); SÚJB-licensed | Czechia; VVER-440 world | ~2–3% of global revenue [E] | **INTEGRATED MANUFACTURER that graduated from licensee to IP owner** | Now owns ŠKODA 440/84 IP — **took the design in-house away from GNS** | [E] $25–40M | UNKNOWN |
| 14 | **EnergySolutions** | USA (Salt Lake City) | Private (PE-backed) | **VSC-24** (CoC 1007) — legacy only | Ventilated concrete cask, Multi-Assembly Sealed Basket (MSB) | **58 VSC-24 casks loaded** at Arkansas Nuclear One, Palisades, Point Beach [F,T2] | **ZERO — line discontinued** | Legacy only | US | ~0% | N/A | Holds CoC 1007 (renewed 40 yrs, 2017) [F,T1] | **~$0** from cask sales | N/A |
| 15 | **Westinghouse Electric Co.** | USA | Brookfield 51% / Cameco 49% | **Spent fuel dry storage SERVICES** (loading campaigns), not a certified cask OEM today. Historic association with VSC-24 CoC 1007 | Services | N/A | N/A | US utilities | US | ~0% of cask hardware | Services only | None material | UNKNOWN (services) | UNKNOWN |
| 16 | **L&T (Larsen & Toubro) Heavy Engineering** | India | Listed | Spent fuel canisters & casks, HLW storage tanks (contract fabrication) [F,T1 company] | Heavy fabrication | UNKNOWN | UNKNOWN | NPCIL, BARC/DAE | India (captive) | ~0–1% | **CONTRACT FABRICATOR** — no own certified cask design found | None found | UNKNOWN | UNKNOWN |
| 17 | **Siempelkamp Giesserei GmbH** | Germany (Krefeld) | Siempelkamp Group (private) | **Cast-iron CASTOR cask bodies** (as GNS's contract foundry) | Spheroidal-graphite ductile iron castings, 3 t to >300 t [F,T3] | Effectively the entire CASTOR fleet's bodies | UNKNOWN | **GNS (sole/primary cask customer)** | Germany | Supplier, not a competitor | **PURE CONTRACT MANUFACTURER** | **None — GNS holds licence & trademark** [F,T3] | UNKNOWN | UNKNOWN |
| 18 | **Joseph Oat Corporation** | USA (Camden NJ) | Private | Contract fabrication of radioactive fuel & waste canisters/containers, incl. dry storage casks [F,T1 company] | Heavy pressure-vessel fabrication | N/A | UNKNOWN | Commercial NPPs, DOE/NNSA/EM and their primes | US | Supplier | **PURE CONTRACT MANUFACTURER** | None | UNKNOWN | UNKNOWN |

**Companies checked and found NOT to be material SNF cask suppliers (evidence-based negatives):**
ANSTO (Australia) — cask *user*, not maker [F,T1]. NECSA (South Africa) — radioisotopes, no cask
line found [I]. INVAP (Argentina) — no cask evidence found; **UNKNOWN, not confirmed absent.**
Shanghai Electric / Dongfang Electric / Harbin Electric / Sichuan Nonferrous — **no evidence found**
of SNF cask manufacture; the Chinese cask actors identified are CNNC (design/ops) and **Xi'an
Nuclear Equipment Co** (licensed manufacture). Hyundai Engineering, Woojin, SecureNuclear,
DoosanTESCO — **no Korean cask supplier evidence found other than Doosan Enerbility.**
Toshiba, IHI, Framatome, Nuvia, BWXT, Tenex — **no current SNF cask product line identified.**

---

## 3. PER-COMPANY PROFILES

### 3.1 HOLTEC INTERNATIONAL — the integrated hegemon

**Corporate.** Founder-controlled private company (Dr Krishna P. Singh), HQ Camden NJ / Jupiter FL.
An IPO vehicle, **Holtec Nuclear Corp** (CIK 0002104277), filed **Form S-1 on 10 July 2026**, with
a subsequent S-1/A; the S-1 is the single most valuable primary document in this entire industry
and it did not exist a year ago. [F,T1]

**Financials [all F,T1 via S-1 extracts]:**
- FY2025 (yr to 31-Dec-25) revenue **$576.6M**; gross operating profit **$199.5M** → **34.6% gross margin**.
- LTM to 31-Mar-26 revenue **$989M**.
- H1 2026 revenue **$269.9M** vs **$286.6M** H1 2025 (−5.8% y/y).
- Backlog at 31-Mar-26: **$10.8bn**, plus an expected **>$2.5bn** from contract renewals.
- Employees **1,511** (Mar-26), **~4,350** including contractors; up 38.4% from 1,092 in 2023.
- Segments ("Enterprise Units"): **Nuclear Power Division (NPD)** and **Palisades**.

**⚠ RECONCILIATION FLAG.** One extract reported "2025 revenue $577M with an EBITDA margin of 86%
and net income of $397.6M." A 69% net margin on a $577M heavy-manufacturing revenue base is
**not operationally plausible** and is almost certainly driven by non-operating items —
most likely a bargain-purchase/asset gain or DOE-loan-related accounting on the **Palisades**
restart, and/or decommissioning-trust-fund accounting. The 34.6% *gross* margin is the
operationally meaningful figure. **Do not use the 86% EBITDA margin without reading the S-1
income statement.** Similarly, "$10.8bn backlog of which only $0.5bn recognised over the next
5 years" implies a ~100-year runoff — consistent with multi-decade decommissioning and ISFSI
service contracts, but it means **backlog is a poor proxy for near-term cask revenue.**

**Market position [F,T1 unless noted]:**
- Dry storage deployed at **81 US operating + decommissioned plants** and **73 plants internationally** (31-Mar-26).
- At **70 of 94 operating US reactors** as of 30-Jun-26 → **~75% of the US market**, attributed to NEI.
- **>90% of the US wet storage (spent fuel rack) market** — adjacent, and the historical beachhead
  that gave Holtec its incumbency at the reactor pool.
- **2025 US loadings: 149 Holtec systems vs 53 for its two primary competitors combined.**
  This is the single hardest market-share datapoint obtained in this workstream.

**Products.** HI-STORM 100 (CoC 1014, 2000), HI-STORM FW (CoC 1032, 2011), HI-STORM UMAX
(CoC 1040 — underground vertical ventilated module), HI-STAR 100 (CoC 1008, 1999), HI-STAR 150,
HI-STAR 190 (transport, accepts MPCs certified for HI-STORM FW and UMAX), HI-TRAC transfer casks,
MPC-24/32/32ML/37/37P/44/68/68F/89, HI-STORE CISF (Lea County NM), a double-wall canister for
extended service life, and the HH-40/20 multi-purpose transport cask for India.

**Manufacturing (the crux).** Holtec is **integrated**:
- **Krishna P. Singh Technology Campus, Camden NJ** — two large manufacturing plants, a 7-storey
  engineering centre, a system test facility. [F,T3]
- **Turtle Creek, PA (outside Pittsburgh)** — Holtec Manufacturing Division, **~450,000 sq ft**
  of manufacturing floor. [F,T3]
- **Orrville, OH — "Orrvilon"**, established 2009, **350,000 sq ft**, aluminium extrusion, special
  material production, systems fabrication. [F,T3] *(Note: the brief's premise placed Orrvilon in
  Pune; that is incorrect — Orrvilon is Orrville, Ohio. The Indian operation is separate.)*
- **Holtec Asia** — engineering in **Pune, Maharashtra**; **Advanced Manufacturing Division in
  Dahej, Gujarat**, 36,800 m², operating since April 2017; capacity reported doubled. [F,T3]
- Public evidence of *deliberate capacity build for export*: "Holtec's U.S. Manufacturing
  Facilities Prepare for Increased Production of HI-STAR Casks for Spent Fuel Storage and
  Transportation in Europe" and "Holtec to step up its production of spent fuel casks." [T3]

**Customers named.** NextEra (St. Lucie — 12 HI-STORM FW loaded in ~1 month, Nov 2025 [F,T2 ANS]);
PG&E (Diablo Canyon — 70 HI-STORM systems [F,T3]); SCE (SONGS — 73 UMAX canisters [F,T1 CDPH]);
**Enresa (Spain)** — HI-STORM MPC selected as the national standard for **6 reactors at 4 sites**,
under EU procurement rules, **with ENSA as consortium partner** [F,T2 ANS/NEI]; Iberdrola/Cofrentes
(5 HI-STAR 150 in 2017, +10 in 2021); Eletronuclear (Angra 1&2); Chornobyl ISF-2 (Ukraine);
NPCIL India (Kudankulam HI-STAR casks; first multi-purpose transport cask shipped Sept 2025).

**Risk disclosed.** "Certain competitors in China and Russia receive substantial state support,
which may disadvantage Holtec in competing for market share." [F,T1] — i.e. Holtec itself
identifies the state-champion bloc as the competitive threat, not Orano/NAC.

---

### 3.2 ORANO NPS / ORANO TN / TN AMERICAS — the state-backed #2, re-integrating

**Corporate.** Orano SA is **~90% French State** (Agence des participations de l'État + CEA);
**JNFL 4.83%** and **MHI 4.83%** since February 2018 [F,T3]. Group ~**17,500 employees** (2024).
The cask business sits in **Orano Nuclear Packages and Services (NPS)** — registered at
23 Place de Wicklow, 78180 Montigny-le-Bretonneux, with **509–514 employees** per French company
registry filings [F,T1 registry]. US operations run through **TN Americas LLC**.

**Financials.** Orano does not disclose cask revenue separately. **Back End** revenue (Recycling +
Nuclear Packages & Services + Dismantling & Services + Projects) was **€3,027M in 2024, +41.8%**,
driven by one-off Japanese utility contracts [F,T1]. H1-2025 Back End **€1,074M, +19.0%** [F,T1].
**Cask-only revenue is UNKNOWN** and is the single biggest financial gap in this workstream.

**Products.** Two distinct families:
1. **NUHOMS** — the only *horizontal* system in the industry: a welded dry shielded canister slid
   into a concrete Horizontal Storage Module. Lineage: **Nutech → VECTRA → Transnuclear → AREVA TN
   → Orano TN → TN Americas.** Variants under CoC 1004 (issued 23-Jan-1995): 24P, 52B, 61BT, 32PT,
   24PHB, 24PTH, 32PTH1, 37PTH, 61BTH, 69BTH. Modern line: **EOS** (Extended Optimized Storage,
   CoC 1042, effective 07-Jun-2017; EOS-37PTH holds 37 PWR assemblies) and **MATRIX** — a two-tier
   horizontal module claimed to cut ISFSI footprint by **up to 45%** [M,T3].
2. **TN-series bolted metal DPCs** — TN-32/32A/32B (CoC 1021, effective 19-Apr-2000), TN-40, TN-68,
   TN-24. Next generation: **TN Eagle** (NRC-approved Nov 2023 [F,T3]) and **TN Gemini**.

**Manufacturing — the re-integration story.** Orano is the clearest case of a former asset-light
licensor **buying its way back into fabrication**:
- **Jan 2013:** AREVA's Transnuclear Inc. acquired a manufacturing facility in North Carolina →
  **TN Fabrication (TNF), Kernersville NC**, which now "manufactures NUHOMS used nuclear fuel
  storage canisters for U.S. customers, **supported by its global supply chain for surge
  resources**" [F,T1 Orano]. That phrase is the tell: **baseline in-house, peaks subcontracted.**
- **Oct 2024:** inaugurated the **TN Eagle Factory, Cherbourg** — Orano's "first 4.0 manufacturing
  plant", **6,600 m²**, capacity **up to 30 packages/year**, construction launched Feb 2023 with
  **France Relance** funding. Equans contracted for maintenance. [F,T3]
- **Japan:** manufactures via **TN Tokyo / Transnuclear Ltd**, a **50/50 JV with Kobe Steel** [F,T1].

**Contracts (named).** Xcel Energy — multi-year **fleet contract** for NUHOMS at **Monticello and
Prairie Island** (Jan 2024, units/value UNKNOWN) [F,T1 Orano]. Evergy — **Wolf Creek** MATRIX
expansion, **+8 modules to a total of 19**, EOS-37PTH canisters (May 2024) [F,T1 Orano]; original
Wolf Creek award 2018; first-ever upper-tier MATRIX loading of 3× EOS-37PTH in 2023. **Axpo
(Switzerland)** selected TN Eagle (Feb 2023). **Nuclear Waste Services (UK)** — TN Gemini
reconditioning for compliance (Nov 2022). **EDF/Cyclife** — transport of 16 steam generators
(May 2022). **MNF (Japan)** joined Orano NPS's package-sharing group (Jun 2023).

**Did Orano subcontract to ENSA / Škoda / Japanese forgers?** **NOT CONFIRMED.** I found
*no direct evidence* of an ENSA→Orano or Škoda→Orano cask fabrication agreement. What *is*
confirmed: (a) Orano manufactures NUHOMS canisters itself at Kernersville with a stated
"global supply chain for surge resources"; (b) Orano manufactures TN Eagle itself at Cherbourg;
(c) in Japan it manufactures through a JV with a forger (Kobe Steel), not through arm's-length
subcontract. **The brief's premise that "Orano TN subcontracts heavily" is only partly supported
and should be treated as UNPROVEN pending supply-chain diligence.** See §9.

---

### 3.3 GNS — the utility-owned, foundry-dependent European licensor

**Corporate.** Owned by its own customers: **PreussenElektra (E.ON) 48%, RWE 28%, EnBW 18.5%,
Vattenfall 5.5%** [F,T2]. HQ Essen. Cask entity: **GNB (Gesellschaft für Nuklear-Behälter mbH)**.
This captive structure means GNS is not a profit-maximising vendor — it is the German utilities'
shared waste-packaging utility. That has three consequences: pricing is cost-plus to shareholders,
margins are structurally low, and **as Germany exits nuclear, GNS's owners have no reason to fund
growth** — which is exactly what is happening.

**Financials [F,T1 — Bundesanzeiger-derived]:**
- 2022 revenue **€274.6M (+7.2%)**, split: **Projects/Container Manufacturing €131.4M**;
  Disposal Projects €72.2M; Container Services €14.4M; Subsidiaries/Administration €56.6M.
- Group-level, separately reported: **~1,000 employees, ~€400M revenue** [T3 — vintage unclear,
  likely group-consolidated vs the €274.6M entity figure. **Reconcile before use.**]
- Growth continued in 2023; 2024 figures UNKNOWN.

**Products.** **CASTOR** family — V/19 (19 PWR), V/52 (52 BWR), X/28F, 440/84 and 440/84 mvK
(VVER-440), and the new **CASTOR geo** family (geo24B = 24 PWR). Plus **CONSTOR** and MOSAIK.
In 2024 GNS **acquired a powder-metallurgy specialist** [F,T1 GNS] — a vertical move into
neutron-absorber basket material, mirroring MHI's powder-metallurgy basket technology.

**Technology differentiation.** The **monolithic ductile (spheroidal-graphite) cast-iron body**
is the defining European alternative to the American welded-stainless-canister-in-concrete
paradigm. It yields a genuinely dual-purpose, retrievable, bolted-lid, double-barrier cask —
which is why Germany, Belgium, Switzerland, Czechia and Japan adopted it, and why the
US "canister" fleet faces a transportability problem the CASTOR fleet does not.

**Installed base.** **>1,400 CASTOR casks loaded in Germany**; **>1,800 GNS casks loaded
worldwide** with spent fuel and vitrified HLW [F/M,T3]. This is the **largest bolted-metal DPC
installed base in the world** and materially larger than any single US system family.

**Manufacturing — ASSET-LIGHT, CONFIRMED.** "**Siempelkamp supplies and manufactures the
thick-walled spheroidal graphite cast iron cask body on behalf of GNS (Gesellschaft für
Nuklear-Service mbH, Essen) as the licence and trademark holder**" [F,T3 — Siempelkamp].
Siempelkamp Giesserei casts 3 t to >300 t. **GNS owns the design, the licence and the trademark;
it does not own the foundry.** This is the textbook asset-light case in this industry.

**The German cliff.** In **November 2023, PreussenElektra placed its LAST CASTOR order with GNS**
— for Grohnde — "more than 40 years after the first seven CASTOR casks were also ordered by
PreussenElektra in 1980 for Würgassen" [F,T1 GNS]. PreussenElektra had earlier ordered **62
CASTOR casks** in a single tranche [F,T3]. GNS's response has been export substitution:
"**in the last seven years alone, GNS has received orders for more than 120 CASTOR casks from
customers outside Germany**" [F,T1 GNS] — ~17/yr, principally **Electrabel/Synatom (Doel,
Belgium)**, where the first **CASTOR geo24B** was loaded in 2024 as "the first of a long series",
and Switzerland. **GNS is a shrinking domestic franchise racing to become an export business.**

---

### 3.4 NAC INTERNATIONAL — the clean asset-light case

**Corporate.** Wholly owned by **Kanadevia Corporation** (renamed from Hitachi Zosen, Oct 2024)
via **Hitz Holdings U.S.A. Inc.** Acquired from **USEC for $45M**, closed spring 2013 [F,T3].
Ownership chain before that: Pinnacle West → USEC (2004). HQ Norcross/Peachtree Corners, GA.
Kanadevia FY2025 group revenue **¥610.5bn (+9.8%)**, net income **¥22.1bn (+16%)**;
**Decarbonization segment ¥70.45bn FY25 vs ¥55.55bn FY24** — NAC is inside this segment but
**not separately disclosed** [F,T1].

**Products.** **MAGNASTOR** (CoC 1031; US-patented; high-capacity vertical concrete storage),
**NAC-UMS** Universal Storage System, **NAC-MPC** (CoC 1025), **NAC-STC** transport cask (PWR
high-burnup), **NAC-LWT**, **OPTIMUS-L/-H**, and the **MSO** Korean metal storage overpack
co-developed with Doosan.

**Installed base.** **236 MAGNASTOR systems loaded and in service** as of Nov 2024 [F,T3].
Plus the legacy NAC-UMS and NAC-MPC fleets (Maine Yankee, Yankee Rowe, Connecticut Yankee,
Palo Verde) — **counts UNKNOWN.**

**Manufacturing — ASSET-LIGHT, CONFIRMED.** "**Ariake Works is Kanadevia's largest and most
advanced fabrication facility and NAC's primary manufacturer of NAC products**" [F,T2].
Ariake plant maximum capacity: **120 canisters (~50 casks) per year** [F,T2]. Kanadevia
"has fabricated dry cask storage and transportation systems for NAC since the 1980s" [F,T3] —
i.e. the fabrication relationship *predates* and *motivated* the 2013 acquisition. NAC itself
holds no heavy fabrication. It has bought a small fabrication foothold — **Niagara Energy
Products (NEP)** — as its Canadian market entry [F,T3].

**Contracts (named).**
- **CGNPC Uranium Resources Co (China), Feb 2025** — **10 NAC-STC transport casks**, adding to
  **10 already in service** with the same customer; **"primarily fabricated in Japan by NAC's
  parent Kanadevia, plus specific local fabrication in China"**; **delivery complete by end-2028**
  [F,T3]. This is the single clearest public statement of NAC's operating model.
- **CNNC Everclean + CNEIC (China)** — **4 NAC-STC** transport casks + ancillaries [F,T3].
- **ZionSolutions** — MAGNASTOR supply [F,T3].
- **Three Mile Island Unit 1** — MAGNASTOR selected [F,T3]; **TMI-2** — NRC licence amendment
  (Nov 2024) to store *all fuel-bearing materials* from the accident site in MAGNASTOR [F,T3].
  TMI-2 is a technically unique, high-value scope.
- **KHNP (Korea)** — teamed with **Doosan Enerbility** to win used-fuel storage design work [F,T3].

**Strategic read.** NAC is a **licence-and-services company with a captive Japanese fabricator**.
Its US flow share is small (~6%), but its franchise is the *export* transport cask (NAC-STC into
China) and the *hard* jobs (TMI-2 damaged fuel). It is also the vector by which Japanese and
Korean industrial capacity acquires NRC-certified IP.

---

### 3.5 ENSA — fabricator, competitor, and consortium partner all at once

**Corporate.** **100% SEPI** (Spanish State). Maliaño, Cantabria. **526 employees** [F,T1].

**Financials [F,T1 — Spanish registry / SEPI]:**
- 2024 sales **€90.18M**; total assets **€114.7M**.
- 2024 group result **−€7.4M**; 2023 **−€30.8M**. 2023 sales grew 29% y/y.
- ⚠ **REJECT a Tier-4 aggregator claim of "$471.9M revenue in 2026"** (LeadIQ/RocketReach-class).
  It is 5× the registry figure and is not credible.
- Losses have been publicly linked to an incident/claim at the Cantabria plant [T3] — **verify.**

**Products.** **ENUN 24P, ENUN 32P, ENUN 52B** dual-purpose casks and **DPT**. The ENUN 52B
(52 BWR assemblies) was delivered to **Garoña NPP** as Spain's first indigenous DPC [F,T1 SEPI].
The **ENUN 24P** was shipped to a **Chinese** customer [F,T1 SEPI].

**Business model — the hybrid.** ENSA is:
1. a **design owner** competing with its own ENUN family;
2. a **merchant heavy-nuclear fabricator** (RPVs, steam generators, casks) selling capacity to others;
3. a **consortium partner to Holtec** on the Enresa national MPC award covering **6 reactors at
   4 sites** [F,T2].

That third role is the important one for this study: **on its home turf, Spain's national
fabricator lost the design/licence position to Holtec and retained only the fabrication scope.**
That is the asset-light-vs-integrated thesis playing out in a single tender — and it explains
why ENSA is loss-making while Holtec earns a 34.6% gross margin on the same programme.

---

### 3.6 THE STATE-CAPTIVE BLOC (China, Russia, Korea)

**China.** CNNC has produced its **first domestically designed 100 t used-fuel transport cask,
"Longzhou-CNSC", holding 21 assemblies** [F,T3]. **Xi'an Nuclear Equipment Company** received
NNSA manufacturing licence approval for used-fuel transport casks in **2017** [F,T3]. **CNNC
Everclean** operates transport from NPP sites to the Lanzhou complex. **The only operating
Chinese dry storage is at Qinshan, and it is being expanded** [F,T2]. Critically, **China is
still importing: 14 NAC-STC casks bought from NAC (10 CGNPC-URC + 4 CNNC-E)** — indigenous
capability is real but not yet sufficient for high-burnup PWR transport. Expect Chinese
self-sufficiency within this decade and then export competition. Holtec's S-1 names Chinese
state support as a risk [F,T1].

**Russia.** **TUK-141O**: 100 t, **18 VVER-1000 assemblies in a removable canister**, up to
**36 kW** heat load; design licensed 2015, safety case approved **February 2017** [F,T3].
Also TUK-19 and research-reactor casks from **JSC SIF "Sosny"**. **The specific roles of
Izhorskiye Zavody / OMZ in cask fabrication were NOT verified.** Post-2022 the Russian bloc is
commercially closed to the West — and note that **Škoda JS was carved out of the Russian OMZ
orbit and bought by ČEZ in 2022**, removing a VVER-cask capability from Rosatom's reach.

**Korea — the market being created right now.** **KHNP awarded Doosan Enerbility a comprehensive
design service contract for an SNF dry storage system, won by international competitive bidding,
in November 2023, with design to be finalised by 2027** [F,T3]. Doosan and **NAC International**
co-developed a Korean metal storage overpack (**MSO**) which obtained **US NRC design approval in
January 2023** [F,T3]. Doosan plans to build the supply chain across **140+ Korean SMEs** [F,T3].
Industry sizing: **~2,800 casks needed; market ~KRW 8.4 trillion by 2060** [T3 — Korean industry
estimate, treat as promotional]. **This is the largest greenfield national cask programme in the
world and it has just been won by an integrated forger licensing US IP.**

---

## 4. CONTRACTS AND AWARDS REGISTER

| Year | Customer | Supplier | Scope | Units | Value | Tier/Source |
|------|----------|----------|-------|-------|-------|-------------|
| 2025 (Nov) | NextEra Energy — St. Lucie | Holtec | HI-STORM FW loading campaign | **12 systems in ~1 month** | UNKNOWN | T2 — ANS Nuclear Newswire |
| 2025 (Sep) | NPCIL (India) — Kudankulam | Holtec / Holtec Asia | First multi-purpose transport cask + first batch high-density wet storage modules | 1 cask + racks | UNKNOWN | T3 — Holtec |
| 2025 (Feb) | **CGNPC Uranium Resources Co (China)** | **NAC International** | **NAC-STC transport casks**, fabricated primarily by Kanadevia (Japan) + local China content | **10** (adds to 10 in service) | UNKNOWN | T3 — NAC |
| 2024 (Nov) | TMI-2 / EnergySolutions | NAC International | NRC licence amendment: MAGNASTOR for **all** TMI-2 fuel-bearing material | n/a | n/a | T1 — NRC |
| 2024 (May) | **Evergy — Wolf Creek** | **Orano / TN Americas** | NUHOMS **MATRIX** expansion, +8 modules → **19 total**; EOS-37PTH canisters | 8 modules | UNKNOWN | T1 — Orano |
| 2024 (Jan) | **Xcel Energy — Monticello & Prairie Island** | **Orano / TN Americas** | Multi-year **fleet contract**, NUHOMS dry storage systems | UNKNOWN | UNKNOWN | T1 — Orano |
| 2024 | **Electrabel/Synatom — Doel (Belgium)** | **GNS** | First **CASTOR geo24B** loaded (24 PWR); "first of a long series" | 1 loaded, series ordered | UNKNOWN | T1 — GNS |
| 2023 (Nov) | **PreussenElektra — Grohnde** | **GNS** | **LAST CASTOR order** from PreussenElektra after 43 years | UNKNOWN | UNKNOWN | T1 — GNS |
| 2023 (Nov) | **KHNP (Korea)** | **Doosan Enerbility** (w/ NAC) | Comprehensive design service, SNF dry storage system; **won by international competitive bidding**; design due 2027 | Design | UNKNOWN | T3 — Doosan/KED |
| 2023 (Feb) | **Axpo (Switzerland)** | **Orano NPS** | **TN Eagle** cask selected | UNKNOWN | UNKNOWN | T3 — Businesswire |
| 2023 | Wolf Creek | Orano | First-ever loading into **upper tier** of MATRIX: 3× EOS-37PTH | 3 canisters | n/a | T1 — Orano |
| 2022 (Nov) | **Nuclear Waste Services (UK)** | **Orano NPS** | **TN Gemini** cask reconditioning for renewed compliance | UNKNOWN | UNKNOWN | T3 — Businesswire |
| 2022 (May) | **EDF / Cyclife** | Orano NPS | Transport of 16 steam generators (adjacent, not SNF) | 16 SGs | UNKNOWN | T3 |
| 2021 | **Iberdrola — Cofrentes** | **Holtec** | HI-STAR 150 casks (follow-on) | **10** | UNKNOWN | T2/T3 |
| 2021 | **ČEZ — Dukovany** | **Škoda JS** | First casks of **Škoda's OWN design, ŠKODA 440/84** — replacing the GNS-licensed CASTOR 440/84 | UNKNOWN | UNKNOWN | T1 — Škoda JS |
| ~2020–21 | **Enresa (Spain)** | **Holtec** (consortium w/ **ENSA**) | HI-STORM **MPC selected as Spanish national standard**, 6 reactors / 4 sites, under EU procurement rules | Fleet | UNKNOWN | T2 — ANS / NEI |
| 2018 (Aug) | Wolf Creek | Orano TN | Original selection: design, build, implement dry fuel storage | — | UNKNOWN | T1 — Orano |
| 2017 | **Iberdrola — Cofrentes** | **Holtec** | HI-STAR 150 casks | **5** | UNKNOWN | T2/T3 |
| 2017 | NNSA/China | NAC | Xi'an Nuclear Equipment licensed by NNSA to manufacture transport casks (regulatory, not a contract) | — | — | T3 |
| pre-2020 | **CNNC Everclean + CNEIC (China)** | **NAC International** | NAC-STC PWR high-burnup transport casks + ancillaries | **4** | UNKNOWN | T3 — NAC |
| 1995–2017 | **ČEZ — Dukovany** | **Škoda JS** under **GNS licence** | CASTOR 440/84 M, ductile iron body (GNS design) + Škoda's own basket design | **99 casks** | UNKNOWN | T1 — Škoda JS |
| 1980 | PreussenElektra — Würgassen | GNS | The **first seven CASTOR casks** ever ordered | 7 | UNKNOWN | T1 — GNS |
| — | PreussenElektra | GNS | Single tranche order | **62 CASTOR casks** | UNKNOWN | T3 — NEI/Power Technology |
| 2017–2024 | Non-German customers (BE, CH, others) | GNS | CASTOR casks, cumulative export orders over 7 years | **>120** | UNKNOWN | T1 — GNS |
| 2013 (Jan) | — | AREVA/Transnuclear Inc. | **Acquisition of a manufacturing facility in North Carolina** → TN Fabrication, Kernersville | M&A | UNKNOWN | T1 — Orano |
| 2013 (spring) | USEC (seller) | **Hitachi Zosen / Hitz Holdings USA** | **Acquisition of 100% of NAC International** | M&A | **$45M** | T1/T3 — USEC/Businesswire |
| 2024 (Oct) | — | **Orano NPS** | **Inauguration of TN Eagle Factory, Cherbourg**: 6,600 m², **up to 30 packages/yr**, France Relance-supported, built from Feb 2023 | Capex | UNKNOWN | T1 — Orano |
| 2024 | — | **GNS** | Acquisition of a **powder metallurgy specialist** (basket/absorber materials) | M&A | UNKNOWN | T1 — GNS |
| 2026 (Jul 10) | — | **Holtec Nuclear Corp** | **Form S-1 filed with SEC** (IPO); $100M placeholder proceeds; backlog $10.8bn | IPO | TBD | T1 — SEC |

**⚠ Contract values: essentially every value cell is UNKNOWN.** Cask contracts are almost never
disclosed with a price. Resolving this requires: utility rate-case filings and FERC Form 1
(US), decommissioning trust fund disbursement schedules, Enresa/SEPI public procurement award
notices in the EU **TED** database (which *do* publish contract values), and KHNP's public
procurement portal. **This is the highest-value remaining diligence task for WS2 and I could not
reach TED or FERC with the tooling available.**

---

## 5. MARKET SHARE — US ANNUAL FLOW (the firmest table available)

This is the **only** share table in this report built on a directly disclosed, contemporaneous
datapoint rather than assembled inference. It uses the Holtec S-1 statement:
*"In 2025, there were 149 Holtec dry storage systems loaded in the United States, while their
two primary competitors combined loaded only 53 systems."* [F,T1]

**Method.** Total 2025 US loadings = 149 + 53 = **202 systems**. Holtec's share = 149/202.
The 53 is split between Orano/TN Americas and NAC using NAC's own disclosed run-rate:
**236 MAGNASTOR systems loaded** by Nov 2024 over a deployment life from ~2009 ⇒
236 ÷ 16 years ≈ **14.8 systems/yr** [E]. Round NAC 2025 to **14**; Orano is therefore
53 − 14 = **39** [E]. This is internally consistent and the residual method puts the estimation
error on Orano/NAC, not on Holtec.

| Vendor | 2025 US systems loaded | Share of 2025 US loadings | Code |
|--------|------------------------|---------------------------|------|
| **Holtec International** | **149** | **73.8%** | [F,T1] |
| **Orano / TN Americas** | 39 | 19.3% | [E] — residual method |
| **NAC International** | 14 | 6.9% | [E] — 236 MAGNASTOR ÷ 16 yrs |
| EnergySolutions (VSC-24) | 0 | 0.0% | [F] — line discontinued |
| All others | 0 | 0.0% | [F] |
| **TOTAL** | **202** | **100.0%** | ✔ sums |

**Cross-check.** Holtec separately states it is at **70 of 94 operating US reactors ≈ 75%**
[F,T1] and "supplies approximately 75% of the US dry spent fuel storage market" [F/M,T1].
Three independent framings (149/202 = 73.8%; 70/94 = 74.5%; company claim 75%) converge.
**Confidence: HIGH.** Holtec's US share is ~74–75%.

### 5b. US CUMULATIVE INSTALLED BASE — much weaker

| Input | Value | Code |
|-------|-------|------|
| US canisters/casks in dry storage, 31-Dec-2022 | **3,862** | [F,T2 — NWTRB] |
| US casks in service at ISFSIs, 1-Jun-2023 | **~4,000** | [F,T2 — NWTRB] |
| Projected US casks by 2080 | **~10,000** | [F,T2 — NWTRB] |
| Annual US loading rate, 2025 | **202** | [F,T1 — Holtec S-1] |
| **⇒ US cumulative, end-2025** | **3,862 + (3 × ~200) ≈ 4,460** | **[E]** |
| States with ≥1 ISFSI | 34 | [F,T2] |
| Older DOE census (~2016): canisters / assemblies / systems / utilities / sites | 2,073 / 83,361 / 16 / 30 / 70 | [F,T1 — DOE] |

**Cumulative split by vendor: I decline to publish a full percentage split.** I could not obtain
NAC-UMS or NAC-MPC unit counts, nor an Orano cumulative NUHOMS count, and the DOE *Dry Storage
Cask Inventory Assessment* (the document that contains exactly this table) was unreachable.
What can be said with evidence:

- **NAC cumulative US ≥ 236** (MAGNASTOR alone) [F]; true total is higher by the UMS/MPC fleets
  at Maine Yankee, Yankee Rowe, Connecticut Yankee and Palo Verde — **UNKNOWN, plausibly
  400–550 total** [E, low confidence].
- **EnergySolutions VSC-24 = 58 exactly**, at Arkansas Nuclear One, Palisades, Point Beach [F,T2]
  ⇒ **1.3% of the ~4,460 cumulative base** [E].
- **Legacy bare metal casks** (CASTOR V/21 and X/33 at Surry, MC-10, NAC I-28 S/T, TN-24) —
  a few tens of units, ~**0.5–1%** [E].
- **Holtec + Orano together hold ~86–88% of the cumulative base** [E, residual], but the
  **split between them is UNKNOWN**. Directionally: Orano/NUHOMS was the volume leader through
  the 1990s–2000s (CoC 1004 dates to 1995 vs Holtec's 1999/2000), and Holtec has been the
  volume leader since. **A reasonable but UNVERIFIED reading is Holtec ~50–55% / Orano ~33–38%
  cumulative, crossing over to 74% / 19% on current flow.** Do not use these two numbers
  without the DOE inventory table.

**What would resolve it:** the DOE/PNNL *Dry Storage Cask Inventory Assessment* (Rev. 1 and
Rev. 2) contains a canisters-loaded-by-system figure. One fetch of that PDF closes this gap.

## 5c. GLOBAL CASK-RELATED REVENUE SHARE — [E] THROUGHOUT, SUMS TO 100%

**Method and health warning.** No company except GNS discloses a cask-revenue line. This table is
built bottom-up from disclosed group/segment revenue × an estimated cask attribution rate, with
the arithmetic shown per line in §7. It should be read as **order-of-magnitude, ±35%**, and the
Chinese/Russian lines are the weakest (state-owned, no disclosure). It is offered because a
share table that sums to 100% was required; it is **not** a substitute for a bottom-up
units × price model, which cannot be built until a cask price is sourced (see §9).

| Rank | Company / bloc | Est. cask revenue (US$m) | Share | Confidence |
|------|----------------|--------------------------|-------|------------|
| 1 | **Holtec International** | 260 | **22.1%** | Medium — group revenue [F], attribution [E] |
| 2 | **Orano NPS / TN** | 250 | **21.2%** | Low-Medium — segment too broad |
| 3 | **NAC International (Kanadevia)** | 150 | **12.7%** | Low |
| 4 | **GNS (+ Siempelkamp pass-through)** | 140 | **11.9%** | **High** — €131.4M segment disclosed [F] |
| 5 | **CNNC bloc (China)** | 80 | **6.8%** | Very low |
| 6 | **Japan domestic (MHI + Kobe/TN Tokyo)** | 100 | **8.5%** | Very low |
| 7 | **Rosatom bloc (Russia)** | 70 | **5.9%** | Very low |
| 8 | **ENSA (Spain)** | 50 | **4.2%** | Medium — €90.2M total sales [F] |
| 9 | **Škoda JS (Czechia)** | 32 | **2.7%** | Low |
| 10 | **Doosan Enerbility (Korea)** | 20 | **1.7%** | Low — design phase only |
| 11 | **All others** (L&T, Joseph Oat, NEP, misc. fabricators) | 25 | **2.1%** | Low |
| | **TOTAL GLOBAL CASK-RELATED REVENUE** | **~$1,177M** | **100.0%** ✔ | **Order of magnitude only** |

**Sanity check on the total.** 202 US systems/yr + an estimated ~150–200 non-US systems/yr
(GNS ~17 export + German backlog loadings, Belgium, Switzerland, Japan, China, Czechia, Korea,
Spain, India) ⇒ ~**350–400 systems/yr globally** [E]. At a ~$1.2bn total that implies
**~$3.0–3.4M average revenue per delivered system including ancillaries and loading services**
[E]. That is a plausible band for a canister + overpack + campaign, but **the per-unit price is
itself unsourced**, so this is a consistency check, not a validation.

**The share table understates Holtec's strategic position.** On *Western commercial units*,
Holtec is ~74%. On *global revenue including state-captive programmes it cannot bid for*, it is
~22%. Both are true; the first is the one that matters for enterprise value.

---

## 6. ⭐ THE KEY QUESTION: ASSET-LIGHT DESIGN/LICENCE OWNERS vs INTEGRATED MANUFACTURERS

**This is the crux of the study, and the evidence is unusually clean.**

The industry splits into four distinct structural models — and the profit pools differ sharply
between them.

### Group A — ASSET-LIGHT DESIGN/LICENCE OWNERS (own the CoC, subcontract the steel)

| Company | Evidence | Who actually fabricates |
|---------|----------|-------------------------|
| **GNS** | **DIRECT QUOTE:** "Siempelkamp supplies and manufactures the thick-walled spheroidal graphite cast iron cask body **on behalf of GNS … as the licence and trademark holder**" [F,T3 — Siempelkamp] | **Siempelkamp Giesserei GmbH**, Krefeld (castings 3 t – >300 t) |
| **NAC International** | **DIRECT QUOTE:** "Ariake Works is Kanadevia's largest and most advanced fabrication facility and **NAC's primary manufacturer of NAC products**" [F,T2]. Also: NAC-STC casks for CGNPC "**will primarily be fabricated in Japan by NAC's parent company, Kanadevia**" [F,T3] | **Kanadevia Ariake Works**, Japan (120 canisters / ~50 casks per year); + local Chinese content; + small NEP foothold in Canada |
| **Westinghouse / EnergySolutions** | Services and legacy CoC custody only; no active fabrication [F] | n/a — exited |

**Verdict on the brief's hypotheses: GNS asset-light — CONFIRMED. NAC asset-light — CONFIRMED.**

### Group B — INTEGRATED: owns BOTH the licence AND the factories

| Company | Evidence |
|---------|----------|
| **HOLTEC INTERNATIONAL** | Owns and operates: **Camden NJ** (2 plants + engineering centre + test facility), **Turtle Creek PA ~450,000 sq ft**, **Orrville OH "Orrvilon" 350,000 sq ft** (aluminium extrusion, special materials), **Dahej India 36,800 m²** (capacity reported doubled), plus **Pune** engineering. Publicly ramping HI-STAR production *for Europe* in its own US plants. [F,T3] **This is the only Tier-1 player that is both the CoC holder and the fabricator, at scale, on two continents.** |
| **Doosan Enerbility** | Changwon heavy forging complex + 140+ SME supply chain; but currently **licenses** the design (MSO co-developed with NAC) — integrated manufacturer *acquiring* IP |
| **Kanadevia** | Integrated fabricator that **bought** the IP (NAC, $45M, 2013) — the mirror image of Doosan |
| **CNNC / Rosatom** | Integrated by state fiat; IP indigenous or state-held |

### Group C — HYBRID / RE-INTEGRATING

| Company | Evidence |
|---------|----------|
| **ORANO NPS / TN** | Historically the archetypal licensor (NUHOMS lineage: Nutech → VECTRA → Transnuclear → AREVA → Orano — a design that changed corporate owners four times without a factory attached). **But Orano has deliberately bought and built its way back into fabrication:** acquired a North Carolina plant in **Jan 2013** → **TN Fabrication, Kernersville**, which makes NUHOMS canisters "**supported by its global supply chain for surge resources**" [F,T1]; and built the **TN Eagle Factory, Cherbourg** (Oct 2024, 6,600 m², **30 packages/yr**) [F,T1]. In Japan it fabricates through a **50/50 JV with Kobe Steel** (Transnuclear Ltd / TN Tokyo) [F,T1]. **Net: baseline in-house, peaks and geographies subcontracted or JV'd.** |
| **ENSA** | An **integrated fabricator that also owns designs** (ENUN family) — and simultaneously sells its fabrication capacity to a competitor (Holtec consortium, Enresa award) |
| **Škoda JS** | An **integrated fabricator that graduated from licensee to IP owner**: 99 casks built 1995–2017 under GNS licence, then its own **ŠKODA 440/84** from 2021 |

### Group D — PURE CONTRACT MANUFACTURERS (no IP, no market share, but they hold the chokepoint)

**Siempelkamp Giesserei** (GNS's foundry — no IP: "GNS … as the licence and trademark holder"),
**Kanadevia Ariake** (pre-2013; now captive), **Joseph Oat Corporation** (Camden NJ — canisters
and casks for commercial NPPs, DOE, NNSA, EM and their primes), **Kobe Steel** (>250 large forged
casks delivered; 420 t max ingot press), **L&T Heavy Engineering** (India — spent fuel canisters
and casks), **Xi'an Nuclear Equipment Co** (China — NNSA-licensed 2017), **Niagara Energy
Products** (now NAC-owned).

### ⭐ THE FINDING

**1. The licence, not the factory, is the moat.** Every asset-light player (GNS, NAC) has held
its market position for decades without owning a foundry, because the barrier to entry is the
Certificate of Compliance / package approval and the loading-services franchise, not steel.

**2. But asset-light players do not capture the growth.** The two structurally weakest P&Ls in
this study are the two most asset-light-adjacent positions: **GNS** (utility-owned, cost-recovery,
losing its domestic market as Germany exits) and **ENSA** (**−€7.4M in 2024, −€30.8M in 2023** —
a fabricator that lost the design position on its own national tender to Holtec and kept only
the metal-bending). Meanwhile **Holtec — the one fully integrated licence-owner — earns a 34.6%
gross margin, holds ~74% of US flow and a $10.8bn backlog.**

**3. Everyone is converging on Holtec's model.** Orano bought a US plant (2013) and built a
French one (2024). Kanadevia bought NAC's IP (2013). Doosan is licensing NAC's IP onto its own
forging base. GNS bought a powder-metallurgy specialist (2024). Škoda JS replaced its licensed
GNS design with its own (2021). **The industry's revealed preference over the last decade is
integration — the asset-light model is being abandoned by the people who invented it.**

**4. The reason is capacity scarcity, not cost.** Ariake's ceiling is **~120 canisters/yr**;
Cherbourg's is **30 packages/yr**. When US annual loadings alone are 202 systems and are heading
toward a ~10,000-cask cumulative 2080 requirement, a licensor whose fabricator is capacity-capped
cannot serve a fleet contract. Holtec's ability to promise a **12-cask campaign in one month**
at St. Lucie is a manufacturing claim, not a design claim.

**5. Investment implication.** The asset-light licensors are the **acquisition targets** or
the **melting ice cubes**; the integrated licence-owners are the **compounders**. The pure
contract manufacturers (Siempelkamp, Joseph Oat, Kobe Steel, L&T) are **picks-and-shovels
exposure with no IP and no pricing power — but they are also the physical bottleneck**, which
makes them interesting only if bought as part of a licence-owning platform.

---

## 7. ESTIMATED CASK REVENUE — ARITHMETIC SHOWN

Every figure below is **[E]**. The single missing input that would collapse the error bars is a
sourced **price per delivered cask system**, which I could not obtain (see §9, item 1).

**Holtec.** FY2025 group revenue **$576.6M** [F]. Group is NPD (racks + dry storage/transport +
decommissioning + SMR development) plus Palisades. Decommissioning (Oyster Creek, Pilgrim,
Indian Point, Palisades) is a large, labour-heavy revenue line. Attribute **45%** of group
revenue to dry storage & transport hardware + campaigns [E, judgement]:
`0.45 × $576.6M = $259M` → **$230–290M, midpoint $260M.**
*Cross-check:* 149 US systems + international deliveries ≈ 175 systems [E] at ~$1.5M average
system revenue ≈ $260M — consistent, but both legs share the unsourced price assumption.
*Margin:* group gross operating profit $199.5M / $576.6M = **34.6%** [F]. Cask hardware margin
is likely **at or above** group, since decommissioning is lower-margin [I].

**Orano NPS/TN.** Back End revenue 2024 **€3,027M** [F], spanning four activities. Nuclear
Packages & Services is the smallest of the four [I]; attribute **15%** ⇒ `0.15 × €3,027M = €454M`
[E]. Of that, transport *logistics services* (a large business — steam generators, fresh fuel,
waste) versus *cask product sales*: attribute **50%** to cask products ⇒ `0.5 × €454M ≈ €227M`
≈ **$250M** [E]. **Range €200–260M.** Margin **UNKNOWN**.

**GNS.** 2022 **"Projects/Container Manufacturing" segment = €131.4M** [F,T1] — this is the
closest thing to a disclosed cask revenue line anywhere in the industry. ⇒ **~€130M ≈ $140M**.
Note this is 2022; the German franchise has since taken its last domestic order.

**NAC.** Not separately disclosed by Kanadevia. Bound by capacity: Ariake ceiling **120
canisters/yr** [F]; NAC's actual US flow ~14 systems/yr [E] plus export transport casks
(10 NAC-STC to CGNPC over 2025–2028 ≈ 2.5/yr, 4 to CNNC-E) plus MAGNASTOR overpacks, licensing
and consulting. **[E] $120–180M, midpoint $150M.**

**ENSA.** 2024 total sales **€90.18M** [F]. ENSA also builds RPVs, steam generators and general
heavy nuclear components. Attribute **~50%** to casks (own ENUN + contract fabrication for
Holtec/Enresa) ⇒ `0.5 × €90.2M ≈ €45M` ≈ **$50M** [E]. **Margin: NEGATIVE** (−€7.4M group
result 2024, −€30.8M 2023) [F].

**Japan (MHI + Kobe Steel + TN Tokyo).** No disclosure. Anchor on Kobe Steel's **>250 casks
delivered** lifetime and Japan's post-restart interim-storage programme (Mutsu RFS). **[E]
$100M combined**, very low confidence.

**China / Russia / Korea / Škoda / others.** All **[E]** with very low confidence; see table §5c.
Korea is ~$20M today because the KHNP award is a *design services* contract, not hardware —
hardware follows after the 2027 design freeze.

---

## 8. EXITS, DISCONTINUED LINES, AND LOST TENDERS (explicitly requested)

**Confirmed EXIT — Sierra Nuclear / VSC-24.** Ownership chain: **Pacific Sierra Nuclear
Associates → Sierra Nuclear Corporation → BNFL Fuel Solutions → EnergySolutions** (current
CoC 1007 holder) [F,T1/T2]. NRC listed VSC-24 on 7 April 1993; initial CoC effective 7 May 1993.
**In the mid-1990s cracks developed in the welded lid seals of at least five units** [F,T2].
**58 VSC-24 casks were loaded, at Arkansas Nuclear One, Palisades and Point Beach — and no
further MSBs will be delivered or loaded at any US site** [F,T2]. EnergySolutions nevertheless
applied in Oct 2012 and obtained a **40-year CoC renewal in 2017** [F,T1] — i.e. it maintains
the certificate for the *existing* fleet's aging management while the product line is dead.
**This is the industry's only clear commercial failure, and it was caused by a quality/technical
defect, which is the single most instructive risk datapoint in this study.**
*⚠ Source conflict:* one search extract listed CoC 1007's holder as "Westinghouse Electric Co.
LLC" while Federal Register material names EnergySolutions. **EnergySolutions is better
sourced (2017 Federal Register). Resolve via 10 CFR 72.214 directly.**

**Confirmed LOST BUSINESS — GNS → Škoda JS.** Škoda JS built **99 CASTOR 440/84 M casks under
GNS licence, 1995–2017**, then **developed and supplied its own ŠKODA 440/84 from 2021** [F,T1].
**A long-standing licensee replaced its licensor's design with its own.** GNS lost the Czech
VVER-440 franchise entirely. This is the sharpest available warning about the durability of an
asset-light licensing model: **the licensee learns, then leaves.**

**Confirmed MARKET LOSS — GNS in Germany.** **PreussenElektra placed its last-ever CASTOR order
in November 2023**, 43 years after the first [F,T1]. GNS's German cask franchise has a defined
terminal date. Offset only partially by **>120 export orders in 7 years** [F,T1].

**Confirmed LOST DESIGN POSITION — ENSA in Spain.** Enresa selected **Holtec's** MPC as the
Spanish national standard for 6 reactors at 4 sites under EU procurement rules; **Spain's own
state fabricator ENSA was relegated to consortium partner (fabrication scope)** [F,T2]. ENSA has
been loss-making in both 2023 and 2024.

**Confirmed COMPETITIVE LOSS — international tender, Korea.** KHNP's dry-storage design contract
was **won by Doosan Enerbility "through international competitive bidding"** in Nov 2023 [F,T3] —
meaning **Holtec, Orano and NAC were all beaten** on the largest greenfield national programme in
the world, by a domestic champion partnered with NAC. (NAC therefore participates via Doosan.)

**Westinghouse.** Present today only as a **spent fuel dry storage services** provider, not a
certified cask OEM. Its historic association with CoC 1007 is legacy custody. **Effectively
exited the cask hardware market.**

**New entrants / disruptors — NOT RESEARCHED (search budget exhausted).** Deep Isolation, and
any 2021–2026 market entrants, remain **UNKNOWN**. See §9, item 5.

---

## 9. TOP 5 UNVERIFIED ITEMS (ranked by impact on the investment case)

**1. PRICE PER CASK SYSTEM — completely unsourced.** Every revenue, margin and market-size number
in this industry ultimately hangs off one number I could not obtain: what a utility pays for a
loaded canister + overpack + campaign. *Resolution:* FERC Form 1 and state rate-case filings
(US); **EU TED procurement award notices** for the Enresa and Synatom awards (EU award notices
publish contract values); DOE standard-contract litigation damages awards (utilities sue DOE for
dry storage costs and the **Court of Federal Claims judgments itemise actual cask costs** — this
is the best single source and it is public).

**2. HOLTEC'S 86% EBITDA MARGIN / $397.6M NET INCOME ON $576.6M REVENUE.** Not operationally
plausible for a heavy manufacturer; almost certainly one-off, Palisades-related. The 34.6% gross
margin is the usable figure. Also unresolved: **$10.8bn backlog of which only $0.5bn converts in
5 years** — that ratio must be understood before backlog is used in any valuation.
*Resolution:* read the S-1 income statement and backlog note directly (sec.gov, blocked here).

**3. CUMULATIVE INSTALLED BASE SPLIT — Holtec vs Orano.** I have current-flow share at high
confidence (74%/19%/7%) but the **cumulative** split, which drives the aging-management,
re-packaging and transport-to-CISF revenue pools for the next 40 years, is UNKNOWN.
*Resolution:* one document — the **DOE/PNNL/Sandia "Dry Storage Cask Inventory Assessment"
(Rev. 1 / Rev. 2)**, which contains canisters-loaded-by-system. Also NRC's ISFSI licensee list.

**4. ORANO'S ACTUAL SUBCONTRACTING FOOTPRINT.** The brief hypothesised that Orano TN
"subcontracts heavily … e.g. to ENSA, Škoda, Japanese forgers." **I could not confirm this and
found contrary evidence** (Kernersville in-house since 2013; Cherbourg in-house since 2024;
Japan via a 50/50 JV, not arm's-length subcontract). The only supporting language is Orano's own
phrase "supported by its global supply chain for **surge resources**." **Treat the "Orano is
asset-light" premise as UNPROVEN and materially at risk of being wrong.**
*Resolution:* Orano Universal Registration Document supplier/related-party notes; ENSA's SEPI
annual accounts customer concentration disclosure; Kernersville plant capacity data.

**5. NEW ENTRANTS AND DISRUPTORS — entirely unresearched.** Deep Isolation, any 2021–2026
entrants, and the Korean/Chinese export threat timing were not reached before the search budget
was exhausted. Also unresearched: **cask pricing pressure from the DPC-transportability problem**
(the NWTRB Feb-2024 report *"Evaluation of DOE R&D on the Disposition of Commercial Spent Nuclear
Fuel in Dual-Purpose Canisters"* is directly on point and would materially inform whether the
existing ~4,000-canister US fleet must eventually be **repackaged** — a potential second cask
market larger than the first).

**Additional lower-ranked unknowns:** MHI/Kobe/TN Tokyo Japanese revenue and unit counts;
Izhorskiye Zavody/OMZ role in Russian cask fabrication; NAC-UMS and NAC-MPC unit counts;
GNS's €274.6M entity revenue vs the "~€400M group" figure (reconcile); ENSA's loss cause;
whether Wolsong (Korea) MACSTOR modules imply an existing AECL/Candu-licensed Korean supplier
(**suspected but UNVERIFIED — do not assert**); and contract values for every entry in §4.

---

## 10. SOURCES USED (with tiering)

**Tier 1 — regulator / government / company filings:**
SEC EDGAR — Holtec Nuclear Corp Form S-1 (CIK 0002104277, filed 10-Jul-2026) and Form S-1/A;
Forms DRS / DRS-A. · 10 CFR 72.214 / eCFR and NRC "Dry Spent Fuel Storage Designs: NRC Approved
for General Use" (CoC numbers 1004, 1007, 1008, 1014, 1021, 1025, 1031, 1032, 1040, 1042). ·
Federal Register: List of Approved Spent Fuel Storage Casks notices (NAC MAGNASTOR CoC 1031,
NAC-MPC, NAC-UMS, Holtec HI-STORM UMAX, EnergySolutions VSC-24 CoC 1007 renewal 2017). ·
US DOE/PNNL/Sandia *Dry Storage Cask Inventory Assessment* Rev. 1 & Rev. 2. · US NWTRB
*Commercial Spent Nuclear Fuel* fact sheet and Feb-2024 DPC report. · Orano Group Annual Activity
Report 2024/2025, 2024 consolidated financial statements, H1-2025 results, and orano.group
news releases. · GNS gns.de corporate news (last CASTOR order 2023; CASTOR geo 2024; powder
metallurgy acquisition 2024). · GNS annual accounts via Bundesanzeiger (2022 revenue and segments).
· SEPI *Cuentas anuales 2023* and SEPI press room (ENSA/Garoña, ENUN 24P to China). · Spanish
company registry data for Equipos Nucleares SA SME. · French company registry (Pappers/Societe.com)
for Orano Nuclear Packages and Services SAS. · Kanadevia Corporation IR (FY2023–FY2025 results,
IR Day Dec-2024) and kanadevia.com newsroom. · Kobelco corporate (Transnuclear Ltd; forged casks).
· Škoda JS corporate references and press. · SÚJB (Czech regulator) licence 10973/2005 for
CASTOR 440/84. · Larsen & Toubro Heavy Engineering product pages. · Joseph Oat Corporation
product pages. · California CDPH SONGS ISFSI reports 2025.

**Tier 2 — association / academic / credible industry press:**
American Nuclear Society *Nuclear Newswire* (Holtec/Enresa; Holtec St. Lucie; NAC company
profile). · Nuclear Engineering International (Orano, GNS, Doosan, Škoda, NAC, USEC/NAC sale). ·
INMM PATRAM proceedings (CASTOR V; MSF cask; ENUN cask history; VSC-24 transport). ·
Southern States Energy Board — NAC presentation on storage/transport advances. · World Nuclear
Association country profiles (China nuclear fuel cycle; Germany; Belgium). · CSG Midwest,
MIT OCW, National Academies.

**Tier 3 — press release / trade media:**
World Nuclear News. · Businesswire (Orano/TN Eagle/Axpo/NWS/Cherbourg; USEC–Hitachi Zosen). ·
KED Global and Doosan Enerbility newsroom (KHNP award; NRC design approval). · Siempelkamp
corporate (casks technology; foundry capability). · Power Technology (GNS 62-cask order;
CASTOR for Japan). · Exchange Monitor. · POWER Magazine. · Foro Nuclear. · NAC International
newsroom (CGNPC-URC 10 NAC-STC; CNNC-E 4 NAC-STC; MAGNASTOR 236 loaded; ZionSolutions; TMI-1/2).
· Holtec International corporate site and Holtec Highlights (HH-40/11, HH-40/20).
· Nuclear Newswire / newsindiatimes (Holtec–NPCIL shipment).

**Tier 4 — CROSS-CHECK ONLY, NOT RELIED ON:**
LeadIQ, RocketReach, ZoomInfo, Zippia, Owler, PitchBook, Tracxn, GlobalData, VentureAtlas,
openPR, datahorizzon, MarketsandMarkets, Credence Research, Growth Market Reports,
Market Data Forecast, UnivDatos. **One Tier-4 claim was explicitly rejected: "ENSA revenue
$471.9M in 2026" — contradicted by registry filings showing €90.18M (2024).**

---
*End of WS2 deliverable. Prepared 3 September 2026. All [E] figures carry the arithmetic that
produced them; all gaps are marked UNKNOWN with a stated resolution path.*
