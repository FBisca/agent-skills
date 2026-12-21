---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", wants integration tests, or when you implement a plan ticket's scenarios or are about to add, extend or prune tests.
---

# Test-Driven Development

TDD is the red → green loop, and it asks for **evidence** of behaviour, not a new test per change: the most regression protection for the least test code, maintenance and run time. Every section applies on every cycle: consult them before and during the loop, not after.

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

Writing a test is cheap; keeping one costs every later run and every later change. Explore freely with **scratch tests**. Admission happens at commit: judge related candidates against the existing suite and each other, including changed assertions and removals.

1. **Start from the contract.** Name the observable guarantee or failure mode, the requirement or credible risk behind it, and the seam that exposes it. Assert observable behaviour, not incidental measurements. A threshold must follow from a requirement or a behavioural invariant, not from whatever the current implementation happens to produce. Search by requirement title, function and error text across files, parameter cases and testing levels. Compare assertions, keeping only expectations still valid under the new contract.
2. **Challenge the group.** Look for a **regression witness**: a plausible mistake that passes the other retained cases but fails this one. A pre-fix failure shows sensitivity, not uniqueness: eight examples may all catch the same missing check. Preserve distinct guarantees, required boundaries, mandatory checks and historical regressions even when they catch the same defect. Similar coverage or a missing witness alone never proves redundancy.
3. **Admit selectively.** Keep a new case only when its additional protection or mandatory obligation is clear. Prefer strengthening or parameterising an existing test to adding a near-copy. Add a separate case for an independent failure. Remove scratch tests before committing.
4. **Retire conservatively.** Before merging, replacing or deleting a test, name the retained assertion for each still-valid guarantee and preserve its tags. If preservation is uncertain, keep the original and report the gap.

Report one short line per changed group (a ticket's `notes`): what the nearest tests miss or the replacement preserves, the defect or obligation that justifies it, and the cost of the chosen seam. Include the case delta and new fixtures or waits. Distinguish observed failures from inferred ones and measured costs from estimates; say when unmeasured.

Keep the named assertion failure for each scenario. One test can prove several when the failing output demonstrates each. For a plan ticket, supply `covers` and `red` for each scenario. If the behaviour already holds at the base, temporarily break it, capture the failing assertion as `mutation red` and revert the mutation. Admission reasoning never substitutes for red.

Before admitting a borderline test, writing one that needs expensive setup or a wait, or deleting, merging or moving any test, read [rules.md](rules.md): the admission and cost rules, each with its nuance.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed. An internal sequence is fair to assert when the sequence is the requirement ("refuse before anything launches").
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.
- **Proliferation**: tests that re-prove a guarantee another test already holds, often at a costlier level. The tell: the suite grows faster than the behaviour.

## Rules of the loop

- **Red before green.** Make a test go red first (a new test, or an existing one extended), then write only enough code to pass it. Don't anticipate future tests or add speculative features.
- **Red is an assertion failure, by name.** A test file that fails to import or compile (the module isn't written yet, generated code isn't built) prints no test name and proves nothing. First write the smallest skeleton that compiles: the new signatures, returning an empty or neutral value. Then run the test and keep the output where it fails by name on its assertion.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** It belongs to the review stage (see the `code-review` skill), not the red → green implementation cycle.
