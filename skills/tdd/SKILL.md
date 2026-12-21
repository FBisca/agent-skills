---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", wants integration tests, or when you implement a plan ticket's scenarios or are about to add, extend or prune tests.
---

# Test-Driven Development

TDD is the red → green loop, and it asks for **evidence** of behaviour, not a new test per change: the most regression protection for the least test code, maintenance and run time. Agree on the seam and check existing assertions before the first red. Decide which tests to keep before committing.

When exploring the codebase, read `GLOSSARY.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists, and it survives refactors because it doesn't care about internal structure.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

### Names and spec tags

Name a test for the behaviour it checks (`test_an_expired_token_is_refused`), never for a plan or scenario ID (`test_S3_…`). A test that proves a spec requirement carries that requirement's exact title as its tag:

- pytest: `@pytest.mark.spec("<Title>")`
- Vitest: `describe("spec: <Title>", …)`
- Rust: a `// spec: <Title>` comment on the test

The spec coverage check fails on a requirement no test tags and on a tag that names no requirement.

## Seams: where tests go

A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals.

**Test only at pre-agreed seams.** Before writing any test, write down the seams under test and confirm them with the user. When your plan or task brief names its seams, they are already agreed: test there and carry on. No test is written at an unconfirmed seam. You can't test everything, so agreeing the seams up front is how testing effort lands on the critical paths and complex logic instead of every edge case.

Ask: "What's the public interface, and which seams should we test?" Give each proposed seam a one-line note on what it catches and what it misses.

### The cheapest level

Each seam sits at a level; pick the lowest that reliably shows the behaviour:

- **Unit**: local decisions, in process. In an orchestrator: scheduling and retry policies, state transitions, plan and config parsing, routing precedence, refusal rules, classifying results.
- **Integration**: real boundaries, with fakes behind them. In an orchestrator: driver-to-worker execution, persistence, subprocess and signal handling, IPC, the full suite run against a real tree.
- **End to end**: a few representative journeys that prove the whole system completes, such as one approved plan driven to an archived result.

A higher level proves its boundary and leaves the cases to the level below: ten validation cases are one parametrised unit test plus one integration test showing a refusal crosses the boundary. Overlap across levels earns its place only when each level proves a different real boundary.

## Test admission

Writing a test is cheap. Every test you keep costs time to run and maintain. Explore freely with **scratch tests**.

### Before writing a case

1. **Name the guarantee.** What must a caller observe, at which seam, and what requirement or credible risk calls for it? Derive thresholds from the contract or a behavioural invariant, not the current output.
2. **Find the baseline.** Search by requirement title, function and error text across files, parameter cases and testing levels. Identify which assertions still apply and what they miss. Strengthen or parametrise an existing test where possible. Give independent failures separate cases.

Before adding expensive setup or a wait, read the [cost rules](rules.md#cost).

### Before committing

Compare related cases against the baseline and each other, including changed assertions and removals. For each candidate, ask: **What plausible defect would this case catch that the other retained cases would miss?** That's its regression witness. **Red proves sensitivity, not uniqueness.** Eight cases can all go red on the same missing check.

For a borderline addition or before merging, moving, replacing or deleting tests, read the [admission rules](rules.md), including when to try a temporary mutation.

- **Admit selectively.** Keep a new case only when it adds protection the retained suite lacks or fulfils an independently required assurance obligation. Preserve distinct contracts, required boundaries, mandatory checks and historical regressions even when they catch the same defect. Remove leftover scratch tests.
- **Retire conservatively.** Before dropping or replacing an assertion, name the test and assertion that will still prove each valid guarantee. Preserve its requirement tags. If you can't, keep the original and report the gap. Similar coverage or the lack of a witness alone never proves redundancy.

### Hand-in

Report one line per changed group (a ticket's `notes`): what the nearest tests miss or the replacement preserves, the defect or obligation, and the cost at that seam. Include cases added and removed, new fixtures and waits. Label inferred failures and estimated costs; say when cost is unmeasured.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed. An internal sequence is fair to assert when the sequence is the requirement ("refuse before anything launches").
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.
- **Proliferation**: tests that re-prove a guarantee another test already holds, often at a costlier level. The tell: the suite grows faster than the behaviour.

## Rules of the loop

- **Red before green.** Make a test go red first (a new test, or an existing one extended), then write only enough code to pass it. Don't anticipate future tests or add speculative features.
- **Red is an assertion failure, by name.** A test file that fails to import or compile (the module isn't written yet, generated code isn't built) prints no test name and proves nothing. First write the smallest skeleton that compiles: the new signatures, returning an empty or neutral value. Then run the test and keep the output where it fails by name on its assertion.
- **Plan tickets.** Capture the named assertion failure for each scenario in `red` and map its test in `covers`. One test can prove several scenarios when the output demonstrates each failure. If the behaviour already holds at the base, temporarily break it, capture the failing assertion as `mutation red` and revert the mutation. Admission notes never substitute for red.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** It belongs to the review stage (see the `code-review` skill), not the red → green implementation cycle.
