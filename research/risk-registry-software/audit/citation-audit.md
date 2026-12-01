# Citation audit: risk-registry-software

Isolated sonnet agent with no research context; method: grep of each cited URL's fetched text against the claims citing it (a targeted spot-check, not a line-by-line read of every cited sentence). Result before fixes: 69 VERIFIED, 7 PARTIAL, 2 INACCURATE, 1 DRIFT, 0 INACCESSIBLE/NOT FOUND, across 79 citations. Corrections were then applied; all items below are **Status: RESOLVED**.

| # | Grade | Issue | Resolution |
|---|---|---|---|
| 64 | INACCURATE | Score bands 1-3 / 4-6 / 7-9 not in Broadcom KB 27099; KB says the degree comes from an admin-defined risk score matrix | **Status: RESOLVED.** Reworded in [enterprise-grc-ppm.md](../references/enterprise-grc-ppm.md); Green 1-3 / Yellow 4-6 now cited to #67 (classic UI page); the 7-9 band is no longer stated |
| 55 | INACCURATE | "Blog quotes 10,000" simulations is not in any Broken Build file; 10,000 is Delivery Forecast's figure | **Status: RESOLVED.** Disagreement removed; 100,000 [54] vs. Delivery Forecast's 10,000 [52] now described as different products |
| 15, 16 | PARTIAL | Two Vose quotes not in the cited pages; first is in the Vose Primavera article, second differs in wording | **Status: RESOLVED.** Added citation #80 and used the verbatim wording |
| 51 | DRIFT | Smartsheet makes no negative statement about schedule days or Monte Carlo | **Status: RESOLVED.** Reworded as an absence of mention |
| 74 | PARTIAL | "strongly applicable" / "ISO 31010" appear only in Thomas et al. [75] | **Status: RESOLVED.** Attributed to [75]; [74] refers to "an ISO standard" |
| 54 | PARTIAL | "P50-P95" shorthand and free-for-10-users placement | **Status: RESOLVED.** Percentile bands P50 / P70 / P85 / P95 and the free tier cited to [54]; SOC 2 to [53] |
| 62 | PARTIAL | "Unlimited risk registers" is on the register page (#63); "complementary" paraphrase about Jira | **Status: RESOLVED.** Cited [63]; Jira framing replaced by the page's own wording |
| 29 | PARTIAL | "Boards for portfolio and program risk management" is on the Marketplace listing | **Status: RESOLVED.** Cited [28] |
| 41 | PARTIAL | "no additional calculations" is a report-wide note | **Status: RESOLVED.** Reworded |

Verified without change: 1-14, 17-28, 30-50, 52, 53, 56-61, 63, 65-73, 75-79 (install counts, Hulett figures, Thomas and Hubbard quotes, Onplana quotes, OpenGRC licence history, EUR/USD prices). Absence claims confirmed by grep across all fetched files: no mention of SSO, SAML or single sign-on anywhere; no Jira, GitHub or Azure DevOps in the Oracle, Safran, Deltek, Lumivero, Vose, Intaver, IQRM or Ten Six files. Citation #30 was fetched after the main batch (file `easerisk-formulas.md`) and is verified. Not read line by line by the auditor: #8, finer details of #26, #31, #36, #65, #66, #68, #69.

## Grade Ledger

Grades as issued by the auditor before corrections (see table above for resolutions). #80 was added after the audit and is not graded.

[1] VERIFIED
[2] VERIFIED
[3] VERIFIED
[4] VERIFIED
[5] VERIFIED
[6] VERIFIED
[7] VERIFIED
[8] VERIFIED
[9] VERIFIED
[10] VERIFIED
[11] VERIFIED
[12] VERIFIED
[13] VERIFIED
[14] VERIFIED
[15] PARTIAL
[16] PARTIAL
[17] VERIFIED
[18] VERIFIED
[19] VERIFIED
[20] VERIFIED
[21] VERIFIED
[22] VERIFIED
[23] VERIFIED
[24] VERIFIED
[25] VERIFIED
[26] VERIFIED
[27] VERIFIED
[28] VERIFIED
[29] PARTIAL
[30] VERIFIED
[31] VERIFIED
[32] VERIFIED
[33] VERIFIED
[34] VERIFIED
[35] VERIFIED
[36] VERIFIED
[37] VERIFIED
[38] VERIFIED
[39] VERIFIED
[40] VERIFIED
[41] PARTIAL
[42] VERIFIED
[43] VERIFIED
[44] VERIFIED
[45] VERIFIED
[46] VERIFIED
[47] VERIFIED
[48] VERIFIED
[49] VERIFIED
[50] VERIFIED
[51] DRIFT
[52] VERIFIED
[53] VERIFIED
[54] PARTIAL
[55] INACCURATE
[56] VERIFIED
[57] VERIFIED
[58] VERIFIED
[59] VERIFIED
[60] VERIFIED
[61] VERIFIED
[62] PARTIAL
[63] VERIFIED
[64] INACCURATE
[65] VERIFIED
[66] VERIFIED
[67] VERIFIED
[68] VERIFIED
[69] VERIFIED
[70] VERIFIED
[71] VERIFIED
[72] VERIFIED
[73] VERIFIED
[74] PARTIAL
[75] VERIFIED
[76] VERIFIED
[77] VERIFIED
[78] VERIFIED
[79] VERIFIED
