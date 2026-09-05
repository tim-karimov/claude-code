# REVIEW AGENT E — SOURCE QUALITY REVIEW
Performed by the synthesis lead. Assesses the evidentiary grade of the whole study.

## 1. THE GOVERNING FINDING — AND IT IS SEVERE

**No primary document was read in full at any point in this study, by any agent.**

The session's egress policy returned HTTP 403 at the gateway for every attempt to
retrieve a document directly (WebFetch and curl alike), across every domain tested:
nrc.gov, ecfr.gov, federalregister.gov, gao.gov, eia.gov, energy.gov, osti.gov,
nwtrb.gov, iaea.org, world-nuclear.org, sec.gov, patents.google.com, espacenet,
courtlistener, justia, businesswire, and even wikipedia.org. This was confirmed as an
organisation policy denial by the proxy's own status endpoint, not a transient fault,
and the proxy README directs that such denials be reported rather than routed around.

WebSearch remained available throughout and DOES surface text from those same
documents. Every figure in this study coded Tier 1 therefore has the following
provenance:

    Tier 1 DOCUMENT  ->  search-engine index  ->  search-result summary  ->  analyst

**The correct description of the study's top source grade is "Tier 1 content received
through a Tier 3 channel."** It is not primary-source verification. The distinction
matters in three specific ways:
- **Transcription risk.** A number can be correct in the source and wrong in the summary.
- **Context loss.** Footnotes, as-of dates, scope definitions and units are exactly what
  summaries drop, and they are exactly what determines whether two figures are comparable.
- **No table access.** The single documents that would have closed the largest gaps are
  tabular (DOE/PNNL *Dry Storage Cask Inventory Assessment*; 10 CFR 72.214's certificate
  list; the Holtec S-1 financial statements). Summaries do not reproduce tables.

**Consequence for the report: it must not claim primary-source verification anywhere,
and the caveat belongs in the executive section, not a footnote.**

## 2. TIER DISTRIBUTION ACROSS THE STUDY

| Tier | Definition | Weight in this study | Assessment |
|---|---|---|---|
| **T1** — regulator / government / court / company filing | NRC, DOE, NWTRB, GAO, IAEA, SEC S-1, SEPI, Orano AAR, court records | **Substantial and load-bearing** — the market model, installed base and Holtec share all rest here | Strong in substance, weakened in channel (§1) |
| **T2** — association / academic / credible industry press | EPRI, Sandia/PNNL/ORNL, ANS, NEI, INMM/PATRAM proceedings, NEI Magazine | Well used, especially for technology and installed base | Appropriate |
| **T3** — press release / trade media / company website | Holtec, GNS, Siempelkamp, Orano, NAC, Kanadevia releases | Heavy use for installed base and capacity | **The main risk area — see §3** |
| **T4** — unverified market aggregator | openPR, datahorizzon, MarketsandMarkets-type | **Correctly quarantined** — used only as an outer bound and explicitly refuted | Handled well |

**Verdict on T4 handling: exemplary.** WS1 did not merely decline the aggregators'
$2.3-2.4bn figures; it refuted them arithmetically ($2.4bn / 400 systems = $6.0m per
system, ~2.9x the highest credible delivered price) and explained the gap as scope
rather than volume. This is the correct treatment and should be preserved in the report.

## 3. THE STRUCTURAL WEAKNESS: [M] CLAIMS DOING [F] WORK

The installed-base and capacity layer of this study rests substantially on
**manufacturer self-reports**, because no independent register is publicly accessible.
These are all [M], Tier 3, and none is independently auditable:

| Claim | Company | Why it matters |
|---|---|---|
| "1,500th system loaded" (Callaway, Mar 2021) | Holtec | Anchors Holtec cumulative installed base |
| "~75% of the US dry storage market" | Holtec | The headline market-share number |
| "1,500 dry storage containers loaded worldwide" | Orano | Anchors Orano installed base; undated |
| "236 MAGNASTOR systems loaded" (Nov 2024) | NAC | Sole basis for NAC's annual run-rate |
| ">1,800 casks loaded worldwide" / ">1,400 in Germany" | GNS | Conflicts with a ~1,020 German SNF figure |
| "production capacity increased to 80 casks/year" | GNS | Looks high against German demand |
| ">400 CASTOR bodies produced" | Siempelkamp | |
| "120 canisters / ~50 casks per year" | Kanadevia Ariake | Load-bearing for the capacity-vs-demand argument |
| "up to 30 packages/yr" | Orano Cherbourg | Same |

**Two specific hazards:**
1. **Scope mixing.** GNS's counts appear to combine SNF casks, vitrified-HLW casks and
   research-reactor casks. Summing them against a US SNF-only count is an error, and the
   ~1,020 vs >1,400 German discrepancy is almost certainly this. Must be adjudicated, not averaged.
2. **Marketing vintage.** "1,500th system" and "1,500 containers loaded" are round
   milestone numbers of the kind that persist unchanged on websites for years. Undated
   milestone claims should not be differenced to derive run-rates without saying so.

## 4. WHERE THE EVIDENCE IS GENUINELY STRONG

Not everything is caveated. These conclusions rest on multiple independent routes and
would survive a primary-source audit:

- **US installed base ~4,460-4,600 (end-2025).** Reconciled two ways — regulator-side
  cumulative counts and vendor-side claimed deliveries — agreeing to ~3%.
- **Holtec's ~74-75% share of US annual loadings.** Three independent framings converge:
  149/202 systems from the S-1 [T1]; 70 of 94 operating reactors [T1]; the company's own
  ~75% claim. Convergence across a derived figure, a count and a claim is strong.
- **The 2056 installed-base projection.** WS1's bottom-up model reaches ~11,065 casks by
  2056; Sandia independently states >11,000 by 2060. Independent method, independent source.
- **The design-owner / fabricator split.** Rests on a direct quotation from Siempelkamp
  (that GNS is "the licence and trademark holder") and a parallel one from Kanadevia about
  NAC. Two companies, two countries, same structure, stated in their own words against
  their own interest in being seen as mere subcontractors.
- **The value-capture conclusion.** Supported by structural argument AND the GNS/Siempelkamp
  natural experiment AND Holtec's disclosed 34.6% gross margin.

## 5. CONCLUSIONS RANKED BY EVIDENTIARY GRADE

| Conclusion | Grade | Basis |
|---|---|---|
| Value accrues to the licence-owning integrated OEM, not the fabricator | **A-** | Multiple independent routes incl. a natural experiment |
| Holtec dominates US flow at ~74% | **A-** | Three converging T1 framings |
| Market is ~$1.2bn, far below aggregator claims | **B+** | Bottom-up, triangulated, aggregators arithmetically refuted; ASP still ±30% |
| US installed base and loading rate | **B+** | Two independent reconciliations |
| Regulatory approval is the binding barrier, not manufacturing | **B** | Strong structural logic; the quantified timelines are [E] |
| Minimum efficient scale ~45-50 units/yr | **B-** | Internally rigorous but built on [E] capex and an [E] ASP |
| Unit-economics margins by value-chain position | **C+** | Bottom-up [E] stacks; input prices unsourced; one internal contradiction (ENSA) |
| Global installed base outside the US | **C** | Mostly [I] country-by-country inference, low confidence flags throughout |
| Licensing/JV commercial terms (royalties, splits) | **D** | Essentially no precedent disclosed terms were obtained; any range is constructed |

## 6. REQUIREMENTS ON THE FINAL REPORT
1. State the channel limitation prominently, in the executive section.
2. Never present an [M] claim as an [F] fact; keep the codes visible in exhibits.
3. Adjudicate — do not average — the GNS German installed-base conflict.
4. Present licensing/JV commercial terms explicitly as CONSTRUCTED, not observed.
5. Keep the T4 refutation visible; it is a strength of the work.
6. Carry a named diligence list of the specific documents that would close each gap.
