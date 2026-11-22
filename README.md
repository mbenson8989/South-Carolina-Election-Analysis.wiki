# README: Start Here

Welcome. If you've never seen this analysis before, this page explains what you're looking at, where the numbers come from, and how to read them. No background in statistics needed.

## Where the numbers come from

Every number on this wiki was pulled directly from the **South Carolina State Election Commission's official website** ([scvotes.gov](https://scvotes.gov), with results published at [enr-scvotes.org](https://www.enr-scvotes.org/SC/)). Nothing came from a news outlet, a campaign or a third-party dataset. We used four sets of official results:

- the November 2022 general election (governor race and ballots cast);
- the November 2026 general election (governor race and ballots cast);
- the June 2022 primary (governor primaries);
- the June 2026 primary (governor primaries).

**\*2026 figures are unofficial** throughout this wiki.

## See the data for yourself

You don't have to take our word for any of it. The sidebar has a **PDF with the county data**, so you can open it and check the numbers yourself:

- [South Carolina County PDF Information](South-Carolina-County-PDF-Information): what each column means
- [Download the PDF](https://raw.githubusercontent.com/mbenson8989/South-Carolina-Election-Analysis/main/docs/South_Carolina_46_County_Democratic_Primary_Proxy_and_Vote_Change.pdf): all 46 counties on 2 pages, with statewide totals

## This is a hypothesis, not a verdict

Please read this part carefully. What you'll find here is a **hypothesis**: a pattern in the official numbers that deserves a closer look. It is not settled fact, and it isn't proof that anything was done wrong.

If election manipulation exists, it would be **multifaceted**: several methods working together, not one single trick. This analysis is **one lens** on that question. It looks at how the vote totals line up against the electorate, county by county. Other lenses (equipment, software, chain of custody, voter rolls) would be needed for a full picture.

## The story behind the numbers

Numbers make more sense with context. Morissa's published hypothesis on her Substack tells the story of what she thinks is going on and why she started looking:

- [The Back Room](https://moebenson.substack.com/p/the-back-room), where she lays out her hypothesis in her own words
- [Who Holds The Keys](https://moebenson.substack.com/p/who-holds-the-keys), a walk through who controls the systems your vote passes through
- [All of Morissa's writing on Substack](https://moebenson.substack.com/)

We suggest reading those first, then coming back here to look at the numbers.

## What you're looking at, in plain terms

**1. A stand-in for party registration.** Many states record each voter's party, but South Carolina doesn't. So Morissa uses the closest official stand-in: in each county, the share of governor-primary voters who chose the **Democratic** primary instead of the Republican one. Every page labels this as a **proxy**, because it isn't the same thing as official registration.

**2. Comparing that to the actual vote.** Next she looks at the November governor race: the Democratic candidate's votes as a share of **all ballots cast** in the county. The difference between the two is the **surplus**. It's how far the Democratic vote ran ahead of (or behind) the county's Democratic primary share.

**3. Working backward ("reverse-factoring").** Reverse-factoring starts from the official totals and works backward. If a county's Democratic share of primary voters went down between 2022 and 2026, you'd expect its Democratic share of the November vote to go down by a similar amount. Reverse-factoring asks how much of the 2026 change that shift explains, and what's left over. Where something is left over, it calculates how many votes that gap would amount to. That number is a hypothesis to investigate, not a finding.

**4. Looking at every county.** All 46 counties go into one line that fits the whole state. The most Republican counties set the **floor** and the most Democratic set the **ceiling**. A county that sits far from the line stands out.

## How Morissa derived the numbers

- She started from the same method first used in the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska, and has since applied it to many other states.
- She used all 46 South Carolina counties, taken straight from the official SEC files.
- Two **independent** checks were run against the raw files: separate code, reading different file formats, with every figure compared one to one. Every cell in the county PDF was also checked against the raw files before it was published.
- The fitted equation, its constants and the raw files and scripts are all public in the [repository](https://github.com/mbenson8989/South-Carolina-Election-Analysis).

## Where to go next

1. [Floor and Ceiling Counties](Floor-and-Ceiling): which counties set the limits, and which counties don't fit the pattern
2. [Bottom-Up Reverse Math](Reverse-Math): the backward calculation, one county at a time
3. [Locked South Carolina Formula](Locked-South-Carolina-Formula): the equation itself
4. [Graphs](Graphs): the charts
5. [South Carolina County PDF Information](South-Carolina-County-PDF-Information): the downloadable data
