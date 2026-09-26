# Research Method

This is the method behind the research hub, written up so it can be reused. It is the reason the hub's figures are citable rather than merely asserted.

## 1. Three independent passes, not one thorough one

The same research brief is run through three genuinely independent research passes: different agents or sessions, never the same one three times. Each is fully sourced, with an explicit as-of date on every claim.

The value is not redundancy. A single pass has no way to see that its own number for a historical event is actually two different measures conflated. Three independent passes surface disagreement, and disagreement is the signal you act on.

## 2. Cross-check, and report the range

Where the passes agree, that is high confidence. Where they disagree, especially on numbers, the disagreement is reported as a range with both sources named. It is never resolved by quietly choosing the pass you like better.

## 3. Verify the load-bearing claims against primary sources

Before anything ships publicly, the small set of highest-stakes, most-shareable claims is verified directly against the primary source, not against a research pass's citation of it. A pass saying "the statute says 93 days" is a claim; the enrolled statute text is the fact.

This step is the one most often skipped, and it is the one that finds errors. Examples found this way in the hub: a GENIUS Act reserve maturity stated as 90 days when the statute says 93; a signing date blurred across two days; a bill cited for the wrong legislation entirely.

## 4. Re-derive every number that describes a chart

When a sentence describes a chart, the number is recomputed from the same data object the chart renders, and the arithmetic is checked before the sentence is written. Then every other place the same number appears is checked too: the chart's accessible label, the no-JavaScript fallback, the page title, the meta description, and any share or social image.

A caption fixed while its accessible label keeps the old figure is a half-fix, and that is exactly what happened here once.

## 5. Check every link before shipping, every time

Every cited URL is refetched before a release, and both the final status code and the final effective URL are recorded.

- A **200 that redirects to a homepage** is a dead source wearing a 200. This is worse than a 404 because the check passes. The hub shipped once with two of these.
- A **403 or 429** is a bot wall and proves nothing. It gets reported as unconfirmed, never as alive and never as dead.

Finding dead sources on a previous ship is evidence the check was skipped, so it runs on every ship rather than once.

## 6. Budget for per-module maintenance

The hub is maintained as modules (one section per topic), each with its own contract: the section it drives, an as-of date with figures classed fast-decaying or stable, its sources with evidence tiers, and the one claim in it that would be screenshotted and how it was verified.

Refreshing one module must not require re-running the others. Without that property, the only maintenance mode is "redo everything", which in practice means it stops being maintained.

## Reusing the method

The method is not specific to stablecoins. It applies to any research-heavy, fact-dense piece of content where sourcing and precision are the point. It is overkill for a quick internal note or a feature description with nothing external to get wrong.
