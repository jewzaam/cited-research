# Citations: risk registry software

All pages were fetched in-session on 2026-12-01 (fetch path: the skill's `fetch_url.py` against a local stand-in service, see [analysis limitations](risk-registry-software.md#limitations)). Tier: 1 = peer-reviewed / institutional; 2 = vendor documentation or specification; 3 = vendor marketing, marketplace listings, practitioner or vendor blogs; 4 = forums / community. "Vendor-authored" means the source describes its own product.

## A. Quantitative schedule-risk tools ([reference](references/schedule-risk-tools.md))

| # | Source | URL | Tier | Data extracted |
|---|---|---|---|---|
| 1 | Oracle Primavera Cloud Risk Management User Guide (Oct 19, 2026) | <https://docs.oracle.com/cd/E80480_01/English/user_guides/risk_management_user_guide/88293.htm> | 2 | Risk register fields, program register, workspace library, approval workflows, quantitative analysis only in project context |
| 2 | OPC "Risk Analysis Prerequisites" (Oct 19, 2026) | <https://docs.oracle.com/cd/E80480_01/English/user_guides/risk_management_user_guide/93538.htm> | 2 | Monte Carlo inputs, unassigned risks hit project finish, P6 import, 30,000 risk limit |
| 3 | OPC "Identify and Analyze Risks" | <https://primavera.oraclecloud.com/help/en/user/90788.htm> | 2 | Risk types, risk factors as percentage, cumulative schedule impact, program matrix |
| 4 | OPC "Risk Iteration Analysis Overview" | <https://primavera.oraclecloud.com/help/en/user/240574.htm> | 2 | Deterministic vs random scenario comparison |
| 5 | Safran Risk docs, "Project Risks" (updated Nov 26, 2026) | <https://docs.safran.com/docs/safran-risk-project-risks> | 2 | Probability default, absolute impact in days/hours, distributions, pre/post mitigation |
| 6 | Safran Risk docs, "Global Risks" (May 21, 2025) | <https://docs.safran.com/docs/safran-risk-global-risks> | 2 | Corporate risk structure across a portfolio |
| 7 | Safran Risk docs, "Analyze" (Nov 25, 2026) | <https://docs.safran.com/docs/safran-risk-analyze> | 2 | Include/exclude risks, sampling options |
| 8 | Safran Risk docs, "Schedule Risk Analysis" (Nov 10, 2025) | <https://docs.safran.com/docs/safran-project-schedule-risk-analysis> | 2 | Consulted, not cited in prose; no claim relies on it |
| 9 | Safran blog, "Integrated Risk Modeling" (Nov 13, 2015) | <https://www.safran.com/blog/integrated-risk-modeling-with-safran-risk> | 3 | Uncertainty risks in driver analysis |
| 10 | IQRM, "How to Run QSRA in Safran Risk" (no year shown; third-party trainer) | <https://iqrm.net/blog/schedule-risk-analysis-safran-risk> | 3 | Imports from P6 / Microsoft Project |
| 11 | Deltek, Acumen Risk & 360 (vendor, 2026) | <https://www.deltek.com/products/delivery-assurance/ppm/acumen/risk-360/> | 3 | Automated risk register, PPM Risk, schedule export |
| 12 | Ten Six, "Deltek Acumen Risk Analysis Settings" (third-party trainer) | <https://tensix.com/deltek-acumen-risk-analysis-settings/> | 3 | Four scenarios (uncertainty only / with risk events / mitigated), 1000 iterations |
| 13 | Lumivero, @RISK (vendor, 2026) | <https://lumivero.com/products/at-risk/> | 3 | Excel desktop, Predict! for portfolio registers, 90+ distributions |
| 14 | Lumivero, ScheduleRiskAnalysis (vendor, 2026) | <https://lumivero.com/products/decision-tools/scheduleriskanalysis/> | 3 | Excel risk registers linked to schedule, P6/MSP import, volume licensing |
| 15 | Vose Software, Tamara (updated Oct 2026; vendor-authored) | <https://www.vosesoftware.com/Project-Risk/> | 3 | Six risk-event kinds, separation from uncertainty, Pelican register, price |
| 16 | Vose Software, "6 Best Project Risk Management Tools" (Oct 2026; discloses Tamara is its own product) | <https://www.vosesoftware.com/Project-Risk/Six-Best-Project-Risk-Analysis-Tools.php> | 3 | Cross-tool comparison, 3-year prices, P6/MSP dependence |
| 17 | Intaver, RiskyProject Lite (vendor, 2026) | <https://intaver.com/products/riskyproject-lite/> | 3 | Risk events (fixed/relative delay), Enterprise multi-user features (inferred from feature-table marks), price |
| 18 | David Hulett, risk driver method (projectrisk.com; no date on page) | <https://projectrisk.com/schedule_risk_analysis_using_risk_drivers.html> | 3 | Probability + multiplicative impact, P80 contingency worked example |
| 19 | Microsoft Support, "Project Online: Best practices for managing risks" | <https://support.microsoft.com/en-us/project/project-online-best-practices-for-managing-risks> | 2 | Title/Probability/Impact fields, Exposure = Probability x Impact |

## B. Developer-tool-native risk tracking ([reference](references/dev-tool-native.md))

| # | Source | URL | Tier | Data extracted |
|---|---|---|---|---|
| 20 | Atlassian Marketplace, Risk Register for Jira (Berk Karabacak) | <https://marketplace.atlassian.com/apps/105833099/risk-register-for-jira> | 3 | 5x5 heat map, portfolio view, 8 installs, free up to 10 users |
| 21 | Marketplace, Risk Register (ProjectBalm) | <https://marketplace.atlassian.com/apps/1213146/risk-register> | 3 | 1,680 installs, Cloud/Server/DC, SOC 2 Type II, JQL-scoped registers |
| 22 | ProjectBalm docs, "Creating and assessing risks" | <https://projectbalm.atlassian.net/wiki/spaces/DOC/pages/1430519965/Creating+and+assessing+risks> | 2 | Probability/impact sliders, level computed from risk model |
| 23 | ProjectBalm docs, "Configuring a risk register" | <https://projectbalm.atlassian.net/wiki/spaces/DOC/pages/1430389294/Configuring+a+risk+register> | 2 | Register scoped to space or saved filter |
| 24 | ProjectBalm docs, "Risk Register User Guide (Cloud)" | <https://projectbalm.atlassian.net/wiki/spaces/DOC/pages/1436352547/Risk+Register+User+Guide+Cloud> | 2 | Per-register administrators, permissions |
| 25 | Marketplace, Risk Register, Risk Management (BOJA Technology) | <https://marketplace.atlassian.com/apps/1223298/risk-register-risk-management-for-jira-confluence> | 3 | 618 installs, Cloud only, configurable matrix, JQL registers |
| 26 | BOJA docs, "Risk Registers Overview" (Oct 10, 2025) | <https://bojaprod.atlassian.net/wiki/spaces/ARM/pages/1001849004> | 2 | Project / JQL / board registers, aggregation |
| 27 | Marketplace, Hedge (Appfire) | <https://marketplace.atlassian.com/apps/1227408/hedge-risk-management-risk-register-risk-matrix-for-jira> | 3 | Probability/impact or likelihood/consequence, 308 installs |
| 28 | Marketplace, easeRisk (Ease Solutions) | <https://marketplace.atlassian.com/apps/1231671/easerisk-risk-management-for-jira> | 3 | Matrix of two metrics, formula editor, 25 installs, Cloud + DC |
| 29 | easeRisk docs, "Risk Register" (updated Feb 12, year not shown) | <https://easesolutions.atlassian.net/wiki/spaces/RM4J/pages/2381119495/Risk+Register> | 2 | Risk and measure issue types |
| 30 | easeRisk docs, "Managing Risk Formulas" (updated Aug 17, year not shown) | <https://easesolutions.atlassian.net/wiki/spaces/RM4J/pages/2379481103/Managing+Risk+Formulas> | 2 | Formula on risk fields, example Exposure = Impact x Probability, Data Center only |
| 31 | Marketplace, T Risk Register (Tronikel) | <https://marketplace.atlassian.com/apps/1232302/t-risk-register> | 3 | Optional numeric "risk budget value", aggregated; 16 installs |
| 32 | Marketplace, Risk Register & Risk Management (Clearlane) | <https://marketplace.atlassian.com/apps/2744029194/risk-register-risk-management-for-jira-by-clearlane> | 3 | 5x5 map, FMEA template, cross-project view |
| 33 | Marketplace, Risk Manager (Optimizory) | <https://marketplace.atlassian.com/apps/3777426449/risk-manager-for-jira> | 3 | Probability and severity mapping, 10 installs |
| 34 | Marketplace, Risk Analyzer for Jira (Pro) | <https://marketplace.atlassian.com/apps/1225439/risk-analyzer-for-jira-pro> | 3 | Custom levels, six risk fields, 305 installs |
| 35 | Marketplace, Risk Analyzer for Jira (Lite) | <https://marketplace.atlassian.com/apps/1232230/risk-analyzer-for-jira-lite> | 3 | Lite limits (5/5/5 levels), 162 installs |
| 36 | Marketplace, Risk Management for Jira (jPlugs) | <https://marketplace.atlassian.com/apps/5245/risk-management-for-jira> | 3 | Risk Index = Consequence x Probability, Data Center only, 141 installs |
| 37 | Jira Align help, "Create risks" | <https://help.jiraalign.com/hc/en-us/articles/115001074487-Create-risks> | 2 | Status/Occurrence/Impact drop-downs, ROAM resolution |
| 38 | Jira Align help, "Risks overview" | <https://help.jiraalign.com/hc/en-us/articles/115001106148-Risks-overview> | 2 | Risk object, Standard/Enterprise editions, owners |
| 39 | Jira Align help, "Visualize risks" | <https://help.jiraalign.com/hc/en-us/articles/115001097067-Visualize-risks> | 2 | ROAM report by portfolio/program/PI |
| 40 | Jira Align help, "More actions for risks" | <https://help.jiraalign.com/hc/en-us/articles/115003438474-More-actions-for-risks> | 2 | Mass move across PIs/programs |
| 41 | Jira Align help, "Program board" | <https://help.jiraalign.com/hc/en-us/articles/115005049268-Program-board> | 2 | Program board risk codes, no extra calculations |
| 42 | Microsoft Learn, "Track bugs, issues, & risks in Azure Boards" CMMI field reference (updated 2025-10-27) | <https://learn.microsoft.com/en-us/azure/devops/boards/work-items/guidance/cmmi/guidance-bugs-issues-risks-field-reference-cmmi?view=azure-devops> | 2 | Risk Probability field 1-99, mitigation fields, no impact field listed |
| 43 | Microsoft Learn, "Work item fields for Agile and Scrum" | <https://learn.microsoft.com/en-us/azure/devops/boards/work-items/guidance/work-item-field?view=azure-devops> | 2 | Field names only |
| 44 | Isaac Sacolick, StarCIO (Aug 2025) | <https://drive.starcio.com/2025/08/agile-risk-registry-jira-azure-devops/> | 3 | Jira/ADO lack built-in registries, 1-10 x 1-10, JQL roll-up |
| 45 | kieranpotts/risks (GitHub) | <https://github.com/kieranpotts/risks> | 3 | Version-controlled risk register template for threat modeling |
| 46 | grcengineering/risk-register-templates (GitHub) | <https://github.com/grcengineering/risk-register-templates> | 3 | Scripts creating registers in Jira/Asana |
| 47 | Asana, risk register template | <https://asana.com/templates/risk-register> | 3 | Qualitative likelihood, 1-5 impact |
| 48 | monday.com support, portfolio Risk Insights (Aug 28, 2026) | <https://support.monday.com/hc/en-us/articles/22551628427666-The-portfolio-Risk-Insights> | 2 | AI-detected risk, Enterprise plan |
| 49 | GitScrum docs, software project risk management | <https://docs.gitscrum.com/en/best-practices/risk-management-for-software-projects> | 3 | High/Med/Low scoring, schedule bands |
| 50 | Attract Group (Sep 3, 2026) | <https://attractgroup.com/blog/software-project-risk-management/> | 3 | 1-5 x 1-5 exposure, mitigation tasks in backlog |
| 51 | Smartsheet, "9 Best Project Risk Management Software in 2026" (vendor ranks itself first) | <https://www.smartsheet.com/content/best-project-risk-management-software> | 3 | Jira/Riskonnect/Wrike characterizations |
| 52 | Marketplace, Delivery Forecast for Jira (EvolRed) | <https://marketplace.atlassian.com/apps/2963365669/delivery-forecast-for-jira> | 3 | Throughput Monte Carlo, 10,000 replays |
| 53 | Marketplace, Monte Carlo simulations for Jira (Broken Build, Data Center) | <https://marketplace.atlassian.com/apps/3888405750/monte-carlo-simulations-for-jira-agile-charts-reports-kpis> | 3 | SOC 2 Type 2, DC versions, multi-team |
| 54 | Broken Build, Agile Monte Carlo charts | <https://www.brokenbuild.net/apps/agile-monte-carlo-charts> | 3 | When/How-many charts, P50-P95, what-if |
| 55 | Broken Build blog (Jun 23, 2026) | <https://www.brokenbuild.net/blog/a-monte-carlo-forecast-you-can-plan-in-time-and-drill-into> | 3 | Forecast uncertainty framing |
| 56 | Focused Objective (Troy Magennis) | <https://www.focusedobjective.com/> | 3 | Free forecasting spreadsheets, "risk" listed among models |
| 57 | Bart Masters, Expedia Group Tech (May 26, 2020) | <https://medium.com/expedia-group-tech/monte-carlo-forecasting-in-software-delivery-474bb49cb3f9> | 3 | Throughput Monte Carlo example, 85% date |

## C. Enterprise GRC / ERM / PPM and open source ([reference](references/enterprise-grc-ppm.md))

| # | Source | URL | Tier | Data extracted |
|---|---|---|---|---|
| 58 | ServiceNow Community, "Risk Register (Qualitative Scoring)" (Aug 2026; user thread, not vendor docs) | <https://www.servicenow.com/community/grc-forum/risk-register-qualitative-scoring/m-p/3591260> | 4 | IRM scoring described by a user as currency-based |
| 59 | Archer help, Risk Management solution (2026) | <https://help.archerirm.cloud/archersolutions/en-us/Content/ArcherSolutions/risk_management.htm> | 2 | Configurable impact/likelihood, roles, business units |
| 60 | Archer, Enterprise & Operational Risk (2026) | <https://www.archerirm.com/enterprise-operational-risk> | 3 | One register, client counts |
| 61 | LogicGate, Enterprise Risk Management (2026) | <https://www.logicgate.ai/solutions/enterprise-risk-management/> | 3 | Financial quantification, Jira listed |
| 62 | Riskonnect, Project Risk Management Software (2026-05-30) | <https://riskonnect.com/project-risk-management-software/> | 3 | Schedule/cost Monte Carlo claim, project-to-enterprise register |
| 63 | Riskonnect, Risk Register Software (2026-09-09) | <https://riskonnect.com/en-gb/risk-register-software/> | 3 | Likelihood and impact captured |
| 64 | Broadcom KB 27099, Clarity PPM risk score calculation | <https://knowledge.broadcom.com/external/article/27099/clarity-ppm-risk-scores-calculation-de.html> | 2 | Probability x Impact, levels 1-3, bands |
| 65 | Broadcom TechDocs, Clarity 16.1.0 Project Risk Register report | <https://techdocs.broadcom.com/us/en/ca-enterprise-software/business-management/clarity-project-and-portfolio-management-ppm-on-premise/16-1-0/advanced-reporting-with-jaspersoft/pmo-accelerator-advanced-reporting-content/project-management-reports/project-risk-register.html> | 2 | Roll-up of risk impact by category, OBS filter |
| 66 | Broadcom TechDocs, Clarity 16.2.0 Investment Risk Register | <https://techdocs.broadcom.com/us/en/ca-enterprise-software/business-management/clarity-project-and-portfolio-management-ppm-on-premise/16-2-0/advanced-reporting-with-jaspersoft/pmo-accelerator-advanced-reporting-content/investment-management-reports/Investment-Risk-Register.html> | 2 | Risks across investments |
| 67 | Broadcom TechDocs, Clarity 16.2.3 classic risks/issues/change requests | <https://techdocs.broadcom.com/us/en/ca-enterprise-software/business-management/clarity-project-and-portfolio-management-ppm-on-premise/16-2-3/Using-Classic-Clarity-PPM/project-management/project-risks-issues-change-requests-and-action-items.html> | 2 | "Change in Schedule" days on change requests |
| 68 | Broadcom TechDocs, Clarity 16.1.0 new UX manage risks | <https://techdocs.broadcom.com/us/en/ca-enterprise-software/business-management/clarity-project-and-portfolio-management-ppm-on-premise/16-1-0/using/new-user-experience-create-open-and-view-projects/new-user-experience-manage-risks-issues-and-changes.html> | 2 | Risks attach to investments, weighted-average formula |
| 69 | Planview ProjectAdvantage (2026) | <https://www.planview.com/products-solutions/products/planview-projectadvantage/> | 3 | Risk tracking across projects, Critical-Chain support |
| 70 | SimpleRisk, open source | <https://www.simplerisk.com/deployment/open-source> | 3 | Free core, unlimited users, roles |
| 71 | eramba | <https://www.eramba.org/> | 3 | Editions and flat annual fees |
| 72 | OpenGRC (GitHub) | <https://github.com/LeeMangold/OpenGRC> | 3 | Elastic License 2.0, self-hosted |
| 73 | Open Risk Register | <https://openriskregister.org/source-code/> | 3 | Browser-local, no server |

## D. Method evidence and counter-perspectives ([reference](references/method-evidence.md))

| # | Source | URL | Tier | Data extracted |
|---|---|---|---|---|
| 74 | Vatanpour, Hrudey, Dinu (2015), Int J Environ Res Public Health 12(8):9575-9588 | <https://pmc.ncbi.nlm.nih.gov/articles/PMC4555299/> | 1 | Risk matrix limitations, case study, caveats |
| 75 | Thomas, Bratvold, Bickel (2014), SPE Economics & Management, SPE 166269 | <https://maverisk.nl/wp-content/uploads/TheRiskofUsingRiskMatrices.pdf> | 1 | No published evidence matrices improve decisions; scale-direction reversal |
| 76 | Hubbard Decision Research webinar slides (22 Jul 2020) | <https://hubbardresearch.com/wp-content/uploads/2020/07/The-Failure-of-Risk-Management-Webinar-22-July-2020-PDF.pdf> | 3 | Recommends probabilistic methods over matrices |
| 77 | Onplana, "Critical Chain Project Management: Buffers, Not Padding" (Sep 27, 2026; vendor blog) | <https://onplana.com/blog/critical-chain-project-management> | 3 | Pooled buffers vs task padding |
| 78 | WIQRO, project risk register guide (Oct 7, 2026; vendor blog) | <https://wiqro.com/blog/project-risk-register-guide> | 3 | 5x5 matrix, "3-week delay" example impact |
| 79 | Alltena, risk register guide (Mar 28, 2026; vendor blog) | <https://alltena.com/en/blog/project-management/risk-management/risk-register/> | 3 | Qualitative or quantitative (percent, euros, days) scoring |
| 80 | Vose Software, "Primavera P6 Schedule Risk & Contingency" (vendor-authored) | <https://www.vosesoftware.com/Articles/Primavera-risk-analysis.php> | 3 | Risk events vs. range uncertainty; P80 minus deterministic date = schedule contingency |

## Inaccessible or empty sources (not cited for any claim)

Fetch FAILED: Cox (2008) Wiley abstract (403), arXiv 2103.05440 (SSL error), Wikipedia Risk matrix (429), PMI critical-chain pages (403), ResearchGate Magennis paper (403), Resolver and Sprinto comparisons (403), Deltek Acumen help pages (404), Broadcom Clarity 16.0.3 Investment Risk Register (404), Riskonnect fact sheet PDF (404), ServiceNow product and data-sheet pages (timeout), Intaver RiskyProject Professional (DNS), monday.com program-risk-register template (SSL), Tameflow CCPM (404).
Fetched but no usable body text: Atlassian Community risk posts, Observable Magennis notebook, SlideShare Magennis deck, Deltek learning bundle (login page).

## Machine-readable index

Tier and title per citation (generated from the tables above for the run report).

**[1]** Oracle Primavera Cloud Risk Management User Guide (Oct 19, 2026)
**Tier:** 2

**[2]** OPC "Risk Analysis Prerequisites" (Oct 19, 2026)
**Tier:** 2

**[3]** OPC "Identify and Analyze Risks"
**Tier:** 2

**[4]** OPC "Risk Iteration Analysis Overview"
**Tier:** 2

**[5]** Safran Risk docs, "Project Risks" (updated Nov 26, 2026)
**Tier:** 2

**[6]** Safran Risk docs, "Global Risks" (May 21, 2025)
**Tier:** 2

**[7]** Safran Risk docs, "Analyze" (Nov 25, 2026)
**Tier:** 2

**[8]** Safran Risk docs, "Schedule Risk Analysis" (Nov 10, 2025)
**Tier:** 2

**[9]** Safran blog, "Integrated Risk Modeling" (Nov 13, 2015)
**Tier:** 3

**[10]** IQRM, "How to Run QSRA in Safran Risk" (no year shown; third-party trainer)
**Tier:** 3

**[11]** Deltek, Acumen Risk & 360 (vendor, 2026)
**Tier:** 3

**[12]** Ten Six, "Deltek Acumen Risk Analysis Settings" (third-party trainer)
**Tier:** 3

**[13]** Lumivero, @RISK (vendor, 2026)
**Tier:** 3

**[14]** Lumivero, ScheduleRiskAnalysis (vendor, 2026)
**Tier:** 3

**[15]** Vose Software, Tamara (updated Oct 2026; vendor-authored)
**Tier:** 3

**[16]** Vose Software, "6 Best Project Risk Management Tools" (Oct 2026; discloses Tamara is its own product)
**Tier:** 3

**[17]** Intaver, RiskyProject Lite (vendor, 2026)
**Tier:** 3

**[18]** David Hulett, risk driver method (projectrisk.com; no date on page)
**Tier:** 3

**[19]** Microsoft Support, "Project Online: Best practices for managing risks"
**Tier:** 2

**[20]** Atlassian Marketplace, Risk Register for Jira (Berk Karabacak)
**Tier:** 3

**[21]** Marketplace, Risk Register (ProjectBalm)
**Tier:** 3

**[22]** ProjectBalm docs, "Creating and assessing risks"
**Tier:** 2

**[23]** ProjectBalm docs, "Configuring a risk register"
**Tier:** 2

**[24]** ProjectBalm docs, "Risk Register User Guide (Cloud)"
**Tier:** 2

**[25]** Marketplace, Risk Register, Risk Management (BOJA Technology)
**Tier:** 3

**[26]** BOJA docs, "Risk Registers Overview" (Oct 10, 2025)
**Tier:** 2

**[27]** Marketplace, Hedge (Appfire)
**Tier:** 3

**[28]** Marketplace, easeRisk (Ease Solutions)
**Tier:** 3

**[29]** easeRisk docs, "Risk Register" (updated Feb 12, year not shown)
**Tier:** 2

**[30]** easeRisk docs, "Managing Risk Formulas" (updated Aug 17, year not shown)
**Tier:** 2

**[31]** Marketplace, T Risk Register (Tronikel)
**Tier:** 3

**[32]** Marketplace, Risk Register & Risk Management (Clearlane)
**Tier:** 3

**[33]** Marketplace, Risk Manager (Optimizory)
**Tier:** 3

**[34]** Marketplace, Risk Analyzer for Jira (Pro)
**Tier:** 3

**[35]** Marketplace, Risk Analyzer for Jira (Lite)
**Tier:** 3

**[36]** Marketplace, Risk Management for Jira (jPlugs)
**Tier:** 3

**[37]** Jira Align help, "Create risks"
**Tier:** 2

**[38]** Jira Align help, "Risks overview"
**Tier:** 2

**[39]** Jira Align help, "Visualize risks"
**Tier:** 2

**[40]** Jira Align help, "More actions for risks"
**Tier:** 2

**[41]** Jira Align help, "Program board"
**Tier:** 2

**[42]** Microsoft Learn, "Track bugs, issues, & risks in Azure Boards" CMMI field reference (updated 2025-10-27)
**Tier:** 2

**[43]** Microsoft Learn, "Work item fields for Agile and Scrum"
**Tier:** 2

**[44]** Isaac Sacolick, StarCIO (Aug 2025)
**Tier:** 3

**[45]** kieranpotts/risks (GitHub)
**Tier:** 3

**[46]** grcengineering/risk-register-templates (GitHub)
**Tier:** 3

**[47]** Asana, risk register template
**Tier:** 3

**[48]** monday.com support, portfolio Risk Insights (Aug 28, 2026)
**Tier:** 2

**[49]** GitScrum docs, software project risk management
**Tier:** 3

**[50]** Attract Group (Sep 3, 2026)
**Tier:** 3

**[51]** Smartsheet, "9 Best Project Risk Management Software in 2026" (vendor ranks itself first)
**Tier:** 3

**[52]** Marketplace, Delivery Forecast for Jira (EvolRed)
**Tier:** 3

**[53]** Marketplace, Monte Carlo simulations for Jira (Broken Build, Data Center)
**Tier:** 3

**[54]** Broken Build, Agile Monte Carlo charts
**Tier:** 3

**[55]** Broken Build blog (Jun 23, 2026)
**Tier:** 3

**[56]** Focused Objective (Troy Magennis)
**Tier:** 3

**[57]** Bart Masters, Expedia Group Tech (May 26, 2020)
**Tier:** 3

**[58]** ServiceNow Community, "Risk Register (Qualitative Scoring)" (Aug 2026; user thread, not vendor docs)
**Tier:** 4

**[59]** Archer help, Risk Management solution (2026)
**Tier:** 2

**[60]** Archer, Enterprise & Operational Risk (2026)
**Tier:** 3

**[61]** LogicGate, Enterprise Risk Management (2026)
**Tier:** 3

**[62]** Riskonnect, Project Risk Management Software (2026-05-30)
**Tier:** 3

**[63]** Riskonnect, Risk Register Software (2026-09-09)
**Tier:** 3

**[64]** Broadcom KB 27099, Clarity PPM risk score calculation
**Tier:** 2

**[65]** Broadcom TechDocs, Clarity 16.1.0 Project Risk Register report
**Tier:** 2

**[66]** Broadcom TechDocs, Clarity 16.2.0 Investment Risk Register
**Tier:** 2

**[67]** Broadcom TechDocs, Clarity 16.2.3 classic risks/issues/change requests
**Tier:** 2

**[68]** Broadcom TechDocs, Clarity 16.1.0 new UX manage risks
**Tier:** 2

**[69]** Planview ProjectAdvantage (2026)
**Tier:** 3

**[70]** SimpleRisk, open source
**Tier:** 3

**[71]** eramba
**Tier:** 3

**[72]** OpenGRC (GitHub)
**Tier:** 3

**[73]** Open Risk Register
**Tier:** 3

**[74]** Vatanpour, Hrudey, Dinu (2015), Int J Environ Res Public Health 12(8):9575-9588
**Tier:** 1

**[75]** Thomas, Bratvold, Bickel (2014), SPE Economics & Management, SPE 166269
**Tier:** 1

**[76]** Hubbard Decision Research webinar slides (22 Jul 2020)
**Tier:** 3

**[77]** Onplana, "Critical Chain Project Management: Buffers, Not Padding" (Sep 27, 2026; vendor blog)
**Tier:** 3

**[78]** WIQRO, project risk register guide (Oct 7, 2026; vendor blog)
**Tier:** 3

**[79]** Alltena, risk register guide (Mar 28, 2026; vendor blog)
**Tier:** 3

**[80]** Vose Software, "Primavera P6 Schedule Risk & Contingency" (vendor-authored)
**Tier:** 3
