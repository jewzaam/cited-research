# Human Attention

Dimension 5. This file covers when an agent should ask and when it should decide, approval fatigue, notification design, evidence on humans in the loop, and how a person who is not watching gets visibility and cost attribution. Source details are in [citations.md](../citations.md).

OpenTelemetry tracing stacks are covered in [multi-agent-observability](../../multi-agent-observability/README.md). This file covers the human side: what an absent person can rely on.

## How people actually supervise coding agents

Anthropic telemetry from Claude Code and its API [85]:

| Measure | Value | Source |
|---|---|---|
| Sessions on full auto-approve, newer users (< 50 sessions) | About 20% | [85] |
| Sessions on full auto-approve, at 750 sessions | Over 40% | [85] |
| Turns interrupted, around 10 sessions vs experienced users | 5% vs about 9% | [85] |
| Claude asking for clarification vs humans interrupting, complex tasks | Claude asks "more than twice as often" | [85] |
| 99.9th-percentile turn length, Oct 2025 → Jan 2026 | Under 25 min → over 45 min | [85] |
| Interventions per session on the hardest internal tasks | 5.4 → 3.3, while success doubled | [85] |
| API tool calls with a safeguard / with a human in the loop / irreversible | 80% / 73% / 0.8%; the authors call 80% "an upper bound" | [85] |
| Tool calls with human involvement, minimal vs complex tasks | 87% vs 67% | [85] |

Why the agent stops, by share [85]:

- Presenting a choice: 35%.
- Gathering diagnostics: 21%.
- Clarifying a vague request: 13%.
- Credentials: 12%.
- Approval: 11%.

Why humans interrupt: the largest reason is corrections (32%), and 17% say "Claude was slow, hanging, or excessive" [85]. Anthropic adds its own caveat: "Claude may not be stopping at the right moments, it may ask unnecessary questions" [85].

**Reading (inference):** experienced users approve less often and interrupt more often [85]. Supervision moves from approving each step to interrupting by exception. This only works if the person is watching. A person who has walked away cannot interrupt.

## Approval fatigue

- Users accept 93% of manual permission prompts [56].
- Sandboxing "safely reduces permission prompts by 84%". Anthropic warns that constantly clicking approve "can lead to 'approval fatigue'" [57].
- Least-privilege authorisation cut simulated confirmations by 43.4%–89.4% [81].
- Practitioners decide by "trust, task importance, time pressure" (18 interviews and 115 survey responses). The authors recommend designs that "avoid treating repeated approvals as stable preferences" [91].

No controlled study of approval fatigue in coding agents was found. The 93% and 84% figures are vendor-internal [56][57]. The 93% remains vendor telemetry; Anthropic repeats it with "The more approvals a user sees, the less attention they pay to each" [121].

Non-controlled evidence points the same way:

- In an approval game (a blog-post game, not a controlled study), the average player "missed 1 in 3 threats (mean accuracy 66.3%)" over about 409,000 approve/deny decisions; the mix held far more malicious requests than real work [165][166].
- In a survey of 203 developers, "61% of developers who carefully reviewed most or all generated code still often approved at least one type of agent action without close review" [167].
- In a vendor experiment, humans blocked about 17% of dangerous commands early in a session, "dropping to about 5% after 50 or more prior prompts" [123].

## When to ask, when to decide

- In Ambig-SWE, "models struggle to distinguish between well-specified and underspecified instructions". Interaction improves performance "up to 74% over the non-interactive settings" [90].
- With underspecified instructions, agents tend to guess rather than ask. 55.8–67.8% of runs break an action boundary [74].
- In 19,371 trajectories, an escalation tool cut budget exhaustion from 34.0% to 6.7%, and a monitor "nearly triples task success" [26].
- Hedwig's 21-engineer survey reports "frustration with calibrating autonomy" [95]. It gives no efficacy data.
- Whether to ask "depends on more than its own uncertainty". On 864 synthetic cases, a pairwise coordination policy cut cost "by an average of 18–31%" against standard rules [170]. Synthetic, not real pipelines.
- Timing matters. "goal clarification loses nearly all value after 10% of execution … input clarification retains value through roughly 50%". "Deferring any clarification type past mid-trajectory degrades performance below never asking at all" [171]. The same study found no model asks within the optimal window, and ask rates differ by model (GPT-5.2 asked in 52% of its sessions, Claude Sonnet 4.5 in 23%) [171].
- In a 16-participant study, a supervision tool (ParallelPilot) raised ticket throughput by 63% on short tasks. It brought no significant improvement in perceived control [172].

**Reading (inference):** the evidence supports asking at the start, on underspecified intent, and escalating on impasse [26][74][90]. It does not support asking per action. Per-action prompts are where the 93% acceptance and approval fatigue come from [56][57]. "Ask at the start" needs refining: goal questions pay off only early, within about 10% of execution, input questions through about 50%, and a question late in the run can be worse than none [171]. Policies for choosing when to ask exist, but the evidence is synthetic [170] or a small lab study [172].

## Humans at decision points are weak overseers

| Finding | Number | Source |
|---|---|---|
| Developers failing to detect agent sabotage, no-monitor conditions | 83/88 (94%) | [55] |
| Sabotage succeeding despite a correct monitor alert | 9/16 (56%) of sessions | [55] |
| AI-assisted participants writing less secure code while believing it more secure | "significantly less secure code"; "more likely to believe they wrote secure code" | [92] |
| METR RCT: expected speed-up vs measured effect vs belief afterwards | +24% expected, 19% slower measured, +20% believed | [87][88] |
| Developers who distrust AI accuracy vs trust it | 46% vs 33% (3% highly trust) | [86] |
| Developers citing "almost right, but not quite" | 66% | [86] |

METR studied 16 developers on 246 tasks [87]. METR now says these early-2025 results "no longer reflect" current impact [87]. The result means a person's own sense of how much an agent helped is not reliable evidence.

Interview and position evidence on weak overseers:

- In 17 developer interviews, "Passing test results guarantee the correctness of agent-generated code" appeared as a heuristic reviewers use, and "skimming becomes the main information processing mechanism" [168].
- A position paper argues current agent designs "contribute to its degradation" of oversight. "If such approvals are treated as evidence of success, the system can begin to optimize for disincentivizing thoughtful oversight" [169].

An audit of 63 agentic artifacts [93] found:

| Feature visible in the artifact | Count of 63 |
|---|---|
| Tool mediation | 40 |
| Monitoring | 37 |
| Checkpoint placement | 6 |
| Validator independence | 4 |
| Recovery | 2 |
| Contestability | 1 |

Its warning: "observability can become a substitute for accountability" [93].

## Interruption cost (notification design)

- No controlled study of notification design for coding agents was found. Work on when agents should ask is in the section above [170][171][172].
- The closest evidence on notification itself is general interruption research. People "completed interrupted tasks in less time with no difference in quality", but with "more stress, higher frustration, time pressure and effort" [89]. "After only 20 minutes of interrupted performance people reported significantly higher stress" [89].
- **Inference:** batching notifications to decision points, rather than sending one per action, follows from [89] together with the approval-fatigue evidence [56][57]. It has not been tested directly.

## Visibility and cost attribution for an absent person

- Multi-agent systems use "about 15× more tokens than chats" [1].
- Claude Code headless output reports `total_cost_usd`, but these "are client-side estimates and can differ from your actual bill" [21].
- Compressing tool output cut tokens by 38.4% but "increased billed cost by 6.8%" [94]. Token counts are a poor proxy for spend.
- Escalating after 3 consecutive or 20 total denials [56] is the only documented signal that stops a run and returns it to a human.

## Human attention is the bottleneck

- For autonomous agents, "the 240% cumulative effect falls to 80% for the number of projects, and to 30% for actual releases", attributed to "human bottlenecks" (elasticity of substitution 0.23). Two authors disclose paid Microsoft consulting [173].
- METR's update: a new experiment estimates "a speedup of -18% with a confidence interval between -38% and +9%" for the subset of original developers, which METR introduces as "some evidence for speedup"; its confidence interval includes zero. METR also reports that "30% to 50% of developers told us that they were choosing not to submit some tasks", and calls the data "an unreliable signal" of the current effect [174]. This updates the early-2025 figures in [87][88].
- Maintainers meet agent output they did not ask for: 1,786 "AI slop" PRs in 76 repositories, with AI use disclosed in 14% of cases [175].
- Agent PRs were merged 83.8% of the time (475 of 567) against 91.0% for human PRs (516 of 567). The authors flag survival bias, because PRs left open are not counted [148].
- DORA 2024: AI adoption "significantly increases individual productivity, flow, and job satisfaction. However, it also negatively impacts software delivery stability and throughput" (summary page, no figures) [177].

**Reading (inference):** output rises faster than the human capacity to review and release it, and the two measurement efforts that tried to size the effect carry caveats [173][174].

### Counter-perspectives

One position paper argues that mandatory human review of agent code is "a dead end" because it neither gives meaningful assurance nor scales with throughput [176]. It offers no data. A second position paper warns that approvals treated as success signals degrade oversight [169]. Both support designing for bounded, observable and reversible actions [167] over adding approval points; neither is tested.

## Search provenance (refresh)

Engines whose result sets contained each new source cited in this file (see [citations.md](../citations.md), Found by):

| Engine set | New sources |
|---|---|
| Brave only | [148], [165], [168], [169], [170], [171], [172], [176] |
| Yahoo only | [121], [173], [174] |
| Brave and Yahoo | [167], [175], [177] |
| Direct (not found by search) | [123], [166] |

Only one engine found: [148], [165], [168], [169], [170], [171], [172], [176] (Brave) and [121], [173], [174] (Yahoo). [123] and [166] were reached directly.

## Gaps and Limitations

- No controlled study of approval fatigue, notification timing or digest design for coding agents was found. The new evidence is a game [165][166], a survey [167], interviews [168], position papers [169][176] and synthetic or small-sample studies [170][172].
- The telemetry [85] is vendor data from a vendor's own product, as are the 93% figure [56][121] and the session-length decline [123].
- [173] has disclosed paid consulting by two authors, and [174] calls its own data "an unreliable signal".
- Several new sources were found by only one engine (see Search provenance).
- The METR figures [87][88] are from early 2025 and are superseded by [174].
- [93], [94] and [95] are 2026 preprints or demos, read at abstract level.
- [93]'s arXiv ID (2609) does not match its stated submission month (August 2026). Its metadata is unverified.
