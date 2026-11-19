# Bottom-Up Reverse Math

> **PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).** **\*2026 figures are unofficial.** Governor race only; these pages measure a pattern and make no claim about intent, fraud or cause.

The same arithmetic at three levels: one county, the six largest counties, then the whole state. It is then solved backward for implied extra votes. The denominator is total ballots cast. The method comes from the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska.

## Step 1: Allendale County (the ceiling county)

*PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).*

| Measure | 2022 | 2026\* | Change |
|---|---|---|---|
| Dem governor votes | 1,234 | 1,910 | |
| Ballots cast | 1,893 | 2,545 | |
| S, Dem share of ballots | 65.19% | 75.05% | +9.86 |
| Dem primary votes [PROXY] | 1,204 | 802 | |
| Dem + Rep primary votes [PROXY] | 1,241 | 1,010 | |
| P [PROXY] | 97.02% | 79.41% | −17.61 |
| G = S − P | −31.83 | −4.36 | **ΔG +27.47** |
| Residual | | | **+9.86** |
| Implied extra votes | | | **+251** |
| Primary-scaled gap | | | +1,088 |

How the results rows are computed:
- **ΔG** = ΔS − ΔP = 9.86 − (−17.61) = +27.47\*, the largest in South Carolina.
- **Residual** = ΔG − absolute ΔP = 27.47 − 17.61 = +9.86\*. Allendale runs this step because its Democratic primary votes fell (1,204 → 802).
- **Implied extra votes** = 1,910 − 65.19% × 2,545 ≈ +251\*.
- **Primary-scaled gap** (Nebraska's "gap in votes", for comparison) = 1,910 − 1,234 × (802 ÷ 1,204) ≈ +1,088\*.

Allendale's ΔG is large because its proxy share fell 17.6 points: Democratic primary votes fell while Republican primary votes rose. Its residual (+9.86\*) is close to the state's typical ΔS (median +7.25\*).

## Step 2: the six largest counties

Largest to smallest population. Inputs:

| County | Population | Dem gov 2022 | Dem gov 2026\* | Ballots 2022 | Ballots 2026\* |
|---|---|---|---|---|---|
| Greenville | 583,125 | 66,943 | 96,410 | 179,296 | 216,883 |
| Charleston | 436,200 | 85,433 | 97,564 | 154,386 | 176,277 |
| Richland | 434,956 | 84,541 | 116,709 | 128,524 | 162,666 |
| Horry | 427,551 | 39,813 | 57,141 | 134,795 | 164,970 |
| Spartanburg | 380,857 | 31,939 | 50,898 | 97,769 | 120,327 |
| Lexington | 317,588 | 33,745 | 46,006 | 100,352 | 116,604 |

Proxy inputs. *PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).*

| County | Dem primary 2022 | Dem primary 2026 | P 2022 | P 2026 |
|---|---|---|---|---|
| Greenville | 11,325 | 32,357 | 23.71% | 36.02% |
| Charleston | 23,942 | 36,512 | 46.04% | 55.20% |
| Richland | 27,415 | 58,810 | 71.03% | 76.00% |
| Horry | 6,102 | 16,550 | 10.91% | 28.86% |
| Spartanburg | 4,959 | 15,774 | 20.55% | 33.17% |
| Lexington | 5,682 | 16,727 | 23.03% | 34.05% |

Results (points, except votes). *PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).*

| County | ΔS\* | ΔP [PROXY] | ΔG\* | Implied extra votes\* |
|---|---|---|---|---|
| Greenville | +7.12 | +12.31 | −5.19 | +15,433 |
| Charleston | +0.01 | +9.16 | −9.15 | +17 |
| Richland | +5.97 | +4.96 | +1.01 | +9,710 |
| Horry | +5.10 | +17.95 | −12.85 | +8,416 |
| Spartanburg | +9.63 | +12.61 | −2.98 | +11,590 |
| Lexington | +5.83 | +11.02 | −5.19 | +6,796 |

ΔG is negative in 5 of the six largest counties; the exception is Richland (+1.01\*). All six are non-loss counties: Democratic primary votes rose in each, so none runs the residual step. Charleston's Democratic share of ballots barely moved (55.34% → 55.35%\*).

## Step 3: all 46 counties

Shares by group. *PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).*

| Group | Counties | S 2022 | S 2026\* | P 2022 | P 2026 |
|---|---|---|---|---|---|
| Six largest counties | 6 | 43.06% | 48.52% | 32.68% | 45.62% |
| Other counties | 40 | 37.93% | 45.19% | 33.33% | 42.68% |
| All South Carolina counties | 46 | 40.30% | 46.75% | 33.04% | 44.03% |

Changes by group. *PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).*

| Group | ΔS\* | ΔP | Pooled ΔG\* | Median ΔG\* | ΔG range\* | Implied extra votes\* |
|---|---|---|---|---|---|---|
| Six largest counties | +5.46 | +12.94 | −7.48 | −5.19 | −12.85 to +1.01 | +51,962 |
| Other counties | +7.26 | +9.35 | −2.08 | +1.33 | −18.66 to +27.47 | +77,874 |
| All South Carolina counties | +6.44 | +10.98 | −4.54 | −1.26 | −18.66 to +27.47 | +129,836 |

- ΔG rose in 21 of 46 counties and fell in 25. The county-level SD of ΔG is 10.70 points, against 2.13 for ΔS.
- **County size.** Smaller counties have higher ΔG: r = −0.61 against log population (p < 0.0001). This comes from the proxy, not the vote: ΔP rises with county size (r = +0.60), while ΔS does not track size (r = −0.16, p = 0.27).

## Residual step: the four counties that lost Democratic primary voters

*PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).*

| County | Dem primary 2022 | Dem primary 2026 | ΔP | ΔG\* | Residual\* | Implied extra votes\* |
|---|---|---|---|---|---|---|
| Dillon | 2,766 | 1,833 | −5.72 | +13.17 | +7.45 | +663 |
| Hampton | 3,338 | 2,915 | −2.71 | +7.91 | +5.19 | +351 |
| Lee | 2,286 | 2,249 | −17.74 | +24.61 | +6.87 | +440 |
| Allendale | 1,204 | 802 | −17.61 | +27.47 | +9.86 | +251 |

Residual = ΔG − absolute ΔP. All four also lost primary *share*, so each residual equals that county's ΔS. The other 42 counties are **non-loss counties** (Democratic primary votes rose) and get raw numbers only.

## Solving backward: implied extra votes (hypothesis)

For each county, implied extra votes = 2026 Democratic votes − (2022 Democratic share of ballots × 2026 ballots). That is how many more Democratic votes the county cast than its 2022 share would give on 2026 turnout.

| Measure | Votes\* |
|---|---|
| Sum of the 46 county figures | 129,836 |
| Statewide, pooled | 132,334 |
| Raw rise in Democratic votes | +267,843 |
| Offset need for a proxy-share decline | None |

How to read the table:
- **Pooled** = (46.75% − 40.30%) × 2,054,835 2026 ballots.
- **Raw rise** = the 132,334 share gain plus 135,509 from more ballots at the 2022 share.
- **No offset need:** the statewide proxy share **rose** +10.98 points (33.04% → 44.03%), so there is no decline to offset.

> **Hypothesis label.** Calling the residual "implied extra votes," and calling those votes injected, switched or offset, is a hypothesis the arithmetic cannot test. The same number reflects candidate choice, crossover voting, turnout changes and any other cause. In South Carolina the proxy itself swings with primary competitiveness.

## What the arithmetic cannot tell you

- **The swing in S was near-uniform.** ΔS is positive in all 46 counties, and 40 of 46 are within 3 points of the median (+7.25\*).
- **ΔG mostly reflects the proxy.** Regressing ΔG on ΔP gives R² 0.96. The counties at the top and bottom of ΔG are the ones whose primary mix shifted most, not the ones whose general-election vote moved most.

![ΔS (blue), −ΔP (orange) and ΔG (black tick) for all 46 counties, largest to smallest population. 2026 unofficial.](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/SC_DeltaG_Components_dS_vs_dP_by_Population.png)

*ΔS (blue), −ΔP (orange) and ΔG (black tick) for all 46 counties, largest to smallest population. 2026 unofficial.*

## Full county table (46 counties, largest to smallest population)

*PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).* † = lost Democratic primary voters (residual step applies). Every figure here matched in both verification passes. CSV: [SC_Governor_2022_2026_DeltaG_by_County.csv](https://github.com/mbenson8989/South-Carolina-Election-Analysis/blob/main/data/SC_Governor_2022_2026_DeltaG_by_County.csv).

### 2022 inputs

| County | Region | Population | Dem primary | Rep primary | Dem gov | Ballots |
|---|---|---|---|---|---|---|
| Greenville | Upstate | 583,125 | 11,325 | 36,432 | 66,943 | 179,296 |
| Charleston | Lowcountry | 436,200 | 23,942 | 28,066 | 85,433 | 154,386 |
| Richland | Midlands | 434,956 | 27,415 | 11,179 | 84,541 | 128,524 |
| Horry | Pee Dee | 427,551 | 6,102 | 49,803 | 39,813 | 134,795 |
| Spartanburg | Upstate | 380,857 | 4,959 | 19,168 | 31,939 | 97,769 |
| Lexington | Midlands | 317,588 | 5,682 | 18,992 | 33,745 | 100,352 |
| York | Upstate | 306,887 | 5,609 | 15,239 | 36,141 | 96,726 |
| Berkeley | Lowcountry | 274,666 | 7,429 | 18,407 | 30,592 | 72,067 |
| Anderson | Upstate | 219,930 | 2,454 | 16,070 | 16,541 | 63,886 |
| Beaufort | Lowcountry | 204,433 | 7,131 | 23,021 | 29,265 | 72,326 |
| Aiken | Midlands | 181,515 | 3,726 | 9,525 | 18,014 | 55,366 |
| Dorchester | Lowcountry | 178,397 | 5,443 | 12,556 | 21,741 | 50,159 |
| Pickens | Upstate | 139,198 | 1,289 | 10,604 | 9,546 | 40,541 |
| Florence | Pee Dee | 138,504 | 5,856 | 11,373 | 18,189 | 41,893 |
| Lancaster | Upstate | 114,296 | 1,988 | 6,652 | 11,653 | 34,884 |
| Sumter | Midlands | 105,067 | 5,338 | 2,922 | 16,051 | 31,062 |
| Oconee | Upstate | 83,775 | 909 | 7,746 | 6,988 | 29,203 |
| Orangeburg | Midlands | 83,177 | 7,059 | 1,978 | 16,481 | 26,534 |
| Kershaw | Midlands | 73,166 | 1,716 | 7,973 | 8,072 | 22,600 |
| Laurens | Upstate | 71,848 | 994 | 5,076 | 5,771 | 20,000 |
| Greenwood | Upstate | 70,379 | 1,372 | 2,765 | 7,330 | 22,020 |
| Georgetown | Pee Dee | 65,912 | 3,235 | 7,850 | 10,889 | 27,750 |
| Darlington | Pee Dee | 62,888 | 2,920 | 5,399 | 8,334 | 20,313 |
| Cherokee | Upstate | 58,275 | 556 | 5,056 | 3,685 | 16,281 |
| Chesterfield | Pee Dee | 44,740 | 1,259 | 4,891 | 4,435 | 12,776 |
| Newberry | Midlands | 39,561 | 979 | 3,793 | 4,248 | 12,942 |
| Colleton | Lowcountry | 39,382 | 1,916 | 3,204 | 5,239 | 12,775 |
| Jasper | Lowcountry | 38,533 | 1,650 | 2,003 | 4,749 | 11,278 |
| Chester | Upstate | 33,001 | 1,749 | 2,422 | 3,695 | 9,719 |
| Clarendon | Midlands | 31,043 | 2,082 | 1,382 | 4,983 | 11,635 |
| Edgefield | Upstate | 29,808 | 930 | 1,541 | 2,790 | 8,922 |
| Williamsburg | Pee Dee | 29,662 | 4,783 | 827 | 5,839 | 9,973 |
| Marion | Pee Dee | 28,242 | 2,297 | 1,934 | 4,484 | 8,588 |
| Dillon† | Pee Dee | 27,458 | 2,766 | 1,611 | 3,508 | 8,072 |
| Union | Upstate | 26,799 | 1,229 | 1,818 | 2,859 | 8,783 |
| Marlboro | Pee Dee | 25,488 | 2,248 | 1,052 | 3,247 | 6,645 |
| Abbeville | Upstate | 24,836 | 611 | 1,478 | 2,498 | 8,666 |
| Barnwell | Midlands | 20,653 | 1,034 | 692 | 2,543 | 6,427 |
| Fairfield | Midlands | 20,340 | 1,471 | 881 | 4,619 | 8,569 |
| Saluda | Upstate | 19,680 | 427 | 1,878 | 1,783 | 6,664 |
| Hampton† | Lowcountry | 18,174 | 3,338 | 283 | 2,907 | 5,812 |
| Lee† | Midlands | 15,730 | 2,286 | 317 | 3,082 | 5,350 |
| Calhoun | Midlands | 14,188 | 788 | 1,020 | 2,301 | 5,707 |
| Bamberg | Midlands | 12,796 | 1,431 | 311 | 2,192 | 4,061 |
| McCormick | Upstate | 10,215 | 663 | 778 | 1,759 | 4,636 |
| Allendale† | Midlands | 7,355 | 1,204 | 37 | 1,234 | 1,893 |

### 2026\* inputs

| County | Dem primary | Rep primary | Dem gov\* | Ballots\* |
|---|---|---|---|---|
| Greenville | 32,357 | 57,476 | 96,410 | 216,883 |
| Charleston | 36,512 | 29,638 | 97,564 | 176,277 |
| Richland | 58,810 | 18,575 | 116,709 | 162,666 |
| Horry | 16,550 | 40,792 | 57,141 | 164,970 |
| Spartanburg | 15,774 | 31,787 | 50,898 | 120,327 |
| Lexington | 16,727 | 32,400 | 46,006 | 116,604 |
| York | 16,109 | 25,970 | 54,356 | 116,685 |
| Berkeley | 16,357 | 17,455 | 45,158 | 91,527 |
| Anderson | 7,672 | 26,326 | 24,282 | 74,334 |
| Beaufort | 13,810 | 21,958 | 37,219 | 86,801 |
| Aiken | 9,516 | 14,944 | 29,311 | 68,194 |
| Dorchester | 11,315 | 12,159 | 30,920 | 62,634 |
| Pickens | 4,039 | 16,409 | 13,182 | 45,044 |
| Florence | 11,494 | 9,448 | 25,433 | 49,388 |
| Lancaster | 5,231 | 10,107 | 18,594 | 43,036 |
| Sumter | 10,519 | 5,253 | 21,956 | 36,736 |
| Oconee | 2,965 | 11,402 | 9,126 | 32,671 |
| Orangeburg | 11,434 | 3,560 | 21,454 | 31,111 |
| Kershaw | 5,387 | 6,639 | 11,518 | 26,092 |
| Laurens | 3,025 | 7,716 | 8,719 | 23,578 |
| Greenwood | 3,788 | 6,818 | 10,353 | 24,848 |
| Georgetown | 5,780 | 8,477 | 13,319 | 31,214 |
| Darlington | 5,237 | 5,171 | 11,787 | 23,740 |
| Cherokee | 1,250 | 7,852 | 5,582 | 17,793 |
| Chesterfield | 2,166 | 2,536 | 5,968 | 13,987 |
| Newberry | 2,259 | 4,394 | 5,507 | 14,497 |
| Colleton | 2,963 | 3,387 | 6,483 | 13,863 |
| Jasper | 3,320 | 4,331 | 8,253 | 17,553 |
| Chester | 2,525 | 2,880 | 5,935 | 12,144 |
| Clarendon | 3,372 | 2,804 | 6,704 | 13,722 |
| Edgefield | 1,640 | 2,336 | 4,330 | 10,877 |
| Williamsburg | 5,111 | 1,363 | 7,836 | 11,827 |
| Marion | 3,371 | 1,529 | 6,792 | 11,398 |
| Dillon† | 1,833 | 1,356 | 4,529 | 8,896 |
| Union | 1,458 | 2,749 | 3,812 | 9,503 |
| Marlboro | 2,377 | 944 | 4,200 | 7,289 |
| Abbeville | 1,290 | 2,932 | 3,158 | 9,084 |
| Barnwell | 1,584 | 1,641 | 3,738 | 7,741 |
| Fairfield | 3,882 | 1,289 | 5,820 | 9,768 |
| Saluda | 937 | 2,705 | 2,310 | 7,055 |
| Hampton† | 2,915 | 343 | 3,735 | 6,765 |
| Lee† | 2,249 | 960 | 4,130 | 6,405 |
| Calhoun | 1,595 | 1,716 | 3,134 | 6,543 |
| Bamberg | 1,648 | 580 | 2,914 | 4,688 |
| McCormick | 1,038 | 1,641 | 2,339 | 5,532 |
| Allendale† | 802 | 208 | 1,910 | 2,545 |

### Shares and ΔG

S and P in %; G and ΔG in points. *PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).*

| County | S 2022 | P 2022 | G 2022 | S 2026\* | P 2026 | G 2026\* | ΔG\* |
|---|---|---|---|---|---|---|---|
| Greenville | 37.34 | 23.71 | +13.62 | 44.45 | 36.02 | +8.43 | −5.19 |
| Charleston | 55.34 | 46.04 | +9.30 | 55.35 | 55.20 | +0.15 | −9.15 |
| Richland | 65.78 | 71.03 | −5.26 | 71.75 | 76.00 | −4.25 | +1.01 |
| Horry | 29.54 | 10.91 | +18.62 | 34.64 | 28.86 | +5.78 | −12.85 |
| Spartanburg | 32.67 | 20.55 | +12.11 | 42.30 | 33.17 | +9.13 | −2.98 |
| Lexington | 33.63 | 23.03 | +10.60 | 39.45 | 34.05 | +5.41 | −5.19 |
| York | 37.36 | 26.90 | +10.46 | 46.58 | 38.28 | +8.30 | −2.16 |
| Berkeley | 42.45 | 28.75 | +13.69 | 49.34 | 48.38 | +0.96 | −12.73 |
| Anderson | 25.89 | 13.25 | +12.64 | 32.67 | 22.57 | +10.10 | −2.54 |
| Beaufort | 40.46 | 23.65 | +16.81 | 42.88 | 38.61 | +4.27 | −12.54 |
| Aiken | 32.54 | 28.12 | +4.42 | 42.98 | 38.90 | +4.08 | −0.34 |
| Dorchester | 43.34 | 30.24 | +13.10 | 49.37 | 48.20 | +1.16 | −11.94 |
| Pickens | 23.55 | 10.84 | +12.71 | 29.26 | 19.75 | +9.51 | −3.20 |
| Florence | 43.42 | 33.99 | +9.43 | 51.50 | 54.88 | −3.39 | −12.82 |
| Lancaster | 33.40 | 23.01 | +10.40 | 43.21 | 34.10 | +9.10 | −1.29 |
| Sumter | 51.67 | 64.62 | −12.95 | 59.77 | 66.69 | −6.93 | +6.02 |
| Oconee | 23.93 | 10.50 | +13.43 | 27.93 | 20.64 | +7.30 | −6.13 |
| Orangeburg | 62.11 | 78.11 | −16.00 | 68.96 | 76.26 | −7.30 | +8.70 |
| Kershaw | 35.72 | 17.71 | +18.01 | 44.14 | 44.79 | −0.65 | −18.66 |
| Laurens | 28.86 | 16.38 | +12.48 | 36.98 | 28.16 | +8.82 | −3.66 |
| Greenwood | 33.29 | 33.16 | +0.12 | 41.67 | 35.72 | +5.95 | +5.83 |
| Georgetown | 39.24 | 29.18 | +10.06 | 42.67 | 40.54 | +2.13 | −7.93 |
| Darlington | 41.03 | 35.10 | +5.93 | 49.65 | 50.32 | −0.67 | −6.59 |
| Cherokee | 22.63 | 9.91 | +12.73 | 31.37 | 13.73 | +17.64 | +4.91 |
| Chesterfield | 34.71 | 20.47 | +14.24 | 42.67 | 46.07 | −3.40 | −17.64 |
| Newberry | 32.82 | 20.52 | +12.31 | 37.99 | 33.95 | +4.03 | −8.28 |
| Colleton | 41.01 | 37.42 | +3.59 | 46.76 | 46.66 | +0.10 | −3.48 |
| Jasper | 42.11 | 45.17 | −3.06 | 47.02 | 43.39 | +3.62 | +6.68 |
| Chester | 38.02 | 41.93 | −3.91 | 48.87 | 46.72 | +2.16 | +6.07 |
| Clarendon | 42.83 | 60.10 | −17.28 | 48.86 | 54.60 | −5.74 | +11.53 |
| Edgefield | 31.27 | 37.64 | −6.37 | 39.81 | 41.25 | −1.44 | +4.93 |
| Williamsburg | 58.55 | 85.26 | −26.71 | 66.26 | 78.95 | −12.69 | +14.02 |
| Marion | 52.21 | 54.29 | −2.08 | 59.59 | 68.80 | −9.21 | −7.13 |
| Dillon† | 43.46 | 63.19 | −19.74 | 50.91 | 57.48 | −6.57 | +13.17 |
| Union | 32.55 | 40.33 | −7.78 | 40.11 | 34.66 | +5.46 | +13.24 |
| Marlboro | 48.86 | 68.12 | −19.26 | 57.62 | 71.57 | −13.95 | +5.30 |
| Abbeville | 28.83 | 29.25 | −0.42 | 34.76 | 30.55 | +4.21 | +4.63 |
| Barnwell | 39.57 | 59.91 | −20.34 | 48.29 | 49.12 | −0.83 | +19.51 |
| Fairfield | 53.90 | 62.54 | −8.64 | 59.58 | 75.07 | −15.49 | −6.85 |
| Saluda | 26.76 | 18.52 | +8.23 | 32.74 | 25.73 | +7.02 | −1.22 |
| Hampton† | 50.02 | 92.18 | −42.17 | 55.21 | 89.47 | −34.26 | +7.91 |
| Lee† | 57.61 | 87.82 | −30.21 | 64.48 | 70.08 | −5.60 | +24.61 |
| Calhoun | 40.32 | 43.58 | −3.27 | 47.90 | 48.17 | −0.27 | +2.99 |
| Bamberg | 53.98 | 82.15 | −28.17 | 62.16 | 73.97 | −11.81 | +16.36 |
| McCormick | 37.94 | 46.01 | −8.07 | 42.28 | 38.75 | +3.54 | +11.60 |
| Allendale† | 65.19 | 97.02 | −31.83 | 75.05 | 79.41 | −4.36 | +27.47 |

---
**Related:** [Home](Home) · [Locked South Carolina Formula](Locked-South-Carolina-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
