# South Carolina 2022 vs 2026 Governor Race: ΔG Method

> **PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).** **\*2026 figures are unofficial.** Governor race only; these pages measure a pattern and make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP), from her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki). Same arithmetic, all 46 South Carolina counties, with one substitution: South Carolina has no party registration, so the Democratic primary-ballot share stands in for registration share. Data: South Carolina Election Commission (SEC) results files; population from the Census Bureau. Compiled Nov 19, 2026. Code and data: [South-Carolina-Election-Analysis](https://github.com/mbenson8989/South-Carolina-Election-Analysis).

## Contents

New here? Read the [README: Start Here](README) first.

Start with the Cedar County audit in Nebraska, where the method began.

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method started
2. [Floor and Ceiling Counties](Floor-and-Ceiling): floor and ceiling counties, regional constants, narrowed-out counties, over-ballot check
3. [Bottom-Up Reverse Math](Reverse-Math): Allendale → the six largest counties → all 46 counties, solved backward for implied extra votes
4. [Locked South Carolina Formula](Locked-South-Carolina-Formula): the equation, the proxy, a blank template, the SC-only constants
5. [Graphs](Graphs): eight charts
6. [South Carolina County PDF Information](South-Carolina-County-PDF-Information): the 46-county data PDF and what its columns mean

## Statewide at a glance

*PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).*

| Measure | 2022 | 2026\* | Change |
|---|---|---|---|
| Democratic governor-primary votes (June) | 181,590 | 371,993 | +190,403 |
| Republican governor-primary votes (June) | 368,005 | 472,956 | +104,951 |
| **P**, proxy Dem share of primary votes | 33.04% | 44.03% | +10.98 pts |
| Democratic governor votes | 692,691 | 960,534\* | +267,843\* |
| Total ballots cast | 1,718,626 | 2,054,835\* | +336,209\* |
| **S**, Dem share of ballots | 40.30% | 46.75%\* | +6.44 pts\* |
| **G** = S − P | +7.26 | +2.72\* | ΔG −4.54\* |

- **S rose in all 46 counties** (ΔS +0.01 Charleston to +10.85 Chester, median +7.25\*). Democratic governor votes and ballots rose in every county.
- **The proxy moved far more than S.** P rose in 34 counties and fell in 12 (−17.74 Lee to +27.08 Kershaw). Democratic primary votes rose +105%, Republican +29%.
- **ΔG is almost entirely the proxy change:** ΔG = −1.019 × ΔP + 7.07\* (R² 0.96). ΔG rose in 21 counties and fell in 25; median −1.26\* (range −18.66 Kershaw to +27.47 Allendale).
- **Ceiling:** Allendale +27.47\*, Lee +24.61\*, Barnwell +19.51\*, Bamberg +16.36\*, Williamsburg +14.02\*. **Floor** (lowest 2022 P): Cherokee 9.91%, Oconee 10.50%, Pickens 10.84%, Horry 10.91%, Anderson 13.25%. Details: [Floor and Ceiling Counties](Floor-and-Ceiling).
- **Residual step** (Democratic primary votes fell): Dillon +7.45\*, Hampton +5.19\*, Lee +6.87\*, Allendale +9.86\*. The other 42 counties get raw numbers only.
- **Implied extra votes (hypothesis):** 129,836\* summed over counties, 132,334\* pooled. No offset need, because P rose statewide. Details: [Bottom-Up Reverse Math](Reverse-Math).
- **SC-only constants** (G = m × P/100 + b): 2022 m = −59.93, b = +24.03 (R² 0.88); 2026\* m = −42.80, b = +20.35 (R² 0.81). Details: [Locked South Carolina Formula](Locked-South-Carolina-Formula).
- **Over-ballot check:** no county has Dem + Rep (or all governor votes) above ballots cast in either year. Closest: Allendale, 97 votes (2022) and 89\* (2026).

## About the data

**The proxy.** South Carolina voters do not register by party. scvotes.gov: "South Carolina does not have registration by party. In primaries, you can vote in only one party's primary." Everywhere these pages use a registration share, it is **P** = Democratic governor-primary votes ÷ (Democratic + Republican governor-primary votes) in that year's June statewide primary. Morissa chose this proxy on Nov 19, 2026. The full definition and denominator choice are on [Locked South Carolina Formula](Locked-South-Carolina-Formula#the-proxy-p).

**Sources and versions.** \*2026 figures are unofficial and are marked \*. They come from SEC results-site election 127300, version 386661 (timestamp 11/10/2026 5:20 PM EST). 2022 figures come from election 115412, version 313728. Primaries come from elections 114143 (2022) and 126294 (2026). Population (sort order only) is from the Census Bureau's Vintage 2025 estimates. Every source URL is listed on [Floor and Ceiling Counties](Floor-and-Ceiling#data-sources).

**Read this before using the numbers.**
- **The proxy is not registration.** South Carolina primaries are open, and a competitive race pulls voters into one party's primary. In 2022 the incumbent won the Republican primary with 83.3%, while five candidates contested the Democratic primary. In 2026 the seat was open, with seven names on the Republican ballot and three on the Democratic. P swings of 10 to 27 points are proxy behavior, not re-registration.
- **Lee and Allendale are ceiling counties because P fell 17.7 and 17.6 points.** Their ΔS (Lee +6.87\*, Allendale +9.86\*) is close to the state median (+7.25\*).
- **A residual is not evidence of altered votes.** Candidate choice, crossover voting, turnout and primary competitiveness all move these numbers.

## Verification

Two independent passes ran over the raw SEC files for 4 elections (2022 and 2026 general, 2022 and 2026 primary):

- **Pass A** read the SEC state-level `detail.xml` files with an XML parser.
- **Pass B** used separate code on each county's own SEC results files. Votes came from `summary.csv`. Registered voters and ballots came from the county `detail.xml` turnout element, read with regex. Pass B fell back to `detail.txt` for Clarendon (2022 general) and Abbeville (2022 primary), and to `detail.xml` for Lee (2026 primary).

| Result | Count |
|---|---|
| Figure comparisons (46 counties × 18 figures) | 828 |
| Matched | 827 |
| Mismatched | 1 |
| Figures used in a calculation, matched | 782 of 782 |

The one mismatch is Clarendon's 2022 registered voters, a figure no calculation uses. The SEC state files (`detail.xml` and `status.json`) read 22,043. The county site reads 21,942 in version 319025 and 0 in version 313514. These pages use the state-file figure.

Other quirks in the raw files:
- The 2022 state `detail.xml` header lists 3,379,089 registered voters, but its county rows add up to 3,379,129.
- The 2026 state `summary.csv` lists 72 as "ballots cast" on one governor row, where the other rows read 2,054,835.
- Kershaw's county `summary.csv` lists 0 ballots cast, so Pass B took Kershaw's ballots from its `detail.xml`: 22,600 and 26,092, matching Pass A.

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Locked South Carolina Formula](Locked-South-Carolina-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
