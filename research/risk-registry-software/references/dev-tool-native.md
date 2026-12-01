# Developer-tool-native risk tracking

Dimension: risk registers that live inside the tools engineering teams already use (Jira, Azure Boards, Git, work-management tools) and throughput-based Monte Carlo forecasting. Sources: [citations](../citations.md) (#20-57). Install counts are as shown on each Marketplace listing at fetch time (2026-12-01).

## Jira Marketplace risk apps

| App | Likelihood / impact model | Time-unit impact? | Scope and roll-up | Hosting / enterprise facts |
|---|---|---|---|---|
| ProjectBalm Risk Register [21][22][23][24] | Sliders for probability and impact; level computed from a configurable risk model; inherent and residual [22] | Not stated | Registers scoped to a space or any JQL filter ("a project, a portfolio, a business unit") [21][23] | Cloud, Server, Data Center; 1,680 installs; SOC 2 Type II; per-register administrators [21][24] |
| BOJA Risk Register [25][26] | Configurable matrix (size, labels, severity) [25] | Not stated | Project, JQL and board registers; JQL aggregates multiple registers [26] | Cloud only; 618 installs; "data never leaves the Jira instance" [25] |
| Hedge (Appfire) [27] | Probability/impact or likelihood/consequence; four templates; multiple calculations per register [27] | Not stated | Multiple projects per register, JQL scoping [27] | Cloud; 308 installs; Atlassian Enterprise Certified [27] |
| easeRisk [28][29][30] | Matrix of two metrics; formula editor [28]. Formulas compute a target field from other risk fields, example Exposure = Impact x Probability [30] | Not stated; formulas operate on Jira fields, so a numeric impact field is possible in principle (inference, not documented) | Boards for portfolio and program risk management [28] | Formulas are "DATA CENTER ONLY" [30]; Cloud + DC listing; 25 installs [28] |
| T Risk Register [31] | Custom probability/impact labels; optional "risk budget value (numeric field)" with "aggregated risk budget value" [31] | Unit not stated | Enabled per project and issue type; cross-project roll-up not stated [31] | Cloud; 16 installs [31] |
| Risk Register for Jira (Karabacak) [20] | 5x5 heat map with configurable bands [20] | Not stated | "Portfolio view: one heat map and totals by band and category across projects" [20] | Cloud; 8 installs; free up to 10 users [20] |
| Clearlane Risk Register [32] | 5x5 map; seven templates including FMEA [32] | Not stated | "registers across projects in one view" [32] | Cloud; free up to 10 users [32] |
| Risk Manager (Optimizory) [33] | Probability and severity with configurable levels [33] | Not stated | Project matrix [33] | Cloud; 10 installs [33] |
| Risk Analyzer Pro / Lite [34][35] | Custom probability, impact and risk levels; initial and residual as Jira fields [34] | Not stated | Per project, JQL loading [34] | Cloud; Pro 305 installs, Lite 162 [34][35] |
| Risk Management for Jira (jPlugs) [36] | "Risk Index = Risk Consequence x Risk Probability" [36] | Not stated | "Compare risks between projects" [36] | Data Center only; 141 installs [36] |

No listing or documentation page read states that impact can be entered in days or weeks. All describe ordinal or labelled scales; T Risk Register's numeric value and easeRisk's formula editor are the two possible exceptions and neither documents a time unit. No page read describes Marketplace apps' SSO behavior (Atlassian-level identity is outside these listings).

## Jira Align, Azure Boards, templates

- **Jira Align** has a Risk object with Status, Occurrence, Impact and Critical Path drop-downs, ROAM resolution, and links to themes, epics, features or program increments [37][38]. The allowed Occurrence and Impact values are not stated and no computed score is described [37]. The ROAM report filters by portfolio, program and program increment [39]; risks can be mass-moved between PIs and programs [40]; the program board flags features and objectives with open ROAM risks as Yellow and states the report applies no additional calculations [41]. Editions are named Standard and Enterprise; SSO and pricing are not stated [38].
- **Azure Boards (CMMI process)** has a Risk work item type with a Probability field "1-99, where 99 indicates the risk is almost certain"; the field reference lists no impact field [42]. Other process templates list only a "Risk" field by name [43].
- **StarCIO** states "The most commonly used agile tools, including Jira and Azure DevOps, don't have out-of-the-box risk registries"; proposes a custom risk work item with probability 1-10 x business impact 1-10 computed by automation, and a cross-team register via JQL or Azure DevOps queries [44]. It says the Confluence template is "hard to use for larger organizations that want to manage risks both bottom-up (by team) and top-down" [44].
- **Git-based** templates exist: a version-controlled register for threat modeling recording "probability, impact, and overall severity rating" [45], and scripts creating registers in Jira and Asana [46].
- **Asana** suggests likelihood labels and a five-point impact scale [47]. **monday.com** Risk Insights is AI-detected portfolio risk on the Enterprise plan, not user-entered likelihood and time impact [48]. **GitScrum** uses High/Med/Low and gives schedule bands (<1 week, 1-4 weeks, >4 weeks) as guidance, not as a field [49]. **Attract Group** uses 1-5 x 1-5 and says to keep mitigation tasks in the backlog [50].
- **Smartsheet's** review (vendor ranking itself first [51]) says Jira has "No out-of-the-box, dedicated risk management module" and "Robust risk scoring often relies on marketplace apps".

## Monte Carlo delivery forecasting in Jira

| Tool | Method | Takes discrete risk events? |
|---|---|---|
| Delivery Forecast for Jira [52] | Recent throughput "replayed 10,000 times in random order"; gives likely / safe / very safe dates | Not stated |
| Broken Build Monte Carlo (Data Center) [53][54][55] | When / How-many charts, percentile bands P50 / P70 / P85 / P95, what-if, capacity coefficient [54]; SOC 2 Type 2 [53]; "free for teams with up to 10 users" [54] | Not stated; "risk" there means forecast uncertainty [55] |
| Focused Objective spreadsheets [56] | Free spreadsheets covering "single backlogs, multiple features, risk, changing delivery pace, and historical data" | Names risk as a model; mechanics not described on the page |
| Expedia example [57] | Throughput history, a story-point range and split factor, 500 simulations; "85% chance of completing by August 5th" | No |

Broken Build's web page says typically 100,000 simulations [54], while Delivery Forecast replays throughput 10,000 times [52]; the figures describe different products.

## Gaps and limitations

- Per-app pricing was not read. Install counts are small for most apps (8-1,680), which bears on how much enterprise use each has seen but is not evidence of quality.
- The claim "no app supports time-unit impact" rests on listing and documentation pages only; the two possible exceptions are noted above.
- Unread: monday.com template (SSL error), Atlassian Community posts and Magennis notebooks/slides (no body text).
