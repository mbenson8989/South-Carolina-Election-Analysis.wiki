# Bottom-Up Reverse Math

> **PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).** South Carolina voters do not register by party (scvotes.gov: "South Carolina does not have registration by party. In primaries, you can vote in only one party's primary."). Everywhere these pages use a registration share, it is **P** = Democratic governor-primary votes ÷ (Democratic + Republican governor-primary votes) in that year's June statewide primary. **2026 status: certified, not unofficial.** The SC State Board of Canvassers certified the 2026 General Election on Nov 11, 2026, and recertified it the same day after amended Calhoun County totals. The 2026 figures are SEC results version 386661 (11/10/2026 5:20 PM EST), posted after Calhoun's amended upload (11/10/2026 5:17 PM EST). 2022 figures are certified SEC results. Governor race only. Votes are votes for the Democratic candidate, not a count of Democrats. These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic at three levels: one county, then the six largest, then the whole state. It is then solved backward for implied extra votes. Denominator: Democratic governor votes ÷ total ballots cast. The method comes from the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska.

## Step 1: Allendale County (the ceiling county)

| Step | Value |
|---|---|
| Democratic share of ballots (S) | 65.19% (2022: 1,234 of 1,893) → 75.05% (2026: 1,910 of 2,545): **+9.86 points** |
| Proxy P [PROXY: Dem primary-ballot share] | 97.02% (1,204 of 1,241) → 79.41% (802 of 1,010): **−17.61 points** |
| ΔG = ΔS − ΔP | 9.86 − (−17.61) = **+27.47 points**, the largest in South Carolina |
| Reverse step: ΔG − proxy-share loss | 27.47 − 17.61 = **+9.86** (the residual) |
| Implied extra votes | 1,910 − 65.19% × 2,545 = **about +251** |
| Primary-scaled gap (Nebraska "gap in votes", for comparison) | 1,910 − 1,234 × (802 ÷ 1,204) = about +1,088 |

Allendale's ΔG is large because its proxy share fell 17.6 points: Democratic primary votes fell from 1,204 to 802 while Republican primary votes rose. Its residual, +9.86, is close to the state's typical ΔS (median +7.25).

## Step 2: the six largest counties

Largest to smallest population.

| County | Population | Dem primary 2022 → 2026 [PROXY] | P 2022 → 2026 [PROXY] | Dem gov votes 2022 → 2026 | Ballots 2022 → 2026 | ΔS (pts) | ΔP (pts) | ΔG (pts) | Implied extra votes |
|---|---|---|---|---|---|---|---|---|---|
| Greenville | 583,125 | 11,325 → 32,357 | 23.71% → 36.02% | 66,943 → 96,410 | 179,296 → 216,883 | +7.12 | +12.31 | −5.19 | +15,433 |
| Charleston | 436,200 | 23,942 → 36,512 | 46.04% → 55.20% | 85,433 → 97,564 | 154,386 → 176,277 | +0.01 | +9.16 | −9.15 | +17 |
| Richland | 434,956 | 27,415 → 58,810 | 71.03% → 76.00% | 84,541 → 116,709 | 128,524 → 162,666 | +5.97 | +4.96 | +1.01 | +9,710 |
| Horry | 427,551 | 6,102 → 16,550 | 10.91% → 28.86% | 39,813 → 57,141 | 134,795 → 164,970 | +5.10 | +17.95 | −12.85 | +8,416 |
| Spartanburg | 380,857 | 4,959 → 15,774 | 20.55% → 33.17% | 31,939 → 50,898 | 97,769 → 120,327 | +9.63 | +12.61 | −2.98 | +11,590 |
| Lexington | 317,588 | 5,682 → 16,727 | 23.03% → 34.05% | 33,745 → 46,006 | 100,352 → 116,604 | +5.83 | +11.02 | −5.19 | +6,796 |

ΔG is negative in 5 of the six largest counties. The exception is Richland, at +1.01. All six are non-loss counties: Democratic primary votes rose in each, so there is no residual step. Charleston's Democratic share of ballots barely moved (55.34% → 55.35%).

## Step 3: all 46 counties

| Group | Counties | Dem share of ballots | Proxy P [PROXY] | ΔS | ΔP | Pooled ΔG | County median ΔG (range) | Implied extra votes |
|---|---|---|---|---|---|---|---|---|
| Six largest counties | 6 | 43.06% → 48.52% | 32.68% → 45.62% | +5.46 | +12.94 | −7.48 | −5.19 (−12.85 to +1.01) | +51,962 |
| Other counties | 40 | 37.93% → 45.19% | 33.33% → 42.68% | +7.26 | +9.35 | −2.08 | +1.33 (−18.66 to +27.47) | +77,874 |
| All South Carolina counties | 46 | 40.30% → 46.75% | 33.04% → 44.03% | +6.44 | +10.98 | −4.54 | −1.26 (−18.66 to +27.47) | +129,836 |

- ΔG rose in 21 of 46 counties and fell in 25. The county-level SD of ΔG is 10.70 points, against an SD of ΔS of 2.13.
- **County size.** Smaller counties have higher ΔG: r = −0.61 against log population (p < 0.0001). This comes from the proxy, not the vote: ΔP rises with county size (r = +0.60), while ΔS does not track size (r = −0.16, p = 0.27).

## Residual step: the four counties that lost Democratic primary voters

| County | Population | Dem primary 2022 → 2026 [PROXY] | P change | ΔG | Residual = ΔG − \|ΔP\| | Implied extra votes |
|---|---|---|---|---|---|---|
| Dillon | 27,458 | 2,766 → 1,833 | −5.72 | +13.17 | +7.45 | +663 |
| Hampton | 18,174 | 3,338 → 2,915 | −2.71 | +7.91 | +5.19 | +351 |
| Lee | 15,730 | 2,286 → 2,249 | −17.74 | +24.61 | +6.87 | +440 |
| Allendale | 7,355 | 1,204 → 802 | −17.61 | +27.47 | +9.86 | +251 |

Each of the four lost primary *share* too, so each one's residual equals its ΔS. The other 42 counties are **non-loss counties** (Democratic primary votes rose) and get raw numbers only.

## Solving backward: implied extra votes (hypothesis)

For each county, implied extra votes = 2026 Democratic votes − (2022 Democratic share of ballots × 2026 ballots). That is how many more Democratic votes the county cast than it would have at its 2022 share on 2026 turnout.

| Measure | Votes |
|---|---|
| Sum of the 46 county figures | 129,836 |
| Statewide, pooled: (46.75% − 40.30%) × 2,054,835 ballots | 132,334 |
| Raw rise in Democratic votes | +267,843 = 132,334 share gain + 135,509 from more ballots at the 2022 share |
| Offset need for a proxy-share decline | **None.** The statewide proxy share **rose** +10.98 points (33.04% → 44.03%), so there is no registration-loss decline to offset. |

> **Hypothesis label.** Turning the residual into "implied extra votes" and calling them injected, switched or offset votes is a hypothesis the arithmetic cannot test. The same number reflects candidate choice, crossover voting, turnout changes and any other cause. In South Carolina the proxy itself swings with primary competitiveness.

## What the arithmetic cannot tell you

- **The swing in S was near-uniform.** ΔS is positive in all 46 counties, and 40 of 46 are within 3 points of the median (+7.25).
- **ΔG mostly reflects the proxy.** ΔG on ΔP has R² 0.96. The counties at the top and bottom of ΔG are the counties whose primary mix shifted most, not the counties whose general-election vote moved most.

![ΔS (blue), −ΔP (orange) and ΔG (black tick) for all 46 counties, largest to smallest population.](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/SC_DeltaG_Components_dS_vs_dP_by_Population.png)

*ΔS (blue), −ΔP (orange) and ΔG (black tick) for all 46 counties, largest to smallest population.*

## Full county table (46 counties, largest to smallest population)

**PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).** P = Dem governor-primary votes ÷ (Dem + Rep governor-primary votes). † = lost Democratic primary voters (residual step applies). Every figure here matched in both verification passes. Full CSV: [SC_Governor_2022_2026_DeltaG_by_County.csv](https://github.com/mbenson8989/South-Carolina-Election-Analysis/blob/main/data/SC_Governor_2022_2026_DeltaG_by_County.csv).

| County | Region | Population 2025 | Dem primary 2022 | Rep primary 2022 | P 2022 | Dem gov 2022 | Ballots 2022 | S 2022 | G 2022 | Dem primary 2026 | Rep primary 2026 | P 2026 | Dem gov 2026 | Ballots 2026 | S 2026 | G 2026 | ΔG |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Greenville | Upstate | 583,125 | 11,325 | 36,432 | 23.71 | 66,943 | 179,296 | 37.34 | +13.62 | 32,357 | 57,476 | 36.02 | 96,410 | 216,883 | 44.45 | +8.43 | −5.19 |
| Charleston | Lowcountry | 436,200 | 23,942 | 28,066 | 46.04 | 85,433 | 154,386 | 55.34 | +9.30 | 36,512 | 29,638 | 55.20 | 97,564 | 176,277 | 55.35 | +0.15 | −9.15 |
| Richland | Midlands | 434,956 | 27,415 | 11,179 | 71.03 | 84,541 | 128,524 | 65.78 | −5.26 | 58,810 | 18,575 | 76.00 | 116,709 | 162,666 | 71.75 | −4.25 | +1.01 |
| Horry | Pee Dee | 427,551 | 6,102 | 49,803 | 10.91 | 39,813 | 134,795 | 29.54 | +18.62 | 16,550 | 40,792 | 28.86 | 57,141 | 164,970 | 34.64 | +5.78 | −12.85 |
| Spartanburg | Upstate | 380,857 | 4,959 | 19,168 | 20.55 | 31,939 | 97,769 | 32.67 | +12.11 | 15,774 | 31,787 | 33.17 | 50,898 | 120,327 | 42.30 | +9.13 | −2.98 |
| Lexington | Midlands | 317,588 | 5,682 | 18,992 | 23.03 | 33,745 | 100,352 | 33.63 | +10.60 | 16,727 | 32,400 | 34.05 | 46,006 | 116,604 | 39.45 | +5.41 | −5.19 |
| York | Upstate | 306,887 | 5,609 | 15,239 | 26.90 | 36,141 | 96,726 | 37.36 | +10.46 | 16,109 | 25,970 | 38.28 | 54,356 | 116,685 | 46.58 | +8.30 | −2.16 |
| Berkeley | Lowcountry | 274,666 | 7,429 | 18,407 | 28.75 | 30,592 | 72,067 | 42.45 | +13.69 | 16,357 | 17,455 | 48.38 | 45,158 | 91,527 | 49.34 | +0.96 | −12.73 |
| Anderson | Upstate | 219,930 | 2,454 | 16,070 | 13.25 | 16,541 | 63,886 | 25.89 | +12.64 | 7,672 | 26,326 | 22.57 | 24,282 | 74,334 | 32.67 | +10.10 | −2.54 |
| Beaufort | Lowcountry | 204,433 | 7,131 | 23,021 | 23.65 | 29,265 | 72,326 | 40.46 | +16.81 | 13,810 | 21,958 | 38.61 | 37,219 | 86,801 | 42.88 | +4.27 | −12.54 |
| Aiken | Midlands | 181,515 | 3,726 | 9,525 | 28.12 | 18,014 | 55,366 | 32.54 | +4.42 | 9,516 | 14,944 | 38.90 | 29,311 | 68,194 | 42.98 | +4.08 | −0.34 |
| Dorchester | Lowcountry | 178,397 | 5,443 | 12,556 | 30.24 | 21,741 | 50,159 | 43.34 | +13.10 | 11,315 | 12,159 | 48.20 | 30,920 | 62,634 | 49.37 | +1.16 | −11.94 |
| Pickens | Upstate | 139,198 | 1,289 | 10,604 | 10.84 | 9,546 | 40,541 | 23.55 | +12.71 | 4,039 | 16,409 | 19.75 | 13,182 | 45,044 | 29.26 | +9.51 | −3.20 |
| Florence | Pee Dee | 138,504 | 5,856 | 11,373 | 33.99 | 18,189 | 41,893 | 43.42 | +9.43 | 11,494 | 9,448 | 54.88 | 25,433 | 49,388 | 51.50 | −3.39 | −12.82 |
| Lancaster | Upstate | 114,296 | 1,988 | 6,652 | 23.01 | 11,653 | 34,884 | 33.40 | +10.40 | 5,231 | 10,107 | 34.10 | 18,594 | 43,036 | 43.21 | +9.10 | −1.29 |
| Sumter | Midlands | 105,067 | 5,338 | 2,922 | 64.62 | 16,051 | 31,062 | 51.67 | −12.95 | 10,519 | 5,253 | 66.69 | 21,956 | 36,736 | 59.77 | −6.93 | +6.02 |
| Oconee | Upstate | 83,775 | 909 | 7,746 | 10.50 | 6,988 | 29,203 | 23.93 | +13.43 | 2,965 | 11,402 | 20.64 | 9,126 | 32,671 | 27.93 | +7.30 | −6.13 |
| Orangeburg | Midlands | 83,177 | 7,059 | 1,978 | 78.11 | 16,481 | 26,534 | 62.11 | −16.00 | 11,434 | 3,560 | 76.26 | 21,454 | 31,111 | 68.96 | −7.30 | +8.70 |
| Kershaw | Midlands | 73,166 | 1,716 | 7,973 | 17.71 | 8,072 | 22,600 | 35.72 | +18.01 | 5,387 | 6,639 | 44.79 | 11,518 | 26,092 | 44.14 | −0.65 | −18.66 |
| Laurens | Upstate | 71,848 | 994 | 5,076 | 16.38 | 5,771 | 20,000 | 28.86 | +12.48 | 3,025 | 7,716 | 28.16 | 8,719 | 23,578 | 36.98 | +8.82 | −3.66 |
| Greenwood | Upstate | 70,379 | 1,372 | 2,765 | 33.16 | 7,330 | 22,020 | 33.29 | +0.12 | 3,788 | 6,818 | 35.72 | 10,353 | 24,848 | 41.67 | +5.95 | +5.83 |
| Georgetown | Pee Dee | 65,912 | 3,235 | 7,850 | 29.18 | 10,889 | 27,750 | 39.24 | +10.06 | 5,780 | 8,477 | 40.54 | 13,319 | 31,214 | 42.67 | +2.13 | −7.93 |
| Darlington | Pee Dee | 62,888 | 2,920 | 5,399 | 35.10 | 8,334 | 20,313 | 41.03 | +5.93 | 5,237 | 5,171 | 50.32 | 11,787 | 23,740 | 49.65 | −0.67 | −6.59 |
| Cherokee | Upstate | 58,275 | 556 | 5,056 | 9.91 | 3,685 | 16,281 | 22.63 | +12.73 | 1,250 | 7,852 | 13.73 | 5,582 | 17,793 | 31.37 | +17.64 | +4.91 |
| Chesterfield | Pee Dee | 44,740 | 1,259 | 4,891 | 20.47 | 4,435 | 12,776 | 34.71 | +14.24 | 2,166 | 2,536 | 46.07 | 5,968 | 13,987 | 42.67 | −3.40 | −17.64 |
| Newberry | Midlands | 39,561 | 979 | 3,793 | 20.52 | 4,248 | 12,942 | 32.82 | +12.31 | 2,259 | 4,394 | 33.95 | 5,507 | 14,497 | 37.99 | +4.03 | −8.28 |
| Colleton | Lowcountry | 39,382 | 1,916 | 3,204 | 37.42 | 5,239 | 12,775 | 41.01 | +3.59 | 2,963 | 3,387 | 46.66 | 6,483 | 13,863 | 46.76 | +0.10 | −3.48 |
| Jasper | Lowcountry | 38,533 | 1,650 | 2,003 | 45.17 | 4,749 | 11,278 | 42.11 | −3.06 | 3,320 | 4,331 | 43.39 | 8,253 | 17,553 | 47.02 | +3.62 | +6.68 |
| Chester | Upstate | 33,001 | 1,749 | 2,422 | 41.93 | 3,695 | 9,719 | 38.02 | −3.91 | 2,525 | 2,880 | 46.72 | 5,935 | 12,144 | 48.87 | +2.16 | +6.07 |
| Clarendon | Midlands | 31,043 | 2,082 | 1,382 | 60.10 | 4,983 | 11,635 | 42.83 | −17.28 | 3,372 | 2,804 | 54.60 | 6,704 | 13,722 | 48.86 | −5.74 | +11.53 |
| Edgefield | Upstate | 29,808 | 930 | 1,541 | 37.64 | 2,790 | 8,922 | 31.27 | −6.37 | 1,640 | 2,336 | 41.25 | 4,330 | 10,877 | 39.81 | −1.44 | +4.93 |
| Williamsburg | Pee Dee | 29,662 | 4,783 | 827 | 85.26 | 5,839 | 9,973 | 58.55 | −26.71 | 5,111 | 1,363 | 78.95 | 7,836 | 11,827 | 66.26 | −12.69 | +14.02 |
| Marion | Pee Dee | 28,242 | 2,297 | 1,934 | 54.29 | 4,484 | 8,588 | 52.21 | −2.08 | 3,371 | 1,529 | 68.80 | 6,792 | 11,398 | 59.59 | −9.21 | −7.13 |
| Dillon† | Pee Dee | 27,458 | 2,766 | 1,611 | 63.19 | 3,508 | 8,072 | 43.46 | −19.74 | 1,833 | 1,356 | 57.48 | 4,529 | 8,896 | 50.91 | −6.57 | +13.17 |
| Union | Upstate | 26,799 | 1,229 | 1,818 | 40.33 | 2,859 | 8,783 | 32.55 | −7.78 | 1,458 | 2,749 | 34.66 | 3,812 | 9,503 | 40.11 | +5.46 | +13.24 |
| Marlboro | Pee Dee | 25,488 | 2,248 | 1,052 | 68.12 | 3,247 | 6,645 | 48.86 | −19.26 | 2,377 | 944 | 71.57 | 4,200 | 7,289 | 57.62 | −13.95 | +5.30 |
| Abbeville | Upstate | 24,836 | 611 | 1,478 | 29.25 | 2,498 | 8,666 | 28.83 | −0.42 | 1,290 | 2,932 | 30.55 | 3,158 | 9,084 | 34.76 | +4.21 | +4.63 |
| Barnwell | Midlands | 20,653 | 1,034 | 692 | 59.91 | 2,543 | 6,427 | 39.57 | −20.34 | 1,584 | 1,641 | 49.12 | 3,738 | 7,741 | 48.29 | −0.83 | +19.51 |
| Fairfield | Midlands | 20,340 | 1,471 | 881 | 62.54 | 4,619 | 8,569 | 53.90 | −8.64 | 3,882 | 1,289 | 75.07 | 5,820 | 9,768 | 59.58 | −15.49 | −6.85 |
| Saluda | Upstate | 19,680 | 427 | 1,878 | 18.52 | 1,783 | 6,664 | 26.76 | +8.23 | 937 | 2,705 | 25.73 | 2,310 | 7,055 | 32.74 | +7.02 | −1.22 |
| Hampton† | Lowcountry | 18,174 | 3,338 | 283 | 92.18 | 2,907 | 5,812 | 50.02 | −42.17 | 2,915 | 343 | 89.47 | 3,735 | 6,765 | 55.21 | −34.26 | +7.91 |
| Lee† | Midlands | 15,730 | 2,286 | 317 | 87.82 | 3,082 | 5,350 | 57.61 | −30.21 | 2,249 | 960 | 70.08 | 4,130 | 6,405 | 64.48 | −5.60 | +24.61 |
| Calhoun | Midlands | 14,188 | 788 | 1,020 | 43.58 | 2,301 | 5,707 | 40.32 | −3.27 | 1,595 | 1,716 | 48.17 | 3,134 | 6,543 | 47.90 | −0.27 | +2.99 |
| Bamberg | Midlands | 12,796 | 1,431 | 311 | 82.15 | 2,192 | 4,061 | 53.98 | −28.17 | 1,648 | 580 | 73.97 | 2,914 | 4,688 | 62.16 | −11.81 | +16.36 |
| McCormick | Upstate | 10,215 | 663 | 778 | 46.01 | 1,759 | 4,636 | 37.94 | −8.07 | 1,038 | 1,641 | 38.75 | 2,339 | 5,532 | 42.28 | +3.54 | +11.60 |
| Allendale† | Midlands | 7,355 | 1,204 | 37 | 97.02 | 1,234 | 1,893 | 65.19 | −31.83 | 802 | 208 | 79.41 | 1,910 | 2,545 | 75.05 | −4.36 | +27.47 |

---
**Related:** [Home](Home) · [Locked South Carolina Formula](Locked-South-Carolina-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
