# WS8 — IP, LICENSING AND REGULATORY BARRIERS (SNF CASK INDUSTRY)

## ⚠️ STATUS: BLOCKED / INCOMPLETE — DO NOT USE AS A FINISHED WORKSTREAM

This workstream could **not** be executed. Two hard tool constraints hit simultaneously:

1. **WebFetch: 100% egress-blocked by organization policy.** Every domain attempted returned
   `EGRESS_BLOCKED` / `connect_rejected`: `patents.google.com`, `patents.justia.com`,
   `worldwide.espacenet.com`, `freepatentsonline.com`, `image-ppubs.uspto.gov`,
   `api.patentsview.org`, `www.nrc.gov`, `www.ecfr.gov`, `www.sec.gov`,
   `holtecinternational.com`, `en.wikipedia.org`. Direct `curl` through the agent proxy
   returns `CONNECT tunnel failed, 403 — connect_rejected (organization policy)`.
   **No primary-source document could be retrieved.**
2. **WebSearch: session-wide budget exhausted (200/200)** after 7 of my searches. The budget is
   shared across the multi-agent session; it was consumed by other workstreams.
   Remaining searches returned: *"this session has used its web search budget."*

The brief called for 35–60 searches/fetches against USPTO/Espacenet, NRC ADAMS, 10 CFR 72.214,
NRC fee schedules, BAM/ASNR/ONR/CNSC/NRA/KINS/NNSA, litigation dockets and Part 810 rulings.
**Approximately 6% of that was achievable.** Per house rules ("never invent a patent number, case
name, or agreement") the rest is left explicitly blank rather than filled.

**To unblock:** raise `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`, and allowlist at minimum
`nrc.gov`, `ecfr.gov`, `federalregister.gov`, `sec.gov`, `patents.google.com`,
`worldwide.espacenet.com`, `courtlistener.com`, `iaea.org`, `bam.de`, `oecd-nea.org`,
`world-nuclear-news.org`.

---

## 1. VERIFIED FINDINGS (the complete set obtained)

Coding: [F] fact from a retrieved source · [E] estimate · [I] inference · [M] modelled.
Source tiers: T1 = regulator/court/company filing primary · T2 = trade press/technical paper ·
T3 = secondary aggregator · T4 = unverified snippet.

### 1.1 Neutron absorber / fuel basket IP — Holtec

| Item | Finding | Code | Tier | Source |
|---|---|---|---|---|
| Metamic-HT ownership | Holtec **proprietary** Al-matrix metal-matrix composite; nano-particle alumina + boron carbide dispersoid on Al grain boundaries. **Brief's premise confirmed.** | [F] | T2 | Holtec/NRC material qualification programme doc `ML082750328` (surfaced in search; not retrievable) |
| Dual function | Qualified as **both** structural (load-bearing basket) and criticality-control material — the first nanotech material to gain USNRC approval in that dual role | [F] | T2 | Holtec technical page + NRC `ML13079A685` |
| NRC approval date | ca. **2008** (approval) / **2009** (licensed for basket use) — two snippets disagree by one year; **unresolved** | [F]/[E] | T2 | conflicting snippets |
| Core patent | **US 8,232,373 B2** cited by Holtec as the Metamic-HT dispersoid patent | [F] | T4 | search snippet — **grant number not independently confirmed; a second snippet cited US 8,158,962 for the same subject matter. DO NOT CITE EITHER UNTIL VERIFIED.** |
| Related family | "Atomized picoscale composite aluminum alloy and method thereof" — USPTO print URLs seen for **8,323,373 · 8,961,647 · 10,202,674 · 10,676,805 · 12,226,829** | [F] | T4 | USPTO `downloadPdf` URLs in search results only; **titles/assignee/claims unverified** |
| Continuation pattern | The 2012→2025 grant spread on one title indicates a **long continuation chain** — a deliberate strategy to keep a live pending application against the same disclosure. Materially extends effective coverage beyond any single expiry. | [I] | — | — |
| Other Holtec-adjacent filings seen | `US20150336204A1` "Joining process for neutron absorbing materials"; `EP4042451A1` "Nuclear waste cask with impact protection"; `US 11,569,001` "Autonomous self-powered system for removing thermal energy…"; `US 12,080,440 B2` (appeared in USPTO Official Gazette wk36/2024) | [F] | T4 | assignees **not confirmed** for any of these |

**Not obtained:** family counts by assignee, priority dates, jurisdictional coverage, expiry
dates, or any portfolio for Orano TN / TN International, GNS, NAC, MHI, Hitachi Zosen, Kobe Steel,
ENSA, Doosan, Rosatom. **The patent-landscape-by-assignee table cannot be built.**

### 1.2 Litigation

| Case | Finding | Code | Tier |
|---|---|---|---|
| **Holtec International v. NAC International, Inc.** (+ Charles Pennington) | **Real and confirmed.** Trade-secret misappropriation, not patent. Pennington was Holtec **VP of Business Development**, resigned, joined NAC. Holtec alleged disclosure of confidential **pricing and business strategy**, breach of duty of loyalty and confidentiality. Filed Superior Court of New Jersey → removed to **D.N.J.** → defendants' motion to transfer to **N.D. Ga.** (NAC's home) **denied**. Outcome/disposition **not obtained**. | [F] | T3 |
| **Holtec International et al v. State of New York** | **No. 7:24-cv-02929 (S.D.N.Y.)** — active docket. Subject matter (almost certainly the Indian Point decommissioning/discharge dispute, **not** cask IP) **not confirmed**. | [F] | T3 |
| Holtec v. Lacey Township, NJ | Suit over denial of permission to expand cask storage — a **local land-use** barrier, distinct from NRC licensing. | [F] | T3 |
| Holtec v. Transnuclear | **Searched for, not found.** Brief asserted this exists; **unsubstantiated on this evidence.** | — | — |

**Analytically significant [I]:** the one confirmed inter-vendor IP action in this industry is a
**trade-secret/personnel** case over commercial information, **not** a patent case over cask
design. That is a genuine directional signal that the moat is held as know-how and commercial
intelligence rather than enforced through patents — but it is a single data point and cannot
carry the central judgement alone.

### 1.3 US certificates of compliance (10 CFR 72.214) — partial

Fragments only; not the full list, no docket numbers, no expiry dates.

| CoC No. | System | Holder | Note | Code |
|---|---|---|---|---|
| 1004 | Standardized NUHOMS® HSM | TN Americas LLC | initial effective **23 Jan 1995** | [F] |
| 1021 | (not identified) | Transnuclear, Inc. → **now TN Americas LLC** | | [F] |
| 1025 | NAC-MPC | NAC International | Amendment 9 | [F] |
| 1026 | (not identified) | — | initial **15 Feb 2001**; **renewed** 3 Jul 2024 | [F] |
| 1027 | (not identified) | Transnuclear → TN Americas | | [F] |
| 1031 | MAGNASTOR® | NAC International | Initial Cert Rev 3 eff. **19 Mar 2025** | [F] |
| 1040 | (not identified) | — | Initial Cert Rev 1 eff. **21 Apr 2025** | [F] |
| 1042 | NUHOMS® EOS | TN Americas LLC | initial **7 Jun 2017** | [F] |

**Useful structural observation [F]:** CoC 1021/1027 are recorded as *"Transnuclear, Inc., now TN
Americas LLC"* — i.e. the certificates survived a **corporate renaming/reorganisation** within the
same corporate family. This is *not* evidence that a CoC can be transferred to an unrelated third
party. **The actual rule under 10 CFR Part 72 Subpart L on CoC transfer was not retrieved and
remains the single most important open legal question in this workstream.**

### 1.4 Other

- **GNS CONSTOR®:** >300 casks manufactured **for Bulgaria and Lithuania**; Type B(U) compliant
  per IAEA. [F] T2. **The alleged CONSTOR manufacturing licence to Izhorskiye Zavody was
  searched for and NOT substantiated** — Izhorskiye Zavody was confirmed only as an OMZ Group
  nuclear-equipment manufacturer. **Treat the licence as unverified.**
- **Holtec HI-STORM FW:** MPC-37 (PWR) / MPC-89 (BWR), Metamic-HT basket, interchangeable welded
  MPCs. [F] T2.
- **NUREG-1536 Rev 1** "Standard Review Plan for Spent Fuel Dry Storage Systems" identified as the
  governing NRC review document — **not retrieved**, but it is the correct anchor for costing a
  US licensing campaign.

---

## 2. REQUIRED TABLES — NOT PRODUCED

All five mandated tables are **empty** and are deliberately not populated:

1. **Patent landscape by assignee** — no assignee-level data obtainable (all patent DBs blocked).
2. **Moat-component transferability ranking** — depends on the CoC-transfer rule and licensing
   precedents, neither obtained.
3. **Licensing / tech-transfer precedent table with commercial terms** — **zero** precedents
   verified. Every candidate named in the brief (Holtec Asia/L&T, Holtec–Energoatom ISF-2,
   Holtec–Hyundai E&C, Holtec–Mitsubishi, Orano TN→Japan/China, NUHOMS licensing, CASTOR→Škoda JS,
   CONSTOR→Izhorskiye, ENSA manufacturing agreements, KORAD/KHNP, CNNC, plus the AP1000→SNPTC,
   Framatome→MHI, APR1400→UAE and VVER-localisation analogues) remains **entirely unresearched**.
   No royalty rate, upfront payment, exclusivity term or improvement-ownership clause was obtained
   for **any** agreement. Inventing these would be a fabrication of the exact kind the brief bars.
4. **Regulatory pathway by country with time and cost** — the NRC 10 CFR 170 hourly review fee
   (the arithmetic base for the whole cost model) was **not retrieved**, so no [E] can be built
   with a defensible method. Nothing obtained for BAM, BASE/§6 AtG, ASNR, NRA, KINS/NSSC, NNSA,
   CNSC, ONR/DfT, or IAEA SSR-6 competent-authority validation.
5. **Export-control matrix** — **nothing** obtained on 10 CFR Part 810 generally-authorized vs
   specific-authorization destinations, EAR/ITAR treatment, Euratom, or NSG guidelines. The
   brief's assertion that Part 810 is a material constraint (esp. China/Russia) is plausible but
   **unverified here**.

## 3. THE CENTRAL JUDGEMENT — NOT DELIVERABLE

The question ("is regulatory approval a stronger barrier than manufacturing technology, and does
the operating-experience/reference-plant barrier exceed both?") requires quantified time and cost
on **both** limbs. Neither limb was quantified. The only relevant evidence obtained is the
single-data-point inference in §1.2 above. **No judgement is offered.** Any figure presented as an
answer at this stage would be invented.

## 4. HIGHEST-VALUE NEXT ACTIONS (for a re-run with restored tooling)

Ordered by information value per query:

1. **10 CFR 72 Subpart L text (§72.238 / §72.244 and the CoC amendment/transfer provisions)** —
   settles whether the certificate itself is a transferable asset. This single answer drives the
   whole transferability ranking and most of the valuation implications.
2. **NRC 10 CFR 170.20 hourly fee for the current FY** + a NUREG-1536 review-hour estimate from a
   completed SER — the two numbers needed to build the [E] cost model for a US campaign.
3. **Docket histories for two recent CoCs (1040 and the CoC 1026 renewal)** — gives real
   application→SER→72.214-rulemaking elapsed durations, i.e. the timeline column.
4. **Verify or kill US 8,232,373 vs US 8,158,962** and pull the Metamic-HT family with priority and
   expiry dates — the only identified hard patent asset in the industry.
5. **Holtec 2026 Form S-1/A (`d40440ds1a.htm`, CIK 0002104277)** — a registration statement must
   disclose material IP, material litigation, material licence agreements and export-control risk
   factors. This one document plausibly answers scope items 1, 2, 3 and 6 simultaneously and is
   the **single highest-yield target in the entire workstream.**
6. Part 810 Appendix A generally-authorized destination list.
7. CourtListener/PACER for the full *Holtec v. NAC* docket and disposition.
