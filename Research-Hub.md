# Research Hub

The hub is a long-form, fully cited report on the stablecoin landscape: how the pegs actually work, who holds the reserves, what the regulation requires, and how the market is growing.

https://stablesense.withkeshav.com/research/

## How to read a number in the report

Every prominent figure in the hub states what it measures and what it leaves out, in the visible label rather than in a footnote. This matters more than it sounds.

"Combined market cap of the five stablecoins tracked on this dashboard" and "total global stablecoin market cap across all issuers" are different numbers. So are "settled between institutions" and "paid by consumers". A figure without that distinction is not usable.

Where two credible sources disagree, the report shows the range and names both, rather than quietly picking the more dramatic one. Where a source could not be reached, that is stated instead of the number being invented.

## Citing the report

The report is referenced by its own as-of date, which appears in the footer of every page. Cite it as:

> StableSense, *State of Stablecoins*, [live report](https://stablesense.withkeshav.com/research/), as-of date shown in the footer.

Please carry the as-of date with the citation. Market cap, supply and regulatory status all move, and a number without its date is the single most common way a report like this gets misused.

## What is fast and what is stable

Figures in the report fall into two groups, and the hub marks them:

- **Fast-decaying**: market caps, supply, transaction volume, regulatory status, anything that changes weekly.
- **Structurally stable**: how a mechanism works, historical case studies such as the Terra/LUNA collapse or the 2023 USDC depeg, and the statutory text of the GENIUS Act.

If you are building something on top of a figure, check which group it is in before you make it a dependency.

## Reporting an error

Open an issue with the figure, the section, and a source that contradicts it: https://github.com/withkeshav/StableSense/issues

Every correction is checked against the primary source before it lands. This has already caught real errors, including a citation that pointed at a homepage returning HTTP 200 with none of the content it claimed, and a statute figure (GENIUS Act reserve maturities) that was off by three days.
