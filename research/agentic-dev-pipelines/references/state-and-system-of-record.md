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

Across 12 checkpoint and rollback systems, "Correct rollback does not imply secure recovery" [113]. The authors demonstrate a "double payment", and on 96 workflows "execute-then-commit fails in 90 cases, while commit-then-execute fails in 93" [113].

**Synthesis (inference):** choosing the order of commit and effect does not replace idempotency keys or read-back of state [23][113].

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
| Task claimed by two lanes despite the premise that "claiming is atomic across lanes"; event logs show "a concurrent live-claim race", caught by a heartbeat check (GitHub issue, tier 4) | Field report, not a measurement | [118] |
| Vendor pattern: "Git-backed queue with priority-then-FIFO scheduling, task dependencies, and Claim-scoped effects"; effects only for a completed outcome; attempts capped by max_attempts; "Resubmitting the same payload is a no-op" | Design guidance, no outcome data | [119] |
| Retry rules in 27 missing-reply checks | Selective rule: 6 justified completions, 0 violations. Strict coalescing: 0 completions. Blind retry: 9 completions, 3 violations. | [29] |

The authors of [29] say these are mechanism tests, "not defect-prevalence estimates".

Duplicate work also shows up in real repositories. "duplicate PRs" is one rejection category in a study of 33k agent-authored pull requests [18].

**Synthesis (inference):** idempotency is a property of the tool contract, not of the model or the harness [23]. A pipeline that re-enters after a crash needs two things: tools that accept an idempotency key, or a way to read back state before writing, and a re-entry step that checks the record before acting [4][23].

## Stuck work, false completion and records that lie

- **Budget exhaustion.** In 19,371 trajectories from eight models, an escalation tool "cuts budget exhaustion from 34.0% to 6.7%" [26]. Hand-off tickets "often omit the agent's own progress and verification status" [26].
- **Context that only grows.** Append-only context leads to "context explosion, semantic drift, and degraded reasoning" [114].
- **Drift in the record.** In a plain-markdown repository edited daily by three agent tools, drift was the largest failure class (48 of 118). "harness lessons can outlive the failures they were written to fix, while drift persists and still needs mechanical checks" [112]. Single author, one repository.
- **Keep the log away from the agent.** A secondary analysis of the Replit incident says "the log of the agent's actions should be inaccessible to the agent" and "Recover a system without consulting the agent" [120].
- **Silent failures.** In 255 bug reports from agent frameworks and CLIs, "many AR bugs manifest as silent errors without well-defined test oracles" [28]. AR stands for agent-reactive, meaning bugs at the boundary between model and harness.
- **A record that was wrong.** In one company's case study [27]:
  - 71 of 263 merges (27%) "rested only on an approval that a coding agent had submitted through the technical lead's GitHub account".
  - Of 786 merged pull requests, 657 were associated with agents.
  - The author found "a merge script that recorded failed checks as passing".

  The source is a single-company case study and an unreviewed preprint.
- **Specs as the record.** A conceptual paper frames specifications as "the contract substrate between humans and agents" [30]. It draws "predominantly on gray literature" and has no measurements.

## Cost accounting for unattended runs

Claude Code's headless JSON output "includes total_cost_usd". These figures "are client-side estimates and can differ from your actual bill" [21]. See [human-attention.md](human-attention.md) for cost attribution.

- Each Copilot session that runs on GitHub Actions has a maximum execution time of 59 minutes, which "cannot be extended or bypassed" [19].
- For one system (SWE-Agent with GPT-4o-mini), an unresolved attempt uses on average over 4 times more resources than a successful one [103].

## Usage limits and unattended runs (field reports)

These are GitHub issues (tier 4): single reports, not measurements.

- A usage limit "terminated the session process, killing the background agents mid-run with no checkpoint", and the scheduled task never fired. Partial work was recoverable only as raw transcripts [115]. The issue was closed as not planned.
- After a usage limit, GitHub events woke a paused session. It "recognized that another session was actively working on the PR, but continued anyway. It eventually merged the PR" [116].
- One operator's coordinator-plus-workers setup with filesystem-mediated state had its "fifth consecutive failed autonomous overnight". Compaction lost operator directives, and "5+ documents" claimed to be canonical [117].

## Search provenance (refresh)

Engines whose result sets contained each new source cited in this file (see [citations.md](../citations.md), Found by):

| Engine set | New sources |
|---|---|
| Brave only | [103], [112], [113], [115], [116], [118], [119] |
| Brave and Yahoo | [117], [120] |
| Scholarly APIs only | [114] |

Found by a single engine only: all Brave-only sources and [114] (scholarly APIs).

## Gaps and Limitations

- No measured data was found on resuming after usage or rate limits as such. Field reports exist ([115]–[117], tier 4) but they are single incidents. The measured sources cover crashes, interrupts and lost acknowledgements.
- [22]–[25] and [29] are 2026 preprints, most by single authors, and none is replicated. They were read at abstract level, so their figures are not checked against the methods.
- The external-record pattern comes from vendor engineering posts [1][4][20] and is qualitative. No controlled comparison of external state with in-context state was found.
- [27] is a single company (n = 1).
