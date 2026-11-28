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

### Evidence for a single agent

- Anthropic's research system won by spending tokens in parallel. Its authors say coding fits worse: "most coding tasks involve fewer truly parallelizable tasks than research, and LLM agents are not yet great at coordinating and delegating to other agents in real time" [1].
- Cognition argues that "Actions carry implicit decisions, and conflicting decisions carry bad results". It says "in 2025, running multiple agents in collaboration only results in fragile systems" and recommends "a single-threaded linear agent" [2]. This is vendor opinion with no measurements.
- Anthropic's guidance is to find "the simplest solution possible, and only increasing complexity when needed" [3].
- Its Claude Code guidance says a subagent gives "parallelism or a fresh pair of eyes out of it, but not a smarter answer", and that it "can end up slower than doing the task where you are" [5].
- The MAST authors note that multi-agent "performance gains often remain minimal compared to single-agent frameworks [18] or simple baselines like best-of-N sampling [19]" [7]. The bracketed numbers inside that quote are MAST's own references.
- When reasoning tokens are held constant, reported multi-agent gains are "better explained by unaccounted computation and context effects" [10].
- Anthropic's long-running harness uses two roles whose prompt, tools and harness are "otherwise identical". It leaves open "whether a single, general-purpose coding agent performs best across contexts, or if better performance can be achieved through a multi-agent architecture" [4].

### Evidence for an orchestrator

- CAID is the strongest pro-orchestration coding result found. Its design uses "centralized task delegation, asynchronous execution, and isolated workspaces", with "executable test-based verification" [12]. It says "branch-and-merge is a central coordination mechanism", using git worktree, commit and merge [12]. It is a single unreviewed preprint, and its abstract gives no token or cost overhead.
- Anthropic recommends orchestrator-workers when "you can't predict the subtasks needed (in coding, for example..." [3].
- Centralised verification matters. "architectures without centralized verification tend to propagate errors more than those with centralized coordination" [9].
- The same study finds overhead and limits. "tool-heavy tasks appear to incur multi-agent overhead" and "coordination yields diminishing returns once single-agent baselines exceed certain performance" [9].

**Synthesis (inference, flagged for review):** in the fetched evidence, multi-agent gains go with extra compute, or with isolation plus test-gated merging. They do not go with agents conversing as peers. For coding, the measured wins pair one coordinator with isolated workspaces and an executable check [9][12]. The measured losses come from agents acting on split context and conflicting implicit decisions [2], high failure rates in open-source multi-agent systems [7], and gains that vanish once compute is matched [10].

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

## What production harnesses look like

- Claude Code's core is "a simple while-loop that calls the model, runs tools, and repeats". Around it sit "a five-layer compaction pipeline", subagent delegation, and "append-oriented session storage" [15].
- A source-code study of eleven coding-agent harnesses found that "no agent runtime imports a general-purpose agentic framework". It also found "behavioral policy migrating from prompt prose to configuration" [16].
- GitHub's cloud agent "can only work on one branch at a time and can open one pull request per task" [19]. That makes the pull request the unit of hand-off.

## Where staged pipelines break

| Stage boundary | Evidence | Source |
|---|---|---|
| Spec to build, long horizon | Tasks average 21 files. GPT-5.4 with OpenHands scores 25%, vs 72.80% for GPT-5.2 on SWE-bench Verified. The models differ, so this is not a clean gap. | [17] |
| Build to merge | 33k agent-authored PRs. Unmerged PRs "touch more files, and often do not pass the project's CI/CD pipeline validation". Rejection reasons include "duplicate PRs, unwanted feature implementations, and agent misalignment". | [18] |
| Build to done | Agents stop early: not recognising completion 12.4%, premature termination 6.20% | [7] |
| Any stage to the next | Hand-off tickets "often omit the agent's own progress and verification status" | [26] |

## Gaps and Limitations

- No controlled coding benchmark found compares a single agent, orchestrator-workers and peer multi-agent systems at matched token budgets. The matched-budget result [10] is multi-hop question answering, not coding.
- Anthropic's 90.2% and 15× figures come from internal research evals and cannot be reproduced [1].
- Most 2026 sources ([9]–[17]) are unreviewed preprints, read at abstract level only. MAST is the only paper here read in full [7].
- The ChatDev and MetaGPT abstracts give no numbers comparing them with a single agent, so they are not cited for results.
- MAST's traces come from models older than the 2025–2026 frontier models.
