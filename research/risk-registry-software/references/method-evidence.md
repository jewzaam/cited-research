# Method evidence and counter-perspectives

Dimension: whether likelihood x impact scoring is sound, why risk events are modelled separately from base estimates, and what practitioners recommend. Sources: [citations](../citations.md) (#18, #74-80).

## Evidence against ordinal likelihood x impact scoring

| Source | Finding | Strength |
|---|---|---|
| Vatanpour, Hrudey, Dinu (2015) [74] | Quotes an ISO standard's limitations (ISO 31010 per Thomas et al. [75]): scales hard to define unambiguously, "significant variation between raters", "risks cannot be aggregated". Reports Cox (2008): matrices can give "outright errors in assigning higher rankings to quantitatively lower risks". In their case data, log-severity and log-frequency correlated at -0.81 and the "low" category spanned a 1000-fold risk range. | Peer-reviewed; single case study. Authors: "practical scope of the problem was limited", "should not be abandoned wholesale", matrices can "stimulate a valuable discussion"; they "do not propose a viable alternative". |
| Thomas, Bratvold, Bickel (2014) [75] | "we are not aware of any published scientific studies demonstrating that RMs improve risk-management decisions"; "There appears to be no mathematical theory that would allow the multiplication of scores"; ranking can reverse when the scale direction is flipped; 83% of probability scores were centered. | Peer-reviewed industry journal; oil and gas examples; reviewed 30 SPE papers. Also concedes matrices "may be better than doing nothing". |
| Hubbard Decision Research (2020) [76] | "If you can't answer 'What is the probability of losing more than X in the next 12 months due to event Y?' then you aren't doing risk analysis." Recommends probabilistic methods, calibrated experts, Monte Carlo; the "one-for-one substitution" turns each matrix dot into a quantified row. | Consultant slides, not peer reviewed. The slide's claim about NASA missions has no primary source on the page and is not relied upon. |

## Evidence that tolerates or supports the matrix

- Thomas et al. report ISO 31010 rates the matrix "strongly applicable" for risk analysis [75]; Vatanpour et al. quote an ISO standard's strengths (ease of use, rapid ranking) and limitations [74].
- Vatanpour et al. support matrices as a discussion aid [74]; Thomas et al. concede matrices "may be better than doing nothing" [75].
- No source read provides empirical evidence that matrices improve decisions [75].

## Evidence for keeping risk events separate from base estimates

- Hulett: three-point estimates bundle "several risks which therefore cannot be individually distinguished and kept track of"; risk drivers, each with a probability and impact range, come from the risk register; estimating error is kept separate as a 100%-probability range [18].
- Vose (vendor-authored): "Ranges describe variability of work that will certainly happen; risk events happen only sometimes. Folding events into ranges hides their all-or-nothing effect on the schedule's tail"; "The gap between the deterministic date and the P80 date is the schedule contingency" [80].
- Alltena allows scoring in "percentages, euros, days" provided all stakeholders use the same scale [79]; WIQRO's example impact is "3-week delay, $80K cost increase" [78].

## Buffers versus padded estimates

Onplana (vendor blog) describes critical chain: use 50/50 estimates, pool the removed padding "typically at 50 percent of what was stripped" into project and feeding buffers, because "individual task buffer is nearly always consumed, whether or not the task actually needed it"; it notes the method "works less cleanly" in a matrix organization [77]. The opposing PMI source could not be read.

## Practitioner guidance for software registers

Attract Group, GitScrum, WIQRO and StarCIO recommend multiplied 1-3, 1-5 or 1-10 scales [50][49][78][44]; Attract adds "Risk scoring should rank attention, not pretend to predict the future" [50]. None of the pages read cites the critical literature above.

## Gaps and limitations

- Cox (2008) is known only through secondary reports [74][75] (Wiley page returned 403).
- The separation-of-risk-events and Monte Carlo claims rest on expert-practitioner and vendor sources, not trials.
- Unread: arXiv 2103.05440, Wikipedia, PMI critical-chain pages, Tameflow; Magennis notebook and slides had no body text.
