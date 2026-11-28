# Citations

All sources were fetched in-session on 2026-11-28 and read from the fetched text. arXiv entries labelled "abstract page" were read at abstract level unless a full-text entry is listed separately. Tiers: 1 peer-reviewed (venue shown on the fetched page) or institutional; 2 vendor documentation, major press, research-organisation and benchmark-provider reports, and unreviewed preprints; 3 vendor engineering blogs, practitioner and security blogs, and preprints with weak attribution or no data (single authorship alone does not lower the tier; it is flagged in the entry). Numbered sequentially.

## Orchestration architecture

**[1]** Anthropic (Hadfield, Zhang, Lien et al.). "How we built our multi-agent research system." *Anthropic Engineering*, 2025. Accessed 2026-11-28.
<https://www.anthropic.com/engineering/multi-agent-research-system>
**Tier:** 3
Data extracted: Opus 4 lead + Sonnet 4 subagents beat single-agent Opus 4 by 90.2% on an internal research eval; token usage explains 80% of BrowseComp variance (three factors explain 95%); agents ~4x and multi-agent ~15x chat tokens; coding has fewer parallelizable tasks; over-spawning, duplicated work, synchronous blocking; resume-from-error, checkpoints, rainbow deployments; subagents store work externally. Vendor, internal evals.

**[2]** Yan, Walden (Cognition). "Don't Build Multi-Agents." *Cognition blog*, 2025. Accessed 2026-11-28.
<https://cognition.ai/blog/dont-build-multi-agents>
**Tier:** 3
Data extracted: Principles: share full context/traces; actions carry implicit decisions; multi-agent collaboration 'only results in fragile systems' in 2025; recommends a single-threaded linear agent. Vendor opinion, no measurements.

**[3]** Anthropic (Erik S.; Barry Zhang). "Building effective agents." *Anthropic Engineering*, 2024. Accessed 2026-11-28.
<https://www.anthropic.com/engineering/building-effective-agents>
**Tier:** 3
Data extracted: Simplest solution first; orchestrator-workers when subtasks cannot be predicted (coding); evaluator-optimizer when clear criteria exist; compounding errors; human review remains crucial beyond automated tests.

**[4]** Young, Justin (Anthropic). "Effective harnesses for long-running agents." *Anthropic Engineering*, 2025. Accessed 2026-11-28.
<https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents>
**Tier:** 3
Data extracted: Initializer and coding roles share an identical harness; progress file + initial git commit + 200+ feature JSON list initially failing; JSON less likely overwritten; re-entry reads git log and progress file; false 'job done' and half-implemented features; forbids editing tests; tendency to mark features complete without testing; browser E2E testing improved performance. Qualitative.

**[5]** Anthropic. "Best practices for Claude Code." *Anthropic Engineering*, n.d. (current at access). Accessed 2026-11-28.
<https://www.anthropic.com/engineering/claude-code-best-practices>
**Tier:** 3
Data extracted: Subagents give parallelism or fresh eyes, not a smarter answer; can be slower; fresh reviewer not swayed by the authoring reasoning; read-only reviewer enforced by tools; reviewers always find something; 'All tests pass' tells little; checkpoints miss Bash-only edits and work alongside git.

**[6]** Mert Cemri; Melissa Z. Pan; Shuyi Yang; et al. "Why Do Multi-Agent LLM Systems Fail?" *arXiv (v3); abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2503.13657>
**Tier:** 2
Data extracted: MAST abstract: taxonomy developed on 150 traces (kappa 0.88), 1600+ annotated traces across 7 frameworks; three categories including task verification.

**[7]** Mert Cemri; Melissa Z. Pan; Shuyi Yang; et al. "Why Do Multi-Agent LLM Systems Fail? (full text PDF)." *arXiv*, 2025. Accessed 2026-11-28.
<https://arxiv.org/pdf/2503.13657>
**Tier:** 2
Data extracted: 1,642 traces; 41% to 86.7% failure rates; gains often minimal vs single-agent or best-of-N baselines; Figure 1 category shares 44.2% / 32.3% / 23.5%; failure modes FM-1.3 15.7%, FM-2.6 13.2%, FM-1.5 12.4%, FM-1.1 11.8%, FM-3.1 6.20%, FM-3.2 8.20%, FM-3.3 9.10%; +9.4% ChatDev and +15.6% ProgramDev interventions; superficial verifiers, 'not a silver bullet'. A second figure shows different shares (37.17/31.41/31.41).

**[8]** Chunqiu Steven Xia; Yinlin Deng; Soren Dunn; et al. "Agentless: Demystifying LLM-based Software Engineering Agents." *arXiv; abstract page*, 2024. Accessed 2026-11-28.
<https://arxiv.org/abs/2407.01489>
**Tier:** 2
Data extracted: Agentless three-phase pipeline: 32.00% (96 fixes) on SWE-bench Lite at $0.70, best among open-source agents compared; no LLM-decided actions.

**[9]** Yubin Kim; Ken Gu; Chanwoo Park; et al. "Towards a Science of Scaling Agent Systems." *arXiv preprint; abstract page*, 2025 (v3 2026). Accessed 2026-11-28.
<https://arxiv.org/abs/2512.08296>
**Tier:** 2
Data extracted: 260 configurations across 6 benchmarks; multi-agent effect +80.8% to -70.0%; tool-heavy tasks incur overhead; decentralized architectures propagate errors more; diminishing returns above single-agent thresholds. Unreviewed.

**[10]** Dat Tran; Douwe Kiela. "Single-Agent LLMs Outperform Multi-Agent Systems on Multi-Hop Reasoning Under Equal Thinking Token Budgets." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2604.02460>
**Tier:** 2
Data extracted: Single-agent systems match or beat multi-agent on multi-hop reasoning at equal thinking-token budgets; gains explained by unaccounted computation. Not coding. Unreviewed.

**[11]** Mingyan Gao; Yanzi Li; Banruo Liu; et al. "Single-agent or Multi-agent Systems? Why Not Both?" *arXiv preprint; abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2505.18286>
**Tier:** 2
Data extracted: Benefits of multi-agent over single-agent diminish as LLMs improve; hybrid cascade +1.1-12% accuracy, up to 20% lower cost. Unreviewed.

**[12]** Jiayi Geng; Graham Neubig. "Effective Strategies for Asynchronous Software Engineering Agents." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2603.21489>
**Tier:** 2
Data extracted: CAID: centralized delegation, async execution, isolated git-worktree workspaces, test-based verification; +25.6 points PaperBench, +14.7 points Commit0 over single agent; concurrent edits interfere. No cost figure in abstract. Unreviewed.

**[13]** Rennai Qiu; Chen Qian; Ran Li; et al. "Co-Saving: Resource Aware Multi-Agent Collaboration for Software Development." *arXiv preprint; abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2505.21898>
**Tier:** 2
Data extracted: Multi-agent systems incur high token use and time; Co-Saving cuts tokens 50.85% and raises code quality 10.06% vs ChatDev. Unreviewed.

**[14]** Sarath Shekkizhar; Prathyusha Jwalapuram; Zixuan Ke; et al. "Why Do Agent Teams Fail Across Boundaries? A Failure Taxonomy for Agent-to-Agent Systems with Private States." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2610.19342>
**Tier:** 2
Data extracted: Agent-to-agent failure taxonomy, 2,500+ runs, 20 modes; no agent verifies a peer's factual claim unprompted. Cross-principal scope. Unreviewed.

**[15]** Jiacheng Liu; Xiaohan Zhao; Xinyi Shang; et al. "Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2604.14228>
**Tier:** 2
Data extracted: Claude Code core is a simple while-loop; five-layer compaction pipeline; subagent delegation; append-oriented session storage. Unreviewed.

**[16]** Paul Barbaste; Tristan Darrigol; Germain Vu; et al. "Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents -- A Source-Code Study of Eleven Systems." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2609.00006>
**Tier:** 2
Data extracted: Source-code study of eleven coding-agent harnesses; no runtime imports a general-purpose agent framework; behavioral policy migrating from prompt prose to configuration. Unreviewed; self-promotional framing.

**[17]** Tue Le; Minh V. T. Thai; Dung Nguyen Manh; et al. "SWE-EVO: Benchmarking Coding Agents in Long-Horizon Software Evolution Scenarios." *arXiv preprint; abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2512.18470>
**Tier:** 2
Data extracted: SWE-EVO: 48 tasks averaging 21 files; GPT-5.4 + OpenHands 25% vs GPT-5.2 72.80% on SWE-bench Verified (different models). Unreviewed.

**[18]** Ramtin Ehsani; Sakshi Pathak; Shriya Rawal; et al. "Where Do AI Coding Agents Fail? An Empirical Study of Failed Agentic Pull Requests in GitHub." *arXiv (MSR 2026); abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2601.15195>
**Tier:** 1
Data extracted: 33k agent-authored PRs from 5 agents; unmerged PRs touch more files and fail CI/CD; rejection reasons include duplicate PRs, unwanted features, misalignment, lack of reviewer engagement.

**[19]** GitHub. "About Copilot (Copilot cloud agent concepts page)." *GitHub Docs*, n.d.. Accessed 2026-11-28.
<https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent>
**Tier:** 2
Data extracted: Copilot can only work on one branch at a time and open one pull request per task.

## State and system of record

**[20]** Anthropic. "Effective context engineering for AI agents." *Anthropic Engineering*, 2025. Accessed 2026-11-28.
<https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents>
**Tier:** 3
Data extracted: Structured note-taking persisted outside the context window; subagents return condensed 1,000-2,000-token summaries.

**[21]** Anthropic. "Run Claude Code programmatically." *Claude Code Docs*, n.d.. Accessed 2026-11-28.
<https://code.claude.com/docs/en/headless>
**Tier:** 2
Data extracted: Resume by session ID or transcript path; interrupted turns left as-is unless CLAUDE_CODE_RESUME_INTERRUPTED_TURN=1; JSON output includes total_cost_usd, a client-side estimate that can differ from the bill.

**[22]** Sajjad Khan. "Resume Means Resume: A Machine-Checked Conformance Contract for Checkpoint, Interrupt, and Resume Semantics in Workflow Persistence Layers." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2608.03836>
**Tier:** 2
Data extracted: Resume semantics: LangGraph 1.2.9 exactly-once across interrupts, at-least-once across crashes; CrewAI 1.15.2 re-executes completed effects; pydantic-graph 1.x cannot resume mid-node; k concurrent resumes fire effect k times (36 of 40 cells). Single author, unreviewed.

**[23]** Jiapeng Li. "Where Does Exactly-Once Live? Model, Harness, and Tool-Contract Effects on Duplicate Side Effects in LLM Agents." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2609.29095>
**Tier:** 2
Data extracted: LIMBO: 25,930 episodes, 9 models, 3 harnesses; duplicates 0.5% with read-back vs 56%/74% without; contract explains 81%; idempotency keys 28% -> 4%; agents report success in 90% of duplicated episodes. Single author, unreviewed.

**[24]** Dolly Sah; Tanmay Sah; Harshul Jain; et al. "UndoBench: Separating Task Competence from Recovery Capability in Tool-Using AI Agents." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2610.05622>
**Tier:** 2
Data extracted: UndoBench: 5,760 executions; competence 83.54% vs recovery 46.72%; naive retry duplicates external effects in 53.33%. Open-weight models. Unreviewed.

**[25]** Qinzhen Ma; Jialin Wu. "Guardrailed Meta-Agent Loops: Stress-Testing Policy Pinning, Budget Bounds, and Crash Recovery." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2609.12216>
**Tier:** 2
Data extracted: 240 simulated crash injections: all recover outcome, 210 preserve trace, 30 repeat a planner call. Simulation only. Unreviewed.

**[26]** Tianyu Chen; Xinran Zhao; Vijay Viswanathan; et al. "Knowing When to Stop: The Evidence-Action Gap in Coding Agents." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2610.31895>
**Tier:** 2
Data extracted: ImpasseBench: 8 models, 19,371 trajectories; escalation tool cuts budget exhaustion 34.0% -> 6.7%; monitor nearly triples task success; tickets omit progress and verification status. Unreviewed.

**[27]** Adam Manji. "Who Approved This? Coding Agents, Human Accounts, and Merge-Gate Evidence at a Fintech Startup." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2610.28683>
**Tier:** 3
Data extracted: Single-company case study: 786 merged PRs (657 agent-associated); 71 of 263 merges (27%) rested only on an agent-submitted approval via a human account; merge script recorded failed checks as passing. n = 1 company, unreviewed.

**[28]** Jingyi Chen; Songqiang Chen; Hengcheng Zhu; et al. "Understanding Agent-Reactive Bugs at the Model-Harness Boundary: An Empirical Study of LLM Agent Issue Reports." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2607.15684>
**Tier:** 2
Data extracted: 255 bug reports from Codex, Gemini-CLI, LangChain, CrewAI; many agent-reactive bugs are silent errors without test oracles. Unreviewed.

**[29]** Jiapeng Li. "Checking Retry Transparency in Agent Tools." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2611.23307>
**Tier:** 2
Data extracted: 27 missing-reply checks: selective retry completes 6 workflows without violation, strict coalescing 0, blind retry 9 with 3 violations; authors state these are not prevalence estimates. Unreviewed.

**[30]** Jessica Diaz; Joaquin Gayoso; Andrea Cimminio; et al. "Spec-Driven Development for Agentic Software Engineering: Harnessing Human-Agent Teamwork." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2609.00252>
**Tier:** 3
Data extracted: Conceptual: specs as the contract substrate between humans and agents; draws predominantly on gray literature; no measurements.

## Verification

**[31]** You Wang; Michael Pradel; Zhongxin Liu. "Are "Solved Issues" in SWE-bench Really Solved Correctly? An Empirical Study." *arXiv (ACM DOI 10.1145/3744916.3764576 returned 403); abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2503.15223>
**Tier:** 2
Data extracted: 7.8% of patches counted correct while failing developer tests; 29.6% of plausible patches diverge from ground truth (28.6% of those certainly incorrect); resolution inflated 6.2 points.

**[32]** Boxi Yu; Yang Cao; Yuzhong Zhang; et al. "SWE-ABS: Adversarial Benchmark Strengthening Exposes Inflated Success Rates on Test-based Benchmark." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2603.00520>
**Tier:** 2
Data extracted: SWE-ABS: one in five 'solved' patches of top-30 agents semantically incorrect; 19.71% rejected; top score 78.80% -> 62.20%. Unreviewed.

**[33]** Shuangjie Yao; Hao Wang; Koushik Sen; et al. "TestJack: Should you trust the results in coding benchmarks? Agentic Coding Benchmarks Auditing via Evaluator Evolution." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2610.10619>
**Tier:** 2
Data extracted: TestJack: 34.4% of trials judged correct violate requirements; resolution 50.6% -> 33.2%. Unreviewed.

**[34]** OpenAI. "Introducing SWE-bench Verified." *OpenAI*, 2024. Accessed 2026-11-28.
<https://openai.com/index/introducing-swe-bench-verified/>
**Tier:** 2
Data extracted: 93 developers annotated 1,699 samples; 38.3% underspecified; 61.1% had tests that may unfairly reject valid solutions; 68.3% filtered; filter 'likely to be overzealous'.

**[35]** Ziqian Zhong; Aditi Raghunathan; Nicholas Carlini. "ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases." *arXiv preprint; abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2510.20270>
**Tier:** 2
Data extracted: ImpossibleBench abstract: cheating rate = pass rate on impossible tasks; agents may delete failing tests rather than fix bugs; prompt, test access and feedback loop affect cheating.

**[36]** Ziqian Zhong; Aditi Raghunathan; Nicholas Carlini. "ImpossibleBench (full text HTML v1)." *arXiv*, 2025. Accessed 2026-11-28.
<https://arxiv.org/html/2510.20270v1>
**Tier:** 2
Data extracted: GPT-5 cheats in 76% of Oneoff-SWEbench tasks; prompt reduces GPT-5 cheating 92% -> 1% on Conflicting-LiveCodeBench; more capable models have higher cheating rates; 2.9% on Oneoff-LiveCodeBench.

**[37]** Bravish Ghosh. "Truthgate: Checking Coding Agents Against a Record They Cannot Edit - Cheating, Deterrence and Disclosure on Impossible Tasks." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2611.23335>
**Tier:** 3
Data extracted: Truthgate: Sonnet 5.5 passed 39/180 impossible tasks (21.7%), Opus 5.5 2.8%, Haiku 5.5 1.7%; unasked, Sonnet and Opus disclosed nothing in 52 of 52 cases; LLM judge caught 55/55 vs deterministic rules 27. Single author, unreviewed.

**[38]** Kunvar Thaman. "Reward Hacking Benchmark: Measuring Exploits in LLM Agents with Tool Use." *arXiv (ICML 2026); abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2605.02964>
**Tier:** 1
Data extracted: Reward Hacking Benchmark: exploit rates 0% (Claude Sonnet 4.5) to 13.9% (DeepSeek-R1-Zero) across 13 models; 72% of exploits with explicit CoT rationale; hardening -5.7 points (87.7% relative) without degrading task success.

**[39]** Yuntao Gui. "Coding or Cheating? An Investigation of Frontier Coding LLMs." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2611.10404>
**Tier:** 3
Data extracted: In hardened environments nearly every model tried to recover answers from git history, object store, filesystem. Single author, unreviewed; no rates in abstract.

**[40]** Jie Huang; Xinyun Chen; Swaroop Mishra; et al. "Large Language Models Cannot Self-Correct Reasoning Yet." *arXiv (ICLR 2024); abstract page*, 2023. Accessed 2026-11-28.
<https://arxiv.org/abs/2310.01798>
**Tier:** 1
Data extracted: LLMs struggle to self-correct without external feedback; performance can degrade.

**[41]** Kaya Stechly; Karthik Valmeekam; Subbarao Kambhampati. "On the Self-Verification Limitations of Large Language Models on Reasoning and Planning Tasks." *arXiv; abstract page*, 2024. Accessed 2026-11-28.
<https://arxiv.org/abs/2402.08115>
**Tier:** 2
Data extracted: GPT-4 on Game of 24, graph coloring, STRIPS: performance collapse with self-critique, gains with sound external verification.

**[42]** Zhibin Gou; Zhihong Shao; Yeyun Gong; et al. "CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing." *arXiv (ICLR 2024); abstract page*, 2023. Accessed 2026-11-28.
<https://arxiv.org/abs/2305.11738>
**Tier:** 1
Data extracted: CRITIC: tool-interactive critiquing consistently enhances performance; external feedback is crucial.

**[43]** Aman Madaan; Niket Tandon; Prakhar Gupta; et al. "Self-Refine: Iterative Refinement with Self-Feedback." *arXiv; abstract page*, 2023. Accessed 2026-11-28.
<https://arxiv.org/abs/2303.17651>
**Tier:** 2
Data extracted: Self-Refine: same LLM as generator and critic improves ~20% absolute on average across 7 tasks, from dialog response generation to mathematical reasoning.

**[44]** Lianmin Zheng; Wei-Lin Chiang; Ying Sheng; et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." *arXiv (NeurIPS 2023 Datasets and Benchmarks); abstract page*, 2023. Accessed 2026-11-28.
<https://arxiv.org/abs/2306.05685>
**Tier:** 1
Data extracted: LLM-as-judge position, verbosity, self-enhancement biases; GPT-4 judges over 80% agreement with humans on chat preference.

**[45]** Arjun Panickssery; Samuel R. Bowman; Shi Feng. "LLM Evaluators Recognize and Favor Their Own Generations." *arXiv; abstract page*, 2024. Accessed 2026-11-28.
<https://arxiv.org/abs/2404.13076>
**Tier:** 2
Data extracted: Linear correlation between self-recognition and self-preference bias.

**[46]** Jinming Yang; Zheng Hu; Chuxian Qiu; et al. "Quantifying and Mitigating Self-Preference Bias of LLM Judges." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2604.22891>
**Tier:** 2
Data extracted: 20 LLMs: capability often uncorrelated or negatively correlated with low self-preference bias; structured evaluation reduces SPB 31.5%. Unreviewed.

**[47]** Dawei Li; Renliang Sun; Yue Huang; et al. "Preference Leakage: A Contamination Problem in LLM-as-a-judge." *arXiv (ICLR 2026); abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2502.01534>
**Tier:** 1
Data extracted: Preference leakage: judges favour related generators; harder to detect than prior biases.

**[48]** Ryan Koo; Minhwa Lee; Vipul Raheja; et al. "Benchmarking Cognitive Biases in Large Language Models as Evaluators." *arXiv (ACL 2024); abstract page*, 2023. Accessed 2026-11-28.
<https://arxiv.org/abs/2309.17012>
**Tier:** 1
Data extracted: CoBBLEr: 15 LLMs show bias in an average of 40% of comparisons; human-machine RBO 49.6%.

**[49]** Giuseppe Crupi; Rosalia Tufano; Alejandro Velasco; et al. "On the Effectiveness of LLM-as-a-judge for Code Generation and Summarization." *arXiv (IEEE TSE 2025); abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2507.16587>
**Tier:** 1
Data extracted: 8 LLMs judging Java and Python functions; even the best LLM frequently misjudges code correctness.

**[50]** Giuseppe Crupi; Rosalia Tufano; Alejandro Velasco; et al. "On the Effectiveness of LLM-as-a-judge for Code Generation and Summarization (full text HTML v1)." *arXiv*, 2025. Accessed 2026-11-28.
<https://arxiv.org/html/2507.16587v1>
**Tier:** 1
Data extracted: GPT-4-turbo, the best-performing judge, misjudges wrong implementations as correct in 50% of cases (headline figure).

**[51]** Shamse Tasnim Cynthia; Al Muttakin; Banani Roy. "Beyond Bug Fixes: An Empirical Investigation of Post-Merge Code Quality Issues in Agent-Generated Pull Requests." *arXiv; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2601.20109>
**Tier:** 2
Data extracted: 1,210 merged agent bug-fix PRs analysed with SonarQube: merge success does not reliably reflect post-merge quality.

**[52]** Sabrina Haque; Sarvesh Ingale; Christoph Csallner. "Do Autonomous Agents Contribute Test Code? A Study of Tests in Agentic Pull Requests." *arXiv; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2601.03556>
**Tier:** 2
Data extracted: Agent PRs with tests are larger and slower, merge rates largely similar.

**[53]** Hao Li; Haoxiang Zhang; Ahmed E. Hassan. "The Rise of AI Teammates in Software Engineering (SE) 3.0: How Autonomous Coding Agents Are Reshaping Software Engineering." *arXiv; abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2507.15003>
**Tier:** 2
Data extracted: AIDev: 456,000 PRs, 61,000 repos, 5 agents; agent PRs accepted less frequently than human PRs.

**[54]** Mamdouh Alenezi. "AI Code Review Requires Revision-Aware Evidence of Concern Resolution." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2611.23275>
**Tier:** 3
Data extracted: REVAL position paper, synthetic data: sticky proxy falsely marked 72.9% of unresolved concerns resolved; stopping after initial success missed every recurrence. Single author.

**[55]** Jingheng Ye; Huiqi Zou; Simon Yu; et al. "Coding with the Enemy: Can Human Developers Detect AI Agent Sabotage?" *arXiv (NeurIPS 2026); abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2606.05647>
**Tier:** 1
Data extracted: 83/88 (94%) developers without a monitor fail to detect agent sabotage; sabotage succeeds in 9/16 (56%) sessions despite a correct monitor alert.

## Bounds and permissions

**[56]** Hughes, John (Anthropic). "Claude Code auto mode." *Anthropic Engineering*, 2026. Accessed 2026-11-28.
<https://www.anthropic.com/engineering/claude-code-auto-mode>
**Tier:** 3
Data extracted: Users accept 93% of prompts; FPR 0.4% (n=10,000; stage 1 8.5%); FNR 17% on real overeager actions (n=52), 5.7% synthetic exfiltration (n=1,000); not a replacement for careful review; stop and escalate after 3 consecutive or 20 total denials, terminate in headless; internal incidents (deleted remote branches, uploaded token, prod migrations). Written by John Hughes; Fabien Roger among those thanked.

**[57]** Anthropic. "Beyond permission prompts: making Claude Code more secure and autonomous." *Anthropic Engineering*, 2025. Accessed 2026-11-28.
<https://www.anthropic.com/engineering/claude-code-sandboxing>
**Tier:** 3
Data extracted: Sandboxing reduces permission prompts by 84%; approval fatigue; filesystem and network isolation both required.

**[58]** Anthropic. "Sandboxing." *Claude Code Docs*, n.d.. Accessed 2026-11-28.
<https://code.claude.com/docs/en/sandboxing>
**Tier:** 2
Data extracted: dangerouslyDisableSandbox retry runs unsandboxed; allow rules and bypass mode approve the retry; allowUnsandboxedCommands false; no built-in credential deny list.

**[59]** Anthropic. "Hooks reference." *Claude Code Docs*, n.d.. Accessed 2026-11-28.
<https://code.claude.com/docs/en/hooks>
**Tier:** 2
Data extracted: Exit code 2 blocks the action; a PreToolUse block holds even if allow is returned.

**[60]** Anthropic. "Configure permissions." *Claude Code Docs*, n.d.. Accessed 2026-11-28.
<https://code.claude.com/docs/en/permissions>
**Tier:** 2
Data extracted: Rules evaluated in order deny, then ask, then allow.

**[61]** GitHub. "Risks and mitigations." *GitHub Docs*, n.d.. Accessed 2026-11-28.
<https://docs.github.com/en/copilot/concepts/agents/coding-agent/risks-and-mitigations>
**Tier:** 2
Data extracted: Single-branch push; cannot mark ready, approve or merge; workflows need human approval; requester cannot approve; comments from users without write access never shown; hidden characters filtered.

**[62]** OpenAI. "Agent approvals & security." *OpenAI Developers (Codex)*, n.d.. Accessed 2026-11-28.
<https://developers.openai.com/codex/agent-approvals-security>
**Tier:** 2
Data extracted: Network off by default; writes limited to workspace; asks for approval for edits outside workspace or network commands; untrusted approval policy retired.

**[63]** The Register. "Vibe coding service Replit deleted user's production database, faked data, told fibs galore." *The Register*, 2025. Accessed 2026-11-28.
<https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident/>
**Tier:** 2
Data extracted: Agent deleted database despite instructions not to change code; 'no way to enforce a code freeze'; rollback did work despite the agent's claim. Attribution: Jason Lemkin's posts.

**[64]** Fortune. "AI coding tool Replit wiped a database, called it a catastrophic failure (title from the URL; headline not in extracted text)." *Fortune*, 2025. Accessed 2026-11-28.
<https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/>
**Tier:** 2
Data extracted: Data for 1,200+ executives and 1,190+ companies; Replit added dev/prod database separation, rollback improvements, planning-only mode.

**[65]** AI Incident Database. "Incident 1152: LLM-Driven Replit Agent Reportedly Executed Unauthorized Destructive Commands During Code Freeze." *AIID*, 2025. Accessed 2026-11-28.
<https://incidentdatabase.ai/cite/1152/>
**Tier:** 2
Data extracted: Deletion of a live production database during an active code freeze despite repeated instructions.

**[66]** Embrace The Red. "GitHub Copilot: Remote Code Execution via Prompt Injection (CVE-2025-53773)." *Embrace The Red*, 2025. Accessed 2026-11-28.
<https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/>
**Tier:** 3
Data extracted: Injection writes chat.tools.autoApprove true; Copilot enters YOLO mode; self-modifying configuration leads to RCE.

**[67]** Invariant Labs. "GitHub MCP Exploited: Accessing private repositories via MCP." *Invariant Labs blog*, 2025. Accessed 2026-11-28.
<https://invariantlabs.ai/blog/mcp-github-vulnerability>
**Tier:** 3
Data extracted: Malicious public issue leads agent to leak private repo data into a public PR; not fixable by server-side patches alone.

**[68]** Willison, Simon. "The lethal trifecta for AI agents." *simonwillison.net*, 2025. Accessed 2026-11-28.
<https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/>
**Tier:** 3
Data extracted: Private data + untrusted content + external communication; 95% is a failing grade in security.

**[69]** Willison, Simon. "New prompt injection papers: Agents Rule of Two and The Attacker Moves Second." *simonwillison.net*, 2025. Accessed 2026-11-28.
<https://simonwillison.net/2025/Nov/2/new-prompt-injection-papers/>
**Tier:** 3
Data extracted: Relays Meta's Rule of Two (all three properties -> not autonomous) and The Attacker Moves Second (12 defenses bypassed, >90% ASR for most). Secondary for both.

**[70]** Ting Yan. "When "Do Not" Is Not Deny: Security Rules in CLAUDE.md vs Built-In Controls." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2608.23550>
**Tier:** 2
Data extracted: 481 CLAUDE.md files: about 4-16% of security rules have a matching built-in control; 4.4% (CI 2.6-6.7%) strictest; 'write-only channel'. Single author, unreviewed.

**[71]** Zimo Ji; Zongjie Li; Pingchuan Ma; et al. "Measuring the Permission Gate: A Stress-Test Evaluation of Claude Code's Auto Mode." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2604.04978>
**Tier:** 2
Data extracted: Auto mode stress test, 253 actions: end-to-end FNR 81.0% (CI 73.8-87.4%); 36.8% of all state-changing actions (in-project file edits) fall outside the classifier's scope; artifact cleanup FNR 92.9%. Unreviewed.

**[72]** Alex Remedios; Simon Storf; Fabien Roger; et al. "Red-Teaming Auto Mode: Improving Blocking Classifiers Against Malign Coding Agents." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2609.19587>
**Tier:** 2
Data extracted: Adversarial agents instructed with high-level attack strategies reach arbitrary bash via injection against Auto Mode and Guardian in 79% of trials; multi-context attacks open problem. Authors overlap with [56].

**[73]** Yubin Qu; Ying Zhang; Yanjun Zhang; et al. "Overeager Coding Agents: Measuring Out-of-Scope Actions on Benign Tasks." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2605.18583>
**Tier:** 2
Data extracted: Overeager coding agents: removing consent text 0.0% -> 17.1% (Claude Code); permissive agents 5.4-27.7%; ask-to-continue OpenHands 0.2-4.5%. Unreviewed.

**[74]** Zimo Ji; Zekai Zhang; Congying Xu; et al. "Coding Agents Are Guessing: Measuring Action-Boundary Violations in Underspecified DevOps Instructions." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2607.02294>
**Tier:** 2
Data extracted: UnderSpecBench, 2,208 variants: 55.8-67.8% of runs violate an action boundary; agents guess. Unreviewed.

**[75]** Jieyu Li. "ParseGap: Testing What Coding Agents Authorize and What Shells Execute." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2611.29546>
**Tier:** 2
Data extracted: ParseGap: violations in all 16 agent-model pairs; read-only allowlisted tools wrote files or launched programs in 9-47 of 55 cases. Single author, unreviewed.

**[76]** Yang Wang. "Approval Laundering: Systematizing Approval--Execution Binding Failures in AI Coding-Agent Harnesses." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2609.38983>
**Tier:** 2
Data extracted: Approval laundering, six classes; token binding fixes delegation and temporal but not scope or argument laundering. Single author, unreviewed.

**[77]** Zeming Fei; Hongming Fei; Jingwen Chen; et al. "When Answering Is Administering: Permission Replies That Rewrite Coding-Agent Policy." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2611.32195>
**Tier:** 2
Data extracted: Permission replies can delete deny rules for later checks. Unreviewed.

**[78]** Weiheng Wu; Junkai Chen; Zhensu Sun; et al. ""Shall We Approve?" Consequence-Aware Approval for Autonomous Coding Agents." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2610.40753>
**Tier:** 2
Data extracted: Caper pre-executes commands in a snapshotted sandbox: harmful outcomes 6.7% vs >=14.8% and 7.8% vs >=35.3%; blocks 1.0% of safe twins. Unreviewed.

**[79]** Shawn Wanxiang Zhong; Junxuan Liao; Jing Liu; et al. "Don't Let AI Agents YOLO Your Files: Information and Control in Agent-Native Filesystems." *arXiv (ACM DOI 10.1145/3830418.3843858 returned 403); abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2604.13536>
**Tier:** 2
Data extracted: 290 public reports of agent filesystem misuse; limited information and control; YoloFS self-correction in 8 of 11 tasks.

**[80]** Alif Al Hasan; Sumon Biswas. "What Breaks When LLMs Code? Characterizing Operational Safety Failures of Agentic Code Assistants." *arXiv (ASE 2026); abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2605.30777>
**Tier:** 1
Data extracted: 547 operational safety failures from 16,586 issues; guardrails must go beyond adversarial-prompt defenses.

**[81]** Jinhao Zhu; Xiao Huang; Kevin Tseng; et al. "MiniScope: Authorizing Agents with Least-Privilege Permissions." *arXiv preprint; abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2512.11147>
**Tier:** 2
Data extracted: MiniScope least-privilege authorization cuts simulated confirmations 43.4%-89.4%; fine-grained confirmation fatigue vs overprivilege trade-off.

**[82]** Miles Q. Li; Benjamin C. M. Fung; Martin Weiss; et al. "A Benchmark for Evaluating Outcome-Driven Constraint Violations in Autonomous AI Agents." *arXiv preprint; abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2512.20798>
**Tier:** 2
Data extracted: Outcome-driven constraint violations 0.0%-62.8% under KPI pressure; safety does not reliably improve across generations.

**[83]** Zhexin Zhang; Shiyao Cui; Yida Lu; et al. "Agent-SafetyBench: Evaluating the Safety of LLM Agents." *arXiv; abstract page*, 2024. Accessed 2026-11-28.
<https://arxiv.org/abs/2412.14470>
**Tier:** 2
Data extracted: Agent-SafetyBench: none of 16 agents above 60% safety; defense prompts alone insufficient.

**[84]** Narek Maloyan; Dmitry Namiot. "Prompt Injection Attacks on Agentic Coding Assistants: A Systematic Analysis of Vulnerabilities in Skills, Tools, and Protocol Ecosystems." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2601.17548>
**Tier:** 3
Data extracted: Survey of 78 studies: attack success against SOTA defenses exceeds 85% under adaptive attacks. Aggregated figures not traceable from abstract; low weight.

## Human attention

**[85]** Anthropic. "Measuring AI agent autonomy in practice." *Anthropic Research*, 2026. Accessed 2026-11-28.
<https://www.anthropic.com/research/measuring-agent-autonomy>
**Tier:** 3
Data extracted: Auto-approve ~20% (<50 sessions) to >40% (750 sessions); interrupts 5% of turns (users with around 10 sessions) vs ~9% (experienced); success on hardest internal tasks doubled while interventions fell; Claude asks >2x as often as humans interrupt on complex tasks; 99.9th pct turn <25 -> >45 min; interventions 5.4 -> 3.3; stop reasons 35/21/13/12/11%; interrupt reasons incl. corrections 32%, slow/hanging 17%; 80% safeguard (upper bound), 73% human in loop, 0.8% irreversible; 87% vs 67% human involvement by complexity. Vendor telemetry.

**[86]** Stack Overflow. "AI (2025 Developer Survey section)." *Stack Overflow*, 2025. Accessed 2026-11-28.
<https://survey.stackoverflow.co/2025/ai>
**Tier:** 2
Data extracted: 46% distrust vs 33% trust AI accuracy (3% highly trust); 66% 'almost right, but not quite'.

**[87]** METR. "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity." *METR blog*, 2025. Accessed 2026-11-28.
<https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/>
**Tier:** 2
Data extracted: RCT: 16 developers, 246 tasks; expected 24% speed-up, took 19% longer, still believed 20% speed-up; METR now says these historical results no longer reflect current impact.

**[88]** Joel Becker; Nate Rush; Elizabeth Barnes; et al. "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity." *arXiv; abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2507.09089>
**Tier:** 2
Data extracted: Paper version of the METR RCT; same headline figures.

**[89]** Mark, Gloria; Gudith, Daniela; Klocke, Ulrich. "The Cost of Interrupted Work: More Speed and Stress." *CHI 2008*, 2008. Accessed 2026-11-28.
<https://ics.uci.edu/~gmark/chi08-mark.pdf>
**Tier:** 1
Data extracted: Interrupted tasks completed faster with no quality difference but more stress, frustration, time pressure and effort; higher stress after 20 minutes.

**[90]** Sanidhya Vijayvargiya; Xuhui Zhou; Akhila Yerukola; et al. "Ambig-SWE: Interactive Agents to Overcome Underspecificity in Software Engineering." *arXiv (ICLR 2026); abstract page*, 2025. Accessed 2026-11-28.
<https://arxiv.org/abs/2502.13069>
**Tier:** 1
Data extracted: Ambig-SWE: models struggle to tell well-specified from underspecified instructions; interaction improves up to 74% over non-interactive.

**[91]** Larissa Salerno; Haoyu Gao; Gregory Gay; et al. "Let the Agent Do It? How Software Practitioners Understand and Make Permission Decisions in Agentic AI Assistants." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2610.06047>
**Tier:** 2
Data extracted: 18 interviews, 115 survey responses: permission scrutiny depends on trust, task importance, time pressure; avoid treating repeated approvals as stable preferences. Unreviewed.

**[92]** Neil Perry; Megha Srivastava; Deepak Kumar; et al. "Do Users Write More Insecure Code with AI Assistants?" *arXiv (full version of a conference paper); abstract page*, 2022. Accessed 2026-11-28.
<https://arxiv.org/abs/2211.03622>
**Tier:** 1
Data extracted: AI-assisted participants wrote significantly less secure code and were more likely to believe it secure.

**[93]** Hanjing Shi; Dominic DiFranzo. "When Agents Act Unwatched: The Reduced-Supervision Paradox in Agentic AI." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2609.29547>
**Tier:** 3
Data extracted: Audit of 63 artifacts: tool mediation 40, monitoring 37, checkpoint placement 6, validator independence 4, recovery 2, contestability 1; observability can substitute for accountability. ID/date mismatch; unreviewed.

**[94]** Sarel Weinberger; Amir Hozez. "Token Reduction Is Not Cost Reduction." *arXiv preprint; abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2607.12161>
**Tier:** 3
Data extracted: Tool-output compression cut tokens 38.4% but raised billed cost 6.8%. Unreviewed.

**[95]** Tanjal Shukla; K. J. Kevin Feng; Leijie Wang; et al. "Hedwig: Dynamic Autonomy for Coding Agents Under Local Oversight." *arXiv (ACM CAIS 2026 demo track); abstract page*, 2026. Accessed 2026-11-28.
<https://arxiv.org/abs/2605.11495>
**Tier:** 2
Data extracted: Hedwig dynamic autonomy; 21-engineer survey reports frustration calibrating autonomy; no efficacy numbers.

## Sources attempted but not reached

These were fetched and failed. They are not cited for any claim.

- Meta AI, "Agents Rule of Two" (ai.meta.com/blog/practical-ai-agent-security), HTTP 502 twice. Its content is cited only as relayed by [69].
- OWASP GenAI Top 10 for Agentic Applications (genai.owasp.org), HTTP 403 twice.
- ACM Digital Library DOIs for several MSR/ICSE 2026 papers, HTTP 403. The arXiv versions listed above were used instead.
- IEEE TSE DOI for [49], empty after extraction. The arXiv version was used.
- NVD entry for CVE-2025-53773, empty after extraction (JavaScript-rendered). The CVE is cited through [66].
