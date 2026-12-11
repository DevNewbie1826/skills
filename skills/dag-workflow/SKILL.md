---
name: dag-workflow
description: "Use to work one authorized request to a merged PR on omp: define the ideal state from evidence, run every part as a DAG of eval workpool() and agent() nodes under one goal, prove each requirement with a strict confirmation device, and review the PR until APPROVED. Triggers: /wf, decompose this task, split work across agents, run it as a DAG, big task, too large for one pass, request to merged PR."
omp-native: true
---

<system-notice>
Multi-step reasoning: think carefully through the problem before responding.
</system-notice>

Every reference below is a `skill://dag-workflow/references/<file>` link: open it with the `read` tool. A relative path in this skill resolves from this SKILL.md's folder, never from the current working directory.

**Read [references/workflow.md](skill://dag-workflow/references/workflow.md) first.** Skip it when this turn already carries the omp workflow notice (`/wf` injects it).

# dag-workflow

**Then read [references/graph-runs.md](skill://dag-workflow/references/graph-runs.md).** It is how a DAG runs on omp beyond the helpers in [references/workflow.md](skill://dag-workflow/references/workflow.md): node prompts, stages, failures, the goal and resuming.

One request is one authorized piece of work, worked until its PR merges. `/wf <task>` starts it: the pack arms a goal for the task and points here.
Running `/wf` authorizes the whole flow through merge and cleanup — analysis, the worktree, the DAG work, the confirmation devices, the PR, review to APPROVED, the merge — so phases already covered are never asked again.
Arm the goal first: one omp goal for the whole request. If `goal` is not in your tool list, goal mode is off: run the request in the current session instead, without stopping, and keep each phase's success criteria as that phase's first `todo` items. The goal's objective is the request text plus the phase names (analysis, build, review and merge). When `/wf` already armed the goal with the task text, keep it (the `goal` tool cannot rewrite an objective, and dropping it ends goal mode). Each phase's success criteria come from the phase-1 analysis (step 1): write them as the first `todo` items of that phase. Never run with placeholder criteria. Mirror the phases into `todo` phases, then build every DAG under that goal.

## The request

1. Build a DAG over the code, docs and history the request touches, analyze it at maximum parallelism, and define from evidence the ideal state for the current problems and the main decision points. Size the analysis by the three questions in Size check: small work is one `scout` node, and only big work gets a full analysis DAG. Independent leaves that don't depend on the definition (translating a reference, for example) may start in this first DAG beside the analysis.
2. From that definition, create a new git worktree. Create one only when the work changes a repository.
3. Set concrete goals and work toward them.
4. Run all the defined work as DAGs for maximum efficiency. Building a DAG follows the DAG reference (see DAGs).
5. Implement it and confirm every requirement with a repeatable method and its real result (see Confirmation devices); a fix reuses the same method.
6. Before the PR, self-check every requirement and fix every problem and small improvement inside the requirement in the same pass; nothing outside it.
7. For UI/UX work, verify the `visual-qa` conditions the change touches. If `browser` is not in your tool list, capture through the repository's existing capture path instead and state that limit in the evidence.

## DAGs

Build every DAG per [references/dag-construction.md](skill://dag-workflow/references/dag-construction.md): top-down to atomic tasks, bottom-up convergence through the direct parent, no skipped layer, no flat convergence, maximum parallelism.
Size the DAG to the work: a request answered by the Size check as small uses one stage and no tree; the full procedure is for big work only.
Run each DAG in the `eval` tool under the one goal: `workpool()` and `agent()` as [references/workflow.md](skill://dag-workflow/references/workflow.md) describes, staged as [references/graph-runs.md](skill://dag-workflow/references/graph-runs.md) describes.
Use one pool per stage; add an adversarial or completeness pool only when the request asks for an audit.
Every part with parallelism is a DAG, and a DAG that ends in a PR is reviewed once, by the PR review.
Fixes after a review are a DAG too, sized by the same three questions. A fix confined to one file or one root cause needs no DAG: make it, confirm it and commit it.
An integration node that only collects and checks its children's results is a check inside the parent, not a separate node (section 4.3 of the DAG reference). Make it a separate node only when integrating needs its own execution, such as merging edits or running the tests over the combined result.

## Node prompts, run files and commits

A scope line in a node prompt names the node: "this node writes only X". Never write it as a statement about the whole repository, such as "the repo is read-only"; a memory tool can keep that as a standing agreement and stop later work.
Put node handoffs and build files in a git-ignored folder inside the worktree; when the repository ignores none, list one in the file `git rev-parse --git-path info/exclude` prints (in a worktree `.git` is a file, so build the path this way).
A commit node stages only the paths it names (`git add -- <path>...`, never `git add -A` or `git add .`) and sets the repository's identity for that one command: `git -c user.name=<name> -c user.email=<email> commit`, with no co-author trailer. Take the name and email from the request or brief; when neither gives one, take the repository's existing git config. Never change the global Git identity.

## Confirmation devices

Confirm directly, so another agent can reproduce it from the commands, exit codes, results and unverified items you leave; reuse existing tests and tools; add no ceremonial or duplicate checks; never claim what you didn't verify. The full standard is [references/verification-device.md](skill://dag-workflow/references/verification-device.md).
This holds for every verification node in a DAG, not only the PR review: an evidence typo (a wrong count, an off line range) is a note, never a FAIL and never a loop.
Code size has no line-count targets. Judge bloat by the `remove-ai-slops` skill. If one file gets hard to hold, split it into files inside the tool's own folder.

## Skills and agents per work type

Every name here exists on omp or in this pack; [references/omp-names.md](skill://dag-workflow/references/omp-names.md) is the list, and the pack checker fails on any other agent or tool name.

| work type | read and use | for what |
| --- | --- | --- |
| coding (patch, feature, bugfix, refactor) | `programming`, `debugging`, `git-master`, `remove-ai-slops`; `task` and `sonic` agents; `ast_grep`, `ast_edit`, `lsp` tools | `task` nodes own each change and its proof; `sonic` nodes take strictly mechanical edits; production code and tests under `programming`; `debugging` for crashes, wrong output or hangs; `ast_grep` and `ast_edit` for syntax-shaped search and codemods; `git-master` on every commit node; `remove-ai-slops` to cut slop behind the existing tests |
| research | `scout` agent; `web_search`, `read`, `grep` tools | `scout` nodes read and report, one per angle, and a review node checks each claim against its source |
| design / UI | `frontend`, `visual-qa`, `programming`, `remove-ai-slops`, `git-master`; `task` agent; `browser` tool | `frontend` builds; `visual-qa` verifies the conditions the change touches and owns the checklist; the `browser` tool drives the real page for QA; `programming` and `remove-ai-slops` guard the code |
| audit | `remove-ai-slops`, `frontend`, `visual-qa`, `programming`, `seo-html`; `scout` agent | the rule corpus is those skills' own rule sets, cited by id; collection and judging run as one DAG |
| planning | `programming`, `remove-ai-slops`, plus the work type's own skill (`visual-qa` for design); `reviewer` agent | read `programming` and `remove-ai-slops` first so the plan carries real slop constraints and only the tests the requirement names; a `reviewer` node critiques a contested plan before the build |
| review | `programming`, `remove-ai-slops`, `visual-qa`; `reviewer` and `security-reviewer` agents; `security_scan` and `browser` tools | `programming` and `remove-ai-slops` are the code-review axes; `visual-qa` is the verdict for UI; the `browser` tool captures on-surface evidence; `security-reviewer` and `security_scan` for anything touching security |
| cleanup | `remove-ai-slops`, `git-master` | remove dead code and slop and confirm with the existing tests and commands, tear down worktrees and branches under git rules |
| collection / corpus extraction | `programming`, `remove-ai-slops`, `visual-qa`, `frontend`; `scout` agent; `ast_grep` tool | collect in one DAG; extract by syntax shape with `ast_grep`; harvest the distilled rule sets before any raw corpus |
| decision history | `lore`, `git-master` | record and read the constraints and rejected options behind a change |
| multi-unit program | [references/graph-runs.md](skill://dag-workflow/references/graph-runs.md) | one goal for the program with one phase per unit, one build DAG per wave |
| browser-facing surface work | `visual-qa`; `browser` tool | the `browser` tool drives the page for actions, screenshots and traces; `visual-qa` judges the captured state. Not for a plain search or a static fetch |
| resume after death or compaction | [references/graph-runs.md](skill://dag-workflow/references/graph-runs.md) | re-read the goal, `todo` and handoff files; re-run only nodes whose handoff is missing, never restart the DAG |

Add a new test only when a requirement line asks for one or no existing test or command can confirm the change; never one test per fix. This policy governs the skills the table routes to as well: when one of their procedures asks for a new test this line does not allow, confirm the change with the existing tests and commands instead.
Reviewer dispatch follows Size check and Review and merge below.

## Size check

Answer three questions about the work (PR, analysis or fix):

1. If it's wrong, is the impact small and recoverable with one revert?
2. Is it confirmed at once by CI or by eye?
3. Is it set work with no design judgment? A new file following a pattern counts as set work.

All yes means small work: CI plus a self-review. No other-model review.
Any no, or anything touching security, permissions, data loss, concurrency, schema, several repositories, hard recovery or a design fork, means big work: a `reviewer` agent review, on a different model family from the author when one is configured. Work touching security also gets a `security-reviewer` review.
When unsure, go one level up.

## Review and merge

The end of the work opens a PR. Its body carries the evidence: commands, exit codes, results and unverified items. Keep no receipts and no ledger.
Measurement scripts, reports and logs stay out of the PR diff and are not reviewed.
Small work puts its self-review in the PR body.
Big work goes to the `reviewer` agent, which reviews endlessly until APPROVED. There's no round cap, and APPROVED is the only end.
Every reviewer runs in its own disposable clone of the PR head, never with the author's worktree as its working directory.
Round 1 reviews the whole PR to the end and lists every problem at once.
Before fixing, check each cited problem against A and B; one that fails them is not fixed, and its reason goes into the next round's request.
Fixes for the cited problems go back to the start of this method, sized as in DAGs: they run as a DAG whose last node is the next round, or, for a fix confined to one file or one root cause, are made, confirmed and committed directly before the next round.
Fix each problem at its root cause; when a re-check finds the same problem or a problem made by an earlier fix, undo that earlier fix and redo it at the layer that owns the data instead of adding another patch.
Commit a new test only when a requirement line names that test; otherwise the reproduction stays in the review or re-check text, not in the PR.
From round 2 on, only the fixed parts are reviewed. There's no final full review.
A re-check reports only on the fixed parts; a new finding outside them counts only if it is an unmet requirement line.
A blocker is one of two things, and only with proof (a reproduce command, or the exact code line and path):
- A. A plan violation: a requirement not met, or a must-hold condition the plan lists broken.
- B. A defect this diff introduces or newly exposes, reached from a real entry point (API, UI action, job, process start or stop, operator action) with realistic input, and not the same on base. A defect that is the same on base is listed, never fixed.
Bytes or values from an external provider count as realistic only when a committed wire fixture, a captured live log, or the provider's own documentation shows that provider sending them; a protocol specification alone is not that evidence, and a stub playing a provider is valid proof only for inputs that pass this test.
Anything without proof is a note. There is no default-conditions list.
Missing tests, weak assertions, hardening and nice-to-haves are never blockers unless a requirement line asks for them.
A reviewer who doubts the evidence re-runs the command itself.
Evidence typos are notes, never a loop. Evidence alone never causes a review loop.
After APPROVED (or the small-work self-review), merge that PR at the reviewed head, then remove the worktree.
