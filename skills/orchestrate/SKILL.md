---
name: orchestrate
description: Implement an approved plan or its next ticket through agents, scenario gates, and archive.
---

# Orchestrate

**Input:** `<plan-path>`: an approved `plan/2` folder (`plan.yaml`, `brief.md`), approved with `plan approve`. Legacy layouts also run: `<name>.plan.yaml`, `<name>.brief.md` (or `<name>.plan.md`); Markdown plans are described below.
**Output:** tickets merged and COMPLETE, each with CI green; archive by mode: `promote` applies the plan's requirement changes to its spec and deletes the plan folder; `discard` deletes the plan folder without writing a spec.
**Scope:** new scope returns to start-planning.

`<engine>` means `python3 <skill-dir>/scripts/orchestrate.py`; this shim forwards commands and arguments unchanged.

## Launch

1. Require an approved plan. For missing/unapproved plans, name the deficiency and direct the user to start-planning; sources (PRDs, issues, vault notes) need planning first. `<engine> plan check <plan>` diagnoses deficiencies.
2. **Risk check (Lead).** If a valid action could silently change the wrong target, lose data, or rewrite history, name what must stay true in the existing brief. Ask the user only if the intended behaviour is unclear. The implementer writes a test that can break that invariant and sees it fail before fixing it; the reviewer checks that the assertion would catch the break.
3. Run `<engine> launch <plan>`.
4. Exit 2: relay the deficiency and stop; nothing started. Otherwise report the printed pane name, `orchestrate-<slug>`, and end the turn. Re-launching a live driver returns its name without duplicating it.

The Python driver handles dispatch, the ticket gate, review/fix rounds, CI, unblocking after user merges, and archive through agent-runtime. It never merges PRs. Answer its requests and complete person-owned tickets. Options: `<engine> run --help`.

## The ticket gate

Each satisfied scenario needs a tagged test and a named assertion failure. Prefer extending a test; one test may cover several scenarios when the evidence proves each. In the report, map each scenario in `covers` (`S<n>` → list of `path::test_name`) and copy its failing output into `red`. For behaviour already true at the base, capture the assertion failure under a temporary mutation, revert it and label the excerpt `mutation red`.

`verify` checks plan integrity and requires at least one node per scenario whose file exists and changed in the ticket and whose name appears in its red excerpt. CI must be green on the same head. The reviewer checks that the assertion proves the outcome.

For related test changes, the worker's `notes` explain the protection and cost. The reviewer checks the assertions against the retained suite. Duplication or cost alone is advisory; losing required protection blocks merge. Notes never replace evidence.

## Change the plan: re-approve

The plan records scope and decisions; approval covers its bytes. Record user decisions in the brief and scope changes in the contract's requirements, tickets or `paths`. A file outside a ticket's `paths` needs no re-approval: the worker keeps the change, and a file another unfinished ticket also lists raises an `overlap` warning to you (below). A contract edit needs the user's yes, then:

```
<engine> plan approve <plan> --reason "<why>"
```

Keep the driver running: the edit drains dispatch until the re-approval; the next round adopts the new digest, dispatches new tickets, and hands each changed ticket its next packet: a ticket still building resumes on it; a handed-in ticket (in review, waiting for CI or for merge) takes an `amended` fix round, its PR back to draft. A changed scenario text, or its requirement's sentence, changes every ticket that satisfies it. COMPLETE tickets and their scenarios are frozen; merged work needs a new ticket. The brief is not digested; a decision-only edit needs no re-approval.

The covers gate says a ticket's `paths` can hold no test → add the test location to its `paths`, re-approve, then decide `retry`.

## Engine and panes

The engine and its tests live in [agent-runtime](https://github.com/FBisca/agent-runtime)'s `agent-orchestrator` member; behavior/contracts: `docs/specs/orchestrator-engine.md`, `docs/specs/plan-contract.md`.

Shim resolution:

1. `$AGENT_RUNTIME_HOME` checkout: `.venv/bin/agent-orchestrator` if synced, otherwise `uv run` there.
2. `agent-orchestrator` on `PATH`.

The named checkout wins over PATH. If neither resolves, exit 2 explains recovery: `uv sync --frozen --all-packages` in an agent-runtime checkout and `export AGENT_RUNTIME_HOME=<that checkout>`, or install the member on PATH. There is no second engine fallback.

In Herdr, `orchestrate-<slug>` nests under the Lead's terminal, falling back to top-level. Names allow `a-z 0-9 - _` (hyphen replaces colon). Workers `<slug>-t<n>` nest under it and appear on Plans ticket rows.

## Observe

`<engine> status <plan>` shows state/history and each ticket's state, reason, and PR; `--json` returns data including `run_dir`.

- `IN PROGRESS · awaiting merge (<PR>)`: user merges; driver then marks COMPLETE and unblocks dependents.
- `needs you: <reason>`: person required.
- `overlap` event (also a warn line in the pane and a note in the archive PR): a ticket changed a file another unfinished ticket lists. No answer needed; order the tickets if the other must build on the change, or expect a rebase when both land.
- `orphaned` event: restarted drive found an open task whose agent runtime no longer lists. An implementer missing its report is redispatched alone as `t<N>o<k>`, retaining worktree, branch, and worker name.

`<run>` = `~/.local/state/orchestrate/<repo-key>/<slug>/`:

| Artifact | Purpose |
|---|---|
| `attention.md` | Pending user questions/actions |
| `metrics.json` | Written at stop: per-ticket route, review rounds, escalations, usage, and facts sent vs acted on; lead model turns = 0 |

## Handoff contracts

Workers and reviewers hand in JSON as the text of their agent-runtime `report` calls. The driver validates it on receipt against `contracts.py`. The review brief carries the accepted worker report, including `notes`.

| File | Writer |
|---|---|
| `<run>/contract.md` | Driver: shared rules |
| `<run>/<task>/task.md` | Driver: worker packet |
| `<run>/events.jsonl` | Driver: accepted reports and review verdicts |
| `<run>/<task>/findings.json` | Driver: fix round |
| `<run>/<task>/request.<n>.json` | Driver |
| `<run>/<task>/decision.<n>.json` | Lead through `decide` |
| `<run>/attention.md`, `<run>/deferred.md`, `<run>/metrics.json` | Driver: human-facing artifacts |

## Send a note

Guidance for a ticket its worker is still building goes out at once, as a **note**:

```
<engine> message <plan> <ticket> "<text>"
```

The driver puts it in the worker's inbox within about a minute. A hand-in with no sign that the worker read the note goes back once with it, as no fix round. `events.jsonl` shows `note-sent` and `note-returned`.

- A note guides work inside the approved contract; a scope change is a re-approval (above).
- An answer that names an open request: settle that request with `decide` too.
- A refusal names its way out. Work already handed in takes guidance through its next request or fix round.

## Answer a permission request

An implementer's shell command that the permission hook neither allows nor refuses waits for you, up to ten minutes; then the prompt falls to the person at the worker's terminal. The request's `permission` holds the exact `command`, the `worker`, its `worktree`, `why` the hook left it, and the `decide` line that answers it, naming the prompt with `--prompt <id>`.

Read the command, then run that `decide` line with one action:

- `allow once`: its effect stays in the ticket's worktree, branch or temporary folder. The same command asks again next time.
- `refuse`: give the reason as a way the worker can act on: the step on its own, a plain path, another tool.

Hand the request to the user and answer nothing when:

- the command touches production data: a production database, bucket, service or deploy, or credentials for one;
- the request offers no `allow once` (a force push the hook did not allow, a path outside the ticket's folders): a person answers in the worker's terminal.

An answer refused because the prompt is gone needs nothing more.

## Resolve pauses

Scope/product questions, unresolved failures, and idle workers pause a unit. Its request names the unit, reason, and menu (`action`, `summary`, `inputs`, each input marked required or optional).

```
<engine> decide <plan> <unit> --json <file|->
<engine> decide <plan> <unit> <action> --reason "<why>" [--answer "<text>"]
```

Prefer JSON: `{"action": "…", "reason": "…", "answer": "…"}` (`answer` optional), from file or stdin (`-`). Both forms return the decision as JSON. Refusal writes `{error, reason, way_out}` to stderr and leaves the request open.

| Action | Effect |
|---|---|
| `retry`, `retry one class up`, `fresh worker` | New attempt of same unit; escalation counts persist |
| `answer` | Same worker resumes with `--answer`; ticket IDs are refused—say "your Paths" |
| `mark blocked`, `skip` | Stops unit; dependents remain blocked |

**Repeat finding (Lead).** If re-review finds the same invariant broken again, keep the same draft and give the implementer one `retry` brief: the shared cause, what must stay true, and the regression cases that prove it. Keep the existing red, review, and same-head CI gates.

A scope-changing answer is a plan change: re-approve (above), then `retry` the unit.

Person-owned tickets show `needs you: <deliverable>` after blockers merge. Complete the work in its `repo`, when specified, then:

```
<engine> complete <plan> <T#> --note "<what landed>"
```

The plan is ACCEPTED when every agent ticket is COMPLETE; archive requires every ticket. A run with only person tickets remaining exits: after `complete`, `launch` again.

## Unblock

The driver wakes you with **facts**: time passing on a unit, an agent's context filling, review rounds or requests piling up, a worker message held behind an open request. A fact asks for nothing. Judge whether the unit is **stuck**; a signal the work explains (a complex ticket running long, context filling on a large change) is expected: let it run.

When a unit is stuck, read the orchestration playbook and the repository's (`<engine> playbook brief <plan>` prints both paths), apply the unblock of the category that matches, and name that category in the decision's reason. No category matches → curate now (below).

**Curate** when a stall matched no category, mid-run or at finish: run `<engine> playbook brief <plan>`, spawn a fresh worker (medium class) with its output as the task, and wait. Done when its report names a category for each stall. At finish with every stall matched, skip curation and say so in one line. A report that flags an orchestrator defect carries an issue draft: before offering it, the curating worker (or you) searches agent-runtime's open and closed issues; a match gets a comment with the new evidence, on the user's yes, instead of a new issue; otherwise file the draft there on the user's yes. A report whose `ceiling` names a cut entry goes to the user, who judges whether it comes back. Show the user each pending playbook rewrite that adds or changes a category's signs or unblock as a diff; it replaces the live playbook only on their yes. A rewrite that only compresses to meet the line cap is not offered.

## Accept, resume

Once every agent ticket is COMPLETE (merged, CI green), the plan is ACCEPTED and archive starts; nothing is re-run, since CI runs on every merge.

- `stranded <unit>`: agent fate unknown; no release/spawn; non-zero exit. Inspect its terminal, then restart the drive.
- `not-dispatched <ticket>`: dispatch failed; `status` gives the reason.

A run exits when only paused units remain. Answer, then `launch` again to resume from plan/ledger; a live run picks up decisions next round.

## Legacy Markdown plans

`<name>.plan.md` with a `## Tickets` table runs until legacy-reader removal. Status cells are its ledger: `TO-DO` retries; `COMPLETE <date>` records manual completion.

## References

- [Routing](references/routing.md): size/difficulty, class/effort, escalation, idle window.
- [State helper](references/state.md): ledger and manual diagnosis commands.
- [Chunked dispatch](references/chunked-dispatch.md), [cross-repository work](references/cross-repository.md): manual-only workflows, outside the driver.

Keep plan ticket and scenario IDs out of product code, test names, commits, and PR descriptions; describe behavior. A test names its requirement by title in its tag (the `tdd` skill).
