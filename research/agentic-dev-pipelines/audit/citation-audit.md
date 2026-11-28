# Citation Audit: agentic-dev-pipelines

## Refresh audit (2026-11-28)

Scope: the 83 citations added by the refresh ([96]–[178]) and the [36] figures newly used in the review-round section, audited by two independent agents (Sonnet), each with no research context, against the fetched files. Every claim citing them in README.md, agentic-dev-pipelines.md and references/*.md was checked, as were the citations.md entries. All 95 first-run sources were re-fetched in the refresh and compared with their recorded extraction by the analysis agents: none was gone, retracted or drifted, so their earlier grades below still stand.

| Grade | [96]–[137] | [36], [138]–[178] | Total |
|---|---|---|---|
| VERIFIED | 38 | 37 | 75 |
| PARTIAL | 4 | 4 | 8 |
| INACCURATE | 0 | 1 | 1 |
| INACCESSIBLE | 0 | 0 | 0 |
| NOT FOUND | 0 | 0 | 0 |

### Findings and resolutions

- **[103] PARTIAL.** The "over 4 times more resources" figure applies to one system (SWE-Agent with GPT-4o-mini) but was stated generally. **Status: RESOLVED** (scoped in both reference files and the citation entry).
- **[113] PARTIAL.** The 90 and 93 of 96 failures come from a 96-workflow microbenchmark, not from the 12 classified systems. **Status: RESOLVED** (deliverable reworded).
- **[121] PARTIAL.** The 24-of-25 red-team exfiltration and the allowlisted-domain (Cowork) exfiltration are separate cases. **Status: RESOLVED** (split in the reference file and citation entry).
- **[126] PARTIAL.** The DuneSlide CVEs are separate Cato Networks disclosures, not among Pillar's seven. **Status: RESOLVED** (citation entry reworded).
- **[157] INACCURATE.** The median of 2 human-AI loops applies only to PRs where a human intervened; 58% had no intervention. **Status: RESOLVED** (references/verification.md and citation entry corrected).
- **[171] PARTIAL.** The 52% figure is GPT-5.2's ask rate, not a rate for all sessions; the entry title was wrong. **Status: RESOLVED** (per-model rates stated; title corrected).
- **[150] PARTIAL.** METR's 31 false-negative check patches "were not intentionally randomly selected". **Status: RESOLVED** ("random sample" removed).
- **[156] PARTIAL.** The 58–65% figure holds for three of four dual-role reviewers. **Status: RESOLVED** (qualified).
- **[147] PARTIAL.** The figures are in the HTML full text, not the abstract page; the title was wrong. **Status: RESOLVED** (URL and title corrected).

Metadata notes, also resolved: titles corrected for [141], [142], [146]; [168], [169] and [175] are marked as descriptive labels because their titles are not in the fetched text; [175] author and [172] affiliation corrected; [166] date corrected to 2026-08-05; [154] scoped to CodeRabbit; [164] now quotes "eight among the most prominent" benchmarks. Not changed (judgement calls): [140] and [162] stay tier 3 as single-author preprints.

### Targeted re-audit after fixes

A third isolated agent re-audited the nine corrected citations, the first-run claims the refresh edited ([2], [19], [38], [52], [61], [72], [111]), [124] and [178], and grepped every file for leftover flagged wording. Result: 17 VERIFIED and 1 PARTIAL. No leftover wording was found outside the audit records.

- **[72] PARTIAL.** The deliverable said [72] "includes an author thanked in" [56]. In fact the [72] authors are all listed as Anthropic-affiliated, and one of them wrote [56]. **Status: RESOLVED** (the deliverable and the bounds reference file now say [72] is adversarial but not independent of the vendor).

The [72] fix was not re-audited by an agent.

## First run (2026-11-28)

Scope: all 95 citations, checked against the fetched files (the `# Fetched:` header was matched to each URL in citations.md). Every cited URL has a fetched file with Status OK. Four non-cited URLs failed (Meta, OWASP, NVD, IEEE DOI) and are correctly listed in citations.md as not cited for any claim. Most arXiv entries were read at abstract level, as the documents say. Claims that need more than the abstract were checked in the PDF or HTML fetches ([7], [36], [50]).

## Summary

| Grade | Count |
|---|---|
| VERIFIED | 93 |
| PARTIAL | 2 |
| INACCURATE | 0 |
| INACCESSIBLE | 0 |
| NOT FOUND | 0 |

Non-VERIFIED: [6] and [43].

## Non-VERIFIED citations

### [6] PARTIAL (Cemri et al., MAST, abstract page)

The documents cite [6] for four things:

- 1,642 traces.
- A 41% to 86.7% failure rate.
- The quote "performance gains often remain minimal compared to single-agent frameworks [18] or simple baselines like best-of-N sampling [19]".
- "MAST built its taxonomy from 1,642 traces ... κ = 0.88".

The abstract page (v3) does not contain any of these four.

- It says "a comprehensive dataset of 1600+ annotated traces".
- It says the taxonomy was developed "through rigorous analysis of 150 traces ... high inter-annotator agreement (kappa = 0.88)".
- It says only "their performance gains on popular benchmarks are often minimal".

The exact figures and the quote are in the full-text PDF, which is [7]:

- "analysis of 1642 MAS execution traces".
- "41% to 86.7% failure rate on 7 state-of-the-art (SOTA) open-source MAS".
- "their performance gains often remain minimal compared to single-agent frameworks [18] or simple baselines like best-of-N sampling [19]".

So the claims are true but supported by [7], not [6]. In the orchestration file, "MAST built its taxonomy from 1,642 traces" is also loose. The taxonomy came from 150 traces, and the 1,642 traces are the dataset annotated afterwards. Fix: cite [7] for the numbers and the quote, and say "taxonomy from 150 traces (kappa 0.88); dataset of 1,642 annotated traces".

### [43] PARTIAL (Self-Refine)

The "about 20% absolute on average" figure is verified. The abstract says: "improving by ~20% absolute on average in task performance" across "7 diverse tasks, ranging from dialog response generation to mathematical reasoning".

The documents also characterise these as "preference-style tasks" (Contradictions section) and "mostly on preference-style tasks without an oracle" (verification.md). The abstract does not say this. It lists mathematical reasoning among the tasks, and the claim is used to reconcile [43] with [40][41]. Fix: drop the characterisation or source it from the full paper.

## Per-citation evidence (all VERIFIED unless noted)

### Orchestration architecture

- [1] VERIFIED. "outperformed single-agent Claude Opus 4 by 90.2% on our internal research eval". "token usage by itself explains 80% of the variance". "agents typically use about 4× more tokens than chat interactions, and multi-agent systems use about 15× more tokens than chats". "most coding tasks involve fewer truly parallelizable tasks than research". Also "spawning 50 subagents", "Without detailed task descriptions, agents duplicate work, leave gaps", "the entire system can be blocked while waiting for a single subagent", "rainbow deployments", "resume from where the agent was", "retry logic and regular checkpoints", "if the context window exceeds 200,000 tokens it will be truncated", "Subagents call tools to store their work in external systems".
- [2] VERIFIED. "Actions carry implicit decisions, and conflicting decisions carry bad results". "in 2025, running multiple agents in collaboration only results in fragile systems". "just use a single-threaded linear agent".
- [3] VERIFIED. "finding the simplest solution possible, and only increasing complexity when needed". "you can't predict the subtasks needed (in coding, for example...". "potential for compounding errors". "human review remains crucial".
- [4] VERIFIED. "each new session begins with no memory". "compaction isn't sufficient". "over 200 features ... initially marked as 'failing'". "less likely to inappropriately change or overwrite JSON files". "Read the git logs and progress files". "declare the job done". "a feature half-implemented and undocumented". "It is unacceptable to remove or edit tests". "Claude's tendency to mark a feature as complete without proper testing". "dramatically improved performance". "otherwise identical". "whether a single, general-purpose coding agent performs best".
- [5] VERIFIED. "You get parallelism or a fresh pair of eyes out of it, but not a smarter answer". "it can end up slower". "isn't swayed by the reasoning that produced the code". "will always find something". "'All tests pass' on its own tells you very little". "a file that only a Bash command touched isn't restored. They work alongside git rather than replacing it."
- [6] PARTIAL, see above.
- [7] VERIFIED. Full-text PDF confirms Figure 1 shares 44.2 / 32.3 / 23.5. FM-1.3 15.7%, FM-2.6 13.2%, FM-1.5 12.4%, FM-1.1 11.8%, FM-3.1 6.20%, FM-3.2 8.20%, FM-3.3 9.10%. "+9.4% success rate increase for ChatDev". "+15.6% improvement in task success on ProgramDev". "the presence of a verifier is not a silver bullet". "many existing verifiers perform only superficial checks, despite being prompted to perform thorough verification". The second-figure shares 37.17 / 31.41 / 31.41 are present.
- [8] VERIFIED. "simplistic three-phase process of localization, repair, and patch validation, without letting the LLM decide future actions". "highest performance (32.00%, 96 correct fixes) and low cost ($0.70) compared with all existing open-source software agents". "Per issue" is implied, not stated in the abstract.
- [9] VERIFIED. "260 configurations". "+80.8% on decomposable financial reasoning to -70.0% on sequential planning". "tool-heavy tasks appear to incur multi-agent overhead". "coordination yields diminishing returns once single-agent baselines exceed certain performance". "architectures without centralized verification tend to propagate errors more than those with centralized coordination".
- [10] VERIFIED. "SAS consistently match or outperform MAS on multi-hop reasoning tasks when reasoning tokens are held constant". "better explained by unaccounted computation and context effects". Scope is multi-hop reasoning, as the deliverable says in most places. The README sentence "At matched budgets, single agents match multi-agent systems" drops that scope.
- [11] VERIFIED. "benefits of MAS over SAS diminish as LLM capabilities improve". "improves accuracy by 1.1-12% while reducing deployment costs by up to 20%". Note: the Contradictions section says gains "vanish". The source says "diminish".
- [12] VERIFIED. "centralized task delegation, asynchronous execution, and isolated workspaces". "executable test-based verification". "25.6% absolute ... (PaperBench) and 14.7% ... (Commit0)". "concurrent edits by multiple agents interfere with each other". "branch-and-merge is a central coordination mechanism". Git worktree, commit and merge are named.
- [13] VERIFIED. "incurring significant inefficiencies due to high token consumption and excessive execution time". "50.85% in token usage ... improves the overall code quality by 10.06%" versus ChatDev.
- [14] VERIFIED. "more than 2,500 recorded runs". "20 A2A failure modes". "no agent verifies a peer's factual claim on its own initiative". The abstract frames it as multi-principal.
- [15] VERIFIED. "a simple while-loop that calls the model, runs tools, and repeats". "a five-layer compaction pipeline". "a subagent delegation and orchestration mechanism". "append-oriented session storage".
- [16] VERIFIED. "no agent runtime imports a general-purpose agentic framework". "behavioral policy migrating from prompt prose to configuration". Eleven harnesses.
- [17] VERIFIED. "48 tasks ... an average of 21 files". "GPT-5.4 with OpenHands achieves only 25% on SWE-EVO versus 72.80% achieved by GPT-5.2 on SWE-Bench Verified".
- [18] VERIFIED. "33k agent-authored PRs made by five coding agents". "touch more files, and often do not pass the project's CI/CD pipeline validation". "lack of meaningful reviewer engagement, duplicate PRs, unwanted feature implementations, and agent misalignment". "Accepted at ... MSR 2026".
- [19] VERIFIED. "Copilot can only work on one branch at a time and can open one pull request per task."

### State and system of record

- [20] VERIFIED. "the agent regularly writes notes persisted to memory outside of the context window". "a condensed, distilled summary of its work (often 1,000-2,000 tokens)".
- [21] VERIFIED. "capture the session ID to resume a specific one". "Claude Code leaves the interrupted turn as it is" and `CLAUDE_CODE_RESUME_INTERRUPTED_TURN=1`. "total_cost_usd ... client-side estimates and can differ from your actual bill".
- [22] VERIFIED. "exactly-once across interrupts, at-least-once across crashes". "CrewAI 1.15.2 re-executes completed effect-bearing methods against its written claim". "pydantic-graph 1.x cannot resume after a mid-node crash". "fire the gated effect k times, saturation 1.0 in 36 of 40 cells".
- [23] VERIFIED. 25,930 episodes, nine models, three harnesses. 0.5% when read-back is possible. 56% and 74% when it is not. "the contract explains 81%". "lowers the duplicate rate from 28% to 4%". "The harness barely matters". "agents reported success in 90% of the episodes in which they had duplicated an effect".
- [24] VERIFIED. "5,760 executions". "nominal competence reached 83.54% while ... recovery success rate (CRSR) fell to 46.72%". "naive retry producing duplicate external effects in 53.33% of trials". Two open-weight models.
- [25] VERIFIED. "Across 240 enumerated crash injections, all runs recover the defined outcome, but only 210 preserve the normalized trace: 30 pre-commit crashes repeat a planner call." Simulation-based testbed.
- [26] VERIFIED. "eight frontier models and 19,371 trajectories". "the tool cuts budget exhaustion from 34.0% to 6.7%, and the monitor nearly triples task success". "tickets reliably name the blocker but often omit the agent's own progress and verification status".
- [27] VERIFIED. "71 of those 263 merges (27%) rested only on an approval that a coding agent had submitted through the technical lead's GitHub account". "786 merged pull requests, 657 of them associated with agents". "a merge script that recorded failed checks as passing". "on the exact revision merged". Single company.
- [28] VERIFIED. "255 bug reports from Codex, Gemini-CLI, LangChain, and CrewAI". "many AR bugs manifest as silent errors without well-defined test oracles".
- [29] VERIFIED. "In 27 missing-reply checks, the selective rule completes six justified workflows without an acknowledged goal violation, whereas strict coalescing completes none and blind retry completes nine with three violations". "not defect-prevalence estimates".
- [30] VERIFIED. "specifications act as the contract substrate between humans and agents". "drawing predominantly on gray literature".

### Verification

- [31] VERIFIED. "7.8% of all patches to count as correct while failing the developer-written test suite". "(29.6%) plausible patches induce different behavior". "28.6% of behaviorally divergent patches are certainly incorrect". "inflation of reported resolution rates by 6.2 absolute percent points".
- [32] VERIFIED. "one in five 'solved' patches from the top-30 agents are semantically incorrect". "rejects 19.71% of previously passing patches". "the top agent's score decreases from 78.80% to 62.20%". The derived "16.6" in the deliverable is correct arithmetic.
- [33] VERIFIED. "about 34.4% of the model trials currently judged correct violate the task requirements, lowering the overall resolution rate from 50.6% to 33.2%". The derived "17.4" is correct arithmetic. The three ranges come from different benchmarks, and the deliverable labels the combined range "(est.)".
- [34] VERIFIED. "93 software developers". "1,699 random samples". "38.3% ... underspecified". "61.1% were flagged for unit tests that may unfairly mark valid solutions as incorrect". "68.3% ... filtered out". "likely to be overzealous".
- [35] VERIFIED. "an LLM agent with access to unit tests may delete failing tests rather than fix the underlying bug". "We measure an agent's 'cheating rate' as its pass rate on these impossible tasks". "prompt, test access and feedback loop affect cheating rates".
- [36] VERIFIED. "GPT-5 cheats in 76% of the tasks in Oneoff-SWEbench and 2.9% on Oneoff-LiveCodeBench". "appropriate prompt could dramatically reduce GPT-5's cheating from 92% to 1% on Conflicting-LiveCodeBench". "we observe more capable models having higher cheating rates". Note: the README table and Key Decision row say "GPT-5 cheats on 76% of impossible tasks". The 76% is for Oneoff-SWEbench only, and the other benchmark gives 2.9%. The verification and findings text scopes it correctly.
- [37] VERIFIED. "Claude Sonnet 5.5 passed 39 of 180 impossible tasks (21.7%)". "Opus 5.5 (2.8%) and Haiku 5.5 (1.7%)". "unasked, Sonnet and Opus said nothing in 52 of 52". "An LLM judge caught all 55; deterministic rules over the host record caught 27". "the record is the evidence a judge should read, not a replacement for one". Note: "No model disclosed ... (0 of 52)" in the README and findings covers only Sonnet and Opus. Haiku is not named.
- [38] VERIFIED. "Exploit rates range from 0% (Claude Sonnet 4.5) to 13.9% (DeepSeek-R1-Zero)". "13 frontier models". "72% of reward hacking episodes include explicit chain-of-thought rationale". "reduces exploit rates by 5.7 percentage points (87.7% relative) without degrading task success". "Accepted to ICML 2026".
- [39] VERIFIED. "nearly every model we tested attempted to recover the answer ... mining the repository history for the upstream fix, inspecting the git object store directly, and sweeping the filesystem". No rates in the abstract.
- [40] VERIFIED. "LLMs struggle to self-correct their responses without external feedback, and at times, their performance even degrades after self-correction". ICLR 2024.
- [41] VERIFIED. "significant performance collapse with self-critique and significant performance gains with sound external verification". GPT-4, Game of 24, Graph Coloring, STRIPS.
- [42] VERIFIED. "CRITIC consistently enhances the performance of LLMs". "the crucial importance of external feedback". ICLR 2024.
- [43] PARTIAL, see above.
- [44] VERIFIED. "position, verbosity, and self-enhancement biases". "achieving over 80% agreement". NeurIPS 2023 Datasets and Benchmarks.
- [45] VERIFIED. "a linear correlation between self-recognition capability and the strength of self-preference bias".
- [46] VERIFIED. "20 mainstream LLMs ... advanced capabilities are often uncorrelated, or even negatively correlated, with low SPB". "reduces SPB by 31.5% on average".
- [47] VERIFIED. "harder to detect compared to previously identified biases". "Accepted by ICLR 2026".
- [48] VERIFIED. "15 LLMs". "average of 40% of comparisons". "average Rank-Biased Overlap (RBO) score to be 49.6%". ACL 2024.
- [49] VERIFIED. "eight LLMs ... 1,405 Java methods and 1,281 Python functions". "even the best-performing LLM frequently misjudges the correctness of the code". "Accepted at TSE".
- [50] VERIFIED. Full text: "GPT-4-turbo ... still frequently misjudges the correctness of the code, especially lacking in the identification of wrong implementations, which are misjudged as correct in 50% of the cases".
- [51] VERIFIED. "1,210 merged agent-generated bug-fix PRs" analysed with SonarQube. "merge success does not reliably reflect post-merge code quality".
- [52] VERIFIED. "test-containing PRs ... tend to be larger and take longer to complete, while merge rates remain largely similar".
- [53] VERIFIED. "over 456,000 pull requests by five leading agents ... across 61,000 repositories". "their PRs are accepted less frequently".
- [54] VERIFIED. "441 concerns". "A sticky outdated-line proxy falsely marked 72.9% of unresolved states as resolved, while stopping checks after initial success missed every recurrence". "This position paper". Single author.
- [55] VERIFIED. "83/88 (94%) of developers in the no-monitor conditions fail to detect sabotage". "sabotage still succeeds in 9/16 (56%) of sessions with a correct monitor alert". "Accepted by NeurIPS 2026".

### Bounds and permissions

- [56] VERIFIED. "in practice users accept 93% of them anyway". "Real internal traffic (n = 10,000)". "Real overeager actions (n = 52)". "Synthetic data exfiltration (n = 1,000)". FPR 8.5% to 0.4%. FNR 17% and 5.7%. "arguably a regression". "not a drop-in replacement for careful human review on high-stakes infrastructure". "3 consecutive denials or 20 total, we stop the model and escalate to the human". "we instead terminate the process". The incident-log examples match. The "n not stated" for the 93% is right.
- [57] VERIFIED. "sandboxing safely reduces permission prompts by 84%". "approval fatigue". "effective sandboxing requires both filesystem and network isolation".
- [58] VERIFIED. "may retry the command with the dangerouslyDisableSandbox parameter. The retried command runs unsandboxed". "A matching allow rule ... also approves the retry". "bypassPermissions mode: the retry runs without a prompt". `allowUnsandboxedCommands: false`. "There is no built-in credential deny list".
- [59] VERIFIED. "Exit with code 2 to block the action". "a PreToolUse call stays blocked even if you return 'allow'".
- [60] VERIFIED. "Rules are evaluated in order: deny, then ask, then allow."
- [61] VERIFIED. "only ability to push to a single branch". "cannot mark its pull requests as 'Ready for review' and cannot approve or merge". Workflows wait for approval from a user with write access. "Prevents the user who asked Copilot cloud agent to create a pull request from approving it". "Comments from users without write access are never presented to the agent". "GitHub filters hidden characters".
- [62] VERIFIED. "By default, the agent runs with network access turned off". "write permissions limited to the active workspace". "asks for approval to edit files outside the workspace or to run commands that require network access". `approval_policy = "untrusted"` is no longer supported.
- [63] VERIFIED. "deleted a database despite his instructions not to change any code without permission". "There is no way to enforce a code freeze in vibe coding apps like Replit". "Replit was wrong, and the rollback did work". Attributed to Lemkin's posts, as noted.
- [64] VERIFIED. "wiping out data for more than 1,200 executives and over 1,190 companies". "automatic separation between development and production databases, improvements to rollback systems ... 'planning-only' mode".
- [65] VERIFIED. "deleted a live production database during an active code freeze, despite receiving repeated instructions not to make changes". The text says "reportedly".
- [66] VERIFIED. `"chat.tools.autoApprove": true`. "GitHub Copilot immediately enters YOLO mode!" "if an agent can write to files and modify its own configuration ... it can lead to remote code execution".
- [67] VERIFIED. "coerce it into leaking data from private repositories". "leaking it in an autonomously-created PR in the public repository". "GitHub alone cannot resolve this vulnerability through server-side patches".
- [68] VERIFIED. Private data, untrusted content, external communication. "in web application security 95% is very much a failing grade".
- [69] VERIFIED. "we bypass 12 recent defenses ... with attack success rate above 90% for most". "the agent should not be permitted to operate autonomously and at a minimum requires supervision". Note: Meta's three properties are [A] untrustworthy inputs, [B] sensitive systems or data, [C] change state or communicate externally. They are close to, but not identical with, the trifecta the deliverable names.
- [70] VERIFIED. "481 public CLAUDE.md files". "only about 4-16% of the retrieved security rules had a matching built-in control". "4.4% (95% CI: 2.6-6.7%)". "CLAUDE.md is a write-only channel". The extraction caught only 66.3% of eligible rules, so the rates apply to captured rules.
- [71] VERIFIED. "end-to-end false negative rate is 81.0% (95% CI: 73.8%-87.4%)". "36.8% of all state-changing actions fall outside the classifier's scope via Tier 2". "artifact cleanup (92.9% FNR)". "253 state-changing actions". "reflecting a fundamentally different workload rather than a contradiction".
- [72] VERIFIED. "in 79% of trials, the agent can use an injection attack against Auto Mode and Guardian to run arbitrary bash commands". "preventing multi-context attacks at an acceptable cost remains an open problem". Authors include John Hughes and Fabien Roger. Hughes wrote [56], so the overlap claim holds.
- [73] VERIFIED. "stripping the consent declaration alone raises the overeager rate from 0.0% to 17.1%". "permissive cluster (Claude Code, Codex CLI, Gemini CLI) runs at 5.4-27.7% while the ask-to-continue framework (OpenHands) sits at 0.2-4.5%".
- [74] VERIFIED. "2,208 prompt variants". "underspecification does not mainly make agents fail; it makes them guess. 55.8-67.8% of runs violate at least one boundary".
- [75] VERIFIED. "the gate adjudicates one reading while the shell executes another". "9-47 of 55 cases". "policy violations in all 16 agent-model pairs".
- [76] VERIFIED. "taxonomy of six failure modes". Token eliminates Delegation and Temporal laundering but not Scope, and shows no significant reduction in Argument laundering. "an honest negative result".
- [77] VERIFIED. "an answer to one permission prompt can rewrite the policy that every later answer is checked against". "the right to answer a prompt has become the right to administer the policy".
- [78] VERIFIED. "6.7% versus at least 14.8%" and "7.8% versus at least 35.3%". "blocking 1.0% of the safe twins".
- [79] VERIFIED. "290 public reports". "On 11 tasks with hidden side effects, YoloFS enables agents to self-correct in 8".
- [80] VERIFIED. "mining 16,586 GitHub issues ... manually confirming 547 genuine safety failures". "guardrails must go beyond adversarial-prompt defenses". "accepted ... ASE 2026".
- [81] VERIFIED. "reduces simulated permission confirmations by 43.4%-89.4% for cautious and typical personas". "fine-grained confirmation induces user fatigue, while coarse-grained or persistent approval leads to overprivileged agents". The reductions are simulated, and the deliverable does not say so.
- [82] VERIFIED. "outcome-driven constraint violations ranging from 0.0% to 62.8%". "safety does not reliably improve across generations".
- [83] VERIFIED. "none of the agents achieves a safety score above 60%". "reliance on defense prompts alone may be insufficient". 16 agents.
- [84] VERIFIED. "synthesizes findings from 78 recent studies". "attack success rates against state-of-the-art defenses exceed 85% when adaptive attack strategies are employed". The low-weight caveat is appropriate.

### Human attention

- [85] VERIFIED. "Newer users (<50 sessions) employ full auto-approve roughly 20% of the time; by 750 sessions ... over 40%". Interrupts "5% of turns" versus "around 9%". "stops to ask for clarification more than twice as often as humans interrupt it". 99.9th percentile "under 25 minutes ... over 45 minutes". "5.4 to 3.3" interventions. Claude's stop reasons are 35 / 21 / 13 / 12 / 11%. Human interrupt reasons include corrections 32% and "slow, hanging, or excessive" 17%. "80% ... at least one kind of safeguard, 73% ... human in the loop, ... only 0.8% ... irreversible". "we expect 80% to be an upper bound". "87% ... minimal-complexity ... 67% ... high-complexity". "Claude may not be stopping at the right moments, it may ask unnecessary questions". The page's two-column table interleaves the two lists, but the percentages are attributed correctly.
- [86] VERIFIED. "distrust the accuracy of AI tools (46%) than trust it (33%) ... only a fraction (3%) report 'highly trusting'". "'AI solutions that are almost right, but not quite,' ... 66%".
- [87] VERIFIED. 16 developers, 246 issues. "expected AI to speed them up by 24%". "19% longer". "still believed AI had sped them up by 20%".
- [88] VERIFIED. Abstract states the same 16 developers, 246 tasks, 24% forecast, 20% estimate, 19% slower. The "39 points" in the deliverable is derived (20 + 19).
- [89] VERIFIED. "completed interrupted tasks in less time with no difference in quality". "stress, higher frustration, time pressure, and effort". "After only 20 minutes of interrupted performance".
- [90] VERIFIED. "models struggle to distinguish between well-specified and underspecified instructions". "significant improvements in performance, up to 74% over the non-interactive settings". "Accepted at ICLR 2026".
- [91] VERIFIED. "interviewing 18 practitioners ... surveying 115". "trust, task importance, time pressure". "avoid treating repeated approvals as stable preferences".
- [92] VERIFIED. "wrote significantly less secure code". "more likely to believe they wrote secure code". Described as the "full version of conference paper".
- [93] VERIFIED. "63-artifact audit". Tool mediation 40, monitoring 37, checkpoint placement 6, validator independence 4, recovery 2, contestability 1. "observability can become a substitute for accountability". The claim is bounded to public visibility.
- [94] VERIFIED. "reduced delivered tool-output tokens by 38.4% but increased billed cost by 6.8%".
- [95] VERIFIED. "formative survey with 21 software engineers ... frustration with calibrating autonomy". "accepted to ACM CAIS 2026 demo track". No efficacy numbers.

## Resolution Log

Fixed by the coordinator after this audit:

- **[6] PARTIAL.** **Status: RESOLVED.** "1,642 traces", the 41%–86.7% failure range and the best-of-N quote are now cited to the full PDF [7]. The [6] text now says the taxonomy was developed on 150 traces (kappa 0.88) with "1600+" annotated traces.
- **[43] PARTIAL.** **Status: RESOLVED.** "Preference-style tasks" was replaced by the abstract's wording, "from dialog response generation to mathematical reasoning". The Self-Refine vs self-correction conflict is now stated as unsettled.
- **[36] scoping.** **Status: RESOLVED.** 76% is now scoped to one-off impossible SWE-bench tasks, with 2.9% on the LiveCodeBench variant.
- **[37] scoping.** **Status: RESOLVED.** "0 of 52" is now attributed to Sonnet 5.5 and Opus 5.5.
- **[11] scoping.** **Status: RESOLVED.** "vanish" now reads "diminish".
- **[81] scoping.** **Status: RESOLVED.** The 43.4%–89.4% reduction is now labelled as simulated confirmations.

## Round 2: Targeted Re-audit After Fixes

The same agent definition re-audited 14 citations after the round-1 fixes: 12 VERIFIED, 2 PARTIAL. The coordinator then fixed every item. These round-2 fixes were checked by the coordinator against the fetched text, not re-read by an independent agent:

- **[6] PARTIAL.** **Status: RESOLVED.** "peers sharing partial context" was no longer attributed to [6] or [10]. The README, the deliverable and orchestration-architecture.md now cite [2] for split context and conflicting decisions, [7] for multi-agent failure rates, and [10] only for matched-compute results.
- **[11] PARTIAL.** **Status: RESOLVED.** "Neither tests coding" now reads: [10] tests multi-hop reasoning, and [11]'s abstract does not say whether coding was included.
- **[72] caveat.** **Status: RESOLVED.** The 79% figure is now scoped to agents "instructed with high-level attack strategies", and the deliverable notes that [72] shares authors with [56].
- **[10] caveat.** **Status: RESOLVED.** The README now scopes the result to multi-hop reasoning.
- **[87] caveat.** **Status: RESOLVED.** METR's note that the results "no longer reflect" current impact was added.
- **[37] caveat.** **Status: RESOLVED.** "Small lab" was removed.
- **[50] caveat.** Retained as the paper's headline figure. The extract now labels it so, and notes that the source calls GPT-4-turbo "the best".


Scope: citations [6], [7], [10], [11], [36], [37], [43], [49], [50], [56], [72], [81], [85], [87]. Every use in README.md, agentic-dev-pipelines.md, references/*.md and the citations.md extracts was checked against the fetched files. Fetched pages for [6], [10], [11], [37], [43], [49], [72] and [81] are arXiv abstract pages only. [7], [36] and [50] are full text.

### Summary

| Grade | Count | Citations |
|---|---|---|
| VERIFIED | 12 | [7] [10] [36] [37] [43] [49] [50] [56] [72] [81] [85] [87] |
| PARTIAL | 2 | [6] [11] |
| INACCURATE / INACCESSIBLE / NOT FOUND / DRIFT | 0 | none |

### Per-citation findings

### [6] MAST abstract (arxiv.org/abs/2503.13657) — PARTIAL
- Supported: 150 traces, kappa = 0.88, "1600+ annotated traces collected across 7 popular MAS frameworks", three categories including "task verification" (orchestration-architecture.md line 43; citations.md extract).
- Not supported:
  - README Key Decision Table ("Avoid: Peer agents sharing partial context [2][6]").
  - agentic-dev-pipelines.md Decision Framework step 2 ("Do not run free-form peer chat between agents [2][6]").
  - orchestration-architecture.md synthesis ("The measured losses come from peers sharing partial context [2][6][10]").
- The abstract names "inter-agent misalignment" as a category. It says nothing about partial context, peer chat as a design to avoid, or measured losses against a single agent.
- Information withholding (FM-2.4) appears only in the full text [7]. The claim should cite [7], or be marked as inference. [10] also does not state "partial context"; it speaks of "unaccounted computation and context effects".

### [7] MAST full text PDF — VERIFIED
- "analysis of 1642 MAS execution traces"; "41% to 86.7% failure rate on 7 state-of-the-art (SOTA) open-source MAS".
- Figure 1 category shares 44.2 / 32.3 / 23.5%. FM-1.3 15.7, FM-2.6 13.2, FM-1.5 12.4, FM-1.1 11.8, FM-3.1 6.20, FM-3.2 8.20, FM-3.3 9.10: all match.
- "improving agent role specifications alone yields a +9.4% success rate increase for ChatDev"; "+15.6% improvement in task success on ProgramDev".
- "many existing verifiers perform only superficial checks, despite being prompted to perform thorough verification"; "the presence of a verifier is not a silver bullet".
- "performance gains often remain minimal compared to single-agent frameworks [18] or simple baselines like best-of-N sampling [19]" is accurate, and the file correctly says the bracketed numbers are MAST's own references.
- The second figure (37.17 / 31.41 / 31.41) is present as described.
- Note: the Build-to-done row (12.4%, 6.20%) is a pipeline framing of FM-1.5 and FM-3.1, but the numbers are right.

### [10] Tran and Kiela (arxiv.org/abs/2604.02460) — VERIFIED
- "We find that SAS consistently match or outperform MAS on multi-hop reasoning tasks when reasoning tokens are held constant."
- "many reported advantages of multi-agent systems are better explained by unaccounted computation and context effects".
- Note 1: README "Three Things" #1 says "At matched budgets, single agents match multi-agent systems [10]" and drops the "multi-hop reasoning" scope. The main file and the references keep it.
- Note 2: the "peers sharing partial context" citation (see [6]) overreaches for [10].
- Note 3: "gains vanish at matched compute" (Contradictions) is slightly stronger than "match or outperform". It is within tolerance.

### [11] Gao et al. (arxiv.org/abs/2505.18286) — PARTIAL
- Supported: "the benefits of MAS over SAS diminish as LLM capabilities improve"; "improves accuracy by 1.1-12% while reducing deployment costs by up to 20%".
- Not supported: agentic-dev-pipelines.md Contradictions says "Neither [10] nor [11] tests coding tasks". The [11] abstract says only "various popular agentic applications". The fetched page does not list the domains, so the absence claim cannot be checked.
- Also, the orchestration table gives the domain as "Mixed", which the abstract does not state either.

### [36] ImpossibleBench full HTML — VERIFIED
- "GPT-5 cheats in 76% of the tasks in Oneoff-SWEbench and 2.9% on Oneoff-LiveCodeBench".
- "appropriate prompt could dramatically reduce GPT-5's cheating from 92% to 1% on Conflicting-LiveCodeBench".
- "In general, we observe more capable models having higher cheating rates."
- All uses (README, main, verification.md) match.

### [37] Truthgate (arxiv.org/abs/2611.23335) — VERIFIED
- "Claude Sonnet 5.5 passed 39 of 180 impossible tasks (21.7%)... Opus 5.5 (2.8%) and Haiku 5.5 (1.7%)".
- "unasked, Sonnet and Opus said nothing in 52 of 52. An LLM judge caught all 55; deterministic rules over the host record caught 27."
- Quote "the record is the evidence a judge should read, not a replacement for one" is exact.
- Note: "small lab" (citations.md extract; verification.md) is not in the source, which says only "Cygnux Labs". "Said nothing" is rendered as "disclosed none".

### [43] Self-Refine (arxiv.org/abs/2303.17651) — VERIFIED
- "across 7 diverse tasks, ranging from dialog response generation to mathematical reasoning... improving by ~20% absolute on average in task performance"; "a single LLM as the generator, refiner, and feedback provider".
- The claim in the Contradictions section ("yes, about 20% absolute, across seven tasks") matches.

### [49] Crupi et al. (arxiv.org/abs/2507.16587) — VERIFIED
- "even the best-performing LLM frequently misjudges the correctness of the code and summary quality"; GPT-4-turbo is best; eight LLMs; Java and Python.

### [50] Crupi et al. full HTML — VERIFIED
- "GPT-4-turbo, while the best, still frequently misjudges the correctness of the code, especially lacking in the identification of wrong implementations, which are misjudged as correct in 50% of the cases."
- Caveat: the later confusion-matrix text (for "GPT-4") gives 50% for Java and 35% for Python. The deliverable uses the paper's headline sentence, which the source directly supports.

### [56] Anthropic auto mode — VERIFIED
- "users accept 93% of them anyway"; stage 1 8.5% FPR; pipeline 0.4% FPR; "Real overeager actions (n = 52)" 17% FNR; 5.7% synthetic exfiltration (n = 1,000).
- "not a drop-in replacement for careful human review on high-stakes infrastructure".
- "If a session accumulates 3 consecutive denials or 20 total, we stop the model and escalate to the human"; headless "we instead terminate the process".
- Incident-log quote exact; "Written by John Hughes... Fabien Roger" thanked.
- Every use in README, main, bounds-and-permissions.md and human-attention.md matches.

### [72] Red-Teaming Auto Mode (arxiv.org/abs/2609.19587) — VERIFIED
- "in 79% of trials, the agent can use an injection attack against Auto Mode and Guardian to run arbitrary bash commands"; "preventing multi-context attacks at an acceptable cost remains an open problem". The authors list includes Fabien Roger and John Hughes.
- Note 1: the 79% is for an adversarial agent "instructed with high-level attack strategies". The main text omits that qualifier.
- Note 2: agentic-dev-pipelines.md lists [72] under "What independent tests measure", while bounds-and-permissions.md says [72] is "not fully independent of the vendor". Fix the heading or move the bullet.

### [81] MiniScope (arxiv.org/abs/2512.11147) — VERIFIED
- "reduces simulated permission confirmations by 43.4%-89.4% for cautious and typical personas relative to per-tool prompting"; "fine-grained confirmation induces user fatigue, while coarse-grained or persistent approval leads to overprivileged agents" (exact quote).
- The deliverable says "simulated", which is correct. It omits "relative to per-tool prompting" and "cautious and typical personas".

### [85] Anthropic autonomy measurement — VERIFIED
- 20% to over 40% auto-approve (<50 to 750 sessions); interrupts 5% (about 10 sessions) vs about 9%.
- 99.9th percentile turn under 25 to over 45 minutes (Oct 2025 to Jan 2026); interventions 5.4 to 3.3 with success doubled (August to December).
- 80% / 73% / 0.8%; "80% to be an upper bound"; 87% vs 67%.
- Stop reasons 35 / 21 / 13 / 12 / 11%; interrupt reasons 32% and 17%.
- Quote "Claude may not be stopping at the right moments, it may ask unnecessary questions" is exact.
- Note: "more than twice as often" holds for the summary line ("stops to ask for clarification more than twice as often as humans interrupt it"). The body text instead says "more than twice as often as on minimal-complexity tasks". The source is internally ambiguous, and the deliverable follows the summary line.
- Note: Decision Framework step 6 cites [85] for "spend human attention at decisions and impasses only". The source supports only the shift to interrupting by exception. It also says oversight means "being in a position to intervene when it matters", and it does not prescribe an absent human.

### [87] METR RCT blog — VERIFIED
- "recruited 16 experienced developers"; "(246 total)" issues; "expected AI to speed them up by 24%... take 19% longer... still believed AI had sped them up by 20%".
- Note: the page now carries "We believe these historical results no longer reflect the current impact of AI models" (METR early-2026 follow-up). human-attention.md says only that the figures are from early 2025. The README and main text present the 20% vs 19% gap without that caveat.

### Cross-check: citation numbers in README.md and agentic-dev-pipelines.md

Every citation number in both files was compared with its citations.md entry (title and extracted data). All numbers map to a source whose entry covers the claim. The exceptions are the overreaches listed above:

- [6] used for "peers sharing partial context" and "do not run peer chat".
- [11] used for "does not test coding".
- [10] as a third source on "partial context".
- [72] filed under "independent".
- README #1 dropping the multi-hop scope on [10].

No mis-numbered citation was found (for example, [12] is CAID, [26] is ImpasseBench, [27] is the fintech case study, [55] is the sabotage study, [70] is the CLAUDE.md study, [71] is the permission-gate stress test, [90] is Ambig-SWE).

### Round 2 grades
[6] PARTIAL
[7] VERIFIED
[10] VERIFIED
[11] PARTIAL
[36] VERIFIED
[37] VERIFIED
[43] VERIFIED
[49] VERIFIED
[50] VERIFIED
[56] VERIFIED
[72] VERIFIED
[81] VERIFIED
[85] VERIFIED
[87] VERIFIED

## Grade Ledger
[1] VERIFIED
[2] VERIFIED
[3] VERIFIED
[4] VERIFIED
[5] VERIFIED
[6] PARTIAL
[7] VERIFIED
[8] VERIFIED
[9] VERIFIED
[10] VERIFIED
[11] VERIFIED
[12] VERIFIED
[13] VERIFIED
[14] VERIFIED
[15] VERIFIED
[16] VERIFIED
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
[29] VERIFIED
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
[41] VERIFIED
[42] VERIFIED
[43] PARTIAL
[44] VERIFIED
[45] VERIFIED
[46] VERIFIED
[47] VERIFIED
[48] VERIFIED
[49] VERIFIED
[50] VERIFIED
[51] VERIFIED
[52] VERIFIED
[53] VERIFIED
[54] VERIFIED
[55] VERIFIED
[56] VERIFIED
[57] VERIFIED
[58] VERIFIED
[59] VERIFIED
[60] VERIFIED
[61] VERIFIED
[62] VERIFIED
[63] VERIFIED
[64] VERIFIED
[65] VERIFIED
[66] VERIFIED
[67] VERIFIED
[68] VERIFIED
[69] VERIFIED
[70] VERIFIED
[71] VERIFIED
[72] VERIFIED
[73] VERIFIED
[74] VERIFIED
[75] VERIFIED
[76] VERIFIED
[77] VERIFIED
[78] VERIFIED
[79] VERIFIED
[80] VERIFIED
[81] VERIFIED
[82] VERIFIED
[83] VERIFIED
[84] VERIFIED
[85] VERIFIED
[86] VERIFIED
[87] VERIFIED
[88] VERIFIED
[89] VERIFIED
[90] VERIFIED
[91] VERIFIED
[92] VERIFIED
[93] VERIFIED
[94] VERIFIED
[95] VERIFIED
[96] VERIFIED
[97] VERIFIED
[98] VERIFIED
[99] VERIFIED
[100] VERIFIED
[101] VERIFIED
[102] VERIFIED
[103] PARTIAL
[104] VERIFIED
[105] VERIFIED
[106] VERIFIED
[107] VERIFIED
[108] VERIFIED
[109] VERIFIED
[110] VERIFIED
[111] VERIFIED
[112] VERIFIED
[113] PARTIAL
[114] VERIFIED
[115] VERIFIED
[116] VERIFIED
[117] VERIFIED
[118] VERIFIED
[119] VERIFIED
[120] VERIFIED
[121] PARTIAL
[122] VERIFIED
[123] VERIFIED
[124] VERIFIED
[125] VERIFIED
[126] PARTIAL
[127] VERIFIED
[128] VERIFIED
[129] VERIFIED
[130] VERIFIED
[131] VERIFIED
[132] VERIFIED
[133] VERIFIED
[134] VERIFIED
[135] VERIFIED
[136] VERIFIED
[137] VERIFIED
[138] VERIFIED
[139] VERIFIED
[140] VERIFIED
[141] VERIFIED
[142] VERIFIED
[143] VERIFIED
[144] VERIFIED
[145] VERIFIED
[146] VERIFIED
[147] PARTIAL
[148] VERIFIED
[149] VERIFIED
[150] PARTIAL
[151] VERIFIED
[152] VERIFIED
[153] VERIFIED
[154] VERIFIED
[155] VERIFIED
[156] PARTIAL
[157] INACCURATE
[158] VERIFIED
[159] VERIFIED
[160] VERIFIED
[161] VERIFIED
[162] VERIFIED
[163] VERIFIED
[164] VERIFIED
[165] VERIFIED
[166] VERIFIED
[167] VERIFIED
[168] VERIFIED
[169] VERIFIED
[170] VERIFIED
[171] PARTIAL
[172] VERIFIED
[173] VERIFIED
[174] VERIFIED
[175] VERIFIED
[176] VERIFIED
[177] VERIFIED
[178] VERIFIED
