# WS3 / WS4 — TECHNOLOGY & PRODUCT ARCHITECTURE; REACTOR & FUEL COMPATIBILITY
## Global Spent Nuclear Fuel (SNF) Cask Industry — Technical Due Diligence
Prepared: 2026-09-03. Owner: WS3/WS4 technical workstream.

---

## 0. METHOD, EVIDENCE CODING, AND A MATERIAL EVIDENCE LIMITATION

### 0.1 Coding convention (applied to every number in this document)
| Code | Meaning |
|---|---|
| **[F]** | Fact — retrieved this session from a named, identifiable source, quoted as published |
| **[I]** | Inference — logically derived by the author from one or more [F] items; the derivation is stated |
| **[E]** | Estimate — author's engineering/commercial judgement. **Not sourced.** Reasoning stated. Treat as opinion |
| **[M]** | Market/third-party reported figure, vendor claim, or trade press number; not independently verified |
| **UNKNOWN** | Deliberately not answered. No number has been invented anywhere in this document |

### 0.2 Source tiering
| Tier | Definition | Examples used here |
|---|---|---|
| **1** | Regulator / government / statutory filing | NRC ML-series documents (SERs, CoCs, FSARs on ADAMS), 10 CFR 72.214, 10 CFR 71.73, NRC ISG-8/ISG-11, NUREG-2215/2224/1927, NRC fee rules, DOE/PNNL/Sandia/ORNL/NWTRB reports |
| **2** | Association / academic / vendor technical paper | PATRAM (INMM) proceedings, IAEA, EPRI, WNTI, peer-reviewed journals, vendor technical bulletins/FSAR extracts |
| **3** | Trade press | World Nuclear News, NEI Magazine, ANS Nuclear Newswire, NucNet, Hoist Magazine |
| **4** | Unverified market report / advocacy | Commercial market-size reports, intervenor fact sheets |

### 0.3 EVIDENCE LIMITATION — READ BEFORE RELYING ON THIS DOCUMENT
Two constraints bit during execution and the reader must price them in:

1. **WebFetch was blocked at the network egress proxy for every domain attempted** (nrc.gov, ecfr.gov, osti.gov, law.cornell.edu, iaea.org, wikipedia). Direct `curl` to nrc.gov returned `CONNECT tunnel failed, response 403`. **I could not open a single PDF of an SER, CoC, FSAR or NUREG in full text.** Everything below marked [F] Tier 1 is a *quoted extract* of a primary document surfaced through search indexing, with the ADAMS accession number or CFR cite given so it can be re-verified in a session with fetch access.
2. **The session-wide WebSearch budget (200 calls, shared across all agents) was exhausted after ~28 of my own calls.** Roughly 12 planned searches did not execute. The specific gaps are enumerated in §12 and are all flagged UNKNOWN in the body rather than filled with invention.

**Consequence for the investment case:** the *architecture, safety-function, materials and compatibility* analysis below is well-evidenced and I have high confidence in it. The *pricing and market-share* layer is thin — I have loading/operations costs from a DOE-lineage cost study but essentially no verified cask *hardware* prices or vendor market shares. Those are the highest-value follow-ups (§12).

---

## 1. TAXONOMY — WHAT IS ACTUALLY BEING SOLD

The industry uses "cask" loosely. For diligence purposes there are five distinct products with different regulators, different economics and different competitive dynamics.

| # | Product class | Regulatory basis (US) | What the customer buys | Reusable? | Commercial character |
|---|---|---|---|---|---|
| 1 | **Storage-only overpack** (ventilated concrete cask, e.g. HI-STORM, MAGNASTOR concrete cask; or horizontal module, NUHOMS HSM) | 10 CFR 72 CoC | Passive shielding structure that receives a canister | Yes, in principle | Commodity-adjacent; heavy civil/steel content; local content possible |
| 2 | **Sealed canister (DSC / MPC / TSC)** — thin-wall welded stainless | 10 CFR 72 CoC (as part of system) | Consumable pressure/confinement boundary + basket + absorber | **No — single use, welded shut** | The razor blade. Recurring revenue. Highest IP density |
| 3 | **Transport overpack for a canister** (HI-STAR 190, NUHOMS MP197HB, NAC-STC/UMS-TC) | 10 CFR 71 CoC (Type B) | Shielded, impact-limited transport shell | **Yes — reusable fleet asset** | Small unit volume, very high engineering barrier, fleet/service model |
| 4 | **Dual-purpose thick-wall metal cask (DPC)** — bolted, e.g. CASTOR V/19, TN-32/TN-68, ENUN 32P, CASTOR geo, ŠKODA 440/84 | 10 CFR 72 CoC **and** 10 CFR 71 / IAEA Type B(U)F or B(M)F | One object that is both the store and the transport package | Yes — reopenable, reloadable | Highest unit price; capex-heavy for the utility; European/Japanese/Korean default |
| 5 | **Bare-fuel transport cask** (no canister; fuel loaded direct into cask, e.g. KN-18, legacy TN casks, reprocessing-route casks) | 10 CFR 71 / IAEA | Transport service asset | Yes | Tied to reprocessing/centralised-store logistics, not to at-reactor storage |

**"MPC" vs "DPC" — a distinction that matters commercially.** A *dual-purpose canister* is licensed for storage and transport. A *multi-purpose canister* was the 1990s DOE/utility concept of a canister licensed for storage, transport **and disposal** without ever being reopened [F, Tier 2 — ORNL, "A Review of Multipurpose Canister Concepts for Standardization of the Waste Management System"]. **The disposal leg was never delivered.** Every canister loaded in the US today is functionally a DPC with an unresolved disposal end-state. This is the single largest latent liability in the US installed base and is quantified in §7.4.

---

## 2. THE TWO ARCHITECTURES — CANISTER-BASED vs THICK-WALL BOLTED METAL CASK

### 2.1 Physical description

**US canister architecture (Holtec, Orano TN, NAC):** fuel is loaded underwater into a thin-wall welded austenitic stainless steel canister containing an internal fuel basket with neutron absorber. The canister is drained, vacuum-dried, helium-backfilled and the lid is **welded** closed. It is then placed inside a separate, non-sealed storage overpack (ventilated concrete cylinder, or a horizontal concrete module) which provides gamma/neutron shielding and passive cooling. For transport, the *same canister* is transferred into a *different*, reusable, heavily shielded transport overpack.

- Canister wall thickness is commonly cited as ~1/2 inch (~12.7 mm) [F, Tier 4 — intervenor fact sheet, sanonofresafety.org; **needs Tier 1 confirmation from an FSAR — flagged in §12**]. Search-surfaced descriptions of welded canister systems describe "an inner steel canister ... surrounded by 3 feet or more of steel and concrete" [F, Tier 1/3 — NRC public meeting material].
- Vacuum drying acceptance criterion: pressure ≤ 4.0E-04 MPa (3 torr), held/stabilised for 30 minutes [F, Tier 2].
- Canisters generally: diameter 0.5–2.5 m, most commonly 1.5–2 m; length 3–5 m depending on fuel [F, Tier 2].

**European/Japanese thick-wall architecture (GNS CASTOR, Orano TN metal casks, ENSA ENUN, ŠKODA, KORAD, Japanese metal casks):** fuel is loaded into a monolithic, thick-walled cask body — ductile cast iron (CASTOR) or forged carbon/low-alloy steel (TN-32/68, KN-18) — that is *itself* the containment, the gamma shield and the structural package. Closure is by **bolted lids with metallic seals**, not welds. There is no separate canister and no separate storage overpack.

- CASTOR V/19: "monolithic body made of ductile cast iron, and the double-lid system made of stainless steel is tightly bolted to the cask body guaranteeing a safe long-term containment" [F, Tier 2 — GNS].
- CASTOR V series: "The lid system consists of two independent lids to realize the double barrier system **which is required to fulfill the German long-term storage criteria**. The primary lid and the secondary lid are made of stainless steel and sealed by metal-O-rings and fastened by bolts." The inter-lid space "is filled with helium at a pressure of 6 bars. This pressure is permanently monitored during storage ... by a pressure switch which is integrated in the secondary lid" [F, Tier 2 — GNS / PATRAM 2013 paper 273].
- TN-32 (bolted, US-certified): "a basket assembly, an inner confinement vessel, a carbon steel gamma shield structure surrounding the primary confinement vessel, and neutron shielding material (jacketed) exterior to the gamma shield. The TN-32 cask lid is bolted directly to the upper ring forging" [F, Tier 1 — NRC SER, ML003696918].
- TN-68: "confinement vessel with bolted lid closure, basket for fuel assemblies, gamma shield, trunnions, neutron shield, **pressure monitoring system**, and weather cover"; gamma shield is "an independent carbon steel shell welded to a bottom shielding plate and to the closure flange"; neutron shield is "a resin compound cast into long slender aluminum containers placed around the cask shell and enclosed within a smooth outer shell" [F, Tier 1 — NRC, ML063340724].
- KN-18 (Korean, bare-fuel transport): "thick forged carbon steel inner shell, a neutron shielding layer and a stainless steel outer shell closed by two stainless steel lids ... longitudinal aluminum heat transfer fins ... Handling weight loaded with fuel is 104 tons and total transportation weight including impact limiters is 126 tons" [F, Tier 2 — PATRAM 2016, F1004].

### 2.2 The German regulatory driver — this is the decisive non-tariff barrier in Europe

German long-term interim storage licensing requires a **double-barrier, continuously pressure-monitored lid system**. GNS states the two-lid design exists specifically because it "is required to fulfill the German long-term storage criteria," with the 6 bar helium inter-lid volume "permanently monitored" [F, Tier 2 — GNS/PATRAM]. The German regulator's stated ageing-management focus is "tightness of double-lid system and durability of metal seals" [F, Tier 2].

**Commercial consequence:** a welded thin-wall canister *cannot* satisfy this requirement — there is no second, independently verifiable, continuously monitorable barrier and no seal to maintain. **The US canister architecture is therefore structurally excluded from the German market and from markets that have adopted German-style licensing logic.** This is not a preference or a habit; it is a design-basis requirement that no amount of commercial effort overcomes without a redesign. It is the clearest example in this industry of regulation acting as a hard market partition.

Conversely, GNS has now attacked the US market from the opposite direction: **the CASTOR geo69 (69 BWR assemblies, ductile cast iron, dual-purpose) has been submitted to the NRC under 10 CFR 72 Subpart L** [F, Tier 1 — NRC ADAMS ML22046A028, non-proprietary 10 CFR 72 application, 2022; first CASTOR geo loaded 2024 per GNS Tier 2]. If certified, this is the first serious thick-wall challenge to the US canister duopoly-plus-one and should be tracked as a live competitive event.

### 2.3 Architecture comparison table — engineering, regulatory and COMMERCIAL consequences

| Dimension | **Thin-wall welded canister + separate overpacks (US)** | **Thick-wall bolted reusable metal cask (DE/JP/ES/CZ/KR)** | Commercial read |
|---|---|---|---|
| Containment boundary | ~12.7 mm [F,T4 — verify] welded austenitic stainless shell; closure welds are the boundary | 200–450 mm [E] monolithic DCI or forged steel body; bolted double lid with metallic O-rings | Canister is cheap to make, expensive to live with |
| Closure | Permanent field weld, multi-pass, remote | Bolted, torqued, gasketed, **reopenable** | Weld = irreversibility = the whole economic argument |
| Leak-tightness verification over life | One-time acceptance test; no continuous monitoring | **Continuous inter-lid pressure monitoring** (pressure switch in secondary lid, 6 bar He) [F,T2] | Monitored barrier is a licensing asset in EU, a cost in US |
| Retrievability / repackaging | **Requires cutting the closure weld. Not practicable outside a hot cell / purpose-built facility.** DOE built exactly such a facility (with hot cell) for RBMK fuel at Chernobyl ISF-2 [F,T2/3] | Unbolt lid, reload. Routine operation | **This is the crux.** See §7.4 |
| Shielding architecture | Shielding lives in the *overpack*, not the sealed article | Shielding is integral to the containment body | Canister system splits cost between consumable and reusable |
| Unit hardware cost | Lower per unit of fuel [E] — thin stainless is cheap, concrete is cheap | Higher per unit of fuel [E] — heavy forging/casting, machining, seals | Canister wins on day-one capex |
| Lifecycle / end-state cost | **Poor.** Repackaging the US DPC fleet for disposal estimated at "on the order of $20 billion" [F, Tier 1 — DOE/Sandia via NWTRB]; DPC *direct* disposal would cost "tens of billions of dollars less" than repackaging routes [F, Tier 1] | Better — cask is reopenable, contents transferable, body reusable | Canister architecture externalised its end-state cost onto the taxpayer/DOE |
| Corrosion exposure | Sealed boundary is **directly exposed to ambient air** inside a ventilated overpack → CISCC risk (§7) | Sealed boundary is a 200 mm+ ferritic/DCI body; seals are inside a lid recess, monitored | CISCC is an architecture-specific liability, not an industry-wide one |
| Transport | Canister lifted into a reusable transport overpack — fleet asset, few needed | The storage object *is* the transport package — no transfer step, no second licence | Canister route needs a transport-overpack fleet that largely does not exist yet |
| Number of licensing actions per fuel type | Two (Part 72 system + Part 71 transport overpack) | Two, but on one object | Similar |
| Fit to VVER/RBMK/CANDU | Poor without a bespoke canister (square basket) | Native — hex baskets are routine for GNS/ŠKODA | See WS4, §9 |
| Who wins | Utilities minimising *near-term* dry-storage capex per assembly | Regulators/utilities optimising *lifecycle* control, monitorability and optionality | Two genuinely different value propositions, not one better product |

### 2.4 Why the architectures diverged (and why that matters for forecasting)
The US split is a direct consequence of the 1982 Nuclear Waste Policy Act promise that DOE would take title to the fuel. Utilities optimised for lowest cost of a *temporary* solution and pushed the end-state cost to the federal government. Germany, with no early repository and an explicit multi-decade interim-storage licensing regime, optimised for a *monitorable, reversible* solution. **Forecast implication:** if the US ever funds consolidated interim storage or a repository, the architecture choice reopens — and the current canister installed base becomes a liability (repackaging) rather than an asset. If it does not, the canister architecture keeps compounding.

---

## 3. VERTICAL vs HORIZONTAL; BARE-FUEL vs CANISTER TRANSPORT

### 3.1 Vertical (HI-STORM, MAGNASTOR concrete cask, HI-STORM UMAX) vs horizontal (NUHOMS HSM)

| Attribute | Vertical ventilated cask (Holtec HI-STORM FW / UMAX; NAC MAGNASTOR) | Horizontal storage module (Orano TN NUHOMS HSM / EOS-HSM / HSM-MX) |
|---|---|---|
| Canister orientation | Vertical, chimney-effect natural convection | Horizontal, cross-flow convection in a concrete module |
| Tip-over | A credible design-basis event; must be analysed | "Horizontal systems cannot tip over" [F, Tier 2 — Orano, vendor claim] |
| Seismic | Free-standing cask on a pad; overturning governs | Low-profile array; Orano claims NUHOMS "engineered for 1.0g horizontal and 1.0g vertical acceleration" and "the highest seismically qualified dry fuel storage system in the world" [M, Tier 2 — vendor claim, not independently verified] |
| Thermal | Vertical creates a significant top-to-bottom temperature difference | Horizontal "avoids the significant temperature difference between the two canister ends of a vertical system, reducing the possibility of thermally induced stresses" [F, Tier 2 — Orano] |
| Heavy lifts | Requires vertical lift of loaded transfer cask; **crane capacity is the binding site constraint** | "No heavy lifts of the waste package occur outside the reactor building because all transfer, module loading and transport operations are performed with the canister in the horizontal position" [F, Tier 2 — Orano] |
| Site footprint / dose | Free-standing casks with gaps | Modules "arranged gap-free, side-by-side, which all but eliminates radiation emissions" [M, Tier 2 — vendor] |
| Underground variant | HI-STORM UMAX / 100U — canister entirely below grade; "essentially inaccessible to threats and hazards of any kind" [M, Tier 2]; heat rejection 34 kW uniform, up to 36.8 kW with hot fuel preferentially loaded in peripheral cells [F, Tier 2 — Holtec] | HSM-MX stacks modules in two compartments (see thermal derate below) |
| Commercial effect | Simple pad, but drives crane/transporter requirements | Module is a civil work — more site-specific engineering, more local content, stickier |

**A quantified example of the horizontal architecture's real constraint:** in the NUHOMS EOS-HSM-MX (stacked/matrix module), the EOS-89BTH is limited to **48.2 kW in the lower compartment but only 41.8 kW in the upper compartment** [F, Tier 1 — CoC 1042 technical specifications, NRC ADAMS]. That 13% derate for the upper tier is the thermal price of the density gain. This is exactly the kind of detail that decides bids.

### 3.2 Bare-fuel vs canister-based transport
- **Canister-based transport:** the sealed canister is moved into a reusable transport overpack. Holtec's HI-STAR 190 (CoC 9373 Rev. 2, Docket 71-9373, issued August 2022) consists of "the overpack, the multipurpose canister (MPC), the MPC spacer, the impact limiters, and the personnel barrier" and "features a larger inside diameter (ID) than all other certified HI-STAR models ... designed for retrieval of large-diameter canisters from nuclear power plants in the United States with onsite storage facilities" [F, Tier 1 — NRC CoC 9373.R2, ML22215A142]. **Read this carefully: Holtec designed a transport overpack specifically to be able to pick up the large canisters it has already sold.** That is a deliberate installed-base monetisation move.
- **Bare-fuel transport:** fuel goes directly into the cask cavity (KN-18: 18 PWR assemblies, Type B(U)F, loadable "under both dry and wet conditions" [F, Tier 2]). Standard on reprocessing routes (France, UK, Japan) and where the receiving facility can unload. Dead in the US at-reactor market because the receiving facility does not exist.
- **A DOE reference transport cask design** used a cavity of **70 in diameter × 182 in long**, accepting **32 PWR or 68 BWR intact assemblies, or 28 PWR / 61 BWR damaged assemblies in damaged fuel cans (DFCs)** [F, Tier 1 — DOE, "Spent Nuclear Fuel Transportation Cask Design Study," ES_TO17]. The ~11% (PWR) / ~10% (BWR) capacity penalty for damaged fuel is a useful planning number.

---

## 4. SAFETY FUNCTION → ENGINEERING SOLUTION MATRIX

A cask must deliver five safety functions simultaneously, under normal, off-normal and accident conditions, for 40–100 years. Every one of them trades against the others (more shielding = more weight = worse handling; more absorber = less heat path; more fuel = more heat and more reactivity). **The design skill is the trade, not any single function.**

| Safety function | Regulatory hook | Canister architecture solution | Thick-wall metal cask solution | Failure mode / live issue | IP density |
|---|---|---|---|---|---|
| **Confinement / containment** | 10 CFR 72.236, 10 CFR 71.51; ASME III **Div. 3** (Subsection **WB** Class TC transport containments, **WC** Class SC storage containments; **WA** general) [F, Tier 1/2 — ASME BPVC.III.3] | Welded austenitic stainless shell + welded lid; one-time helium leak test; **no in-service monitoring** | Bolted double lid, **metallic O-rings** (not elastomer for the safety boundary), inter-lid He at 6 bar with permanent pressure-switch monitoring [F, Tier 2] | Canister: CISCC of welds (§7). Metal cask: **metal seal ageing** — the German regulator's named concern [F, Tier 2] | Medium |
| **Gamma shielding** | 10 CFR 72.104/106 dose limits at the controlled-area boundary | Carbon steel liner + **reinforced/heavy concrete** overpack ("3 feet or more of steel and concrete" [F, Tier 1/3]) | Integral: thick **ductile cast iron** body, or forged carbon steel gamma-shield shell "welded to a bottom shielding plate and to the closure flange" (TN-68) [F, Tier 1]; lead used in some designs | Concrete degradation, cracking, aggregate/rebar ageing over 60–100 yr | Low |
| **Neutron shielding** | Same | Concrete (hydrogen content) does double duty | **Borated polymer/epoxy resin** cast into aluminium containers around the shell (TN-68) [F, Tier 1]; polyethylene rods; water-extended polyester; boronated concrete (CONSTOR steel-concrete-steel sandwich [F, Tier 2]) | **Thermal degradation is real and documented**: Holtite-A ≡ Bisco NS-4-FR epoxy resin, "limited thermal resistance at temperatures above 325°F, with the rate of material loss increasing geometrically with rising temperatures" [F, Tier 1 — NRC ML003743072]. A 1998 **10 CFR 21 notification** records NS-4-FR poured with internal voids from a "lack of specific installation procedure"; samples "failed and together with the voids were considered unsuitable for use" [F, Tier 1 — NRC ML003719586] | **High** (formulation + pour process is proprietary and has bitten before) |
| **Criticality control** | 10 CFR 72.124, 10 CFR 71.55; **NRC ISG-8** | Fixed neutron absorber in the basket: **BORAL**, **Metamic / Metamic-HT**, borated aluminium MMCs, borated stainless. Geometry control via basket cell pitch. **Flux traps** (a water slot with boron absorbers both sides — fast neutrons thermalised in the water then absorbed) where burnup credit is not taken [F, Tier 2 — LLNL NCSP module] | Same absorber families; CASTOR 440/84 uses "84 hexagonal tubes made of **borated steel** with aluminium heat-conducting sheets between them" [F, Tier 2 — GNS] | Absorber areal-density verification, blister/swelling (Boral), Boraflex degradation (pools, not casks) | **Highest** |
| **Decay heat removal** | 10 CFR 72.128; **ISG-11 Rev. 3** cladding limit | Passive: chimney-effect natural convection through the overpack annulus (vertical) or cross-flow (horizontal); helium backfill conducts across the basket; aluminium heat-conduction elements | Conduction through the monolithic body to external fins; longitudinal aluminium heat-transfer fins (KN-18) [F, Tier 2]; aluminium sheets between basket tubes (CASTOR 440/84) [F, Tier 2] | **Peak cladding temperature ≤ 400°C** for normal storage and short-term loading; thermal cycling <10 cycles with ΔT <65°C each [F, Tier 1 — NRC ISG-11 Rev. 3] | High |
| **Structural / drop / puncture / fire** | **10 CFR 71.73 hypothetical accident conditions**: 9 m free drop onto an essentially rigid target; 1 m drop onto a 15 cm diameter puncture probe; fully engulfing hydrocarbon fire, average flame temperature ≥ 800°C for 30 minutes, fire extending 1–3 m beyond the package edge — "essentially the same tests specified in ... IAEA ... (now SSR-6)" [F, Tier 1 — NRC/10 CFR 71.73] | Transport overpack + **impact limiters** absorb the drop; canister itself is not the impact structure | Body + impact limiters; DCI fracture toughness at low temperature is the governing property (§5.3) | Brittle fracture of DCI at low temperature; weld failure; seal unseating under impact | High |
| **Seismic / tip-over** | 10 CFR 72.102 | Free-standing vertical cask overturning analysis; UMAX below grade removes it | Horizontal HSM array claimed non-tip-over and 1.0g/1.0g qualified [M, Tier 2 — vendor] | Sliding/rocking on the pad, pad-cask interaction | Medium |
| **Ageing management over the licence term** | **NUREG-1927** (renewal SRP), **NUREG-2214** MAPS report; CoC renewable "for a term not to exceed 40 years" [F, Tier 1] | Time-limited ageing analyses (TLAAs) + aging management programmes (AMPs). CISCC is the dominant AMP driver | AMP focus is seal/bolt/monitoring integrity | Canister AMPs are harder because the boundary is inaccessible and uninspectable in situ | Medium |

**Decay-heat capability is now a primary competitive axis — and the numbers have moved well above the "30–45 kW" rule of thumb.** Verified per-canister design-basis heat loads:

| System | Canister | Design-basis heat load | Source |
|---|---|---|---|
| Orano TN NUHOMS **EOS-37PTH** | 37 PWR | **54 kW** per DSC (new HLZC 14, in EOS-HSM and EOS-TC125/135, Amendment No. 5) | [F, Tier 1 — CoC 1042 Amd. 5, NRC ADAMS] |
| Orano TN NUHOMS **EOS-89BTH** | 89 BWR | **48.2 kW** in EOS-HSM and in the EOS-HSM-MX *lower* compartment; **41.8 kW** in the *upper* compartment | [F, Tier 1 — CoC 1042] |
| Holtec **MPC-89** (HI-STORM FW) | 89 BWR | 37.1 kW at 80% of loading pattern; later **46.36 kW** max design basis | [F, Tier 1 — Holtec FSAR HI-2114830, NRC ML21155A029] |
| Holtec **MPC-37 / MPC-37P** (HI-STORM FW) | 37 PWR | 35.27 kW (80% Pattern A) / 39.68 kW (90% Pattern A); later **44.09 kW (Pattern A) – 45.0 kW (Pattern B)** | [F, Tier 1 — Holtec FSAR HI-2114830] |
| Holtec **HI-STORM UMAX** (underground) | MPC-37 | **34 kW** uniform; **36.8 kW** with hot fuel preferentially in peripheral cells | [F, Tier 2 — Holtec] |
| NAC **MAGNASTOR** | 37 PWR / 87 BWR | **35.5 kW** (PWR design basis) | [F, Tier 1 — NRC SER / CoC 1031] |

**Commercial read [I]:** on a like-for-like 37-PWR canister, Orano's EOS-37PTH (54 kW) has ~20% more thermal headroom than Holtec's MPC-37 (45.0 kW) and ~52% more than NAC's MAGNASTOR (35.5 kW). Thermal headroom converts directly into (a) shorter minimum pool cooling time before a canister can be loaded, and (b) the ability to take high-burnup fuel. For a utility running a pool-offload campaign against a hard pool-capacity date, this is often the deciding technical criterion, ahead of price. **Note the loading-pattern mechanism:** heat load limits are quoted against *heat load zoning configurations* (HLZCs) — the vendor buys thermal capacity by putting hot assemblies in peripheral cells. This is analysis IP, not hardware IP, and it is how vendors uprate a certified system without changing steel.

---

## 5. MATERIALS ANALYSIS AND SUPPLY-CHAIN CONCENTRATION

### 5.1 Materials table

| Material | Typical spec | Function | Where used | Supply-chain concentration | Substitutability |
|---|---|---|---|---|---|
| **Austenitic stainless plate/forgings** — 304/304L/316/316L | SA-240 (plate), SA-182 (forgings), SA-336 | Canister shell, lids, baskets, DSC | All US canisters; CASTOR primary/secondary lids [F, Tier 2] | **Low concentration.** Global commodity mills. The scarce input is *nuclear-QA-qualified* material with full traceability under 10 CFR 50 App. B / NQA-1, not the alloy | High (alloy), Medium (qualified supply) |
| **Duplex stainless** — 2205 (S32205), 2304, 2507, S32101 | — | Proposed CISCC-resistant canister alternative | R&D only; not in a certified US canister CoC as far as verified | n/a | Research-stage: duplex grades "were resistant to SCC but corroded selectively with the maximum depth of 200 µm" [F, Tier 2] |
| **Carbon / low-alloy forged steel** | SA-350, SA-508, SA-533 (grades not individually verified this session — [I]) | Gamma shield shells, closure flanges, ring forgings, transport overpack bodies | TN-32 "upper ring forging" [F, Tier 1]; KN-18 "thick forged carbon steel inner shell" [F, Tier 2]; HI-STAR overpacks | **Medium-high.** Large-diameter heavy forgings are a genuine bottleneck; the heavy-forging base is the same one that serves reactor pressure vessels | Low in the short run |
| **Ductile (nodular) cast iron** — GGG40 / EN-GJS-400-15(U) | DIN 1693 / EN 1563 grade family [I — the *cask-specific* grade and its qualified low-temperature toughness requirement were not verified this session; flagged §12] | Monolithic cask body = containment + gamma shield + structure, in one casting | CASTOR family; CASTOR geo69 "made of robust Ductile Cast iron (DCI)" [F, Tier 1 — NRC ML22046A028] | **VERY HIGH — this is the single most concentrated input in the industry.** GNS claims "over 50 years of experience in utilizing DCI for nuclear casks" [M, Tier 2 — vendor] | **Very low.** See §5.3 |
| **Heavy / reinforced concrete** | — | Gamma + neutron shield, structural overpack/module | HI-STORM overpack, NUHOMS HSM, MAGNASTOR concrete cask, MACSTOR monolith, CONSTOR sandwich | **None.** Locally batched | Total. This is why the overpack is the commodity end |
| **Lead** | — | Gamma shield in space-constrained transport casks | Various transport overpacks | Low, but ES&H/handling burden | Medium |
| **BORAL** (Al-clad B4C core) | ASTM C1671 qualification/acceptance practice for boron-based NAMs [F, Tier 2] | Fixed neutron absorber, non-structural | Legacy baskets; "BORAL, alone, is used in about 60 percent of SFPs" [F, Tier 1 — NRC ML19353A030] | Medium | Medium |
| **Metamic / Metamic-HT** (Al–B4C MMC, powder metallurgy) | "nuclear grade boron carbide (ASTM C750 Type 1) and high-purity aluminum powder" [F, Tier 2 — Holtec] | **Dual function: neutron absorber AND the structural basket material** | Holtec MPC baskets; first approved as sole basket structural+absorber material in HI-STAR 180 (~2008) [F, Tier 2] | **HIGH — captive.** "Fabricated by Holtec affiliate, **Orrvilon**, located in Orrville, Ohio" [F, Tier 2] | Low for Holtec's own design; competitors have sought NRC approval to use Metamic in their baskets [F, Tier 1/2], i.e. **Holtec supplies its competitors' criticality-safety material** |
| **Borated stainless steel** (SA-887 family) | [I — the SA-887 spec tie was not verified this session] | Absorber + structure, hex tubes | CASTOR 440/84 basket: "84 hexagonal tubes made of borated steel" [F, Tier 2] | Medium | Medium |
| **Borated aluminium / Al-B4C, Boral alternatives** | Studied in VVER-1000 DPC basket work: "borated stainless steel with 0.5 to 2.5 wt% boron and Boral (Al-B4C) with 1.5 to 40 wt% boron carbide were investigated" [F, Tier 2] | Absorber | Non-US designs | Medium | Medium |
| **Neutron-shield resins** — Holtite-A, NS-4-FR, borated polymer/epoxy, polyethylene | Holtite-A ≡ NS-4-FR [F, Tier 1] | Neutron shielding in metal casks | TN-68 resin in aluminium containers [F, Tier 1]; Holtec Holtite | **High — formulation + pour process proprietary**, and historically defect-prone (§4) | Low |
| **Metallic O-ring seals** (typically Ni-alloy/silver- or aluminium-jacketed helicoflex-type) | [I — supplier not verified this session] | The reopenable containment seal | Every bolted metal cask | **HIGH — a very small number of qualified metal-seal suppliers globally** [E]. German regulator names "durability of metal seals" as a key ageing concern [F, Tier 2] | Low |
| **B4C powder, nuclear grade** | ASTM C750 Type 1 [F, Tier 2] | Feedstock for all Al-B4C absorbers | Universal | **HIGH** — nuclear-grade boron carbide with certified B-10 content is a specialty feedstock [E] | Low |

### 5.2 The three genuinely concentrated inputs
[E] Ranked by how hard they would be to replace inside 24 months:
1. **Large ductile-cast-iron cask bodies** — see §5.3. Effectively single-continent, arguably single-group capability.
2. **Nuclear-grade B4C and the qualified Al-B4C/MMC absorber supply** — with the added structural wrinkle that Holtec's Orrvilon supplies Metamic to the wider market [F, Tier 1/2], creating a competitor-as-supplier dependency.
3. **Qualified metallic seals** for bolted-lid casks [E, unverified].
Everything else — stainless plate, concrete, carbon steel, lead — is a commodity plus a QA programme.

### 5.3 Why large ductile cast iron cask bodies are genuinely hard (the CASTOR moat)
This is the most under-appreciated technical barrier in the sector and deserves to be stated precisely.

A CASTOR-class body is a **single monolithic casting** that must simultaneously be: (a) very large (multi-metre, tens of tonnes), (b) thick-sectioned but with sections thin enough that solidification does not wreck nodularity, (c) **guaranteed** to a minimum fracture toughness **at low temperature** (the 9 m drop under 10 CFR 71.73 / SSR-6 must be shown to be survivable at the regulatory cold temperature), and (d) uniform in graphite nodule count and matrix across the whole wall, verified non-destructively.

The published metallurgical literature confirms the hard part: research shows "the difficulties in determining the fracture toughness of nodular cast iron because of the large influence of **specimen thickness** on toughness" [F, Tier 2]. Toughness in thick sections is not the toughness you measure in a test bar. The regulatory route is fracture-mechanics-based: "applicability of fracture mechanics to DCI casks is demonstrated by the results of fracture tests of **reduced scale model casks**" [F, Tier 2]. That means the qualification evidence base itself — scale-model fracture tests, decades of foundry process data, nodularity statistics — is an accumulated, non-purchasable asset.

**[E] Assessment:** an entrant could buy a foundry. It could not buy fifty years of qualified thick-section DCI process data, the fracture-mechanics licensing precedent, or the regulator's familiarity with it. Time to replicate: **10–15 years [E]**, and only with an existing heavy foundry base. This is a materially higher barrier than fabricating a stainless canister, which a competent pressure-vessel shop with an ASME N-stamp and NQA-1 can do in **2–3 years [E]**.

**The asymmetry is the whole story:** the US canister architecture is *easy to manufacture and hard to live with*; the European thick-wall architecture is *hard to manufacture and easy to live with*. Barriers to entry sit in completely different places in the two systems — manufacturing/metallurgy in Europe, analysis/licensing/installed-base in the US.

---

## 6. COMPONENT RANKING — ENGINEERING, IP, MANUFACTURING, REGULATORY, VALUE-ADD

Scores 1–5 (5 = highest). **The % of cost column is [E] — author's estimate, not sourced — and is given as a range for a delivered canister-based storage system (one loaded canister + one storage overpack), then separately for a thick-wall metal cask.** These estimates should be replaced with vendor cost build-ups in a management session; they are directionally reliable but not audit-grade.

### 6.1 Canister-based system (US architecture)

| Rank | Component | (a) Eng. complexity | (b) IP content | (c) Mfg complexity | (d) Reg. complexity | (e) **% of system cost [E]** | Why |
|---|---|---|---|---|---|---|---|
| 1 | **Fuel basket + fixed neutron absorber** | 5 | **5** | 4 | **5** | **25–35%** | Criticality safety lives here. Absorber areal density, cell pitch, flux traps vs burnup credit, and (for Metamic-HT) dual structural/absorber qualification. Every gram of fuel capacity is won or lost in this component. Longest NRC review chapter |
| 2 | **Canister shell + closure weldment** | 4 | 3 | **5** | 4 | **15–22%** | ASME III Div. 3 Subsection WC pressure boundary; full-penetration remote field closure weld; helium leak-tightness; weld residual stress is *also* the CISCC initiator (§7). Hardest thing to actually build correctly |
| 3 | **Thermal design / heat-load zoning analysis (HLZC)** | 5 | **5** | 1 | **5** | 3–6% (pure engineering) | Not a part — an *analysis product*. It is how 35 kW becomes 45 kW or 54 kW on the same steel. Very high margin, very high IP |
| 4 | **Storage overpack (concrete + steel liner) or HSM** | 3 | 2 | 2 | 3 | **22–32%** | Heavy, bulky, commodity-adjacent. Local content candidate. Where a low-cost entrant would attack first |
| 5 | **Transfer cask (HI-TRAC / EOS-TC)** | 4 | 3 | 4 | 4 | 5–10% (amortised over many loads) | Reusable; drives site crane requirement (§11.3) |
| 6 | **Ancillaries: vacuum drying, welding, He backfill, lift/handling rigs** | 3 | 3 | 2 | 3 | 6–12% | Sold as a system + services. Sticky, because plant procedures are written to them |
| 7 | **Licensing/QA/engineering overhead amortisation** | — | — | — | 5 | 8–15% | See §11.2 |

### 6.2 Thick-wall bolted metal cask

| Rank | Component | (a) Eng. | (b) IP | (c) Mfg | (d) Reg. | (e) **% of cask cost [E]** | Why |
|---|---|---|---|---|---|---|---|
| 1 | **Monolithic DCI casting / forged body + machining** | 4 | 4 | **5** | 4 | **35–45%** | §5.3. The dominant cost and the dominant barrier |
| 2 | **Basket + neutron absorber (hex or square)** | 5 | **5** | 4 | **5** | **18–28%** | Same as above |
| 3 | **Double-lid system, metallic seals, bolts, monitoring** | 4 | 4 | 4 | **5** | 8–13% | The German licensing differentiator; small mass, high criticality |
| 4 | **Neutron shielding (resin/poly/moderator rods) + jackets** | 3 | 4 | 3 | 3 | 6–11% | Proprietary formulation and pour process; documented defect history [F, Tier 1] |
| 5 | **Trunnions, fins, surface treatment, final machining** | 3 | 2 | 4 | 2 | 9–15% | Precision machining of a very heavy part |
| 6 | **Impact limiters (for the transport licence)** | 4 | 3 | 3 | 4 | 5–9% | Governs the 9 m drop performance |

### 6.3 The two-sentence version for the IC
**Highest IP and highest regulatory content: the fuel basket, the neutron absorber, and the criticality/thermal analysis package.** **Highest manufacturing difficulty: the containment weldment (canister route) or the monolithic DCI casting (metal-cask route).** The concrete overpack, which is a large share of tonnage and a meaningful share of cost, is the least defensible part of the product and the natural entry point for a low-cost competitor.

---

## 7. CHLORIDE-INDUCED STRESS CORROSION CRACKING (CISCC) — THE LIVE COMMERCIAL ISSUE

### 7.1 The mechanism, stated precisely
CISCC requires three coincident conditions: **concentrated chlorides, temperature and relative humidity in the right window, and sufficient weld residual stress** [F, Tier 1/2 — NRC/EPRI]. The pathway is deliquescence: sea-salt aerosol deposits on the canister surface, and above roughly **20–30% relative humidity** the deposit takes up water and forms a concentrated brine film [F, Tier 1/2]. Austenitic stainless steel (304/304L/316/316L) under residual tensile stress in that brine cracks. **The heat-affected zones of the canister closure and longitudinal/circumferential welds are simultaneously the highest-residual-stress locations and the containment boundary.**

### 7.2 Why it is an architecture-specific problem
- The canister is a **~12.7 mm** [F, Tier 4 — needs verification] boundary sitting in a **ventilated** overpack that deliberately draws ambient air — including marine air — across it. There is no coating, no cathodic protection, and no second barrier.
- The bolted metal cask boundary is a 200 mm+ ferritic DCI or forged steel body; the seal faces are recessed, dry, helium-blanketed and continuously pressure-monitored.
- **Therefore CISCC is a US/canister-architecture liability, not an industry-wide one.** Any diligence that treats "canister corrosion" as a sector risk is mis-scoping it; it is a risk concentrated in the US installed base and in coastal sites specifically.

### 7.3 State of the mitigation/repair toolkit (as of this research)
| Approach | Status | Source |
|---|---|---|
| Susceptibility screening of ISFSIs | EPRI has published assessment criteria to rank individual ISFSIs by relative CISCC susceptibility | [F, Tier 2 — EPRI 3002005371] |
| Consequence analysis of a through-wall crack | EPRI investigating consequences of a through-wall CISCC crack to inform aging management actions | [F, Tier 2 — EPRI] |
| Robotic in-overpack inspection | DOE and EPRI developing remote robotic inspection systems for loaded canisters | [F, Tier 1 — Sandia/PNNL] |
| **Cold spray repair/mitigation** | Under active development. "The stress reduction arising from cold spray could be as effective as common peening methods"; "technical basis for cold spray application within the overpack using **remote robotic equipment** is established"; in-situ stainless cold spray demonstrated with an **EPRI–Robotic Technologies of Tennessee robotic crawler** | [F, Tier 1 — PNNL-30484 / Sandia] |
| Peening | Established stress-mitigation technique referenced as the benchmark | [F, Tier 1] |
| Duplex stainless as a future canister material | Duplex S32101/2304/2205/2507 "resistant to SCC but corroded selectively with the maximum depth of 200 µm" | [F, Tier 2] |
| Aging management programmes | Mandated route under NUREG-1927/NUREG-2214 for CoC and ISFSI licence renewal | [F, Tier 1] |

### 7.4 The commercial consequence — and it is very large
**A welded canister cannot be reopened outside a purpose-built facility.** The search-surfaced literature is blunt: "lids on thin-wall canisters are welded, so contents (fuel assemblies, fuel baskets) are not inspectable, retrievable or maintainable," and welded closures "require time-consuming and cumbersome cutting processes to sever a welded joint between the lid and shell" [F, Tier 3/1 — NRC public meeting material and US patent filings]. Where a welded-canister fuel *has* had to be reopened and repackaged at scale — Chernobyl ISF-2 — the solution was to build **"the world's largest fuel dismemberment facility including a hot cell"** [F, Tier 2/3 — Holtec/WNN]. That is the honest benchmark for what "repackaging" costs: a nuclear facility, not a tool.

The macro number is the one to carry into the IC: **DOE/Sandia work reports that repackaging the US spent fuel currently in dual-purpose canisters into disposal canisters would cost "on the order of $20 billion," including disposal-canister procurement, repackaging operations, and disposal of the DPC shells and baskets as low-level waste; DPC *direct* disposal "would cost tens of billions of dollars less"** than repackaging routes [F, Tier 1 — DOE/Sandia via NWTRB, March 2022].

**Reading for investors:** the US canister fleet is a ~$20bn contingent liability sitting between the utilities, DOE and (potentially) the cask vendors. Three commercial scenarios follow, and a cask business is exposed differently in each:
- **(A) DPC direct disposal succeeds** — canister vendors are vindicated; the installed base is an asset; no repackaging market.
- **(B) Repackaging is required** — a very large new market opens for hot-cell/repackaging services and for *disposal* canisters, but the incumbents' legacy product is retrospectively revealed as a cost-shifting exercise; reputational and possibly legal exposure.
- **(C) Status quo persists indefinitely** — continued at-reactor storage, growing AMP/inspection/mitigation service revenue (robotic inspection, cold spray), and rising political salience of CISCC.
Scenario (C) is the base case [E]. Scenario (B) is the tail that a cask investor is implicitly short.

---

## 8. HIGH-BURNUP FUEL AND CLADDING — THE CONSTRAINT THAT CAPS CAPACITY

- **High burnup fuel (HBU) is defined as >45 GWd/MTU** [F, Tier 1 — NRC].
- **Peak cladding temperature must not exceed 400°C** for normal storage and short-term loading operations (drying, backfilling, transfer), for all burnups; thermal cycling limited to <10 cycles with ΔT <65°C each [F, Tier 1 — NRC ISG-11 Rev. 3].
- The mechanism of concern is **hydride reorientation**: radial hydrides embrittle Zircaloy. "High-burnup fuel rods typically have more precipitated hydrides because of their higher oxidation, making them at a higher risk." Critically, **"research results obtained since ISG-11, Revision 3, have shown that hydride reorientation can still occur below the generic 400°C peak cladding temperature limit"** [F, Tier 1 — NRC/PNNL]. The technical basis for the limit is therefore not fully settled, which is a live regulatory risk to thermal uprates.
- Vacuum drying is implicated: PNNL/DOE work on "The Effect of Vacuum Drying on Hydride Reorientation" [F, Tier 1] indicates the *loading process*, not just storage, drives the damage.

### 8.1 The storage/transport licensing divergence — a genuine structural gap
> "While dry storage licenses have kept pace with reactor discharge burnups, **transportation licenses have not**—and are considered on a case by case basis." NRC "is currently reevaluating the technical basis for the transportation of spent fuel including assemblies with average assembly burnups exceeding 45 GWd/MTU, and until further guidance is developed, the transportation of high burnup commercial spent fuel will be handled on a case-by-case basis." The limitation arises from "the paucity of mechanical property data available for spent fuel irradiated above 45 GWd/MTU" for hypothetical accident condition analysis. [F, Tier 1/2 — NRC / NUREG-2224 / EPRI-PATRAM]

And the operational bite: **"Fuel with burnup higher than the NRC certificate allows cannot be loaded. It must remain in pool storage until a cask approved for higher burnup becomes available."** [F, Tier 1/2]

**Commercial reading [I]:** (1) burnup envelope is a hard product specification that directly gates addressable demand — a vendor whose CoC covers higher burnup can bid on fuel a competitor literally cannot accept; (2) a very large fraction of the US canister fleet is loaded with fuel that is *stored* under a valid CoC but has **no established route to being transported**. That is a second, less-discussed contingent liability sitting alongside CISCC, and it argues that the transport-overpack business (HI-STAR 190 and equivalents) plus the HBU transport technical basis is where the next licensing battle — and next moat — will be fought.

---

# WORKSTREAM 4 — REACTOR AND FUEL COMPATIBILITY

## 9. THE COMPATIBILITY MATRIX

### 9.1 The three variables that decide whether a platform fits
Whether an existing cask platform can take a new fuel is decided by exactly three things, in this order:
1. **Cross-section geometry** — square vs hexagonal lattice, and the flat-to-flat / across-flats dimension. This decides whether the *basket* can be adapted or must be redesigned from scratch.
2. **Active length / overall length** — this decides whether the *cavity and therefore the shell/body* must change, which is the expensive case.
3. **Source term** — enrichment, burnup, cooling time, decay heat and fissile content, which decide the criticality, shielding and thermal analyses.

**Change (1) alone: expensive but bounded. Change (2): a new product. Change (3) alone: an analysis-and-amendment exercise.** This hierarchy is the single most useful framework in WS4.

### 9.2 Reactor-to-cask compatibility matrix

| Reactor / fuel type | Geometry | Fits standard Western square-basket MPC? | Certified/deployed systems (verified) | Notes and evidence |
|---|---|---|---|---|
| **PWR — Westinghouse 14x14 / 15x15 / 17x17; CE 16x16; B&W 15x15** | Square, ~8 in across, ~160 in long, ~1,500 lb for 17x17 [F, Tier 3 — needs Tier 1] | **Yes — this is the design point** | Holtec MPC-24/32/37; NUHOMS 24P/24PTH/32PT/32PTH1/37PTH, EOS-37PTH; NAC MAGNASTOR (37 PWR), NAC-UMS; TN-32; ENUN 32P; HI-STAR 190 | Highest standardisation in the industry. Vendors handle the sub-variants with basket cell inserts, spacers and re-analysis, not new casks. **CoC 1004 alone lists 24P, 24PHB, 24PTH, 32PT, 32PTH1, 37PTH, 52B, 61BT, 61BTH, 69BTH** — i.e. one certificate spans ten configurations [F, Tier 1 — 10 CFR 72.214] |
| **BWR — GE 7x7 through 10x10** | Square, ~139 mm [I — not verified this session], long | **Yes** | Holtec MPC-68/68F/89; NUHOMS 52B/61BT/61BTH/69BTH, EOS-89BTH; MAGNASTOR (87 BWR); TN-68; CASTOR geo69 (69 BWR) [F, Tier 1] | Channels, and channel removal, are a real operational variable. Damaged fuel requires DFCs at a ~10% capacity penalty [F, Tier 1 — DOE ES_TO17: 61 BWR damaged vs 68 intact] |
| **VVER-440 (and VVER-70)** | **Hexagonal**, 145 mm across flats (144.2 +1.5), 146.5 mm at the head; alt. cited 145 mm flat-to-flat × 167 mm across corners [F, Tier 2]; ~3.2 m [I — not verified] | **NO** | **CASTOR 440/84** (up to 84 VVER-440 or VVER-70 assemblies; basket = 84 hexagonal **borated steel** tubes with aluminium heat-conducting sheets between them, external aluminium profiles, binding bands, bottom plate) [F, Tier 2 — GNS]; **ŠKODA 440/84** (first casks delivered to Dukovany 2021, "completely developed and manufactured by ŠKODA JS") [F, Tier 2] | Long operating record — Dukovany has published operating experience with CASTOR 440/84 [F, Tier 2 — PATRAM]. **A dedicated hexagonal-basket product line exists and is supplied by GNS and ŠKODA, not by the US majors** |
| **VVER-1000 / VVER-1200** | **Hexagonal**, ~4.5 m assembly length [UNKNOWN — could not verify this session] | **NO — length is the killer, not just the lattice** | **CASTOR 1000/19** [F, Tier 2]; **ŠKODA 1000/19** (19-assembly basket; first cask to Temelín 2018, "developed and produced entirely by ŠKODA JS") [F, Tier 2]; Russian TUK-series [UNKNOWN — not researched, search budget exhausted] | Capacity collapses to **19** assemblies vs 84 for VVER-440 — a direct consequence of assembly size. Academic work on VVER-1000 DPC baskets investigated "borated stainless steel with 0.5 to 2.5 wt% boron and Boral (Al-B4C) with 1.5 to 40 wt% boron carbide" and determined "the minimum required receptacle pitch" [F, Tier 2] |
| **APR1400 / OPR1000 (Korea, CE 16x16-derived)** | Square — **geometrically compatible with Western platforms** | **Yes, geometrically** | **KN-18** transport cask: 18 PWR assemblies, Type B(U)F, "CE 16x16 fuel with maximum enrichment of 5.0 wt.%, maximum burnup of **60 GWd/MTU** and minimum cooling time of **9 years**"; loadable wet or dry; 104 t loaded handling weight, 126 t with impact limiters [F, Tier 2 — PATRAM 2016]. **KORAD** dual-purpose metal cask "designed to maintain its integrity for **50 years**" [F, Tier 2]; KORAD-21 dry cask drop analyses published [F, Tier 2] | **The important finding: Korea is building an indigenous metal-cask capability rather than buying US canisters.** Note Orano NPS's 2022 cooperation agreement with KEPCO E&C and SeAH Besteel for Korean dry storage [F, Tier 3 — Businesswire]. Korea is a *contested*, not a captured, market |
| **CANDU / PHWR** | **Short bundles (~0.5 m), completely different form factor** | **NO — different product category entirely** | **MACSTOR** concrete monolith: cylinders in rows of ten, each cylinder holding 10 baskets of 60 bundles = **12,000 bundles per module**; basket is **SS 304L, 1.06 m OD × 0.56 m high, 60 bundles** [F, Tier 2]. Also concrete silos and dry storage containers (DSCs). MACSTOR selected in **Canada, Romania, Korea and China** [F, Tier 2] | Low decay heat and low fissile content per bundle make this technically the *easiest* fuel, but it is a **separate product line with separate incumbents (AECL/Candu Energy lineage)**. A Western LWR cask vendor has essentially nothing transferable except QA and licensing capability |
| **AGR (UK)** | Stainless-steel clad (Nb-stabilised), unique geometry | **NO** | **No dry storage route deployed.** ~6,200 MgU in **wet** storage at Sellafield; reprocessing ceased 2018; strategy is wet storage until a GDF "in around 2080" [F, Tier 2] | **Key technical blocker:** "AGR fuel is stainless steel clad and as such **a new safety case will be required to ensure that fuel can be adequately and safely dried**. This is in contrast to zirconium-clad fuels, where dry storage is commonly used worldwide" [F, Tier 2]. A latent but genuinely large opportunity — gated on a drying safety case, not on cask hardware |
| **Magnox (UK)** | Magnesium alloy clad, reactive | **NO** | Pool storage "good under controlled conditions, but generally restricted to interim storage lasting only a few years" [F, Tier 2]; dry-storage contingency options studied by UK government [F, Tier 1 — DECC/BEIS "Magnox Fuel Strategy – Contingency Options," 2014] | Clad reactivity makes this a specialist problem. Small, non-recurring |
| **RBMK (Ukraine, Lithuania)** | Long, segmented; waterlogged legacy fuel | **NO — required bespoke designs and a fuel-cutting facility** | **Ukraine ISF-2 (Chernobyl, Holtec):** capacity **21,297 RBMK-1000 assemblies**, throughput **2,500 assemblies/yr**; storage based on the **NUHOMS** interim dry storage system; **double-walled canisters (DWC), 93 assemblies each**; includes "the world's largest fuel dismemberment facility including a **hot cell** for RBMK fuel, as well as the first double wall canister design and a **Forced Gas Dehydration** system to dry waterlogged RBMK fuel"; Holtec took the project over in 2011; first canister in storage 18 Nov 2020, hot testing complete 14 Dec 2020 [F, Tier 2/3]. **Lithuania Ignalina (GNS CONSTOR):** steel-concrete-steel sandwich cask; facility opened Oct 2016; **142 CONSTOR RBMK-1500/M2 casks holding 12,891 assemblies**, with ~**202** containers planned for ~18,000 assemblies, stored **50 years** [F, Tier 2/3] | Two different vendors solved the same fuel two completely different ways. **Ignalina is ~91 assemblies/cask [I: 12,891 ÷ 142].** These are project businesses — bespoke engineering, EPC risk, long timelines — not product businesses |
| **TRISO / HALEU** | Particle fuel in compacts/pebbles; enrichment up to ~19.75% | **NO** | For **fresh** fuel a route now exists: NAC's **OPTIMUS-L** received an NRC CoC as "the first high-capacity (>500 lb payload) packaging certified by the U.S. NRC for HALEU TRISO fuel transport in the United States," used to deliver fuel for Project Pele [F, Tier 2/3 — NAC/WNN/NEI]. **For irradiated TRISO in storage/transport, no certified system was identified** | **The criticality-safety problem is real and new.** At ~19.75% enrichment, burnup credit methodology (ISG-8 is explicitly *PWR spent fuel*) does not apply, absorber requirements rise sharply, and the fuel form (graphite matrix, no cladding boundary in the LWR sense) invalidates the standard confinement/source-term arguments |
| **Metallic fuel (SFR), molten salt fuel** | Sodium-bonded metallic; salt | **NO** | **UNKNOWN / none identified.** Sodium-bonded fuel additionally raises a chemical-reactivity and disposal-acceptance problem | Genuinely greenfield. New criticality, chemistry and confinement bases required |

### 9.3 How much standardisation actually exists — quantified
- **Within the Western LWR square-lattice world: very high.** One certificate (CoC 1004, NUHOMS) covers **ten** canister configurations spanning PWR and BWR [F, Tier 1]. Holtec states "All standard MPCs share identical outer diameters and heights, ensuring complete interchangeability," compatible across HI-STAR 100, HI-STORM 100 and HI-TRAC [F, Tier 2 — vendor]. The vendor's own product family is deliberately dimensionally standardised so that overpacks and transfer casks are common.
- **Across vendors: effectively zero.** A Holtec MPC does not fit an Orano HSM, and a NUHOMS DSC does not fit a HI-STORM. Canister outside diameters and lengths differ by vendor and by generation. There is **no industry-standard canister interface.** This is the mechanical basis of vendor lock-in (§11).
- **Across fuel families (LWR ↔ VVER ↔ CANDU ↔ RBMK ↔ TRISO): zero.** Each is a separate product line with, in practice, separate incumbents.

---

## 10. ADAPTATION COST AND TIME BY SCENARIO

**All cost and person-year figures in this table are [E] — author's engineering-judgement estimates, not sourced.** They are anchored on two verified data points: the NRC FY2025 full-cost professional hourly rate of **$318/hour** [F, Tier 1 — NRC FY2025 fee rule], and NRC's own statement that it "receives about eight cask applications a year and spends about 1,500 staff-hours per rule" [F, Tier 1 — note: that 1,500 hours is the *rulemaking* increment, not the technical review, so it is a floor not a total]. Timelines are calibrated on observed certificate histories, e.g. ENSA requested the ENUN 32P licence in 2012 and achieved it in September 2015 — **~3 years for a storage licence on an already-developed cask** [F, Tier 2].

| # | Scenario | What actually changes | Engineering effort [E] | Vendor cost [E] | Regulatory route | Elapsed time [E] |
|---|---|---|---|---|---|---|
| 1 | **New heat-load zoning config (HLZC) / burnup or cooling-time envelope extension on an existing certified system** | Analysis only. No hardware change | 2–6 person-years | $1.5–5m | CoC amendment, 10 CFR 72.214 direct final rule (NRC treats these as "limited and routine ... expected to be non-controversial") [F, Tier 1] | 12–24 months |
| 2 | **New basket variant for a different square-lattice LWR assembly within an existing canister shell** | Basket cell size/pitch, absorber loading, re-do criticality + thermal + shielding | 8–20 person-years | $6–20m | CoC amendment; new Chapter 6/7 criticality and thermal reviews | 18–36 months |
| 3 | **New canister size within an existing platform family (e.g. MPC-24 → MPC-37)** | New shell diameter/length, new basket, new overpack cavity, possibly new transfer cask | 25–60 person-years | $25–70m | New CoC or major amendment; may drag the transport overpack with it | 3–5 years |
| 4 | **Adapt a Western platform to VVER-440 (hexagonal, shorter)** | **Complete basket redesign** (hex tubes, borated steel, aluminium conduction sheets), new criticality basis, new thermal model. Shell may be reusable | 40–80 person-years | $40–90m | New national licence (CZ/SK/HU/FI regulator) + IAEA Type B; **no NRC pathway is relevant** | 4–6 years |
| 5 | **Adapt to VVER-1000 (hexagonal + ~4.5 m long)** | **New product.** Cavity length drives a new body/shell, new handling, new transport package, new impact limiter design | 80–150 person-years | $90–200m | Full new storage + transport licence in the host country | 5–8 years |
| 6 | **Adapt to CANDU/PHWR** | Not an adaptation — a different product category (silo/module + basket) | 40–90 person-years | $40–100m | New national licence (CNSC or equivalent) | 4–7 years |
| 7 | **RBMK / damaged / waterlogged legacy fuel (ISF-2, Ignalina class)** | Bespoke canister + **fuel dismemberment hot cell + specialised drying (Forced Gas Dehydration)** [F, Tier 2] | 150–400+ person-years incl. EPC | **$300m–$1bn+ (project, not product)** | Host-state licence + IFI (EBRD) oversight | **10–20 years** — ISF-2 ran from the 1990s concept to hot testing complete in Dec 2020 [F, Tier 2/3] |
| 8 | **TRISO / HALEU irradiated fuel storage+transport system** | New criticality basis above ISG-8's PWR scope, new source term, new confinement argument, new fuel-form qualification | 60–150 person-years | $70–200m | New CoC; likely first-of-a-kind review, no precedent to lean on | 5–10 years |
| 9 | **De-novo entrant: an entirely new certified canister system, no prior CoC** | Everything, plus building an NQA-1 QA programme, an ASME III Div. 3 shop, and regulator credibility | 150–300 person-years | **$150–400m before first revenue** | New CoC under 10 CFR 72 Subpart L + a Part 71 transport CoC | **7–12 years** |

**Sanity check on the regulatory cost component [I]:** at $318/hour [F, Tier 1], NRC review fees alone for a substantial new-system application are plausibly **$3–10m [E]** on 10,000–30,000 review hours, before the applicant's own engineering. Separately, a Part 72 licensee pays an annual fee of **$326,000** for spent fuel storage/reactor decommissioning [F, Tier 1 — FY2025]. Regulatory *fees* are therefore a small fraction of the barrier; the barrier is the **elapsed time and the analysis effort**, not the invoice.

---

## 11. DO REACTOR-SPECIFIC REQUIREMENTS CREATE BARRIERS, INSTALLED-BASE ADVANTAGE, AND LOCK-IN?

**Answer: yes to all three, but the mechanism is NOT reactor specificity in the way the question implies. Within the Western LWR fleet, fuel geometry is highly standardised and is a weak barrier. The lock-in comes from three other places — canister/overpack interface proprietariness, site infrastructure, and the licensing basis — and it is very strong.** Quantification follows.

### 11.1 Barrier 1 — Fuel geometry (WEAK inside LWR, ABSOLUTE across fuel families)
- Inside the square-lattice LWR world, one certificate covers ten configurations [F, Tier 1] and vendors adapt with basket variants (Scenario 2: 18–36 months, $6–20m [E]). **Not a meaningful barrier to a credible incumbent; a real one to a startup.**
- Across fuel families it is close to absolute: a Western MPC cannot take VVER (hex), VVER-1000 (hex + length), CANDU (bundle form factor) or RBMK. Note the empirical evidence: **VVER dry storage is supplied by GNS and ŠKODA, CANDU by the MACSTOR/AECL lineage, and RBMK by bespoke Holtec and GNS projects.** The market has already partitioned by fuel family, and the partition has held for decades.
- **[E] Quantified:** cross-family entry costs $40–200m and 4–8 years (Scenarios 4–6). That is the barrier height.

### 11.2 Barrier 2 — The licensing basis and the analysis IP (STRONG)
The defensible asset is not the steel; it is the **approved safety analysis and the regulator's familiarity with it**. Evidence:
- Certificates are long-lived and cumulative: CoC 1004 renewed to **2055**, CoC 1007 to **2059**, CoC 1014 to **2060**, CoC 1015 to **2060** [F, Tier 1 — 10 CFR 72.214]. A CoC is renewable "for a term not to exceed 40 years" [F, Tier 1].
- The whole capability ladder — burnup credit under ISG-8, HLZC thermal uprating, HBU envelope extension — is *analysis* that compounds on a certified baseline. Orano's move from a lower EOS-37PTH limit to **54 kW via a new HLZC in Amendment 5** [F, Tier 1] is a pure-analysis capacity uprate on unchanged hardware. An entrant has no baseline to amend.
- **[E] Quantified:** a de-novo entrant faces $150–400m and 7–12 years to first revenue (Scenario 9). Against an incumbent that can uprate an existing certificate for $1.5–5m in 12–24 months (Scenario 1). **That is a ~50–100x cost asymmetry on incremental capability.**

### 11.3 Barrier 3 — Site infrastructure (STRONG; this is the true switching cost)
Once a utility has loaded even one canister of vendor X, the site is physically configured for vendor X:
- **Crane capacity is the binding constraint and it is documented.** The Indian Point Unit 3 crane "did not have sufficient capacity to lift casks holding 32 spent fuel assemblies" [F, Tier 2/3 — NY DPS]. Cask weights range **60 t to 300 t depending on storage plan** [F, Tier 3 — Hoist Magazine]; a loaded transport cask can be **126 t with impact limiters** (KN-18) [F, Tier 2]. A crane upgrade or a single-failure-proof crane retrofit inside an operating fuel building is a major, outage-consuming capital project.
- **The rest of the configured asset base:** the storage pad or HSM array (poured to one vendor's footprint and anchorage), the cask transporter (vertical cask transporters sized to one geometry), the transfer cask, the drying/welding/handling rigs, the cask washdown and staging areas, the fuel-building rigging, and — critically — the **10 CFR 72.212 site evaluation report, the site-specific procedures, and the operator training and qualification** all written to one vendor's system.
- A utility with a partially built ISFSI cannot mix vendors on the same pad without a second set of everything.
- **[E] Quantified switching cost for a mid-campaign vendor change at a single site: $20–60m plus 2–4 years**, comprising a second pad/module array, a second transfer cask and transporter, possible crane work, a new 72.212 evaluation, requalified procedures and retrained crews — set against a base ISFSI construction cost of **~$25m** [F/M, Tier 2 — DOE-lineage cost study]. **Switching costs are therefore of the same order as, or larger than, the entire original ISFSI capital cost.** That is textbook lock-in.

### 11.4 Barrier 4 — The reusable-overpack and end-of-life hook (STRONG, and under-appreciated)
Because the canister is welded and vendor-proprietary, **only a transport overpack designed for that canister's diameter can ever move it.** Holtec's HI-STAR 190 was explicitly certified with "a larger inside diameter than all other certified HI-STAR models ... designed for **retrieval of large-diameter canisters from nuclear power plants in the United States** with onsite storage facilities" [F, Tier 1 — NRC CoC 9373.R2]. The vendor that sold the canister is positioned to own the eventual transport revenue on it, 20–60 years later. **The installed base is an annuity on future transport, not just on future canisters.**

### 11.5 Where lock-in is WEAK
Honesty requires naming the counter-cases:
- **Greenfield sites and new fleets are genuinely contestable** — nothing is configured yet.
- **The concrete overpack/module is the soft underbelly** — low IP, high tonnage, high shipping cost, natural local-content target [E].
- **Regulators can reset the board.** GNS's CASTOR geo69 10 CFR 72 application [F, Tier 1] is precisely an attempt to do this; if the NRC certifies a thick-wall DCI dual-purpose cask, US utilities gain a credible architectural alternative for the first time in decades.
- **Utilities do re-tender.** Orano won a "competitively bid" fleet contract from Xcel Energy for Monticello and Prairie Island [F, Tier 3 — Orano/WNN]. Prairie Island is a **TN-40/TN-32 (bolted metal cask) site** historically [F, Tier 1 — NRC Prairie Island ISFSI documents], so the incumbent-family effect is visible in that award. Contract value **UNKNOWN — not disclosed in any source found.**

### 11.6 Lock-in scorecard

| Lock-in mechanism | Strength | Quantification | Confidence |
|---|---|---|---|
| Fuel geometry within LWR | **Weak** | $6–20m / 18–36 months to adapt [E] | High |
| Fuel geometry across families (VVER/CANDU/RBMK/TRISO) | **Absolute** | $40–200m / 4–8 years [E]; market already partitioned [F] | High |
| Canister↔overpack interface proprietariness | **Very strong** | No industry-standard interface exists [F, Tier 2 + I] | High |
| Site infrastructure (crane, pad, transporter, transfer cask, procedures) | **Very strong** | $20–60m + 2–4 years to switch vs ~$25m original ISFSI cost [E vs F] | Medium-high |
| Licensing basis / analysis IP | **Very strong** | 50–100x cost asymmetry on incremental capability [E] | High |
| Future transport of already-loaded canisters | **Very strong** | Vendor-specific transport overpack required [F, Tier 1] | High |
| Concrete overpack/module supply | **Weak** | Commodity; 22–32% of system cost [E] | Medium |

---

## 12. KEY UNCERTAINTIES, AND THE FOLLOW-UPS THAT WOULD MOVE THE VALUATION

These are UNKNOWN, not estimated. Each was either not reachable (WebFetch blocked) or not searched (budget exhausted). Ranked by value to the investment case.

| # | Open question | Why it matters | How to close it |
|---|---|---|---|
| 1 | **Actual cask/canister hardware prices and gross margins by product** | The entire unit-economics layer of the model. I have loading/operations costs (~$0.3m/cask to load for storage; ~$0.15m/cask to load for transport; ~$25m ISFSI construction [F/M, Tier 2]) but **no verified hardware price** | Utility procurement filings; state PUC rate cases (these often disclose per-cask costs); Xcel/Dominion/Duke rate filings; vendor management sessions |
| 2 | **Vendor market shares (US and global), by canisters loaded** | Competitive position. Verified only: US total **3,862** commercial SNF canisters/casks in dry storage; **>95,000 MT** SNF at **79 sites** in **30+ states** [F, Tier 1/2 — DOE/PNNL]; **33 US facilities** use Orano TN systems [M, Tier 2 — vendor] | PNNL/Curie SNF inventory database (curie.pnnl.gov, PNNL-33938) — a Tier 1 dataset that would settle this precisely |
| 3 | **Canister wall thickness, actual, from an FSAR** | Underpins the entire CISCC argument; currently my only figure is Tier 4 | HI-STORM FW FSAR (HI-2114830) or NUHOMS EOS FSAR on NRC ADAMS |
| 4 | **The specific DCI grade, its guaranteed low-temperature fracture toughness, and the number of qualified foundries worldwide** | This is the single most concentrated input in the sector (§5.3) and the CASTOR moat | GNS/Siempelkamp technical papers; the CASTOR geo69 application ML22046A028; German BAM (Bundesanstalt für Materialforschung) publications |
| 5 | **Status and schedule of the CASTOR geo69 NRC review** | A live competitive event that could break the US architectural monoculture | NRC ADAMS docket 72-1040-series; NRC licensing action status reports |
| 6 | **Metallic seal supplier concentration** | Named as a German regulatory ageing concern; a plausible chokepoint | Vendor supply-chain disclosure |
| 7 | **Russian (TUK-141/TK-13) and Chinese dry storage capability** | Determines whether VVER and the Chinese fleet are addressable or captured | Not searched — budget exhausted |
| 8 | **VVER-1000 assembly length confirmation (~4.5 m)** | Underpins the Scenario 5 adaptation cost | ŠKODA JS / GNS product data |
| 9 | **NRC actual review durations for CoCs and amendments** | My Scenario timings are [E]; NRC publishes actual schedules | NRC licensing action schedules; Federal Register CoC amendment notices (dates give application-to-approval intervals directly) |
| 10 | **Whether any Part 71 CoC covers HBU >45 GWd/MTU generically** | The size of the "loaded but not transportable" liability (§8.1) | NRC Part 71 CoC register; NUREG-2224 |

---

## 13. BOTTOM LINE FOR THE INVESTMENT COMMITTEE

1. **Two architectures, two different businesses.** The US canister model is a consumables business (welded canister = razor blade) with low manufacturing barriers and enormous licensing/installed-base barriers. The European thick-wall model is a capital-equipment business with a genuine metallurgical moat (large DCI castings) and a regulatory moat (German double-lid monitoring) that partitions the market geographically.
2. **The moat is analysis, not metal.** The fuel basket, the neutron absorber and the criticality/thermal analysis package carry the IP; the concrete overpack — 22–32% of cost [E] — carries almost none.
3. **Thermal headroom is the current competitive battleground** and Orano's EOS-37PTH at 54 kW leads the verified field.
4. **CISCC and the ~$20bn repackaging exposure are architecture-specific liabilities of the US canister fleet** [F, Tier 1], not sector-wide risks.
5. **High-burnup fuel is transportable only case-by-case** [F, Tier 1] — a second, quieter contingent liability on the same installed base.
6. **Lock-in is real and large**: switching vendors mid-campaign at a site costs of the same order as the original ISFSI [E vs F]. But it derives from site infrastructure, proprietary canister interfaces and the licensing basis — **not** primarily from reactor-specific fuel geometry, which is highly standardised inside the LWR world.
7. **The uncontested prize is the fuel families nobody's platform fits**: VVER-1000, CANDU, AGR (gated on a drying safety case), RBMK legacy, and irradiated TRISO/HALEU — where no incumbent has a transferable certified product and entry costs run $40–200m over 4–8 years [E].

*End of WS3/WS4 findings.*
