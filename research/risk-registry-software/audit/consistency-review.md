# Consistency review: risk-registry-software

Isolated sonnet agent with no research context; it read only the produced markdown files (it did not open source pages). Result: no FAIL on cross-file values, citation existence, table agreement, arithmetic or links; checks on conclusions and inference labelling returned WARNs, all addressed below (**Status: RESOLVED**).

| Check | Result | Finding and resolution |
|---|---|---|
| 1 Cross-file values | PASS, 2 WARN | Tool list and "per-team" cell differed between README and main file. **Status: RESOLVED:** both now say "Lumivero @RISK / ScheduleRiskAnalysis" and the same GRC wording |
| 2 Citations exist and relevant | PASS, 2 WARN | [57] (Expedia) cited as a Jira app; [60] cited for two separate page claims. **Status: RESOLVED:** [57] re-attributed; both Archer client counts are stated as appearing on the same page [60] |
| 3 Tables vs. references | PASS, 2 WARN | Acumen and RiskyProject unverified detail; flat "No" cells. **Status: RESOLVED:** "(field detail unverified)" added; "No" changed to "Not stated" for Monte Carlo on Jira apps |
| 4 Conclusions vs. evidence | WARN x4 | "only in schedule-analysis tools" ignored Riskonnect's claim; "None of these cites..." absolute; discussion-aid point attributed to both papers; GitScrum "1-3". **Status: RESOLVED:** all reworded |
| 5 Inference labelling | PASS, 1 WARN | Schedule-model sentence not marked as inference. **Status: RESOLVED:** prefixed "Inference:" |
| 6 Arithmetic | PASS | 5,510 x 3 = 16,530; 2,570 x 2 = 5,140 and x 3 = 7,710; 135/359 = 38%; 109/359 = 30%; 80 sources (after adding #80) |
| 7 Links | PASS, 2 WARN | Link label mismatch; "report in the reply" not persistent. **Status: RESOLVED:** relabelled; now points to [report.md](../report.md) |
| Other | WARN | Brave listed as both passing and failing; update dates lacked years. **Status: RESOLVED:** "Brave scraping" vs. Brave API; "year not shown" added |

Not checked by the reviewer: source accuracy (covered by the [citation audit](citation-audit.md)), and the ~110 fetched / ~20 failed counts.
