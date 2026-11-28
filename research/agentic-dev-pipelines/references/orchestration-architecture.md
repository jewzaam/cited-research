# Orchestration Architecture

Dimension 1. This file compares three ways to organise software agents: one curated session, an orchestrator with workers, and peer multi-agent systems. It covers measured results, cost and overhead, and where staged pipelines break (backlog, spec, build, review, done). Source details are in [citations.md](../citations.md).

Sibling topics already cover framework internals ([LangGraph](../../langgraph-agent-orchestration/README.md), [Temporal](../../temporal-workflow-orchestration/README.md)) and sandboxed orchestration loops ([agent-sandbox-orchestration](../../agent-sandbox-orchestration/README.md)). This file covers the architecture choice itself.

## Measured results by architecture

| Finding | Number | Task domain | Source | Evidence type |
|---|---|---|---|---|
| Lead agent plus subagents vs a single agent | +90.2% on an internal research eval | Research, not coding | [1] | Vendor, internal eval |
| Share of performance variance explained by token usage | 80% (three factors together: 95%) | BrowseComp research | [1] | Vendor |
| Token use compared with chat | Agents about 4×; multi-agent systems about 15× | General | [1] | Vendor |
| Multi-agent effect relative to a single agent | +80.8% (decomposable financial reasoning) to −70.0% (sequential planning) | 260 configurations, 6 benchmarks | [9] | Preprint |
| Single agent vs multi-agent at an equal reasoning-token budget | Single agent matches or beats multi-agent | Multi-hop reasoning, not coding | [10] | Preprint |
| Multi-agent advantage as models improve | Benefits "diminish" | Mixed | [11] | Preprint |
| Fixed three-phase pipeline with no agent loop | 32.00% (96 fixes) at $0.70; highest among open-source agents at the time | SWE-bench Lite | [8] | Paper (arXiv) |
| Orchestrator with isolated git-worktree workers and test-based verification, vs a single agent | +25.6 points (PaperBench), +14.7 points (Commit0) | Coding | [12] | Preprint |
| Resource-aware collaboration, vs ChatDev | −50.85% tokens, +10.06% code quality | Coding | [13] | Preprint |
| Failure rate of open-source multi-agent systems | 41% to 86.7% | 7 frameworks, 1,642 traces | [7] | Paper (arXiv v3) |
| Teams of 8 vs a restarted single agent at 32M tokens | 93.2% vs 97.0% (one model; 32.0% vs 41.9% for the other) | Reimplement git in Zig, one of four long-horizon tasks | [97] | Independent blog study, unreviewed, budget-constrained |
| Swarms vs a single agent at the same total token budget | About 6× faster, "quality penalty (about 7%)" | Four long-horizon tasks, over 1,100 runs | [97] | Independent blog study, unreviewed |
| Six multi-agent workflows vs a single-agent reference | EvoAgent 79.70% vs 76.65%; the other five trail by 1.71–8.76 points (extra tokens) | Ten reasoning, coding and tool-use benchmarks, GPT-4.1 | [98] | Paper (arXiv v2) |
| Single agent vs organisation at matched output-token budgets | A single agent "recovers much of the organisation's performance gain"; organisations mainly buy latency (3.9× sooner on average) | Mixed, including SWE-Bench Pro | [110] | Vendor release |
| Error amplification, independent vs centralised agents | 17.2× vs 4.4× | Multi-agent scaling study | [111] | Paper (arXiv v3, full text of [9]) |
| Hierarchical vs two other structures, with faulty agents | Performance drop 5.5% vs 10.5% and 23.7% | Multi-agent collaboration | [105] | Preprint, abstract only |

### Evidence for a single agent

- Anthropic's research system won by spending tokens in parallel. Its authors say coding fits worse: "most coding tasks involve fewer truly parallelizable tasks than research, and LLM agents are not yet great at coordinating and delegating to other agents in real time" [1].
- Cognition argues that "Actions carry implicit decisions, and conflicting decisions carry bad results". It says "in 2025, running multiple agents in collaboration only results in fragile systems" and recommends "a single-threaded linear agent" [2]. This is vendor opinion with no measurements. The same author revised the position in April 2026: multi-agent setups work when "writes stay single-threaded", and a review agent works best when it shares no context with the coding agent [96]. [96] is a vendor self-report with no denominators.
- Anthropic's guidance is to find "the simplest solution possible, and only increasing complexity when needed" [3].
- Its Claude Code guidance says a subagent gives "parallelism or a fresh pair of eyes out of it, but not a smarter answer", and that it "can end up slower than doing the task where you are" [5].
- The MAST authors note that multi-agent "performance gains often remain minimal compared to single-agent frameworks [18] or simple baselines like best-of-N sampling [19]" [7]. The bracketed numbers inside that quote are MAST's own references.
- When reasoning tokens are held constant, reported multi-agent gains are "better explained by unaccounted computation and context effects" [10].
- At matched budgets the gain shrinks. A restarted single agent beat teams of 8 (97.0% vs 93.2% at 32M tokens on git-to-zig), and the authors attribute earlier swarm premiums to "a single agent going stale" [97]. The result is budget-constrained and unreviewed. At matched output-token budgets a single agent recovers much of an organisation's gain [110] (vendor).
- Across SWE-bench Lite and Verified submissions, "we cannot determine that one architecture achieves better results than the other" [99]. nFactorial merged two agents because passing context "sometimes resulted in the loss of critical information", and Warp "found that a single primary agent yielded the most consistent and reliable results" [99].
- Anthropic's long-running harness uses two roles whose prompt, tools and harness are "otherwise identical". It leaves open "whether a single, general-purpose coding agent performs best across contexts, or if better performance can be achieved through a multi-agent architecture" [4].

### Evidence for an orchestrator

- CAID is the strongest pro-orchestration coding result found. Its design uses "centralized task delegation, asynchronous execution, and isolated workspaces", with "executable test-based verification" [12]. It says "branch-and-merge is a central coordination mechanism", using git worktree, commit and merge [12]. It is a single unreviewed preprint, and its abstract gives no token or cost overhead.
- Anthropic recommends orchestrator-workers when "you can't predict the subtasks needed (in coding, for example..." [3].
- Agyn reports 72.2% on SWE-bench 500, above single-agent baselines with comparable models [104]. This is self-reported and not budget-matched.
- With faulty agents, the hierarchical structure had the smallest performance drop (5.5%, vs 10.5% and 23.7%) [105]. This is an abstract-level result.
- Error amplification is 17.2× for independent agents and 4.4× with centralised coordination [111].
- Centralised verification matters. "architectures without centralized verification tend to propagate errors more than those with centralized coordination" [9].
- The same study finds overhead and limits. "tool-heavy tasks appear to incur multi-agent overhead" and "coordination yields diminishing returns once single-agent baselines exceed certain performance" [9].

**Counterweight to CAID.** One team ran seven coding streams in parallel with worktrees, file lanes, review and an integrator, then went back to serial builds [106]. Parallel streams were "locally right and globally wrong": six parallel fixes merged in nine minutes, and "Nobody, human or agent, read those six together" [106]. One team, self-reported, post marked AI-assisted (tier 3).

**Synthesis (inference, flagged for review):** in the fetched evidence, multi-agent gains go with extra compute, or with isolation plus test-gated merging. They do not go with agents conversing as peers. For coding, the measured wins pair one coordinator with isolated workspaces and an executable check [9][12]. The measured losses come from agents acting on split context [106], high failure rates in open-source multi-agent systems [7], and gains that vanish once compute is matched [10].

### Harness and evaluation confounds

- Scaffold choice moves scores as much as architecture does. Within-model scaffold ranges reach 29.8 points, against an 8.8-point spread across the top thirty SWE-bench entries; exact paired McNemar tests separate none of the 29 adjacent top-thirty Verified pairs [100]. The study is observational.
- In one grid, harness variance is 7.80× model variance (18.48 vs 2.37 pp²), and changing the harness moves one model by 13.0 points [101]. It is a position paper.
- Task-specific agents beat generalist scaffolds on SWE-bench Verified Mini in 11 of 12 comparisons, and higher reasoning effort reduced accuracy in the majority of runs [102].
- "a system's effectiveness is not an inherent property of its scaffold but emerges from its synergy with the base LLM". For one system (SWE-Agent with GPT-4o-mini), an unresolved attempt uses "over 4 times more resources than a successful one", and Agentless leads resolution (48% with Qwen3-32B) at 83.1 API calls on average [103].

## Where multi-agent systems fail (MAST)

MAST developed its taxonomy on 150 traces with inter-annotator κ = 0.88, then annotated "1600+" traces across 7 frameworks [6]. The full paper puts the count at 1,642 [7]. Category shares come from Figure 1 of the full paper [7].

| Category | Share | Largest failure modes [7] |
|---|---|---|
| System design | 44.2% | Step repetition 15.7%; not recognising completion 12.4%; disobeying the task specification 11.8% |
| Inter-agent misalignment | 32.3% | Reasoning-action mismatch 13.2% |
| Task verification | 23.5% | Premature termination 6.20%; no or incomplete verification 8.20%; incorrect verification 9.10% |

The interventions gave modest gains [7]:

- Role-specification fixes: "+9.4% success rate increase for ChatDev".
- High-level objective verification: "+15.6% improvement in task success on ProgramDev".

The PDF also has a second figure with different shares (37.17% / 31.41% / 31.41%). It appears to come from an earlier dataset, so this file uses the 1,642-trace figure.

A study of agent teams that work across owners (more than 2,500 runs, 20 failure modes) found that "no agent verifies a peer's factual claim on its own initiative" [14]. That applies only indirectly to a pipeline with a single owner.

## Orchestrator overhead and operational failure modes

| Failure mode | Evidence | Source |
|---|---|---|
| Over-spawning | "spawning 50 subagents for simple queries" | [1] |
| Vague delegation | Without detailed task descriptions, "agents duplicate work, leave gaps" | [1] |
| Synchronous blocking | "the entire system can be blocked while waiting for a single subagent to finish" | [1] |
| Token cost | "incurring significant inefficiencies due to high token consumption and excessive execution time" | [13] |
| Parallel workers on shared files | "concurrent edits by multiple agents interfere with each other" | [12] |
| False completion | A subagent cut off mid-task "is reported back to the parent as completed . The deliverable is missing" (GitHub issue, tier 4, labelled bug) | [107] |
| Recursive spawning | "Subagents recursively spawn child agents 50+ levels deep", "1.2M+ tokens consumed in ~30 minutes" (GitHub issue, tier 4, labelled duplicate) | [108] |
| Error amplification | Independent agents 17.2×, centralised coordination 4.4× | [111] |
| Over-prescriptive managers | Managers become "overly prescriptive", and agents "assume they share state with their children when they don't" (vendor self-report) | [96] |

## What production harnesses look like

- Claude Code's core is "a simple while-loop that calls the model, runs tools, and repeats". Around it sit "a five-layer compaction pipeline", subagent delegation, and "append-oriented session storage" [15].
- A source-code study of eleven coding-agent harnesses found that "no agent runtime imports a general-purpose agentic framework". It also found "behavioral policy migrating from prompt prose to configuration" [16].
- In GitHub Actions-based and cloud sandbox sessions, Copilot "can only work on one branch at a time and can open one pull request per task" [19]. Other session types are not covered by that wording. That makes the pull request the unit of hand-off.

## Where staged pipelines break

| Stage boundary | Evidence | Source |
|---|---|---|
| Spec to build, long horizon | Tasks average 21 files. GPT-5.4 with OpenHands scores 25%, vs 72.80% for GPT-5.2 on SWE-bench Verified. The models differ, so this is not a clean gap. | [17] |
| Build to merge | 33k agent-authored PRs. Unmerged PRs "touch more files, and often do not pass the project's CI/CD pipeline validation". Rejection reasons include "duplicate PRs, unwanted feature implementations, and agent misalignment". | [18] |
| Build to done | Agents stop early: not recognising completion 12.4%, premature termination 6.20% | [7] |
| Review to merge | Pull requests reviewed only by code-review agents: 45.20% merge rate vs 68.37% for human-only PRs (23.17 points lower), with higher abandonment | [109] |
| Any stage to the next | Hand-off tickets "often omit the agent's own progress and verification status" | [26] |

## Search provenance (refresh)

Engines whose result sets contained each new source cited in this file (see [citations.md](../citations.md), Found by):

| Engine set | New sources |
|---|---|
| Brave only | [97], [100], [101], [102], [103], [106], [107], [108], [109], [111] |
| Brave and Yahoo | [96], [98], [99] |
| Scholarly APIs only | [104], [105] |
| Direct fetch (no search hit) | [110] |

Found by a single engine only: all of the Brave-only and scholarly-only sources above; [110] was reached directly.

## Gaps and Limitations

- No peer-reviewed coding benchmark found compares a single agent, orchestrator-workers and peer multi-agent systems at matched token budgets. One independent, unreviewed blog study [97] and one vendor release [110] now exist. The matched-budget result [10] is multi-hop question answering, not coding.
- Leaderboard gaps among top SWE-bench entries are not statistically separable [100], so small architecture differences on it should not be read as real.
- Anthropic's 90.2% and 15× figures come from internal research evals and cannot be reproduced [1].
- Most 2026 sources ([9]–[17]) are unreviewed preprints, read at abstract level only. MAST is the only paper here read in full [7].
- The ChatDev and MetaGPT abstracts give no numbers comparing them with a single agent, so they are not cited for results.
- MAST's traces come from models older than the 2025–2026 frontier models.
