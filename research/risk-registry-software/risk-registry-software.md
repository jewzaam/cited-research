# Risk registry software for development teams in a large organization

Last revised: 2026-12-01. Sources: [citations](citations.md). Detail by dimension: [schedule-risk tools](references/schedule-risk-tools.md), [developer-tool-native](references/dev-tool-native.md), [enterprise GRC/PPM](references/enterprise-grc-ppm.md), [method evidence](references/method-evidence.md). Audits: [citation audit](audit/citation-audit.md), [consistency review](audit/consistency-review.md).

## Question

Which existing software lets many development teams in a large organization record known risks with a likelihood (plausibility) and an impact if triggered (for example, time added to completion), so that engineering estimates stay on the expected path while known risks remain recorded?

Requirements checked against each tool: probability plus a schedule-time impact; per-team or per-project use; enterprise scale (SSO, permissions, many users); developer-tool integration (Jira, GitHub, Azure DevOps); roll-up across teams; Monte Carlo or other schedule-risk analysis.

## Answer

On the pages read, **no single tool is documented as meeting all requirements.** The tools fall into three groups, each strong on a different subset.

| Group | Records probability + time impact | Monte Carlo | Per-team in dev tools | Org roll-up | Main gap |
|---|---|---|---|---|---|
| Schedule-risk tools: Oracle Primavera Cloud, Safran Risk, Deltek Acumen Risk (field detail unverified), Vose Tamara, RiskyProject, Lumivero @RISK / ScheduleRiskAnalysis | Yes: probability with a duration impact (Safran: "in days or hours") [5] | Yes [2][5][15] | No: all work from a P6 or MS Project schedule [2][14][15][16]; no Jira/GitHub/Azure DevOps/SSO on any readable page | Partly: portfolio or global registers exist [1][6][11] | Needs an activity network that backlog-based teams do not keep |
| Jira-native risk apps (ProjectBalm, BOJA, Hedge, easeRisk and others) and Jira Align | Not documented: ordinal or labelled scales [22][25][27][37] | Not stated | Yes: registers in Jira projects, scoped by JQL [21][23][26] | Yes: JQL / portfolio views [20][26]; Jira Align by portfolio, program and PI [39] | Impact in days not documented; two possible exceptions below |
| Enterprise GRC / PPM: Archer, LogicGate, ServiceNow IRM, Riskonnect, Broadcom Clarity, Planview | Mostly not stated; Clarity is a 3 x 3 score [64]; Riskonnect claims schedule Monte Carlo but does not describe how impact is entered [62] | Riskonnect claims it [62]; others not stated | No Jira/GitHub documented except link-level mentions [61][62] | Yes: business-unit and enterprise registers [59][60][62][65] | Compliance and portfolio orientation; time-unit impact not shown |

## Findings that decide the choice

1. **The quantified model is documented only in schedule-analysis tools (plus Riskonnect's unsubstantiated claim [62]).** Safran, Tamara, Primavera Cloud and the Hulett method record a risk as a probability and a duration impact, keep it separate from the base schedule, and simulate it. Example: the deterministic date "is less than 1% likely" and the P80 date is 359 days later, with the risk register explaining where those days come from [18]. Tamara states the separation directly: "Tamara models risk events separately from everyday uncertainty" [15] (vendor-authored); its article states that "risk events happen only sometimes" and folding them into ranges hides their effect [80].
2. **Those tools assume a schedule network.** Primavera Cloud, Lumivero and Tamara read P6 or MS Project files [2][14][15]. Vose's own comparison says all six tools it reviews run on schedules imported from P6 or MS Project [16]. Inference: a team that tracks work as a backlog would have to maintain a schedule model alongside.
3. **Jira registers fit how teams work but score on ordinal scales.** ProjectBalm, BOJA, Hedge and others record probability and impact on matrices with computed levels; ProjectBalm scopes a register to a project, portfolio, business unit or any JQL query [21][23]. StarCIO says Jira and Azure DevOps "don't have out-of-the-box risk registries" and suggests a custom work item with a score calculated by automation [44].
4. **Two documented partial routes to a number in a Jira register.** T Risk Register has an optional numeric "risk budget value" with an aggregated total, but its unit is not stated [31]. easeRisk can compute a target field from other risk fields (example Exposure = Impact x Probability) but formulas are Data Center only [30]. Whether either can hold days is not documented; check with the vendor.
5. **Throughput forecasters do not take risk events.** Jira Monte Carlo apps replay historical throughput [52][54]; the Expedia example works the same way [57]. No page read says they accept discrete risk events [52][54]. Focused Objective's spreadsheets name risk among their models but the mechanics are not described on the page read [56].
6. **Enterprise GRC platforms scale but target compliance.** Archer's impact and likelihood scales are configurable [59], and its units roll up to one register [60]; none of the GRC pages read shows a time-unit impact. Clarity keeps "Change in Schedule" days on change requests, not risks [67].
7. **Open-source options are compliance-oriented or single-user.** SimpleRisk (free core, unlimited users) [70], eramba (flat annual fee) [71], OpenGRC (Elastic License 2.0) [72]; Open Risk Register stores everything in the browser [73].

## How the method evidence bears on the choice

Multiplying ordinal scores is criticized in peer-reviewed work: "no mathematical theory that would allow the multiplication of scores", and no published study showing matrices improve decisions [75]; the Hubbard slides recommend quantified probabilities and Monte Carlo [76]. Vatanpour et al. say a matrix can "stimulate a valuable discussion" [74]; Thomas et al. say matrices "may be better than doing nothing" [75]. A register that stores probability as a percentage and impact as time avoids the ordinal-product problem and matches what the schedule-risk tools do [5][18]. The software-practitioner guides read (GitScrum, Attract Group, WIQRO, StarCIO) still recommend multiplied or scored High/Med/Low, 1-5 or 1-10 scales [44][49][50][78]; Alltena allows "percentages, euros, days" [79].

## Options for the stated goal (inference from the findings above)

These are conclusions drawn from the cited facts; no source describes this exact combination in use.

- **A. Jira register plus numeric fields.** Pick a Jira risk app or a custom Risk issue type; record probability (percent) and impact (days) in numeric fields; compute expected days with Jira Automation or a Data Center formula tool [30][44]. Fits per-team use and JQL roll-up [23][26]. Gives an expected-value total, not a simulation. Needs a check that the chosen app exposes numeric fields (T Risk Register or easeRisk) or custom fields are used instead.
- **B. Schedule-risk tool for the top-level plan.** Use Safran, Tamara or Primavera Cloud where programs already keep a schedule, importing risks from the team registers (Excel import/export exists in Safran [5]; Pelican registers feed Tamara [15]). Gives P50/P80 contingency. Requires a schedule model.
- **C. Enterprise GRC register as the system of record.** Choose when audit and compliance reporting dominate; confirm with the vendor that a time-unit impact can be configured and rolled up, since the pages read do not show it [59][61][62].

## Limitations

- **Search and retrieval.** Search ran through the skill's `multi_search.py` on the two backends that passed the health probe (Yahoo scraping and the Brave API); the other scraping backends (Brave scraping, DuckDuckGo, Mojeek, Startpage, Grokipedia) failed it. The skill's host fetch service exists only inside its sandbox, so pages were fetched through a local stand-in service run with the skill's own scripts. About 20 of the ~110 fetched files failed (listed in [citations](citations.md#inaccessible-or-empty-sources-not-cited-for-any-claim)).
- **Discovery and triage** were done by the coordinator, not by the skill's discovery agents; the named analysis agent type was unavailable, so general-purpose agents with the same instructions were used. Plan approval was skipped under the user's standing hands-off instruction.
- **Vendor-authored sources.** Most capability facts come from vendor pages, Marketplace listings and vendor blogs. Vose's comparison [16] is by a competitor of the tools it ranks; Smartsheet's article [51] ranks itself first.
- **"Not stated" is not "not supported."** Cells marked not stated mean the fetched page did not say; sub-pages and pricing tabs were mostly not read. No fetched page mentions SSO or SAML for any tool.
- **Not covered:** Atlassian-level identity (Atlassian Guard/SSO) for Jira apps, per-app pricing, user reviews, newer entrants not surfaced by the queries, and products not in the fetched set.
- **Coverage of the search-engine wave check** is reported in [report.md](report.md).
