# South Carolina County PDF Information

> **PROXY: Democratic primary-ballot share, not official party registration (SC has no party registration).** **\*2026 figures are unofficial.**

**[Download the PDF: South Carolina 46 County Democratic Primary Proxy and Vote Change](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/docs/South_Carolina_46_County_Democratic_Primary_Proxy_and_Vote_Change.pdf)** (2 pages, landscape)

The PDF lists all 46 South Carolina counties, sorted by their 2026 Democratic share from highest to lowest, with a statewide total row at the bottom. It follows the same layout as Nebraska's 93-county PDF. Every figure comes from the South Carolina State Election Commission's official results.

## Columns

- **County**: the county's name.
- **Dem Share 2026\* % (primary proxy)**: of everyone who voted in the June 2026 Democratic or Republican governor primary, the percent who chose the Democratic one. It stands in for party registration, which South Carolina doesn't record.
- **Dem Gov Votes 2022 / 2026\***: votes for the Democratic governor candidate in the November general election.
- **Vote Change # / %**: 2026\* minus 2022, then the same change as a percent of the 2022 votes.
- **Total Ballots 2022 / 2026\***: all ballots cast in the county in the November general election.
- **Ballot Change # / %**: 2026\* minus 2022, then the same change as a percent of the 2022 ballots.

## Statewide totals

| | 2022 | 2026\* | Change |
|---|---:|---:|---:|
| Democratic governor votes | 692,691 | 960,534 | +267,843 (+38.7%) |
| Total ballots | 1,718,626 | 2,054,835 | +336,209 (+19.6%) |

The statewide Democratic primary share in 2026\* is 44.0%.

## How it was checked

Before the PDF was published, every cell was read back out of the PDF and compared with a fresh calculation from the raw SEC files: per-county XML and text files for the general elections, and the statewide detail text files for the primaries. All 423 numeric cells, plus the county list and the sort order, matched exactly (469 checks, 0 mismatches). The check script and its log are in the [repository](https://github.com/mbenson8989/South-Carolina-Election-Analysis/tree/main/verification).

See also: [README](README) · [Home](Home) · [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
