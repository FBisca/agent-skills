# Rules behind admission

Each rule carries the nuance that keeps it from being applied as a blunt count. Apply both when you admit, delete, merge or move a test.

## Admission

- **One behaviour, one primary test.** Extend or parametrise the existing test instead of adding a near-copy.
  _Nuance:_ independent failure modes (authentication, concurrency, failure recovery, rollback, a race) each earn their own test, even on one feature.
- **A test lives in its seam's suite.** Add it to the existing file or `describe` for the interface it tests.
  _Nuance:_ a seam with no suite yet gets a new file, named for the seam, never for a plan, phase or ticket.
- **Parametrise one contract** (`pytest.mark.parametrize`, `subTest`, `test.each`), with an id per case.
  _Nuance:_ a case that needs different setup, or asserts a different outcome, is a different test.
- **Edge cases are distinct failure modes** that a requirement or a credible risk names: empty, one, many, the limit and one past it, malformed input, a failing dependency.
  _Nuance:_ different input data alone adds nothing; each case must be able to fail on its own.
- **An observed failure earns a regression test,** even when it resembles an existing one: it pins a path that already broke.
- **Tests follow the contract.** When a contract changes, update or delete the tests of the old one in the same change.
  _Nuance:_ a deleted duplicate's requirement tag moves to the test that keeps its guarantee; name that test.
- **Fault detection is the measure**, not test count or coverage percentage. If two cases catch a missing filter, check whether one also catches a wrong boundary.
  _Nuance:_ keep required safety, security and contract checks. Never weaken, delete or reclassify a useful test just to speed up the run.
- **Proportionality.** Match the cases you keep to the risk and gaps in protection. A one-line fix may expose several independent failures; a large refactor may need no new permanent tests.
  _Nuance:_ count the cases you retain, not the ones you explore or how often you run them.

## When a mutation can settle the decision

If a borderline addition or proposed consolidation hinges on which tests catch a particular defect, check it directly:

1. Introduce a plausible defect: flip a boundary, drop a filter or return the wrong status.
2. Run the relevant baseline and candidates against that same defect. Record which assertions fail. Revert only the mutation, even if a run fails.
3. Compare the failures. A candidate that alone catches the defect adds protection. If only the original catches it, the replacement loses protection. Matching failures show overlap, not equivalence.

## Cost

A test that earns its place still costs no more than it must.

- **Build expensive setup once.** A server, a repository, a release build or a full lifecycle is built once per class or session. Tests that only read it share it; tests that change it take a copy. Start only what the test talks to.
- **Seed state directly.** Reach a state the test does not exercise (a full team, a long inbox, a delivered plan) through the store or a fixture, and drive only the step under test through the real boundary.
- **Wait on events.** Use an injected clock or a barrier: a fixed sleep or a waited-out timeout costs its full duration on every run and flakes under load. Keep a real wait only when the assertion is about elapsed time.
  _Nuance:_ "still running after N seconds" passes even when the code under test was never reached; assert on a signal the code produced.
