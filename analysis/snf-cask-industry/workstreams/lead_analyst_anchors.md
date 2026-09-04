# LEAD ANALYST INDEPENDENT ANCHOR SET
Gathered by the synthesis lead BEFORE reading workstream output, to act as an
independent check. Any workstream figure that contradicts these must be
reconciled explicitly.

## TOOLING / EVIDENCE CONSTRAINT (must appear in final report)
- WebFetch and curl are 100% blocked by organization egress policy (HTTP 403 at the
  gateway) for ALL domains tested, including nrc.gov, gao.gov, eia.gov, energy.gov,
  osti.gov, iaea.org, ecfr.gov, federalregister.gov, sec.gov, patents.google.com,
  courtlistener, and even wikipedia.org.
- CONSEQUENCE: NO primary document was read in full by any agent in this study.
  All "Tier 1" content reached us as search-engine SUMMARIES of those documents.
- WebSearch works. Session cap was hit at 200/200, then raised to 3000 via
  .claude/settings.json env CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION (took effect live).
- Therefore the highest source grade honestly available in this study is
  "Tier 1 content via Tier 3 channel". The report must say so plainly and must NOT
  claim primary-source verification.

## ANCHOR FACTS (lead analyst, independently searched)

### US installed base and flow — the load-bearing numbers
| Metric | Value | As of | Code | Source / channel |
|---|---|---|---|---|
| Commercial SNF canisters/casks in dry storage, US | 3,862 | 31 Dec 2022 | [F] | NWTRB / PNNL-33938 inventory, via search summary |
| Canisters loaded per year, US | ~150-200 | recent yrs | [F] | NWTRB fact sheet, via search summary |
| Casks/canisters loaded, US | >2,300 | 1 Aug 2016 | [F] | NRC/DOE, via search summary |
| Projected US total | ~4,500 | 2025 | [E] | projection quoted in same source |
| Annual growth rate implied 2016->2022 | (3862-2300)/6.4yr = 244/yr | | [I] | arithmetic; NOTE conflicts with the 150-200/yr figure - RECONCILE |
| Share of US commercial SNF in dry storage | ~27% (18,112 MTU) | ~2017-19 vintage | [F] | via search summary; vintage uncertain, likely understates 2026 |
| US commercial SNF accumulation | ~2,000 MTHM/yr | current | [F] | NWTRB |
| ISFSIs licensed by NRC | 82, in 36 states | recent | [F] | NRC via search summary |
| Distinct certified dry-storage system types, US | >25 | recent | [F] | NWTRB |

**FLAGGED INCONSISTENCY #1:** 150-200 canisters/yr (NWTRB) vs 244/yr implied by the
2016->2022 installed-base delta. Both cannot be right. Possible causes: the 2,300
figure counts only some systems; the 3,862 figure includes DOE/non-commercial or
GTCC canisters; or loading rate rose then fell. MUST be resolved before the market
model is anchored, because global market size scales off it.

### Pricing — first-pass benchmarks (all need inflation adjustment and scope check)
| Item | Value | Vintage | Code | Note |
|---|---|---|---|---|
| Purchase + load + deploy one dry cask | ~$1.3m | ~2014 | [F] | Stanford/EPRI-derived, via summary |
| Cask hardware only | ~$1.0m | ~2014 | [F] | same |
| Loading cost per cask | ~$0.3-0.5m | 2010-2014 | [F] | sources differ 0.3 vs 0.5 |
| Build an ISFSI pad/facility | ~$25m | ~2014 | [F] | |
| Annual ISFSI operating cost | ~$1m/yr | ~2014 | [F] | |
| EPRI: move all >5yr fuel to dry storage | $3.6bn | Nov 2010 | [F] | |
SCOPE WARNING: "cask" here = canister + overpack, US style. Not comparable to a
European reusable metal DPC, which is a different and much more expensive object.

### Supply side
| Fact | Code | Source |
|---|---|---|
| Siempelkamp has produced >400 CASTOR cask bodies to date | [M] | Siempelkamp website (Tier 3, company claim) |
| GNS is the CASTOR licence and trademark holder; Siempelkamp manufactures the DCI body | [F] | Siempelkamp website |
| => Germany's flagship product already runs a design-owner / contract-foundry split | [I] | lead analyst inference - STRUCTURALLY IMPORTANT for the client's question |
| GNS production capacity "increased to 80 casks per year" | [M] | via summary; unverified, looks high vs German demand - CHALLENGE THIS |
| CONSTOR is Type B(U); >300 built for Bulgaria and Lithuania | [F] | via WS8 |
| Orano 2024 group revenue | EUR 5,874m (+23.0% LFL vs EUR 4,775m 2023) | [F] | Orano Annual Activity Report 2024 |
| Orano NPS = cask design/manufacture + ~5,000 logistics ops/yr | [F] | Orano AAR 2024 |
| Orano inaugurated "TN Eagle" factory, Cherbourg, for new-gen transport/storage packaging | [F] | Orano AAR 2024 - NEW CAPACITY, material to footprint analysis |
| TN Americas has a US production facility (TNF) making dry storage containers | [F] | Orano AAR 2024 |
| Holtec headcount | ~1,374 (2024), ~1,504 (2025), ~1,511 (Mar 2026) | [E] | Revelio/Zippia scrapers, Tier 4 - treat as indicative only |
| Holtec revenue estimates | $240m (Zippia) vs $1.1bn (Datanyze) vs $1.4bn (ZoomInfo) vs $100-500m (Owler) | [E] | ALL Tier 4 and mutually contradictory - a ~6x spread |

**FLAGGED INCONSISTENCY #2:** Holtec revenue estimates span $240m to $1.4bn across
Tier 4 aggregators. None is usable. The Holtec Nuclear Corp Form S-1 (SEC CIK
0002104277) is the only credible resolution. This matters because Holtec market
share and the entire "who captures margin" conclusion depend on it.

### IP / legal
| Fact | Code | Note |
|---|---|---|
| Metamic-HT is a Holtec-proprietary Al metal-matrix composite (nano-alumina + B4C), NRC-qualified c.2008/09 for combined structural + criticality-control duty; sole basket material in MPC-37/MPC-89 | [F] | The one clearly identified hard IP asset in the industry |
| Metamic-HT patent number | UNRESOLVED - sources give US 8,232,373 vs US 8,158,962; a continuation chain 8,323,373 -> 8,961,647 -> 10,202,674 -> 10,676,805 -> 12,226,829 is suggested but assignee unconfirmed | [I] | DO NOT CITE a number downstream |
| Holtec v. NAC International + Charles Pennington: real, TRADE SECRET not patent; ex-Holtec VP Business Development joined NAC; filed NJ Superior, removed to D.N.J.; transfer to N.D. Ga. denied; disposition unknown | [F] | Only confirmed inter-vendor IP action found |
| "Holtec v. Transnuclear" | NOT FOUND - treat as unsubstantiated | [I] | |
| GNS CONSTOR -> Izhorskiye Zavody licence | UNSUBSTANTIATED - could not confirm | [I] | Do not assert |
| CoCs 1021/1027 recorded as "Transnuclear, Inc., now TN Americas LLC" | [F] | A RENAME within a corporate family - NOT evidence a CoC transfers to an unrelated third party. Legal rule still to be established. |
| Known CoC numbers seen: 1004, 1014 (HI-STORM 100), 1021, 1025, 1026 (Westinghouse FuelSolutions), 1027, 1031 (NAC MAGNASTOR), 1040, 1042 | [F] | partial list |

## STANDING CHALLENGES TO PUT TO EVERY WORKSTREAM
1. Reconcile the US annual loading rate (150-200 vs 244 implied). Global model must not be built until this is settled.
2. Never compare a US canister-system price to a European metal DPC price without saying they are different objects.
3. Transport casks are REUSABLE fleet assets; storage overpacks+canisters are CONSUMABLES. Unit counts must never be summed across the two.
4. Any market-size number must be reconcilable to: units x price. If a Tier 4 report says $3.7bn, test it against ~200-400 units/yr globally x ~$1-2m = $0.2-0.8bn hardware. A large gap means the Tier 4 number includes services/ISFSI/lifecycle or is simply wrong.
5. Holtec revenue must come from the S-1, not from scrapers.
