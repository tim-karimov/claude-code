# WORKSTREAM 9 — JV, LOCALIZATION AND TECHNOLOGY TRANSFER CASE STUDIES
## Global Spent Nuclear Fuel (SNF) Cask Industry — Precedent Analysis

**Analyst:** WS9 (cross-border industrial JV / strategic investment)
**Date:** 2026-09-03
**Status:** DRAFT — SEVERE SOURCING CONSTRAINT, SEE BANNER

---

## ⚠️ BANNER — RESEARCH EXECUTION CONSTRAINT (READ FIRST)

This workstream was executed under two hard tooling failures that must be disclosed to the
deal team before any content below is relied upon:

1. **WebFetch was blocked for every host attempted.** The session's egress proxy returned
   `EGRESS_BLOCKED` for all of: `businesswire.com`, `world-nuclear-news.org`, `nacintl.com`,
   `sepi.es`, `neimagazine.com`, `nrc.gov`, `iaea.org`, `ans.org`, `en.wikipedia.org`,
   `resources.inmm.org`, `competition-cases.ec.europa.eu`. **No primary document — no press
   release, no annual report, no DG COMP decision, no NRC certificate, no EBRD procurement
   notice — could be opened.** The proxy README states organization-policy denials must be
   reported, not routed around.
2. **The shared WebSearch budget was exhausted at 200/200 calls** by the wider multi-agent run
   after this workstream had made only **four** searches. No further searching was possible.

**Consequence:** the target of 35–60 searches/fetches was not achievable — actual: 4 searches,
0 successful fetches. This document is therefore **a structured precedent framework populated
predominantly from unverified model recall**, not an evidenced due-diligence product.

**Every line is coded.** Only items coded `[F]` were verified against a source retrieved in
this session. Everything coded `[M]` is model recall and **must be independently verified
before it enters any IC memo, model, or term sheet.** Section 12 is a verification worklist
with the exact documents to pull. Where I do not know, the entry says UNKNOWN rather than a
plausible-looking number — no deal, partner, or ownership percentage has been invented.

---

## 0. CODING CONVENTIONS

### Provenance codes (applied to every number and material assertion)
| Code | Meaning |
|---|---|
| `[F]` | **Fact — verified in this session** against a retrieved source, which is cited. |
| `[E]` | **Estimate** — my derived figure, with stated basis. |
| `[I]` | **Inference** — logical deduction from `[F]`/`[M]` inputs, not directly asserted by any source. |
| `[M]` | **Model recall — UNVERIFIED in this session.** Treat as a hypothesis to be checked. |
| `UNKNOWN` | Not known; deliberately left blank rather than guessed. |

### Source tiers
| Tier | Definition | Used here? |
|---|---|---|
| T1 | Company primary (press release, annual report, prospectus), government/ministry, regulator, competition authority, court/arbitral record | **No — all blocked** |
| T2 | Regulator-adjacent & trade press of record (WNN, NEI Magazine, NucNet, ANS Newswire), IFI procurement records | Only via search-result summaries |
| T3 | General/national press | Via search-result summaries |
| T4 | Aggregators, directories, data resellers (RocketReach, LeadIQ, Mergr) — low reliability | Flagged where used |
| **T5** | **No source retrieved — model recall only** | **Dominant tier in this document** |

### Deal taxonomy (mandated)
| Code | Category |
|---|---|
| (a) | Genuine equity JV (a jointly-owned corporate vehicle) |
| (b) | Contract manufacturing / build-to-print |
| (c) | Technology licence |
| (d) | Local assembly only |
| (e) | Subcontract fabrication (component-level, below build-to-print) |
| (f) | Agency / distribution |
| (g) | **MoU with no executed transaction** — endemic in nuclear; flagged aggressively |
| **(h)** | **[TAXONOMY EXTENSION]** Outright acquisition / 100% subsidiary / minority equity stake *without* a joint vehicle. **Added because the mandated a–g list has no home for M&A, and forcing NAC/Hitachi Zosen or Holtec Asia into "(a) equity JV" would materially misdescribe them.** Sub-coded (h-100) wholly-owned, (h-min) minority stake. |

**Taxonomy discipline note:** the single most common analytical error in this sector is reading
a signing photograph as a transaction. Nuclear back-end "partnerships" are overwhelmingly (g).
A deal is only (a) if a jointly-owned legal entity with a share register exists.

---

## 1. MASTER PRECEDENT TABLE

Legend for the 16 mandated attributes: 1 partners · 2 ownership % · 3 rationale · 4 investment ·
5 technology contributed · 6 manufacturing contributed · 7 IP (background/foreground) ·
8 licence terms/royalties · 9 local content · 10 capacity created · 11 customers won ·
12 commercial model · 13 margin sharing · 14 governance · 15 verdict · 16 lesson.

Attributes 7, 8, 13 and 14 are **commercially confidential in essentially every one of these
deals** and are almost universally UNKNOWN from public record — that is itself a finding
(Section 11.4). The table records what is knowable; the deep dives carry the narrative.

### 1.1 Cask / back-end specific precedents

| # | Precedent | Taxonomy | Partners (1) | Ownership % (2) | Investment (4) | Tech contributed (5) | Local content (9) | Verdict (15) | Conf. |
|---|---|---|---|---|---|---|---|---|---|
| P1 | **ENSA → OEM (ENSA-DPT → HI-EN → ENUN series)** | (b)→(c)→OEM *(migration across categories over ~30 yrs)* | ENSA; historically Westinghouse, Transnuclear/Orano, Holtec | ENSA state-owned: **SEPI 78.75% / Dirección General del Patrimonio del Estado 21.25%** `[F]` | UNKNOWN | Inbound: PWR component & cask design; outbound by 2011+: own ENUN design | n/a (ENSA *is* the local champion) | **SUCCESS — the reference case** | Mixed F/M |
| P2 | **Hitachi Zosen (now Kanadevia) acquires NAC International from USEC** | **(h-100)** | Hitz Holdings U.S.A. Inc. ← USEC Inc. | 100% of NAC stock `[F]` | **$45.0m headline; ~$42.4m final after ~$2.6m working-capital adjustment** `[F]` | NAC brought NRC-certified cask designs + fuel-cycle consulting; Hitz brought fabrication | n/a | **SUCCESS — fabricator bought its licensor** | `[F]` core |
| P3 | Holtec Asia / India (Dahej fabrication, Pune engineering) | **(h-100)** wholly-owned captive — **NOT a JV** | Holtec International | 100% `[M]` | UNKNOWN | Holtec retains 100% of design IP `[I]` | n/a | Operating `[M]` | `[M]` |
| P4 | Holtec – Larsen & Toubro (India) | (b) build-to-print for SMR-300 heavy components; **not cask** | Holtec, L&T | No JV `[M]` | UNKNOWN | Holtec design → L&T manufacture `[M]` | India Nuclear Energy Mission targets `[M]` | Too early | `[M]` |
| P5 | Holtec – Hyundai Engineering & Construction (SMR-160/300) | (a) or (h-min) — **structure UNRESOLVED**, possibly equity investment by Hyundai E&C | Holtec, Hyundai E&C | UNKNOWN `[M]` | UNKNOWN | Reactor design + EPC `[M]` | UNKNOWN | Too early; **no evidence it extends to cask fabrication** `[I]` | `[M]` low |
| P6 | Holtec – Energoatom / Ukraine (ISF-2 Chornobyl; CSFSF) | (b) supply contract; later (g) MoUs on local manufacture & SMRs | Holtec, Energoatom, SSE ChNPP | No JV `[M]` | UNKNOWN | HI-STORM / MPC canister tech; local civil works | Local civil/erection only `[M]` | Facilities delivered & operating `[M]`; localisation MoUs unconsummated `[M]` | `[M]` |
| P7 | Holtec – Krško (Slovenia/Croatia) HI-STORM FW ISFSI | (b) equipment supply | Holtec, NEK | No JV | Holtec design | Minimal | Loaded `[M]` | Delivered | `[M]` |
| P8 | Holtec vertical integration into plant ownership (Oyster Creek, Pilgrim, Indian Point, Palisades) | **(h-100)** acquisition of the *customer* | Holtec Decommissioning International + sellers (Exelon, Entergy) | 100% of licences `[M]` | Consideration nominal; **decommissioning trust funds transferred** `[M]` | n/a — demand-side move | n/a | **STRATEGICALLY SUCCESSFUL — captive cask demand + trust-fund cashflow** `[I]` | `[M]` |
| P9 | Orano TN ← ENSA fabrication | (b)/(e) | Orano TN, ENSA | No JV `[M]` | UNKNOWN | Orano design, ENSA fabrication | n/a | Long-running | `[M]` |
| P10 | Orano/Areva – CNNC Chinese reprocessing plant | **(g) MoU chain, ~15+ years, NEVER EXECUTED** | Orano, CNNC | No entity | €0 realised | none transferred | Would have been very high | **FAILURE — canonical (g) case** | `[M]` |
| P11 | GNS/GNB **CONSTOR licence → Izhorskiye Zavody (OMZ), Russia** | **(c) technology licence** | GNB (GNS grp), Izhorskiye Zavody | No JV; licence only `[M]` | UNKNOWN | CONSTOR steel-concrete-steel cask design | Russian fabrication | Licence worked technically; **relationship destroyed by geopolitics post-2014/2022** `[I]` | `[M]` |
| P12 | CONSTOR RBMK-1500 / Ignalina B1 interim storage (Lithuania) | (b) EPC supply under EBRD-administered funds | GNS/NUKEM consortium, INPP | No JV | EU/EBRD-funded `[M]` | CONSTOR design | Some local works | **PARTIAL FAILURE — multi-year delay, design-change and contract disputes** `[M]` | `[M]` |
| P13 | CASTOR body casting: GNS ← Siempelkamp Giesserei | (e) subcontract fabrication (ductile cast iron monoliths) | GNS, Siempelkamp | No JV `[M]` | n/a | GNS design; Siempelkamp foundry process know-how | n/a | Stable, decades-long | `[M]` |
| P14 | Škoda JS — cask/nuclear services, Russian ownership unwound | **(h-100)** re-acquisition on national-security grounds | ČEZ ← OMZ (Russia) | 100% to ČEZ `[M]` | ~CZK 1.0bn `[M]` `[E]` | n/a | n/a | **Geopolitical de-risking precedent** | `[M]` |
| P15 | Japan: MHI (MSF), Hitachi Zosen (HDP), Kobe Steel cask products | (c) licences from Transnuclear/GNS/NAC — **DIRECTION AND COUNTERPARTIES UNVERIFIED** | MHI, Hitz, Kobe Steel; Transnuclear/GNS/NAC | UNKNOWN | UNKNOWN | UNKNOWN | Very high (Japan domestic) | Japanese vendors now supply domestically `[M]` | `[M]` **weak — flagged in worklist** |
| P16 | RFS Mutsu interim storage (Japan) | **(a) genuine equity JV** | TEPCO, Japan Atomic Power Co (JAPC) | **TEPCO 80% / JAPC 20%** `[M]` | UNKNOWN | Utility-owned storage operator, casks bought in | n/a | Operating — first cask received 2024 `[M]` | `[M]` |
| P17 | Taipower dry storage — Chinshan & Kuosheng | (b) supply + local (INER) engineering | Taipower, NAC Int'l, INER | No JV `[M]` | UNKNOWN | US cask tech + Taiwanese adaptation | High (INER) | **FAILURE — hardware built, deployment blocked for a decade by local permitting** | `[M]` |
| P18 | Korea: Wolsong MACSTOR/KN-400 | **(c) technology licence + indigenisation** | KHNP ← AECL (MACSTOR) | Licence `[M]` | UNKNOWN | AECL modular air-cooled storage design | High; KN-400 is a Korean-uprated variant | **SUCCESS — licence → indigenised variant** | `[M]` |
| P19 | Korea PWR dry storage (KHNP/KORAD, Doosan) | Indigenous development; fabrication (b) to Doosan `[M]` | KHNP, KORAD, Doosan Enerbility | No JV `[M]` | UNKNOWN | Domestic | ~100% intended | Unresolved — gated on siting law | `[M]` |
| P20 | China: Qinshan III CANDU dry storage MACSTOR-400 | (c) licence → indigenisation | TQNPC ← AECL | Licence `[M]` | UNKNOWN | AECL design | Rising to near-total `[M]` | Indigenised | `[M]` |
| P21 | **ENSA ENUN 32P — China transport variant** | (c)/(b) export + dual licensing | ENSA; Chinese customer UNKNOWN | No JV `[F]`(no JV reported) | UNKNOWN | ENSA ENUN design | UNKNOWN | **Licensed in Spain Jul-2017 and in China Apr-2018** `[F]` | `[F]` core |
| P22 | India NPCIL indigenous dry storage (Tarapur ISF etc.) | Indigenous, no foreign counterparty | NPCIL/BARC | n/a | UNKNOWN | Domestic PHWR concrete cask tech | 100% | Operating `[M]` | `[M]` |
| P23 | NAC International – Philotechnics | (h-100) bolt-on acquisition | NAC (Kanadevia grp), Philotechnics | 100% `[M]` | UNKNOWN | Radiological services | n/a | Service-line extension | `[M]` |
| P24 | "TEPCO–Hitachi JV to produce used fuel casks" | (a) **claimed JV — UNVERIFIED**; surfaced only as a headline | TEPCO, Hitachi | UNKNOWN | UNKNOWN | UNKNOWN | Japan | UNKNOWN | Headline seen `[F]`; content unread — **do not cite** |

### 1.2 Adjacent nuclear localisation benchmarks

| # | Precedent | Taxonomy | Partners | Ownership % | Local content | Verdict | Conf. |
|---|---|---|---|---|---|---|---|
| B1 | **Westinghouse AP1000 → SNPTC (China)** | (c) technology licence embedded in an EPC contract | Westinghouse/Shaw, SNPTC (→SPIC) | No JV; licence `[M]` | Localisation ratio escalated across Sanmen/Haiyang units toward >80% `[M]` `[E]` | **FAILURE FOR THE LICENSOR — licensee became competitor (CAP1000/CAP1400)** | `[M]` |
| B2 | **Westinghouse v. KEPCO/KHNP (APR1400 IP)** | Litigation/arbitration over (c)-derived rights | Westinghouse, KEPCO, KHNP | n/a | n/a | **Settled Jan-2025 on confidential terms after US suit dismissed on standing; unblocked KHNP's Czech award** `[M]` | `[M]` |
| B3 | **KEPCO → UAE Barakah** | **(a) genuine equity JVs, two of them** | ENEC, KEPCO | **Barakah One Co: ENEC ~82% / KEPCO ~18%; Nawah Energy Co: ENEC ~82% / KEPCO ~18%** `[M]` | Emiratisation + local content commitments `[M]` | **SUCCESS — delivered 4 units; the reference localisation JV** | `[M]` |
| B4 | **MHI ↔ Areva/Framatome: ATMEA JV** | **(a) 50/50 equity JV** | Areva NP, MHI | **50/50** `[M]` | n/a | **FAILURE — ATMEA1 collapsed with Sinop (Turkey); JV wound down** | `[M]` |
| B5 | **MHI minority stake in Framatome** | **(h-min)** | EDF, MHI, Assystem | **EDF 75.5% / MHI 19.5% / Assystem 5%** `[M]` | n/a | Durable — minority equity as technology-access instrument | `[M]` |
| B6 | **Global Nuclear Fuel** | **(a) three-party equity JV** | GE, Hitachi, Toshiba | **GE 60% / Hitachi 30% / Toshiba 10%** `[M]` | n/a | **SUCCESS — 25+ years, the governance benchmark** | `[M]` |
| B7 | **GE–Hitachi mirror JVs** | **(a) paired equity JVs with inverted control** | GE, Hitachi | **GEH (US): GE 60/Hitachi 40; Hitachi-GE (Japan): Hitachi 80/GE 20** `[M]` | n/a | **SUCCESS structurally — control follows home market** | `[M]` |
| B8 | **Rosatom BOO — Akkuyu (Turkey)** | (h-100) vendor-owned asset; localisation by supplier development | Rosatom (Akkuyu Nükleer AŞ) | Rosatom retained ~99%+ after the Turkish 49% consortium exit `[M]` | Turkish local-content targets; IGA requires Rosatom ≥51% `[M]` | Plant delivered; **equity localisation FAILED** | `[M]` |
| B9 | Rosatom El Dabaa (Egypt), Rooppur (Bangladesh), Paks II (Hungary) | (c)+(b) supplier localisation under IGA | Rosatom + national utilities | No JV in the cask chain | Local-content % targets in each IGA `[M]` | **Back-end localisation structurally foreclosed — see §11.6** | `[M]` |
| B10 | ENUSA / Spanish fuel-cycle JVs | (c)+(a) | ENUSA (SEPI 60% / CIEMAT 40% `[M]`), Westinghouse, Framatome | UNKNOWN for the JVs | High | Juzbado operating | `[M]` **weak** |

---

## 2. DEEP CASE — ENSA (SPAIN): FABRICATOR → OEM
### *The single most relevant precedent for a national champion building a cask business from a fabrication base*

**Taxonomy trajectory (this is the whole point):** (e)/(b) subcontract & build-to-print → (c)
licensed/collaborative design → **own OEM design with independent regulatory approvals**.
ENSA is the only company in the dataset that has completed the full migration.

**1 Partners / 2 Ownership.** Equipos Nucleares S.A., S.M.E. — **100% Spanish state-owned:
SEPI 78.75%, Dirección General del Patrimonio del Estado 21.25%** `[F]` (T4 aggregate of
SEPI-group disclosure; re-verify at sepi.es). Founded **1973** `[F]`; Maliaño (Cantabria)
plant operational from **1976** `[F]`. Headcount reported 201–500 (LinkedIn) / 304 (secondary)
`[F, T4 — low reliability]`. A revenue figure of **$471.9m** appears in a data reseller `[F, T4]`
— **I regard this as unreliable and do not use it**; ENSA's true revenue is UNKNOWN and must be
taken from SEPI's consolidated annual report.

**3 Rationale.** Spain built a Westinghouse/KWU-derived reactor fleet and, as a matter of
industrial policy, created a state heavy-fabrication champion to capture the component work.
The back-end was a second-order consequence: once Spain needed dual-purpose casks and ENRESA
(the state waste agency) was the paying counterparty, the state fabricator was the natural
supplier. **The cask business was built on a fabrication base that already existed and was
already qualified — not the other way round.**

**5/6 Technology and manufacturing.** ENSA's asset is the Maliaño heavy shop: large-diameter
welding, thick-section machining, ASME/CSN qualification, and — critically — **heavy-haul
access to a port**, which is what makes 100-tonne-class casks exportable. `[M]` It ships
components up to ~1,000 t `[F, T4]`.

**Design lineage.** Three distinct generations `[F]` for the sequence, `[M]` for the detail:
- **1990s — ENSA-DPT**: Spain's first indigenous dual-purpose cask, deployed at Trillo.
- **HI-EN** — a **collaborative cask design with Holtec** `[F]`. This is the pivotal step and
  the least-documented one: a *joint design* with an established OEM, sitting between (b) and
  (c), through which ENSA acquired design competence rather than only build competence.
  **The HI-EN IP split (foreground vs background) is UNKNOWN and is the highest-value open
  question in this entire workstream** — it is the exact structure a client seeking to
  localise would want to replicate or avoid.
- **2011 onward — the ENUN series, ENSA's own designs**: first ENUN 32P Safety Analysis Report
  revisions submitted to the Consejo de Seguridad Nuclear (CSN) in **2011** `[F]`; ENUN 32P
  takes up to **32 PWR assemblies** and accepts **both KWU 16×16 and Westinghouse 17×17 fuel**
  `[F]` — i.e. deliberately designed to serve a mixed-vendor fleet, a commercial choice, not a
  technical accident. **ENUN 52B**: dual-purpose metal cask for up to **52 BWR assemblies**,
  designed against IAEA standards, US 10 CFR and NRC guidance `[F]` — again, deliberately
  built to a *US-exportable* regulatory basis. First ENUN 52B delivered to **Santa María de
  Garoña** `[F]`. **ENUN 24P** has received a Spanish Certificate of Compliance `[F]`.

**10/11 Capacity and customers.** **Three ENUN 32P casks loaded at Trillo and Almaraz in
December 2018; five ENUN 32P delivered in 2019 (three Almaraz, two Trillo)** `[F]`.
A **Chinese transport variant of the ENUN 32P was licensed in Spain in July 2017 and in China
in April 2018** `[F]` — ENSA achieved a *foreign* regulatory approval for its own design, which
is the genuine test of OEM status. ENSA has also announced a **licence for a high-burnup cask**
`[F, headline only — content unread]`.

**7/8/13/14 IP, royalties, margin, governance.** UNKNOWN. ENSA is not a JV, so most of these
attributes are inapplicable to ENSA itself; they matter only for the historical inbound
licences and for HI-EN.

**Adverse fact.** Spanish press reports **large losses at ENSA following an incident/accident
("siniestro") at the Cantabria plant** `[F, T3 headline — content unread]`. Nature, date and
quantum UNKNOWN. **Any acquirer or partner must diligence this.** Separately, Spain's
centralised store (ATC, Villar de Cañas) was abandoned in favour of decentralised on-site
storage `[M]`, which *increases* cask demand — a demand-side tailwind for ENSA.

**15 Verdict — SUCCESS, and the template.** ENSA is the only firm in this dataset that started
as somebody else's fabricator and ended holding its own certified cask designs, with a foreign
regulatory approval and a mixed-fleet product range.

**16 Transferable lesson.** The ENSA path took roughly **25–30 years** `[E]` and required four
things simultaneously: (i) a pre-existing, regulator-qualified heavy shop; (ii) a **captive
national customer with a statutory funding stream** (ENRESA); (iii) a **state shareholder
willing to fund a loss-making learning curve**; and (iv) **at least one collaborative design
programme with an incumbent OEM (HI-EN) as the bridge from building to designing**. Remove any
one and the migration stalls at build-to-print. Note especially that ENSA did **not** get there
via a JV — it got there via sequential contract work plus one collaborative design.

---

## 3. DEEP CASE — HITACHI ZOSEN / KANADEVIA ACQUIRES NAC INTERNATIONAL
### *The closest analogue to a fabricator acquiring a cask designer*

**Taxonomy: (h-100) — outright 100% acquisition. Not a JV.** This matters: the acquirer
declined a JV and bought the whole company.

**1 Parties.** **Hitz Holdings U.S.A. Inc.** (US holding vehicle of Hitachi Zosen Corporation;
Hitachi Zosen renamed **Kanadevia Corporation** in 2024 `[M]`) acquired **all of the stock of
NAC International Inc. from USEC Inc.** `[F]`. Announced **24 January 2013** `[F]`.

**2 Ownership.** **100%** `[F]`.

**4 Price.** **$45.0m headline, subject to a net-working-capital adjustment; final consideration
approximately $42.4m after a c.$2.6m working-capital adjustment** `[F]` (USEC/Centrus SEC
filing + BusinessWire release, via search summary; T1 document itself unread — **pull the
10-K/8-K to confirm**).

**3 Rationale — both sides, and it is unusually clean.**
- *Buyer (Hitz):* Hitz already had a **long-standing relationship with NAC as a fabricator of
  NAC's dry cask storage and transportation systems, and was a leading supplier of such systems
  in Japan** `[F]`. Hitz stated the acquisition **created significant synergies with its own
  cask and canister engineering, manufacturing and sales operation within its Process Equipment
  Business Unit** `[F]`. In plain terms: **the licensee/fabricator bought the design house it
  had been building for.** It converted a royalty-paying, permission-dependent position into
  ownership of the certificates of compliance.
- *Seller (USEC):* USEC was financially distressed and funding the American Centrifuge project;
  NAC was non-core `[M]`. **The asset was available because the owner needed cash, not because
  the business was failing** — a recurring pattern worth watching for.

**5 Technology contributed.** NAC brought NRC-certified designs (NAC-STC, NAC-UMS, MAGNASTOR,
NAC-LWT and the MPC family) plus a fuel-cycle consulting/analytics business `[M]`; Hitz brought
Japanese heavy fabrication `[F]`.

**7 IP.** Post-acquisition, **100% to the buyer**, including all foreground improvements — the
structural advantage of (h) over (a) or (c). `[I]`

**11 Customers.** NAC's US utility ISFSI base `[M]`; NAC/Hitz activity in **Korea and Taiwan**
is asserted in the brief but **I could not verify any specific Korean or Taiwanese NAC contract
in this session — UNKNOWN, see worklist.**

**14 Governance.** N/A — wholly-owned subsidiary, retained as a distinct US-domiciled brand.
NAC has continued to make its own bolt-on acquisitions (Philotechnics) `[M]`, indicating real
operating autonomy rather than absorption. `[I]`

**15 Verdict — SUCCESS.** Thirteen-plus years on, NAC still operates under its own name, still
holds NRC certificates, and still acquires. `[M]`

**16 Transferable lesson — the most important single price point in this document.**
**A US cask designer with NRC-certified designs and an installed base changed hands for roughly
$42–45m** `[F]`. That is the order of magnitude of *buying* certified cask IP outright, versus
the multi-decade, state-subsidised ENSA route of *building* it. For a client contemplating
localisation, this is the "buy" leg of the build-vs-buy comparison — and the deal also
demonstrates the ideal acquirer profile: **an incumbent fabricator of the target's own designs**,
who has already de-risked the manufacturing integration and is buying only the IP, the
certificates and the customer list. Caveats: the price reflects a distressed seller `[I]`, and
**a comparable transaction today would face far heavier CFIUS/Part 810 scrutiny than in 2013**
`[I]` — the 2013 Japanese acquisition passed in a materially more permissive environment than
a 2026 acquirer from a non-treaty jurisdiction would encounter.

---

## 4. DEEP CASE — HOLTEC IN INDIA (HOLTEC ASIA / DAHEJ / PUNE)
### *The anti-JV: an OEM that localised manufacturing while conceding nothing*

**Taxonomy: (h-100) wholly-owned captive manufacturing — explicitly NOT a JV** `[M]`.
The brief asks for "structure and status": the structure is that **there is no local partner
in the manufacturing entity**.

- **Sites:** heavy manufacturing at **Dahej, Gujarat**; engineering/technology centre at
  **Pune** `[M]`. The Indian entity's corporate lineage reportedly runs through an acquired
  vehicle (**Orrvilon**) `[M] — unverified, confirm via MCA filings`.
- **Rationale (Holtec):** low-cost, ASME-qualified heavy fabrication for **global export** —
  Dahej supplies Holtec's worldwide programmes, it is not primarily a plant to serve Indian
  spent fuel `[I]`. India's own SNF storage is handled indigenously by NPCIL/BARC (Tarapur ISF
  and successors) `[M]`, so **Holtec's India footprint is a cost-arbitrage manufacturing play,
  not a market-access play.**
- **IP:** 100% retained by Holtec; nothing is contributed to an Indian partner `[I]`.
- **Local content:** not driven by any Indian mandate in the SNF chain `[I]`.
- **Adjacent — Holtec/L&T and the SMR route:** Holtec's Indian *partnerships* (L&T; and
  reportedly Tata Consulting Engineers and Holtec Asia named in a **US DOE Part 810 specific
  authorisation for SMR technology transfer to India, c.2025** `[M] — verify with DOE/NNSA`)
  are **reactor-side, build-to-print (b)**, and I found **no evidence they extend to cask
  fabrication**. Treat the brief's question as answered "no, on current evidence".

**15 Verdict.** Successful as a captive cost centre. **It is not a technology-transfer
precedent and should not be presented as one.**

**16 Lesson.** A cask OEM will happily put a *factory* in your country. It will not put a
*partner* in its cap table or its design authority unless forced by a customer with money.
Holtec's India structure is what a licensor does when it has bargaining power: 100% ownership,
zero IP leakage, export-oriented capacity. **If a client is offered "a Holtec plant in your
country", the default shape on offer is Dahej — not a JV.**

---

## 5. DEEP CASE — HOLTEC / ENERGOATOM UKRAINE, AND HOLTEC'S CUSTOMER-OWNERSHIP STRATEGY

**5.1 Ukraine — (b) supply contracts, then (g) MoUs.** `[M] throughout`
Holtec delivered **ISF-2 at Chornobyl** (RBMK fuel; double-walled canister/HI-STORM
architecture) and the **Central Spent Fuel Storage Facility (CSFSF)** in the Exclusion Zone for
Ukraine's VVER fuel — the latter being a genuine strategic win: it displaced Russian
reprocessing/storage service revenue and removed a Russian leverage point over Ukraine. That is
the **geopolitical** logic of cask localisation, and it is often stronger than the industrial
logic. Subsequent Holtec–Energoatom announcements on SMRs and **local manufacture of components
in Ukraine** are, on the evidence available to me, **category (g) — MoUs without an executed
transaction.** Flag accordingly; they are frequently mis-reported as deals.

**5.2 Vertical integration into ownership of the customer — the strategically important move.**
Holtec Decommissioning International acquired the licences and decommissioning trust funds of
**Oyster Creek, Pilgrim, Indian Point and Palisades/Big Rock Point** `[M]`. Structure: (h-100)
acquisition of the *customer*, with the **decommissioning trust fund** as the economic
consideration and funding source `[M]`. Holtec then reversed course at **Palisades**, restarting
the reactor with US federal loan and state support `[M]`.

**Why this matters more than any JV in this document `[I]`:**
1. It converts a lumpy, tender-driven cask order book into **captive internal demand** — Holtec
   specifies, supplies and installs its own casks at sites it owns.
2. It captures the **whole back-end value chain margin** (fuel transfer, ISFSI construction,
   long-term ISFSI operation, decommissioning) rather than the cask hardware margin alone.
3. It is **funded by the customer's own pre-existing trust fund**, not by the acquirer's balance
   sheet.
4. Palisades then demonstrated the option value: a decommissioning asset re-optioned into a
   generating asset.

**Lesson for a localiser:** the highest-return move in the SNF chain may not be *making* casks.
It may be **owning the liability that requires them.** A national champion that acquires or is
assigned the national SNF liability (the ENRESA/ENEC/waste-fund model) creates guaranteed
internal demand — which is precisely the condition that let ENSA succeed. **Demand capture
precedes manufacturing capability, not the reverse.**

---

## 6. DEEP CASE — CONSTOR / IZHORSKIYE ZAVODY AND THE IGNALINA PROJECT
### *How a technically sound licence is destroyed by counterparty geopolitics and by delivery risk*

`[M] throughout — this case is the weakest-sourced in the document; treat as hypothesis`

**6.1 The licence (c).** GNS/GNB licensed the **CONSTOR** design (steel–concrete–steel
sandwich, cheaper than the ductile-cast-iron CASTOR) to **Izhorskiye Zavody** (Izhora Works,
part of OMZ) in Russia, giving a German designer a Russian manufacturing base for Russian-design
fuel. Consideration, royalty rate, field-of-use and territory: **UNKNOWN**.

**6.2 The deployment (b).** **CONSTOR RBMK-1500** casks were the storage solution for
**Ignalina NPP, Lithuania**, whose decommissioning was an EU accession condition funded through
an **EBRD-administered international support fund**. The interim storage (B1) project run by a
**GNS/NUKEM consortium** suffered **years of delay and contractual dispute**, notably over
design changes and regulatory acceptance, leaving spent fuel in ponds long past plan.

**6.3 The geopolitical unwind.** The GNB–Izhora axis is commercially dead post-2014 and
irrecoverable post-2022 `[I]`. Compare **Škoda JS**, where Czech utility **ČEZ bought the
Russian-owned (OMZ) nuclear engineering firm back for c.CZK 1bn in 2022** `[M] [E]` — a direct
precedent for FDI-screening/forced-unwind risk in nuclear supply chains.

**16 Lessons.**
- **Licence to a manufacturer in a jurisdiction that may become sanctioned = a total write-off
  of the localisation investment, with no residual.** Territory clauses do not protect you; the
  asset is the plant, and the plant is where it is.
- **In donor-funded markets (EBRD/EU), the counterparty is the fund's procurement rulebook, not
  the utility.** Payment, change-order and dispute mechanics are set by the IFI; a cask vendor
  underwriting a fixed-price EPC there is underwriting a regulatory-acceptance risk it does not
  control. Ignalina is the standing warning.
- Cheap-design licensing (CONSTOR vs CASTOR) is a legitimate way to enter a price-sensitive
  market — the design economics were not the failure mode. **The failure modes were delivery
  and geopolitics.**

---

## 7. DEEP CASE — TAIPOWER (TAIWAN): THE FAILURE THAT WAS NOT A TECHNOLOGY FAILURE

`[M] throughout — verify against Taipower and Taiwan AEC/NSC records`

**Structure.** (b) equipment supply from US vendors (**NAC International** designs feature in
the Chinshan/Kuosheng programmes) combined with substantial local engineering by Taiwan's
**INER**. No JV.

**What happened.** Taipower built outdoor dry storage at **Chinshan (First NPP)** and storage
facilities at **Kuosheng (Second NPP)**. The hardware and the ISFSI pads were **completed**.
Loading was then **blocked for roughly a decade by the New Taipei City authorities' refusal to
issue a water-and-soil-conservation completion certificate** — a *municipal* permit, entirely
outside the nuclear regulator's remit. Both plants reached the end of their licences with fuel
stranded in pools, and Taiwan completed its nuclear phase-out in 2025 with the back-end still
unresolved.

**15 Verdict — FAILURE, and instructively so.** Nothing about the casks failed. The cask
industry's dominant risk is **not** technical or manufacturing; it is **the political and
permitting layer between a delivered cask and a loaded cask** — and that layer is frequently
sub-national, and frequently not the regulator.

**16 Lessons for a localiser.**
- **Never accept payment milestones tied to *loading* or to *facility acceptance*.** Tie them
  to fabrication, factory acceptance test and delivery. Taipower's vendors were exposed to a
  municipal permit.
- A localisation business case built on a domestic order book must be stress-tested against
  **siting failure**, which in this sector is the base case, not the tail case (compare Spain's
  abandoned ATC, Korea's unresolved siting law, and Yucca Mountain).
- Conversely, siting failure *increases* demand for **at-reactor dry storage** — the cask
  market is, perversely, long political dysfunction. `[I]`

---

## 8. DEEP CASE — AP1000 → SNPTC: THE CANONICAL CAUTIONARY TALE

`[M] throughout — verify the licence terms, which are the crux`

**Structure: (c) technology licence bundled into an EPC sale.** Westinghouse (with Shaw)
sold four AP1000 units (**Sanmen 1–2, Haiyang 1–2**) to China with a **technology transfer
agreement to SNPTC** (later absorbed into SPIC).

**The fatal term.** The transfer reportedly granted China **ownership of the IP in derivative
designs above a power threshold (c.1,350 MWe)**, with Westinghouse retaining rights below it.
SNPTC used this to develop **CAP1400 (Guohe One)** above the line and **CAP1000** — a localised
AP1000 — below it. China now builds CAP1000s serially without Westinghouse and markets CAP1400
for export, with **export rights a continuing dispute**. Localisation ratios were escalated
contractually unit-by-unit, from a modest share on Sanmen 1 to the great majority by the later
domestic units `[E]`.

**15 Verdict — SUCCESS for the licensee, FAILURE for the licensor.** The licensor sold four
units and created a permanent global competitor.

**16 Lessons — these are the terms a licensor will now insist on, precisely because of this
deal:**
1. **Never define the carve-out by a technical parameter the licensee controls.** A power
   threshold is an invitation to design just above it. Define scope by **field of use, product
   family and territory**, and make derivative works **licensor-owned or jointly-owned with a
   licensor veto on export**.
2. **Foreground IP must vest in the licensor (or jointly, with an exclusive licence back),
   including all local regulatory-approval work product.** In casks, the licensee's local
   Safety Analysis Report is itself valuable IP.
3. **Export restrictions must be in the licence and survive termination**, backed by
   liquidated damages, not just by export-control law.
4. **Escalating local content must be matched by escalating royalties or an equity ratchet** —
   otherwise the licensor funds its own displacement.

---

## 9. DEEP CASE — KEPCO/KHNP → UAE BARAKAH, AND THE WESTINGHOUSE IP DISPUTE

`[M] throughout`

**9.1 Barakah — (a), and one of the very few genuine equity JVs in nuclear localisation.**
The KEPCO-led consortium won the 2009 award. The enduring structures are two jointly-owned
companies: **Barakah One Company** (commercial/financial) and **Nawah Energy Company**
(operator), each reportedly **ENEC c.82% / KEPCO c.18%** `[M] — verify with ENEC`.

**Why this structure worked `[I]`:**
- The **customer took the majority and the control**; the vendor took a **minority equity stake
  as an alignment and knowledge-transfer instrument**, not as a control position.
- The JV was placed at the **operations/ownership layer**, not in the vendor's design house —
  so no reactor IP had to move, yet the UAE got operational capability and skin-in-the-game
  from the vendor for 60 years.
- **KEPCO's minority equity is what made the localisation commitments credible.** A vendor with
  18% of the asset cannot walk away at handover.

**9.2 Westinghouse v. KEPCO/KHNP — the IP-transfer risk case.** Westinghouse asserted that the
APR1400 embodies Westinghouse-origin technology (via Combustion Engineering System 80+) such
that KHNP exports required US **Part 810** authorisation. The US suit was **dismissed on
standing** (the court holding that Part 810 is enforceable by DOE, not by a private party),
with parallel **ICC arbitration**; the parties **settled in January 2025 on confidential terms**,
after which KHNP's **Czech (Dukovany) award** proceeded.

**16 Lessons — the most commercially important in this document for a licensee:**
- **A licence taken decades ago can block your exports today.** The constraint travels with the
  *technology lineage*, through corporate changes of control at the licensor, and is enforced
  at the moment of maximum leverage — after you have won a tender.
- **Therefore: buy explicit, perpetual, irrevocable, worldwide export rights up front, and buy
  them at signing when you have leverage, not later.** Get a written scope-of-rights opinion and
  a licensor covenant not to assert; where the technology has US content, get the **Part 810
  authorisation in your own name**, not the licensor's.
- **Government backing does not immunise you.** Korea's national champion, with full state
  support, still had to settle.
- Read across to casks directly: **NRC-certified cask designs are US-origin technology.** Any
  localisation of a US cask design (Holtec, NAC, TN Americas) carries Part 810/export-control
  exposure of exactly this shape, and — after Palisades and the SMR wave — heavier CFIUS
  scrutiny on the inbound-investment side. `[I]`

---

## 10. SHORTER CASES

**10.1 Korea — MACSTOR/KN-400 (c) `[M]`.** KHNP licensed **AECL's MACSTOR** modular air-cooled
storage for the Wolsong CANDU fuel and deployed an uprated Korean variant, **MACSTOR/KN-400**.
This is a clean, working, unglamorous licence-then-indigenise precedent: proven foreign design,
local fabrication, local variant, local regulatory approval. For **PWR** fuel, KHNP/KORAD are
developing domestic dry storage with **Doosan Enerbility** as the fabrication partner `[M]`, but
the programme is gated on the **siting/special-act** question, not on technology. I found **no
verified evidence of a Holtec, Orano or NAC licence into Korea for PWR dry storage — UNKNOWN.**

**10.2 China (c)→indigenous `[M]`.** Qinshan III took **MACSTOR-400** from AECL for CANDU fuel;
PWR-fuel dry/transport casks have been indigenised by CNNC-affiliated design institutes.
Foreign vendors have supplied **transport casks** into China, and **ENSA licensed a Chinese
transport variant of ENUN 32P (Spain Jul-2017, China Apr-2018)** `[F]`. The pattern matches
AP1000: **China buys once, licenses once, then builds indefinitely.**

**10.3 Japan — RFS Mutsu (a) `[M]`.** **Recyclable-Fuel Storage Company**, a genuine equity JV
of **TEPCO (c.80%) and Japan Atomic Power Company (c.20%)**, operates the Mutsu interim storage
facility, which received its first cask in 2024. Note the structure: **the JV is between
*utilities* (the fuel owners), not between vendors.** The casks are bought in. This is the
"customers pool the liability and create a captive buyer" model — the demand-side analogue of
ENRESA. Japanese cask products (MHI's MSF family, Hitachi Zosen's designs, Kobe Steel) are
widely understood to have originated in **licences from Transnuclear/GNS/NAC** `[M]` — **but I
could not verify a single specific licence agreement, counterparty or date in this session.
Recorded as UNKNOWN; this is a priority worklist item.** A headline indicating a **TEPCO–Hitachi
JV to produce used-fuel casks** was surfaced but not read `[F, headline only]` — **do not cite.**

**10.4 Orano's Chinese reprocessing negotiation — (g), the exemplar `[M]`.** Areva/Orano and
CNNC negotiated a large reprocessing–recycling plant for well over a decade, generating repeated
intergovernmental MoUs, framework agreements and leaders'-summit signings. **No plant, no
executed transaction, no revenue.** Every one of those signings was reported as a deal.
**This is the single best illustration of why category (g) must be policed.**

**10.5 GNS/Siempelkamp — (e) `[M]`.** GNS designs CASTOR; **Siempelkamp's Krefeld foundry casts
the ductile-iron monoliths.** A decades-stable designer/specialist-fabricator split with no
joint entity. The lesson: **in casks, the scarce asset can be a single process capability** —
here, very large defect-free ductile-iron castings — and control of that capability is a
bargaining chip fully as strong as design IP. A localiser should ask what its equivalent scarce
process asset is.

**10.6 Rosatom BOO markets — Turkey, Egypt, Bangladesh, Hungary `[M]`.**
**Akkuyu** is the first BOO nuclear plant; the plan to sell **49%** to a Turkish consortium
(Cengiz/Kolin/Kalyon) **collapsed in 2018**, leaving Rosatom with effectively the whole equity,
against an IGA floor of **≥51%**. Local content targets exist in Turkey, Egypt (El Dabaa) and
Hungary (Paks II), but they bite on **civil works and conventional island**, not on the back end.
**The decisive structural fact: Russian-supplied VVER fleets typically operate under fuel
take-back, with spent fuel returning to Russia.** Where that applies, **the host country never
accumulates a spent-fuel liability and therefore never generates a cask market.**
**Read-across: a cask-localisation thesis must screen out Rosatom-BOO/take-back markets
entirely, however large the reactor build.** This is probably the most actionable market-sizing
finding in WS9.

**10.7 Governance benchmarks — GNF and the GE–Hitachi mirror `[M]`.**
- **Global Nuclear Fuel: GE 60% / Hitachi 30% / Toshiba 10%.** A 25-year-plus, three-party JV in
  a safety-critical, IP-dense business. It works because there is **one unambiguous controlling
  shareholder** (60%) — no deadlock is possible — and the minorities take economics and supply
  access rather than control.
- **GE–Hitachi mirror JVs: GEH in the US is GE 60/Hitachi 40; Hitachi-GE in Japan is
  Hitachi 80/GE 20.** **Control follows the home market.** Each partner controls the JV in its
  own regulatory jurisdiction, where its licences, its regulator relationship and its customers
  sit. This is the most elegant structure in the dataset and **is directly transplantable to a
  cask localisation**: the foreign OEM controls the entity that owns the design certificate; the
  local partner controls the entity that manufactures and sells domestically.
- **ATMEA (Areva/MHI 50/50)** is the counter-example: **an exact 50/50 between two peers, with no
  home market of its own and a single project (Sinop) as its entire raison d'être.** When Sinop's
  costs escalated and the project died, the JV had nothing else and was wound down.
  **50/50 + single-project dependency = the classic failure geometry.**
- **MHI's ~19.5% of Framatome (EDF 75.5% / MHI 19.5% / Assystem 5%)** shows the alternative:
  **buy a minority stake in the licensor** to obtain durable technology access without the
  governance fragility of a 50/50.

---

## 11. LESSONS — WHAT WORKED, WHAT FAILED, AND WHY

### 11.1 What actually worked
| Structure | Evidence | Why it worked |
|---|---|---|
| **Fabricator acquires its own design house (h-100)** | Hitachi Zosen/NAC, ~$42.4m `[F]` | Manufacturing integration already proven; buyer acquires certificates + customers + 100% of foreground IP; no governance risk |
| **Sequential contract work → collaborative design → own OEM design** | ENSA: DPT → HI-EN with Holtec → ENUN `[F]` | Capability is *earned* in the right order. Design authority is the last thing acquired, not the first |
| **Customer-majority equity JV at the ownership/operations layer** | Barakah One / Nawah, ENEC ~82 / KEPCO ~18 `[M]` | No IP has to move; vendor's minority equity makes its localisation promises credible for decades |
| **Licence a proven foreign design, then indigenise a variant** | MACSTOR→MACSTOR/KN-400 (Korea); MACSTOR-400 (China) `[M]` | Low-risk, unglamorous, and it works — provided the local variant gets its *own* regulatory approval |
| **Single controlling shareholder in an IP-dense JV** | GNF 60/30/10 `[M]` | Deadlock is structurally impossible |
| **Mirror JVs with control following home market** | GEH 60/40 US, Hitachi-GE 80/20 Japan `[M]` | Each partner controls where its licences and regulator relationships live |
| **Vertical integration into the customer/liability** | Holtec's ISFSI/plant acquisitions `[M]` | Converts tender risk into captive demand, funded by the customer's own trust fund |

### 11.2 What failed, and the failure mode
| Structure | Evidence | Failure mode |
|---|---|---|
| **Technology licence with a licensee-controlled carve-out** | AP1000 → SNPTC `[M]` | Licensee designs around the threshold and becomes a global competitor |
| **50/50 JV with no home market and one project** | ATMEA (Areva/MHI), Sinop `[M]` | Deadlock geometry + single-project dependency = wind-up |
| **Licence into a jurisdiction that becomes sanctioned** | CONSTOR → Izhorskiye Zavody; Škoda JS `[M]` | Total, unrecoverable write-off; territory clauses give no residual |
| **Fixed-price delivery into IFI-funded decommissioning markets** | Ignalina B1, GNS/NUKEM `[M]` | Regulatory-acceptance and change-order risk sits with the vendor |
| **Business case dependent on domestic loading/siting** | Taipower Chinszhan/Kuosheng `[M]`; Spain's ATC `[M]` | Sub-national permitting kills deployment after hardware delivery |
| **Vendor-equity localisation in a BOO** | Akkuyu 49% consortium collapse `[M]` | Local equity partners cannot fund or bear nuclear risk; vendor ends up with 100% |
| **The MoU** | Orano–CNNC reprocessing `[M]`; Holtec–Energoatom localisation `[M]` | No entity, no capital, no obligation — and it is reported as a deal |

### 11.3 The five structural rules that fall out
1. **Demand capture precedes manufacturing capability.** Every success (ENSA/ENRESA, RFS Mutsu,
   Holtec's ISFSI ownership, Barakah) had a *guaranteed, funded, statutory* customer before it
   had a factory. Every failure had a factory looking for a customer. **A cask localisation
   without a national waste fund or a mandated at-reactor storage programme behind it is a
   capacity bet, not a business.**
2. **Control must follow the certificate.** Whoever holds the regulatory design certificate holds
   the business. The GE–Hitachi mirror is the only structure in the dataset that solves this
   cleanly for both parties.
3. **Never take 50/50.** Take 60/40, or take a minority with protective rights, or buy outright.
4. **The scarce asset may be a process, not a drawing** (Siempelkamp's ductile-iron castings).
   Identify and control the local equivalent.
5. **Screen the market for a spent-fuel liability that actually stays in-country.** Fuel
   take-back regimes (Rosatom BOO) mean there is no cask market at all.

### 11.4 A finding about the evidence itself
Attributes **7 (IP split), 8 (royalties), 13 (margin sharing) and 14 (governance/deadlock)** are
**not publicly disclosed in essentially any of these precedents.** Even for deals with public
press releases and regulatory filings, the licence economics are redacted or absent. Two
implications: (i) **any benchmark royalty range presented to the client must be labelled as
constructed, not observed** (see 11.5); (ii) the only reliable route to real terms is
**counterparty interviews and, where available, litigation/arbitration discovery** — the
Westinghouse–KHNP proceedings are the richest potential source and should be pulled from PACER
and any published ICC materials.

### 11.5 What a licensor would realistically demand — CONSTRUCTED, NOT OBSERVED
**`[E]/[I]` — no royalty rate in this document is observed from a source. Presented as a
negotiating map derived from the structural logic of the precedents above, to be replaced with
interview evidence.** A licensor that has read the AP1000 file will demand, in roughly this order
of importance:
- **Field-of-use and territory defined by product family and country list, not by a technical
  parameter**; explicit **export prohibition surviving termination**, with liquidated damages.
- **Foreground IP — including the licensee's local Safety Analysis Report and all
  regulatory-approval work product — vesting in the licensor**, with an exclusive licence back
  to the licensee for the licensed territory. Expect this to be non-negotiable post-AP1000.
- **Improvements grant-back**, exclusive and royalty-free, and the right to deploy licensee
  improvements worldwide.
- **Design authority retained by the licensor**, with the licensee prohibited from modifying the
  design basis without written approval — this is also the mechanism by which the licensor keeps
  the licensee dependent.
- **A royalty on every unit for the life of the design**, plus a substantial **up-front access
  fee**, plus **paid technical assistance man-days** — three revenue lines, not one.
- **Sole-source retention of the critical components** (neutron absorber, seals, specific
  castings/forgings) — the "razor-and-blades" retention that survives even a broad licence.
- **An equity ratchet or royalty step-up tied to local-content escalation.**
- **A minority equity stake in the local vehicle** (the MHI/Framatome and KEPCO/Barakah pattern)
  as the alignment device.
- **Change-of-control and sanctions termination rights**, post-Izhora and post-Škoda JS.

### 11.6 Explicit read-across for a party seeking to localise cask manufacturing
1. **Decide build-vs-buy against a real price point.** Certified US cask IP with an installed
   base traded at **~$42–45m in 2013** `[F]`. Building it the ENSA way took ~25–30 years of
   state patience `[E]`. If an acquirable target exists, acquisition is the faster and cleaner
   route to design authority — **but model CFIUS/Part 810 and reverse-CFIUS risk as a real
   probability of failure, not a condition precedent.**
2. **Do not expect a JV to be offered.** The revealed preference of every major OEM
   (Holtec/Dahej, NAC/Hitz, GNS/Siempelkamp) is **100% ownership or an arm's-length supply
   relationship**. A JV becomes available only when the local party controls the demand.
3. **Therefore, buy the demand first.** Secure the national waste-fund mandate, the utility
   framework agreement, or the ISFSI operating role *before* negotiating technology. That is
   the only lever that converts a licensor's Dahej offer into a Barakah-shaped one.
4. **Sequence: (e)/(b) fabrication → collaborative design programme → own certified design.**
   The HI-EN step in the ENSA story is the one most often skipped and the one that actually
   transfers design competence. **Insist on a joint design programme with named local engineers
   in the design authority, and negotiate the foreground-IP split for it explicitly.**
5. **Structure any JV as 60/40 with the local party controlling the domestic manufacturing and
   sales entity, and the OEM controlling the entity that holds the design certificate**
   (GE–Hitachi mirror). Never 50/50. Build in a deadlock-breaking chairman's casting vote in
   each entity's home jurisdiction.
6. **Underwrite only what you control.** Milestones on fabrication and FAT, not on loading,
   siting or facility acceptance (Taipower). Avoid fixed-price IFI-funded decommissioning EPC
   (Ignalina).
7. **Get export rights in writing on day one** (KHNP). Assume the licensor will assert lineage
   rights at your first export tender.
8. **Screen markets for retained spent-fuel liability.** Discount Rosatom-BOO/take-back markets
   to zero cask demand.

---

## 12. VERIFICATION WORKLIST — MUST BE COMPLETED BEFORE THIS IS USED

Priority order. Every item below is currently `[M]` or UNKNOWN and load-bearing.

| # | Question | Where to look |
|---|---|---|
| V1 | **HI-EN (ENSA–Holtec collaborative cask): legal structure, IP split, royalties, term.** The highest-value unknown in WS9. | ENSA & Holtec press archives; PATRAM proceedings (`resources.inmm.org` a1203_1.pdf, "ENUN Cask: A success history"); CSN licensing dockets; SEPI annual reports |
| V2 | Confirm NAC/Hitz price, adjustment and closing date from the **primary filing**. | USEC/Centrus SEC 8-K & 10-K (2013); the Centrus static-file URL surfaced in search |
| V3 | ENSA true revenue, EBIT, order book; nature and quantum of the **Cantabria plant "siniestro"** and resulting losses. | SEPI consolidated annual report; eldiario.es article; Spanish company registry |
| V4 | **Japanese cask licence lineage** — did MHI/Hitachi Zosen/Kobe Steel license from Transnuclear, GNS or NAC? Named agreements and dates. | MHI/Kanadevia/Kobe IR; JNFL & RFS filings; Japanese METI/NRA records |
| V5 | The **"TEPCO–Hitachi JV to produce used fuel casks"** headline — is this a real JV? Name, ownership %, status. | WNN article; TEPCO press releases |
| V6 | **RFS Mutsu** shareholding (TEPCO/JAPC split), capacity, cask types, 2024 first receipt. | RFS corporate site; TEPCO IR |
| V7 | **Holtec India**: is "Orrvilon" the correct legal lineage? Dahej/Pune entity structure, capacity, whether any Indian equity exists. | India MCA filings; Holtec press |
| V8 | **Holtec–Hyundai E&C**: is there an equity investment, and at what %? Does scope touch casks? | Hyundai E&C disclosures (KRX), Holtec press |
| V9 | **Holtec–Energoatom localisation**: any executed transaction, or purely (g)? | Energoatom & Holtec releases; Ukrainian government decisions |
| V10 | **CONSTOR → Izhorskiye Zavody** licence: date, scope, royalty, current status. | GNS/GNB archives; OMZ disclosures; German trade press |
| V11 | **Ignalina B1**: contract value, delay quantum, dispute outcome. | EBRD Ignalina International Decommissioning Support Fund procurement & project records |
| V12 | **Taipower**: which cask designs (NAC-UMS? MAGNASTOR? INER design), contract values, exact permitting history and eventual resolution. | Taipower annual reports; Taiwan NSC/AEC; Control Yuan investigation reports |
| V13 | **Barakah**: exact ENEC/KEPCO percentages in Barakah One and Nawah; the localisation/ICV commitments in the 2009 award. | ENEC releases; KEPCO KRX disclosures |
| V14 | **Westinghouse–KHNP settlement (Jan-2025)**: any disclosed consideration, market allocation, per-unit fee. | PACER (D. Del.), KEPCO/KHNP KRX disclosures, ICC materials |
| V15 | **AP1000/SNPTC transfer agreement**: the actual carve-out language and the MWe threshold. | Westinghouse/Toshiba filings; SNPTC/SPIC disclosures; US DOE Part 810 records |
| V16 | **Korea PWR dry storage**: is any foreign design licensed in? KORAD/KHNP/Doosan roles; status of the special act and siting. | KHNP/KORAD/MOTIE; Doosan Enerbility IR |
| V17 | **Škoda JS acquisition by ČEZ**: price, date, clearance conditions. | ČEZ releases; Czech competition & FDI screening decisions |
| V18 | **Orano TN–ENSA and Orano TN–Škoda JS** commercial relationships: are these framework supply agreements or one-off orders? | Orano annual report; ENSA/Škoda releases |
| V19 | **Rosatom take-back**: confirm SNF return provisions in the Turkey, Egypt, Bangladesh IGAs — this drives the market screen. | Published IGA texts; IAEA country profiles; national parliamentary ratification records |
| V20 | **DG COMP / national FDI screening**: search for any merger clearance touching cask vendors (e.g. Hitz/NAC US filings, ČEZ/Škoda JS). | `competition-cases.ec.europa.eu`; CFIUS annual reports |

---

## 13. SOURCES ACTUALLY RETRIEVED IN THIS SESSION

Four WebSearch calls succeeded; all WebFetch attempts were blocked. Links surfaced (content of
the underlying documents was **not** readable):

- [ENUN Cask: A success history — PATRAM/INMM](https://resources.inmm.org/patram-proceedings/enun-cask-success-history) *(blocked)*
- [Paper 19-A-1203 PATRAM — ENUN Cask](https://resources.inmm.org/system/files/patram_proceedings/2019/a1203_1.pdf) *(blocked)*
- [ENSA awards a license for a cask for fuel with a high burnup level — SEPI](https://www.sepi.es/en/press-room/news/ensa-awards-license-cask-fuel-high-burnup-level) *(blocked)*
- [ENSA sends its second ENUN 32P to Almaraz — SEPI](https://www.sepi.es/en/press-room/news/ensa-sends-its-second-container-enun-32p-almaraz-nuclear-power-station) *(blocked)*
- [Ensa receives the Certificate of Compliance of the ENUN 24P cask](https://www.ensa.es/ensa-receives-the-certificate-of-compliance-of-the-enun-24p-cask-in-spain/)
- [ENSA — Equipos Nucleares S.A. S.M.E. (Cedinox technical profile, PDF)](https://www.cedinox.es/export/sites/cedinox/.galleries/publicaciones-tecnicas/26.ENSA-Equipos-Nucleares-S.A.-S.M.E-English.pdf)
- [New cask for China — Nuclear Engineering International](https://www.neimagazine.com/features/featurenew-cask-for-china-6034792/) *(blocked)*
- [Historia y éxito del primer contenedor ENSA-DPT — Revista Nuclear España (PDF)](https://www.revistanuclear.es/wp-content/uploads/hemeroteca/378/NE378-07.pdf)
- [Ensa delivers first ENUN 52B dual-purpose cask to Garoña — Foro Nuclear](https://www.foronuclear.org/en/updates/news/ensa-has-delivered-to-garona-npp-the-first-enun-52b-dual-purpose-spent-fuel-cask/)
- [Demonstration of the Structural Performance of Ensa's ENUN 52B — PATRAM](http://resources.inmm.org/patram-proceedings/demonstration-structural-performance-ensas-enun-52b-range-impact-scenarios)
- [USEC to Sell NAC International to Hitachi Zosen — BusinessWire](https://www.businesswire.com/news/home/20130124006391/en/USEC-to-Sell-NAC-International-to-Hitachi-Zosen) *(blocked)*
- [USEC to Sell NAC International to Hitachi Zosen — Centrus IR](https://investors.centrusenergy.com/news-releases/news-release-details/usec-sell-nac-international-hitachi-zosen)
- [Centrus/USEC SEC filing (purchase price and working capital adjustment)](https://centrusenergy.gcs-web.com/static-files/9febba7c-1bb3-48c2-94ce-2ef742450ed7)
- [Hitz Holdings U.S.A. Inc. Acquires All of the Stock of NAC International — NAC](https://www.nacintl.com/newsroom/nac-news/hitz-holdings-u-s-a-inc-acquires-all-of-the-stock-of-nac-international-inc-from-usec-inc) *(blocked)*
- [Hitachi Zosen buys NAC International — World Nuclear News](https://www.world-nuclear-news.org/Articles/Hitachi-Zosen-buys-NAC-International) *(blocked)*
- [Tepco, Hitachi create JV to produce used fuel casks — World Nuclear News](https://www.world-nuclear-news.org/Articles/Tepco,-Hitachi-create-JV-to-produce-used-fuel-cask) *(blocked — headline only, DO NOT CITE)*
- [Hitachi Zosen M&A summary — Mergr](https://mergr.com/hitachi-zosen-acquisitions) *(T4)*
- [NAC International acquires Philotechnics — ANS Nuclear Newswire](https://www.ans.org/news/article-4648/nac-international-acquires-philotechnics/) *(blocked)*
- [ENSA moves registered office from Madrid to Cantabria — El Periódico de la Energía](https://elperiodicodelaenergia.com/ensa-la-empresa-de-equipos-nucleares-traslada-su-sede-social-desde-madrid-a-cantabria/)
- [ENSA suffers heavy losses after plant incident in Cantabria — eldiario.es](https://www.eldiario.es/economia/empresa-estatal-equipos-nucleares-sufre-perdidas-millonarias-siniestro-planta-cantabria_1_10452134.html)
- [SEPI — Wikipedia](https://en.wikipedia.org/wiki/Sociedad_Estatal_de_Participaciones_Industriales) *(blocked)*
- [Equipos Nucleares — LinkedIn](https://es.linkedin.com/company/equipos-nucleares-s.a.) *(T4, headcount)*
- [Equipos Nucleares — RocketReach](https://rocketreach.co/equipos-nucleares-sa-sme-ensa-profile_b5ce1482f42e090c) *(T4, revenue figure — UNRELIABLE, not used)*
