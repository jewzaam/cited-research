# Risk Registry Software for Development Teams in a Large Organization

Last revised: 2026-12-01

Which existing software lets many development teams record known risks with a likelihood and a time impact, keeping engineering estimates on the expected path? On the pages read, no single tool is documented as meeting every requirement. Schedule-risk tools model it correctly but need a P6 or MS Project schedule; Jira risk apps fit team workflow but score on ordinal scales; enterprise GRC platforms scale but target compliance.

## Key table

| Group | Probability + time impact | Monte Carlo | Per-team in dev tools | Org roll-up |
|---|---|---|---|---|
| Schedule-risk tools (Primavera Cloud, Safran, Acumen [field detail unverified], Tamara, RiskyProject, Lumivero @RISK / ScheduleRiskAnalysis) | Yes (Safran: days or hours) | Yes | No: schedule-file based; no Jira/GitHub on pages read | Partly (global / program registers) |
| Jira-native risk apps, Jira Align | Not documented (matrices) | Not stated | Yes (JQL-scoped registers) | Yes (JQL / portfolio views) |
| Enterprise GRC / PPM (Archer, LogicGate, ServiceNow, Riskonnect, Clarity, Planview) | Mostly not stated; Clarity 3 x 3 score | Riskonnect claims | No Jira/GitHub documented except link-level mentions | Yes |

## Decision framework

1. Do teams keep a schedule network (P6 or MS Project)? If yes, a schedule-risk tool gives P50/P80 contingency from the register.
2. If teams work from Jira backlogs, start from a Jira register with probability (percent) and impact (days) in numeric fields, and compute expected days (option A in the [analysis](risk-registry-software.md)). Verify the chosen app exposes numeric fields.
3. If audit and compliance reporting dominate, confirm with the GRC vendor that time-unit impact can be configured and rolled up.
4. Prefer percent and days over multiplied 1-5 scores; peer-reviewed sources criticize multiplied ordinal scores.

## Files

| File | Contents |
|---|---|
| [risk-registry-software.md](risk-registry-software.md) | Full analysis, options, limitations |
| [citations.md](citations.md) | 80 numbered sources and unreadable sources |
| [references/schedule-risk-tools.md](references/schedule-risk-tools.md) | Primavera, Safran, Acumen, @RISK, Tamara, RiskyProject, Hulett, MS Project |
| [references/dev-tool-native.md](references/dev-tool-native.md) | Jira apps, Jira Align, Azure Boards, templates, Monte Carlo forecasting |
| [references/enterprise-grc-ppm.md](references/enterprise-grc-ppm.md) | Archer, LogicGate, ServiceNow, Riskonnect, Clarity, Planview, open source |
| [references/method-evidence.md](references/method-evidence.md) | Risk-matrix criticism, risk events vs. base estimates, buffers |
| [audit/](audit/) | Citation audit and consistency review |
| [report.md](report.md) | Run measurements |
