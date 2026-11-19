# Graphs

> **PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).** South Carolina voters do not register by party (scvotes.gov: "South Carolina does not have registration by party. In primaries, you can vote in only one party's primary."). Everywhere these pages use a registration share, it is **P** = Democratic governor-primary votes ÷ (Democratic + Republican governor-primary votes) in that year's June statewide primary. **2026 status: certified, not unofficial.** The SC State Board of Canvassers certified the 2026 General Election on Nov 11, 2026, and recertified it the same day after amended Calhoun County totals. The 2026 figures are SEC results version 386661 (11/10/2026 5:20 PM EST), posted after Calhoun's amended upload (11/10/2026 5:17 PM EST). 2022 figures are certified SEC results. Governor race only. Votes are votes for the Democratic candidate, not a count of Democrats. These pages measure a pattern; they make no claim about intent, fraud or cause.

Every chart carries the proxy label and the source in its footer. Bars run left to right from the largest county to the smallest (Census Vintage 2025).

## 1. Slope chart: G, 2022 → 2026
![County G (S − P), 2022 → 2026. Red = ceiling counties; blue = floor counties.](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/SC_Slope_G2022_to_G2026.png)

*County G (S − P), 2022 → 2026. Red = ceiling counties; blue = floor counties.*

## 2. ΔG by county, population order
![ΔG for all 46 counties, largest to smallest population, with the ceiling and floor counties marked.](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/SC_DeltaG_by_Population.png)

*ΔG for all 46 counties, largest to smallest population, with the ceiling and floor counties marked.*

## 3. What ΔG is made of: ΔS vs ΔP
![ΔS (change in Democratic share of ballots) and −ΔP (minus the change in the proxy) for each county. ΔG = ΔS − ΔP.](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/SC_DeltaG_Components_dS_vs_dP_by_Population.png)

*ΔS (change in Democratic share of ballots) and −ΔP (minus the change in the proxy) for each county. ΔG = ΔS − ΔP.*

## 4. Democratic share of ballots and the proxy, population order
![Bars: Democratic share of ballots, with the 2026 gain stacked on top. Markers: proxy P in 2022 and 2026.](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/SC_Stacked_Share_and_Proxy_by_Population.png)

*Bars: Democratic share of ballots, with the 2026 gain stacked on top. Markers: proxy P in 2022 and 2026.*

## 5. Forward fit: SC-only constants
![G vs P, 2022 and 2026, with the all-county and narrowed least-squares lines. Black outline = narrowed-out counties.](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/SC_Forward_Fit_G_vs_P_2022_2026.png)

*G vs P, 2022 and 2026, with the all-county and narrowed least-squares lines. Black outline = narrowed-out counties.*

## 6. ΔG vs ΔP
![ΔG against the proxy change ΔP. A slope near −1 means ΔG is almost entirely the proxy change; the intercept (+7.07) is the near-uniform rise in S.](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/SC_DeltaG_vs_DeltaP_Scatter.png)

*ΔG against the proxy change ΔP. A slope near −1 means ΔG is almost entirely the proxy change; the intercept (+7.07) is the near-uniform rise in S.*

## 7. Regional constants
![Separate fits for Upstate, Midlands, Pee Dee and Lowcountry, 2022 (top) and 2026 (bottom), against the statewide line.](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/SC_Regional_Fits.png)

*Separate fits for Upstate, Midlands, Pee Dee and Lowcountry, 2022 (top) and 2026 (bottom), against the statewide line.*

## 8. Over-ballot check
![Ballots cast minus (Democratic + Republican governor votes), as a share of ballots. No county is below zero in either year.](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/SC_Overballot_Check_by_Population.png)

*Ballots cast minus (Democratic + Republican governor votes), as a share of ballots. No county is below zero in either year.*


## Data behind the charts

- County table: [https://github.com/mbenson8989/South-Carolina-Election-Analysis/blob/main/data/SC_Governor_2022_2026_DeltaG_by_County.csv](https://github.com/mbenson8989/South-Carolina-Election-Analysis/blob/main/data/SC_Governor_2022_2026_DeltaG_by_County.csv)
- Fits, regional tests, over-ballot checks: [https://github.com/mbenson8989/South-Carolina-Election-Analysis/blob/main/data/SC_results_summary.json](https://github.com/mbenson8989/South-Carolina-Election-Analysis/blob/main/data/SC_results_summary.json)
- Verification (both passes, figure by figure): [https://github.com/mbenson8989/South-Carolina-Election-Analysis/tree/main/verification](https://github.com/mbenson8989/South-Carolina-Election-Analysis/tree/main/verification)

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked South Carolina Formula](Locked-South-Carolina-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
