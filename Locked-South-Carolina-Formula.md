# Locked South Carolina Formula

> **PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).** South Carolina voters do not register by party (scvotes.gov: "South Carolina does not have registration by party. In primaries, you can vote in only one party's primary."). Everywhere these pages use a registration share, it is **P** = Democratic governor-primary votes ÷ (Democratic + Republican governor-primary votes) in that year's June statewide primary. **2026 status: certified, not unofficial.** The SC State Board of Canvassers certified the 2026 General Election on Nov 11, 2026, and recertified it the same day after amended Calhoun County totals. The 2026 figures are SEC results version 386661 (11/10/2026 5:20 PM EST), posted after Calhoun's amended upload (11/10/2026 5:17 PM EST). 2022 figures are certified SEC results. Governor race only. Votes are votes for the Democratic candidate, not a count of Democrats. These pages measure a pattern; they make no claim about intent, fraud or cause.

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total ballots cast × 100. Ballots cast is the SEC county turnout figure.
- **P** (proxy for Democratic registration share) = Democratic governor-primary votes ÷ (Democratic + Republican governor-primary votes) × 100, from the same year's June statewide primary. **PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).**
- **G** = S − P
- **ΔG** = G(2026) − G(2022) = (S2026 − S2022) − (P2026 − P2022)
- **Reverse step (residual).** Run it only where Democratic primary votes fell. Residual = ΔG − |P2026 − P2022|: the vote-share movement left after subtracting the expected loss from the proxy-share decline.
- **Solved backward: implied extra votes** = D2026 − (S2022 ÷ 100) × ballots2026
- **Primary-scaled gap** (the Nebraska wiki's "gap in votes" line, for comparison) = D2026 − D2022 × (DemPrimary2026 ÷ DemPrimary2022)

### Why this denominator for the proxy

The SEC primary files give one ballots-cast figure per county, combining both parties' primaries. They do not give ballots by party. The per-party count therefore comes from the governor primary race, contested in both parties in both years (2022 Democratic: Boyd, Cunningham, McLeod, McMillan, Williams; 2022 Republican: McMaster, Musselwhite; 2026 Democratic: Johnson, McLeod, Webster; 2026 Republican: DuBose (decertified before the primary), Evette, Kimbrell, Mace, Norman, Reddy, Wilson).

- The denominator is Democratic + Republican governor-primary votes, so P is a two-party share. It is not a share of all registered voters.
- Governor-primary votes leave out ballots with no governor vote. Dem + Rep governor-primary votes are 549,595 of 565,538 primary ballots in 2022 (97.2%) and 844,949 of 856,005 in 2026 (98.7%).
- The runoffs (2026 Republican governor runoff) are not used. Only the first primary round is.

## Blank template

| Line | Item | 2022 | 2026 |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast (SEC county turnout) | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic governor-primary votes (June primary) **[PROXY]** | ______ | ______ |
| 5 | Democratic + Republican governor-primary votes **[PROXY]** | ______ | ______ |
| 6 | P = line 4 ÷ line 5 × 100 **[PROXY: not party registration]** | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 | | ______ |
| 9 | Proxy-share change = P 2026 − P 2022 | | ______ |
| 10 | Did Democratic primary votes fall? (line 4: 2026 < 2022) | | Yes / No |
| 11 | If yes: residual = line 8 − \|line 9\| | | ______ |
| 12 | Implied extra votes = line 1 (2026) − line 3 (2022) ÷ 100 × line 2 (2026) | | ______ |
| 13 | Primary-scaled gap = line 1 (2026) − line 1 (2022) × (line 4 2026 ÷ line 4 2022) | | ______ |
| 14 | Fitted G for this county = m × (line 6 ÷ 100) + b, SC constants for that year | ______ | ______ |
| 15 | Distance from the SC line = line 7 − line 14 | ______ | ______ |

## Worked example: Allendale (ceiling county, lost Democratic primary voters)

| Line | Item | 2022 | 2026 |
|---|---|---|---|
| 1 | Democratic governor votes | 1,234 | 1,910 |
| 2 | Total ballots cast | 1,893 | 2,545 |
| 3 | S | 65.19 | 75.05 |
| 4 | Democratic governor-primary votes [PROXY] | 1,204 | 802 |
| 5 | Dem + Rep governor-primary votes [PROXY] | 1,241 | 1,010 |
| 6 | P [PROXY] | 97.02 | 79.41 |
| 7 | G | −31.83 | −4.36 |
| 8 | ΔG | | +27.47 |
| 9 | Proxy-share change | | −17.61 |
| 10 | Primary votes fell? | | Yes (1,204 → 802) |
| 11 | Residual | | +9.86 |
| 12 | Implied extra votes | | +251 |
| 13 | Primary-scaled gap | | +1,088 |
| 14 | Fitted G | −34.11 | −13.63 |
| 15 | Distance from the SC line | +2.28 | +9.28 |

## SC-only constants (forward fit)

The forward surplus equation is fit by least squares across all 46 South Carolina counties, each county weighted equally: **G = m × (P ÷ 100) + b**. It uses South Carolina data only. No other state's constant is reused.

| Fit | n | m (SE) | b (SE) | R² | Residual SE | Within ±1 / ±2 / ±3 pts | Median abs. residual |
|---|---|---|---|---|---|---|---|
| 2022, all counties | 46 | −59.93 (3.34) | +24.03 (1.60) | 0.880 | 5.47 | 13% / 26% / 43% | 3.92 |
| 2026, all counties | 46 | −42.80 (3.14) | +20.35 (1.60) | 0.808 | 3.90 | 37% / 52% / 65% | 1.84 |
| 2022, narrowed | 42 | −60.35 (3.27) | +23.78 (1.43) | 0.895 | 4.59 | 19% / 26% / 43% | 3.76 |
| 2026, narrowed | 42 | −41.70 (2.28) | +19.75 (1.09) | 0.893 | 2.45 | 38% / 60% / 71% | 1.64 |
| 2022, ballot-weighted | 46 | −45.78 (3.86) | +22.75 (1.45) | 0.761 | 8.00 | 13% / 24% / 35% | 4.98 |
| 2026, ballot-weighted | 46 | −33.48 (2.64) | +17.83 (1.22) | 0.785 | 4.70 | 28% / 39% / 63% | 2.40 |
| 2022 + 2026 pooled | 92 | −52.33 (2.61) | +22.88 (1.29) | 0.817 | 5.42 | 17% / 32% / 45% | 3.42 |

**The locked SC constants are the all-county fits: 2022 m = −59.93, b = +24.03; 2026 m = −42.80, b = +20.35.** Narrowed fits leave out Allendale, Charleston, Hampton, Richland (see [Floor and Ceiling Counties](Floor-and-Ceiling#counties-narrowed-out-of-the-fit)) and barely move m and b.

- **The 2026 line has a different slope from the 2022 line.** In a pooled model with year terms, the slope changes by +17.13 (p = 0.0006). The intercept change, −3.68, is not significant (p = 0.13).
- **What m means.** G already contains −P, so m = −100 would mean S does not move with P at all. South Carolina's m of about −60 (2022) and −43 (2026) means S rises roughly 0.4 to 0.6 points for each point of proxy share. It is not an "injection multiplier."
- **Reverse-factoring constant across counties.** Regressing ΔG on ΔP gives ΔG = −1.019 × ΔP + 7.07 (SE of intercept 0.37; R² 0.961; residual SE 2.15). A slope of almost exactly −1 means ΔG moves point for point, in the opposite direction, with ΔP. The intercept, **+7.07 points**, is the near-uniform statewide rise in S once the proxy change is factored out. It is the single South Carolina figure closest to a "constant" in the reverse direction.

## Rules for using this formula

1. **Always label P as a proxy.** South Carolina has no party registration. Every table and chart that uses P must say so.
2. **If a county lost Democratic primary voters, run the residual step.** In South Carolina that is 4 counties (Dillon, Hampton, Lee, Allendale). The other 42 are **non-loss counties** and get raw numbers only.
3. **The starting point is different in every state.** South Carolina's constants come from South Carolina's own counties. Its P is a primary share, so its G values aren't comparable with states that have real party registration.
4. **Always pull out the ceiling and floor counties.** In South Carolina the ceiling county is Allendale (+27.47), and the lowest ΔG is Kershaw (−18.66). The floor (most Republican baseline) is Cherokee, Oconee, Pickens, Horry, Anderson. See [Floor and Ceiling Counties](Floor-and-Ceiling).

**Terms used in this wiki** (full definitions on [Floor and Ceiling Counties](Floor-and-Ceiling#terminology)):
- **Ceiling counties**: the five largest ΔG (Allendale, Lee, Barnwell, Bamberg, Williamsburg).
- **Floor counties**: the most Republican baseline, the five lowest 2022 proxy shares (Cherokee, Oconee, Pickens, Horry, Anderson).
- **Non-loss counties**: no drop in Democratic primary votes (42 counties). Raw numbers only.
- **Narrowed-out counties**: counties that distort the fit (Allendale, Charleston, Hampton, Richland).

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
