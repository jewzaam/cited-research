# State and the System of Record

Dimension 2. This file covers state kept outside the chat context: hand-offs between sessions, resuming after crashes or interruptions, idempotent re-entry, and accounting for stuck or background work. Source details are in [citations.md](../citations.md).

Durable-execution engines are covered in [temporal-workflow-orchestration](../../temporal-workflow-orchestration/README.md) and [langgraph-agent-orchestration](../../langgraph-agent-orchestration/README.md). Crash recovery per orchestrator is covered in [agent-sandbox-orchestration](../../agent-sandbox-orchestration/README.md). This file adds agent-specific evidence on re-entry and duplicate side effects.

## Why the context window cannot be the record

- "each new session begins with no memory of what came before", and "compaction isn't sufficient" [4].
- Anthropic's research system saves its plan to memory "since if the context window exceeds 200,000 tokens it will be truncated" [1].
- Anthropic describes structured note-taking as "a technique where the agent regularly writes notes persisted to memory outside of the context window" [20].
- Subagents return "a condensed, distilled summary of its work (often 1,000-2,000 tokens)" [20].
- Subagents "call tools to store their work in external systems, then pass lightweight references back to the coordinator" [1]. They do not relay the work through the coordinator's context.

## The external-record pattern (vendor practice)

Anthropic's long-running harness keeps its state in three artifacts [4]:

| Artifact | Role | Detail |
|---|---|---|
| Git history | Durable log of changes, re-entry anchor | Begins with "an initial git commit" |
| `claude-progress.txt` | What has been done | "a log of what agents have done" |
| Feature list (JSON) | What "done" means | "over 200 features", all initially "failing"; JSON because "the model is less likely to inappropriately change or overwrite JSON files compared to Markdown files" |

Every session starts with the same re-entry routine: "Read the git logs and progress files" [4].

Two failure modes made this necessary [4]:

- An agent "would look around, see that progress had been made, and declare the job done". This is false completion from reading partial state.
- Work left "a feature half-implemented and undocumented". The next session then lacks a clean starting point.

Anthropic's guidance says Claude Code's checkpoints "work alongside git rather than replacing it" [5]. They also cover only part of the state: "a file that only a Bash command touched isn't restored" [5].

## Resumability: what the mechanisms do and do not guarantee

| Mechanism | Guarantee | Source |
|---|---|---|
| Claude Code headless resume | Resumes a session by its ID ("capture the session ID to resume a specific one") | [21] |
| Claude Code interrupted turn | "Claude Code leaves the interrupted turn as it is". It continues only with `CLAUDE_CODE_RESUME_INTERRUPTED_TURN=1`. | [21] |
| Anthropic research system | "resume from where the agent was when the errors occurred", with "retry logic and regular checkpoints" | [1] |
| LangGraph 1.2.9 | "exactly-once across interrupts, at-least-once across crashes": it re-executes durably recorded work after SIGKILL | [22] |
| CrewAI 1.15.2 | "re-executes completed effect-bearing methods against its written claim" | [22] |
| pydantic-graph 1.x | "cannot resume after a mid-node crash" | [22] |
| Concurrent resume of one interrupt | k processes "fire the gated effect k times, saturation 1.0 in 36 of 40 cells" | [22] |
| Simulated crash injection | All 240 runs recover the outcome; 30 pre-commit crashes "repeat a planner call" | [25] |

Anthropic says restarting from scratch is not acceptable: "restarts are expensive and frustrating for users" [1]. It uses "rainbow deployments" so that deploys do not break agents mid-run [1].

## Idempotent re-entry and duplicate side effects

| Finding | Number | Source |
|---|---|---|
| Duplicate writes when the agent can read back the state | 0.5% | [23] |
| Duplicate writes when the tool contract allows no read-back | 56% and 74% of episodes | [23] |
| Variance explained by the tool contract | 81% ("The harness barely matters") | [23] |
| Duplicates with idempotency keys | 28% → 4% | [23] |
| Agents reporting success after duplicating an effect | 90% | [23] |
| Nominal competence vs recovery success | 83.54% vs 46.72% | [24] |
| Naive retry producing duplicate external effects | 53.33% of trials | [24] |
| Retry rules in 27 missing-reply checks | Selective rule: 6 justified completions, 0 violations. Strict coalescing: 0 completions. Blind retry: 9 completions, 3 violations. | [29] |

The authors of [29] say these are mechanism tests, "not defect-prevalence estimates".

Duplicate work also shows up in real repositories. "duplicate PRs" is one rejection category in a study of 33k agent-authored pull requests [18].

**Synthesis (inference):** idempotency is a property of the tool contract, not of the model or the harness [23]. A pipeline that re-enters after a crash needs two things: tools that accept an idempotency key, or a way to read back state before writing, and a re-entry step that checks the record before acting [4][23].

## Stuck work, false completion and records that lie

- **Budget exhaustion.** In 19,371 trajectories from eight models, an escalation tool "cuts budget exhaustion from 34.0% to 6.7%" [26]. Hand-off tickets "often omit the agent's own progress and verification status" [26].
- **Silent failures.** In 255 bug reports from agent frameworks and CLIs, "many AR bugs manifest as silent errors without well-defined test oracles" [28]. AR stands for agent-reactive, meaning bugs at the boundary between model and harness.
- **A record that was wrong.** In one company's case study [27]:
  - 71 of 263 merges (27%) "rested only on an approval that a coding agent had submitted through the technical lead's GitHub account".
  - Of 786 merged pull requests, 657 were associated with agents.
  - The author found "a merge script that recorded failed checks as passing".

  The source is a single-company case study and an unreviewed preprint.
- **Specs as the record.** A conceptual paper frames specifications as "the contract substrate between humans and agents" [30]. It draws "predominantly on gray literature" and has no measurements.

## Cost accounting for unattended runs

Claude Code's headless JSON output "includes total_cost_usd". These figures "are client-side estimates and can differ from your actual bill" [21]. See [human-attention.md](human-attention.md) for cost attribution.

## Gaps and Limitations

- No measured data was found on resuming after usage or rate limits as such. The sources cover crashes, interrupts and lost acknowledgements.
- [22]–[25] and [29] are 2026 preprints, most by single authors, and none is replicated. They were read at abstract level, so their figures are not checked against the methods.
- The external-record pattern comes from vendor engineering posts [1][4][20] and is qualitative. No controlled comparison of external state with in-context state was found.
- [27] is a single company (n = 1).
