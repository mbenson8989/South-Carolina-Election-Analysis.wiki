# South Carolina 2022 vs 2026 Governor Race: ΔG Method (proxy version)

> **PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).** South Carolina voters do not register by party (scvotes.gov: "South Carolina does not have registration by party. In primaries, you can vote in only one party's primary."). Everywhere these pages use a registration share, it is **P** = Democratic governor-primary votes ÷ (Democratic + Republican governor-primary votes) in that year's June statewide primary. **2026 status: certified, not unofficial.** The SC State Board of Canvassers certified the 2026 General Election on Nov 11, 2026, and recertified it the same day after amended Calhoun County totals. The 2026 figures are SEC results version 386661 (11/10/2026 5:20 PM EST), posted after Calhoun's amended upload (11/10/2026 5:17 PM EST). 2022 figures are certified SEC results. Governor race only. Votes are votes for the Democratic candidate, not a count of Democrats. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). It began with her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki). That audit is where the ΔG method and the reverse step come from. This wiki applies the same arithmetic to all 46 South Carolina counties. Because South Carolina has no party registration, it uses one substitution, the primary-ballot proxy, chosen by Morissa on Nov 19, 2026. Data: South Carolina Election Commission (SEC) results files ([enr-scvotes.org](https://www.enr-scvotes.org/SC/)). Population comes from the U.S. Census Bureau. Compiled Nov 19, 2026. Code and data: [South-Carolina-Election-Analysis](https://github.com/mbenson8989/South-Carolina-Election-Analysis).

## Pages

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method started
2. [Bottom-Up Reverse Math](Reverse-Math): Allendale → the six largest counties → all 46 counties, then solved backward for implied extra votes
3. [Locked South Carolina Formula](Locked-South-Carolina-Formula): the equation, the proxy, a blank template, and the SC-only constants
4. [Floor and Ceiling Counties](Floor-and-Ceiling): the floor and ceiling counties, regional constants, and the counties narrowed out of the fit
5. [Graphs](Graphs): slope chart, ΔG by population, the ΔS and ΔP components, forward fit, regional fits, and the over-ballot check

## Statewide at a glance

| Measure | 2022 | 2026 | Change |
|---|---|---|---|
| Democratic governor-primary votes (June) | 181,590 | 371,993 | +190,403 |
| Republican governor-primary votes (June) | 368,005 | 472,956 | +104,951 |
| **P** proxy: Dem share of governor-primary votes | 33.04% | 44.03% | +10.98 pts |
| Democratic governor votes | 692,691 | 960,534 | +267,843 |
| Total ballots cast | 1,718,626 | 2,054,835 | +336,209 |
| **S**: Dem share of ballots cast | 40.30% | 46.75% | +6.44 pts |
| **G** = S − P | +7.26 | +2.72 | ΔG −4.54 |

## County results in brief

- **The Democratic share of ballots (S) rose in all 46 counties.** County ΔS ranges from +0.01 (Charleston) to +10.85 (Chester), with a median of +7.25. Democratic governor votes and total ballots both rose in every county.
- **The proxy moved far more than S.** The proxy P rose in 34 counties and fell in 12, ranging from −17.74 (Lee) to +27.08 (Kershaw). Democratic primary votes roughly doubled statewide (+105%), while Republican primary votes rose +29%.
- **ΔG is almost entirely the proxy change.** Across counties, ΔG = −1.019 × ΔP + 7.07 (R² 0.96). ΔG rose in 21 counties and fell in 25. The county median is −1.26 (range −18.66 Kershaw to +27.47 Allendale).
- **Ceiling counties** (largest ΔG): Allendale (+27.47), Lee (+24.61), Barnwell (+19.51), Bamberg (+16.36), Williamsburg (+14.02). **Floor counties** (most Republican baseline, lowest 2022 proxy share): Cherokee (9.91%), Oconee (10.50%), Pickens (10.84%), Horry (10.91%), Anderson (13.25%). See [Floor and Ceiling Counties](Floor-and-Ceiling).
- **Residual step:** only 4 counties lost Democratic primary voters (Dillon, Hampton, Lee, Allendale), so only they run the residual step. Their residuals are Dillon +7.45, Hampton +5.19, Lee +6.87, Allendale +9.86. The other 42 are non-loss counties: raw numbers only.
- **Solved backward (hypothesis):** implied extra votes sum to 129,836 across the 46 counties (132,334 on pooled statewide numbers). The proxy share **rose** statewide, so there is no registration-loss offset to cover. See [Bottom-Up Reverse Math](Reverse-Math).
- **SC-only constants** (G = m × P/100 + b, 46 counties): 2022 m = −59.93, b = +24.03 (R² 0.88); 2026 m = −42.80, b = +20.35 (R² 0.81). No other state's constant is used. See [Locked South Carolina Formula](Locked-South-Carolina-Formula).
- **Over-ballot check (Texas-style):** in both years, no county has Democratic + Republican governor votes above ballots cast, and no county has total governor votes above ballots cast. The closest margin is Allendale, with 97 votes to spare (2022) and 89 (2026).

## Verification: two independent passes over the raw SEC files

- **Pass A** parsed the SEC state-level `detail.xml` file for each of the 4 elections (2022 and 2026 general, 2022 and 2026 primary) with an XML parser.
- **Pass B** used separate code on different files: each county's own SEC results site (46 counties × 4 elections). Votes came from `summary.csv`; registered voters and ballots came from the county's `detail.xml` turnout element, read with regex. Where a county file isn't served, Pass B fell back to that county's `detail.txt` (Clarendon 2022 general, Abbeville 2022 primary) or its `detail.xml` (Lee 2026 primary).
- **Result:** 828 figure comparisons (46 counties × 18 figures). **827 matched, 1 mismatched.** Every figure used in a calculation (46 × 17 = 782) matched in both passes.
- **The one mismatch is a registered-voter count that no calculation uses.** Clarendon's 2022 registered voters read 22,043 in the SEC state files (`detail.xml` and `status.json`). The county's later results-site version (319025) reads 21,942, and its earlier version (313514) reads 0. These pages show the state-file figure.
- **Other notes on the raw files:** the 2022 state `detail.xml` header lists 3,379,089 registered voters, while its 46 county rows add up to 3,379,129 (40 more). The 2026 state `summary.csv` lists 72 as "ballots cast" on its first governor row, where every other row reads 2,054,835. Kershaw's county `summary.csv` lists 0 ballots cast, so Pass B takes Kershaw's ballots from its `detail.xml` (22,600 and 26,092, which match Pass A). Statewide 2026 ballots, 2,054,835, match the SEC certification release.

## Read this before using the numbers

- **The proxy is not registration.** Primary ballots measure which primary voters chose in one June election. South Carolina primaries are open, so a voter picks a ballot each time. A competitive race in one party pulls voters into that primary. In 2022 the incumbent governor won the Republican primary with 83.3% of the vote, while five candidates contested the Democratic primary. In 2026 the seat was open, with seven names on the Republican primary ballot and three on the Democratic. Swings in P of 10 to 27 points in a few years are proxy behavior, not voters re-registering.
- **Lee and Allendale are ceiling counties because their proxy share fell 17.7 and 17.6 points.** Their Democratic share of ballots rose about as much as the state's did (Lee +6.87, Allendale +9.86; state median +7.25).
- **A residual is not evidence of altered votes.** Candidate choice, crossover voting, turnout and primary competitiveness all move these numbers. The arithmetic cannot separate them.

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Locked South Carolina Formula](Locked-South-Carolina-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
