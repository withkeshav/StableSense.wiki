# Data and Confidence

## Where the numbers come from

The dashboard reads market data through the optional same-origin backend, which accumulates history from Helix trends and serves market snapshots plus CoinGecko 90-day charts. CoinGecko remains the source for the coin-tab chart and the top-venue ticker list.

The backend's fetch job runs on a 10 minute cadence. When the backend is absent, the app degrades to showing a hyphen rather than a false number.

An older description of this project said the browser fetched DefiLlama and CoinGecko directly. That is no longer how the dashboard's supply and price path works, and any doc that still says so is out of date.

## The rule the dashboard follows

**A missing measurement is shown as missing, never as a good result.**

When a source fails to answer, a field renders as a hyphen `-` rather than as a zero, a neutral default, or a plausible-looking value. A zero would read as a real measurement of nothing, and an outage would look like an on-peg coin. That distinction is the difference between a dashboard you can act on and one that quietly lies during an outage.

The same rule holds in the code: a formatter that receives an invalid price returns "unknown", not zero, and the callers were changed to handle that rather than to paper over it.

## Reading the peg stress index

Peg stress is a 0 to 100 observation score, driven by peg drift, active alerts and cross-chain flow pressure. The interface also shows stability as `100 - stress`, because most people find "how stable is this" easier to read than "how stressed is this". They are the same number viewed from opposite ends.

It is an observation score, not a prediction, and not a risk rating.

## Reading the volume figures in the research

Stablecoin volume is the most commonly misread number in this sector. Different sources answer a different question and the answers differ by multiples:

| What it counts | Rough scale, calendar 2025 |
|---|---|
| Every on-chain transfer, no exclusions | tens of trillions |
| "Adjusted" transfer volume, bots and exchange internals removed | around $11 trillion |
| Goods and services between distinct parties | hundreds of billions |

These are not the same quantity measured with different precision. They are different quantities. The report always states which one it is using and who published it.

One consequence worth stating plainly: a comparison of stablecoin transfer volume against card network payment volume is not like for like, because the card figure counts purchases while the stablecoin figure includes financial plumbing. BlackRock, whose own report makes that comparison, prints a note on the same page saying the measures are not directly comparable. The hub prints that qualification next to the comparison rather than dropping it.

## When a figure has a single source

Some figures have exactly one publisher, often the operator of the network being measured. That is a self-report, and it is labelled as one. It is not the same as an independent measurement, and the report says so rather than presenting it with the same confidence.
