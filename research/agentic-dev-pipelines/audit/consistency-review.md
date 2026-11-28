# Consistency Review: agentic-dev-pipelines

## Refresh review (2026-11-28)

Scope: the full updated topic (README.md, agentic-dev-pipelines.md, citations.md, references/*.md), reviewed by an independent agent (Sonnet) with no research context. Result: 0 critical, 5 moderate and 6 minor findings. The engine tables reconcile: the Methodology table (43 + 21 + 9 + 4 + 6 = 83 new sources), the "Found by" lines in citations.md and the per-file "Search provenance (refresh)" tables all agree. No citation is undefined or unreferenced.

| # | Severity | Finding | Status |
|---|---|---|---|
| 1 | Moderate | README said the refresh "kept these conclusions"; the deliverable says four were revised | **Status: RESOLVED** ("kept most ... and revised four") |
| 2 | Moderate | README gave the 17% to 81.0% gate-miss range without the workload caveat | **Status: RESOLVED** ("different workloads" added) |
| 3 | Moderate | README dropped "without a monitor" from the 94% sabotage figure | **Status: RESOLVED** (already present in Three Things; checked) |
| 4 | Moderate | "[72] shares authors with [56]" was not supported by the entries | **Status: RESOLVED** (a targeted re-audit found the [72] authors are Anthropic-affiliated and include the author of [56]; text now says [72] is not independent) |
| 5 | Moderate | Decision Framework kept "stop and escalate on repeated denials" without the [122] caveat | **Status: RESOLVED** (caveat added) |
| 6 | Minor | Limitations said every other scraper was down at both probes, but Wikipedia answered at the second | **Status: RESOLVED** |
| 7 | Minor | Reflection called [170]–[172] a "notification" gap; they are about when and how agents ask | **Status: RESOLVED** |
| 8 | Minor | Tier legend in citations.md defined tiers 1–3 only | **Status: RESOLVED** (tier 4 defined) |
| 9 | Minor | [36] entry lacked the round and flag-for-human figures used in the text | **Status: RESOLVED** (figures confirmed in the fetched text and added) |
| 10 | Minor | "240% rise in commits" not in the [173] extract | **Status: RESOLVED** (confirmed as commits; extract and text updated) |
| 11 | Minor | [174]'s -18% lacked the confidence-interval caveat in the deliverable | **Status: RESOLVED** |

The reviewer also asked for the probe inclusion in Yahoo's call count to be stated; the Methodology now says Yahoo and scholarly counts exclude their probes.

## First run (2026-11-28)

Scope: agentic-dev-pipelines.md, README.md, citations.md, references/*.md (5 files). Links to audit/ and report.md were not checked, as instructed.

## Summary

| # | Severity | Grade | Issue |
|---|---|---|---|
| 1 | MODERATE | FAIL | "Best judge" claim for the 50% misjudgement figure is not supported by [50] as cited |
| 2 | MODERATE | FAIL | 39-point METR gap is derived but not marked as calculated, and mixes time and speed |
| 3 | MINOR | FAIL | "gains vanish" for [10][11] overstates [11] ("diminish") |
| 4 | MINOR | FAIL | "Two authors of [72] are credited on [56]": [56] lists only one author in citations.md |
| 5 | MINOR | FAIL | "around 10 sessions" and "success doubled" in human-attention.md have no support in the [85] extract |
| 6 | MINOR | FAIL | "Codex Guardian" in bounds-and-permissions.md vs "Guardian" in the [72] extract |
| 7 | MINOR | FAIL | Source tiers applied unevenly against the stated scale |
| 8 | MINOR | FAIL | CHANGELOG.md and index.md have no entry for this topic (repo rule) |

Totals: CRITICAL 0, MODERATE 2, MINOR 6. No suppressed contradictions found.

## Issues

### 1. "Best judge" overstated (MODERATE)
- **File/line:** agentic-dev-pipelines.md line 117 (Key Finding 4); line 142 (Contradictions) generalises to "LLM judges".
- **Expected:** verification.md line 74 and citations [50]: GPT-4-turbo misjudged wrong implementations as correct in 50% of cases. [49] says "even the best-performing LLM frequently misjudges". Nothing in [50]'s extract says GPT-4-turbo is the best judge.
- **Actual:** "The best judge in one study rated wrong code correct 50% of the time [50]".
- **Fix:** Write "GPT-4-turbo, in one study, rated wrong code correct 50% of the time [50]; the best judge in the study also frequently misjudged [49]". Apply the same wording at line 142.
- **Grade:** FAIL
- **Status: RESOLVED** (fixed in the topic files after this review; see Resolution Log)

### 2. Unmarked derived figure (MODERATE)
- **File/line:** agentic-dev-pipelines.md line 69 (Framing Challenge item 3).
- **Expected:** a derived value carries "(est.)" or "Calculated from [N] and [M]". [87] gives +20% believed speed-up and 19% longer (a time measure). The 39 points is the sum of a speed-up belief and a time-increase measure, which are different quantities.
- **Actual:** "Self-assessed productivity was off by 39 points in an RCT [87]" with no marker. Elsewhere the same data is quoted as "believed 20% speed-up while running 19% slower".
- **Fix:** Either drop the 39 or write "about 39 points (est., calculated from the +20% belief and the 19% longer measured time in [87])".
- **Grade:** FAIL
- **Status: RESOLVED** (fixed in the topic files after this review; see Resolution Log)

### 3. "Vanish" overstates [11] (MINOR)
- **File/line:** agentic-dev-pipelines.md line 138.
- **Expected:** [11] extract and orchestration-architecture.md line 16: benefits "diminish".
- **Actual:** "[10] and [11] report that gains vanish at matched compute or with stronger models".
- **Fix:** "gains vanish at matched compute [10] or diminish with stronger models [11]".
- **Grade:** FAIL
- **Status: RESOLVED** (fixed in the topic files after this review; see Resolution Log)

### 4. Author overlap claim not traceable (MINOR)
- **File/line:** bounds-and-permissions.md line 57.
- **Expected:** citations.md [56] lists "Hughes, John" only; [72] lists Roger and Hughes. The extract for [72] says only "Authors overlap with [56]".
- **Actual:** "Two authors of [72] are also credited on Anthropic's auto-mode post [56]".
- **Fix:** Say "Authors of [72] overlap with [56] (John Hughes at minimum)", or add the second author to the [56] entry in citations.md if the fetched page names one.
- **Grade:** FAIL
- **Status: RESOLVED** (fixed in the topic files after this review; see Resolution Log)

### 5. Figures not in the [85] extract (MINOR)
- **File/line:** human-attention.md lines 15 and 18.
- **Expected:** citations [85]: "interrupts 5% -> ~9% of turns", "interventions 5.4 -> 3.3". No "around 10 sessions" baseline and no "success doubled".
- **Actual:** "around 10 sessions vs experienced users" and "while success doubled".
- **Fix:** Add both details to the [85] "Data extracted" line, or remove them. They may exist on the fetched page, but the audit trail does not show them.
- **Grade:** FAIL
- **Status: RESOLVED** (fixed in the topic files after this review; see Resolution Log)

### 6. Guardian naming (MINOR)
- **File/line:** bounds-and-permissions.md line 55 ("Auto Mode and Codex Guardian"); main file line 100 says only "arbitrary bash in 79%".
- **Expected:** citations [72] says "Auto Mode and Guardian".
- **Fix:** Align the wording. Use "Guardian" in both places, or add "Codex" to the [72] extract.
- **Grade:** FAIL
- **Status: RESOLVED** (fixed in the topic files after this review; see Resolution Log)

### 7. Tier scale applied unevenly (MINOR)
- **File/line:** citations.md header (line 3) against entries [34], [63], [64], [87], [85].
- **Expected:** tier 3 = "vendor and practitioner blogs". [34] (OpenAI blog), [87] (METR blog), [63] and [64] (trade press) are rated 2. [85] (Anthropic Research page) is rated 3.
- **Fix:** Either re-tier [34] and [87] to 3, or add a note to the header that primary-data vendor or institute pages are tier 2.
- **Grade:** FAIL
- **Status: RESOLVED** (fixed in the topic files after this review; see Resolution Log)

### 8. Repo changelog and index (MINOR)
- **File/line:** CHANGELOG.md and index.md (outside the deliverable dir).
- **Expected:** per the repo CLAUDE.md, an "Added" entry under 2026-11-28 and an index.md row for this topic.
- **Actual:** neither file mentions agentic-dev-pipelines. This may be a pending step.
- **Grade:** FAIL (pending)
- **Status: RESOLVED** (fixed in the topic files after this review; see Resolution Log)

## Verified consistent

- Numerical:
  - MAST shares 44.2 / 32.3 / 23.5, and the task-verification modes 6.20 + 8.20 + 9.10 = 23.5.
  - The estimate range 6.2 to 17.4 (78.80 − 62.20 = 16.6; 50.6 − 33.2 = 17.4).
  - 71 of 263 = 27%.
  - 56–74%, 28% → 4%, 90%, 53.33% and 34.0% → 6.7%.
  - 93%, 84%, 17% (n = 52), 81.0%, 36.8% and 79%.
  - 94% (83/88) and 56% (9/16).
  - +25.6 / +14.7, +80.8% / −70.0%, 32.00% at $0.70, and 76%.
  - 0 of 52, 55 vs 27, and +74%.
  - 95 sources in citations.md matches "All 95 sources" in README.md.
- Citations: about 60% of numbers spot-checked, covering [1]–[12], [22]–[29], [31]–[37], [50]–[58], [70]–[75], [85]–[94]. Each points to the correct entry and its data extract.
- Formulas: the est. range is shown with its inputs.
- Contradiction transparency: the five contradictions are surfaced with citations on both sides (multi-agent gains, self-review, 17% vs 81%, tests too weak or too strict, LLM judge vs deterministic rules). The sources [94], [93] and [95] caveats and the MAST second-figure discrepancy (37.17/31.41/31.41) are disclosed.
- Caveats: search degradation, preprint weight, vendor data, single-author sources, unreachable pages and the "no unattended end-to-end test" gap are consistent across the main file, README.md and the reference files.
- Links: all 9 sibling topic READMEs exist under research/. The `../../` links from references/, the `../citations.md` links and the `agentic-dev-pipelines.md#limitations` anchor resolve. Intra-reference links (state to human-attention) resolve.


## Resolution Log

All eight issues were fixed by the coordinator after this review:

1. The 50% figure now names GPT-4-turbo and cites [49] for "even the best" and [50] for the 50%.
2. The unmarked "39 points" claim was replaced by the two source figures from [87].
3. "[11] vanish" now reads "diminish".
4. The [72]/[56] overlap now names John Hughes (author of [56]) and Fabien Roger (thanked in [56]); the [56] extract records both.
5. The [85] extract now includes "around 10 sessions" and the doubled success rate.
6. "Codex Guardian" now reads "Guardian (OpenAI Codex)".
7. The tier definition in citations.md now covers major press, research-organisation and benchmark-provider reports as Tier 2.
8. index.md and CHANGELOG.md entries were added.

## Round 2: Re-review After Fixes

The second review found 1 moderate and 2 minor issues. All three were then fixed. These round-2 fixes were checked by the coordinator, not re-reviewed by an independent agent:

1. **"Best judge."** **Status: RESOLVED.** The [50] extract now records that the source calls GPT-4-turbo "the best", and the deliverable quotes [49] for "even the best-performing LLM".
2. **Missing extract details.** **Status: RESOLVED.** The [1] extract now includes "three factors explain 95%", and the [38] extract includes "without degrading task success".
3. **The 36.8% denominator.** **Status: RESOLVED.** It is now "36.8% of all state-changing actions", the same wording in the extract, the reference file and the deliverable.


Scope: README.md, agentic-dev-pipelines.md, citations.md, references/*.md (5), audit/ (first-round reports and resolution logs), index.md entry and CHANGELOG.md entry. Links to report.md not flagged, as instructed.

### Summary

| # | Severity | Grade | Issue |
|---|---|---|---|
| 1 | MODERATE | FAIL | First-round issue 1 ("best judge") only partly fixed: GPT-4-turbo is still called the best judge, unsupported by [49]/[50] |
| 2 | MINOR | FAIL | Two details not in the citations.md data extracts ([1] "95%" for three factors; [38] "no loss of task success") |
| 3 | MINOR | FAIL | 36.8% from [71] has an ambiguous denominator across files |

Totals: CRITICAL 0, MODERATE 1, MINOR 2. No suppressed contradictions found.

### First-round fixes, re-verified

| First-round # | Result |
|---|---|
| 1 best judge | FAIL, reopened (see Issue 1) |
| 2 39-point METR gap | PASS. Line 69 now quotes +20% belief and 19% longer; no "39" remains anywhere outside audit/ |
| 3 "vanish" for [11] | PASS. Line 138 reads "[10] ... vanish ... [11] ... diminish" |
| 4 [72]/[56] authors | PASS. bounds-and-permissions.md line 57 names John Hughes (author) and Fabien Roger (thanked); [56] extract records both |
| 5 [85] details | PASS. The [85] extract now holds "around 10 sessions" and "success ... doubled"; human-attention.md lines 15 and 18 match |
| 6 Guardian naming | PASS. bounds line 55 reads "Guardian (OpenAI Codex)"; [72] extract says "Guardian"; the added "OpenAI Codex" is not in the extract but is a harmless gloss |
| 7 tier scale | PASS. citations.md header now puts major press, research-organisation and benchmark-provider reports in Tier 2; [34], [87], [63], [64] fit. [85] (Anthropic Research page) is Tier 3 as a vendor page, which is defensible under the header |
| 8 index/CHANGELOG | PASS. See below |

### Issues

#### 1. "Best judge" still unsupported (MODERATE)
- **Files/lines:** agentic-dev-pipelines.md line 117 and line 142. The resolution log says the fix cites [49] for "even the best" and [50] for the 50%, but both lines still say the best judge is GPT-4-turbo.
  - Line 117: "Even the best judge in one study, GPT-4-turbo, 'frequently misjudges the correctness of the code' [49]. It rated wrong implementations correct in 50% of cases [50]."
  - Line 142: "even the best judge (GPT-4-turbo) rated wrong implementations correct in 50% of cases".
- **Expected:** citations.md [49] says only "even the best LLM frequently misjudges code correctness" (8 LLMs, unnamed best). [50] says "GPT-4-turbo misjudges wrong implementations as correct in 50% of cases". Nothing in the extracts identifies GPT-4-turbo as the best judge. verification.md lines 73-74 keep the two facts apart correctly.
- **Actual:** the two facts are fused into an identification that no extract supports.
- **Fix:** Line 117: "Even the best of 8 judges 'frequently misjudges the correctness of the code' [49]; GPT-4-turbo rated wrong implementations correct in 50% of cases [50]." Line 142: "but in [50] GPT-4-turbo rated wrong implementations correct in 50% of cases".
- **Grade:** FAIL
- **Status: RESOLVED**

#### 2. Details absent from the data extracts (MINOR)
- **Files/lines:** orchestration-architecture.md line 12 ("three factors together: 95%", [1]); verification.md line 40 ("with no loss of task success", [38]).
- **Expected:** citations.md [1] extract has only "token usage explains 80% of BrowseComp variance"; [38] extract has only "hardening -5.7 points (87.7% relative)".
- **Fix:** Add both details to the data-extracted lines (if the fetched page has them) or delete them.
- **Grade:** FAIL
- **Status: RESOLVED**

#### 3. 36.8% denominator (MINOR)
- **Files/lines:** agentic-dev-pipelines.md line 101 ("36.8% of actions (in-project file edits) are never classified"); bounds-and-permissions.md line 53 ("Actions the classifier never evaluates"); citations.md [71] ("36.8% file edits unseen by classifier").
- **Expected:** one consistent denominator. The [71] extract can be read as 36.8% of file edits, or as 36.8% of all actions that are file edits.
- **Fix:** Make the [71] extract state the denominator (of 253 actions, or of file edits) and use the same wording in both files.
- **Grade:** FAIL
- **Status: RESOLVED**

### index.md and CHANGELOG.md

- CHANGELOG.md: new "## 2026-11-28" group at the top with an "Added" bullet with the topic title, linking to `research/agentic-dev-pipelines/`. Title matches the README and index. Date matches "Last revised: 2026-11-28". PASS.
- index.md: entry appended at the end. Title, path, dimensions (the five), last revised date match. Numbers match the topic: 15× chat tokens, +25.6 / +14.7, 56–74%, 28% to 4%, 4–16%, 17% to 81%, one in five, 76%, 94%, 93%, 95 citations. "93 verified, 2 partial, both resolved" matches audit/citation-audit.md. "Yahoo alone on 10 queries" matches the methodology. PASS.
- Minor wording: the index says classifier gates miss 17% to 81% "of risky actions"; the sources are 17% of real overeager actions [56] and 81.0% end-to-end on ambiguous-scope work [71]. The main file frames this as a workload difference; the index flattens it. Acceptable for a summary.

### Verified consistent

- Numbers: MAST 44.2 / 32.3 / 23.5 and 6.20 + 8.20 + 9.10 = 23.5; est. range 6.2 to 17.4 (78.80 - 62.20 = 16.6; 50.6 - 33.2 = 17.4); 71 of 263 = 27%; 56–74%, 28% to 4%, 90%, 53.33%, 34.0% to 6.7%; 93%, 84%, 17% (n = 52), 81.0%, 79%; 94% (83/88), 56% (9/16); +25.6 / +14.7, +80.8% / -70.0%, 32.00% at $0.70, 76% vs 2.9%; 0 of 52, 55 vs 27, +74%; METR +20% belief / 19% slower / +24% expected; 95 entries in citations.md match "All 95 sources".
- Citation spot-check (about 60%): [1]-[12], [22]-[29], [31]-[37], [49]-[58], [70]-[75], [85]-[94] point to the right entries and agree with their extracts, apart from Issues 1-3.
- Contradictions: five surfaced with citations on both sides; the MAST second-figure discrepancy, [93] ID mismatch and [84] low weight are disclosed.
- Estimates: the 6.2 to 17.4 range is marked "(est.)" with inputs shown; no other unmarked derived figures found.
- Caveats: search degradation, preprint weight, vendor data, single-author sources, unreachable pages and the "no unattended end-to-end test" gap are consistent across the main file, README and references.
- Links: all 9 sibling READMEs exist; `../../`, `../citations.md`, `human-attention.md` and the `agentic-dev-pipelines.md#limitations` anchor resolve; audit/ files exist.

