---
description: "How a DAG of this skill runs on omp beyond the eval helpers in workflow.md: which agent a node uses, edges as handoff files, stages joined by a review node, node prompts, retrying or revising one node, the single goal with todo phases, and picking a run back up after a death or a compaction."
---

# Running a DAG on omp

> Read this when you are about to start, steer, repair or resume a DAG, after [references/workflow.md](skill://dag-workflow/references/workflow.md). The DAG's shape comes from [references/dag-construction.md](skill://dag-workflow/references/dag-construction.md); the eval helpers (`workpool()`, `agent()`, `wait()`, result delivery, the `wait` tool) are in [references/workflow.md](skill://dag-workflow/references/workflow.md) and not repeated here. Names come from [references/omp-names.md](skill://dag-workflow/references/omp-names.md).

## The pieces

- **A node** is one item of a stage's named `workpool()`, or one `agent()` handle when it is dependency-coupled, must return schema data, or carries a time box ([references/workflow.md](skill://dag-workflow/references/workflow.md)). A time box is an allow-condition of its own, extending the workflow notice's handle rule: an independent node that writes plain handoff files still starts as a handle when it can overrun. Pick the agent by what the node does: `task` for a change and its proof, `sonic` for a purely mechanical edit, `scout` for read-only collection, `reviewer` or `security-reviewer` for a review node.
- **An edge** is a file. A node writes its result to the handoff path its prompt names; a node that depends on it reads that path. Starting the downstream node only after the upstream one finished is the edge's ordering; the file is its data. A missing handoff file is a FAIL for the consumer, never an empty input.
- **A stage** is one pool (or one set of handles) that settles before the next stage starts. When a stage of handles closes on the kernel `wait()`, pass `raiseErrors: false` (Python: `raise_errors=False`) so one failed node keeps its slot and only its own branch degrades.
- **The run file** is one small markdown table you (the orchestrating agent) keep beside the handoffs: node id, agent, handoff path, status (`waiting`, `running`, `done`, `failed`, `blocked`), attempt number, and the pool item id or `agent://` handle. Update it when a node starts and when it ends. It is what makes a run resumable.

Keep handoffs, the run file and build files in the worktree's git-ignored folder ([SKILL.md](skill://dag-workflow/SKILL.md), Node prompts).

## Writing a node prompt

A node sees only its prompt. Write it so a stranger can do the work without asking:

1. `TASK:` one imperative sentence naming the deliverable.
2. `DELIVERABLE:` the exact file or files it writes, and the shape of its report.
3. `SCOPE:` what this node reads and what this node writes, as paths. Name the node, never the repository ([SKILL.md](skill://dag-workflow/SKILL.md), Node prompts).
4. `VERIFY:` the command it runs on its own work and the result that means PASS.
5. `STOP WHEN:` the one observable condition that ends it.

Paste every fact the node needs; a phrase like "as above" points at nothing. Give each node one role: a node that writes code does not review it. When a node edits a repository at the same time as others, give it `isolated: true` so it works in its own copy, and decide with `apply` and `merge` how its change comes back.

## Building and starting a DAG

1. Write the tree per [references/dag-construction.md](skill://dag-workflow/references/dag-construction.md): goal, levels, atomic leaves, the direct parent of each leaf, and the real dependencies.
2. Turn the leaves into stages: everything whose inputs exist goes in the first stage; each later stage holds the nodes whose inputs the earlier stages produce. A parent that only collects and checks its children is a check you (the orchestrating agent) run after the stage, not a node.
3. Between two stages, put one review node instead of a web of edges only when a later stage would build on an unchecked result whose failure is costly. It reads the earlier handoffs and writes PASS or FAIL per node, so a finding re-runs only the node it names.
4. End the DAG with one review node that reads the last stage's handoffs; it re-runs a VERIFY command only when the handoff's result is missing or doubtful. A DAG that ends in a PR, or in the next review round, adds no such node: that review is its end review. A one-stage DAG adds no such node either: the work that consumes its result checks it.
5. Write the run file, then start the first stage in one `eval` cell and record the ids.

Size the work, not the node count: one node per independent piece, and a piece small enough that briefing it costs more than doing it folds into its neighbour. Keep one judgment that needs the whole problem in view (a design choice, a root-cause diagnosis) in one node; split across nodes, it comes back as confident partial answers instead of a verdict. For a wide wave, give each node a bounded report (a short file with a fixed shape) and let a review node read those, so you never read raw output.

## Supervising a running DAG

Steering and cancelling work only on `agent()` handle nodes. When one drifts outside its SCOPE or circles one sub-problem, steer it with `.send()` naming the exact boundary. Give a node that can overrun a time box, and start it as an `agent()` handle: a running `workpool()` item cannot be stopped, so a box rides on handles only. A node past its time box gets one steer; if its handoff file still has not changed, `.cancel()` it, keep what it wrote, and treat it as failed. A `workpool()` item has only the pool's `.push()`, `.status()`, `.peek()` and `.close()`, and none of them stops a running item: `.close()` drops only queued items, and an item already running keeps running until it finishes. To redirect pool work, `.close()` the pool, let its running items finish and treat their output as stale, then push the corrected items to a new named pool. Start a node you may need to steer or cancel as an `agent()` handle. A node past twice its time box is cancelled and its branch marked blocked, whatever its file does.
Before marking a node `done`, check the facts in its handoff that the next node depends on.

## When a node fails

- **Call failure** (the node never ran, a provider error, a refused start): start the same prompt again. That is a retry; it costs nothing upstream. When many nodes of a stage fail at start within seconds of each other, the agent or model route is failing, not the prompts: start no more nodes, fix the route, then retry the failed ones.
- **Work failure** (it ran and its VERIFY failed, or its review said FAIL): fix the prompt with the finding and start the node again with the edited prompt. That is a revision. Every node downstream of it runs again; every node beside it or upstream keeps its handoff.
- A node gets two attempts. After the second failure, mark it `blocked` with the reason; its branch stops, independent branches keep running, and its parent is not done.
- When a node was right but its definition was wrong (the task itself changed), revise only that node and its downstream nodes; finished nodes elsewhere keep their files.

Never restart a whole DAG to repair one node.

## The goal and the phases

omp holds one goal at a time (`goal` tool), so one request has one goal. Its objective is the request text plus the phase names (analysis, build, review and merge). Each phase's success criteria, and the device that will prove each one, come from the phase-1 analysis and go in `todo` as that phase's first items, marking each step when it starts and when it finishes. The `goal` tool can create, read, resume, complete or drop a goal but cannot rewrite one, so when `/wf` already armed it with the task text, keep that goal.
A phase is done when its criteria pass with captured evidence, not when its last node reports. Mark the goal complete only when every phase's criteria pass.

## Picking a run back up

After a session death or a compaction, before any other action:

1. Read the goal (`goal` op `get`; resume it if it is paused), the `todo` list and the run file.
2. For each node marked `running`, check its id or its handoff file. A handoff that is complete and passes its VERIFY means `done`; anything else means the node starts again.
3. Start only the nodes that are not `done`. Never re-run a node whose handoff already passed, and never repeat a remote action (a push, a PR comment, a merge) that already happened: check the remote state first.

The `checkpoint` tool is a context checkpoint you later `rewind`; it is not where run state lives. The run file, the handoffs, `todo` and the goal are.
