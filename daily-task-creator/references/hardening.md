# Task hardening

## Diagnose the current revision

1. Pin the task commit, validation generation, task format, and track rules.
   In Codimango, use the supported read-only task view and
   `codimango job list TASK --commit SHA --json`. Read valid passing traces
   and use `codimango task failures TASK --commit SHA --json` to check recurring
   failures and scoring coverage. Use the repository fixture at that revision.
2. Find the first shortcut shared by honest passes. Map each stated requirement
   to the observable behavior and test that grade it. Check that the scaffold
   lets a solver reach each required behavior. Use a correct alternate solution
   and a plausible wrong solution to probe the tests. Fix missing coverage,
   unfair rejection, or broken scaffolding before tuning difficulty.
3. Record the old verdict and pass counts, the proposed change, the evidence
   that makes it fair, the expected movement, and a rollback criterion.
   Retain that record when replacing the revision.

## Choose the smallest change that defeats the shortcut

- **Broaden evidence first.** When one source gives away the conclusion, require
  the solver to reconcile two independent, visible sources. Give a plausible
  rival explanation a visible falsifier. A change record and an observed
  counter can jointly support a conclusion that either source alone leaves open.
- **Add controls that share the symptom.** Give healthy cases the same visible
  symptom as affected cases. Make a supported time, scope, or identity join
  distinguish them. Replace answer-bearing labels with the underlying events
  and keys the solver can use to derive the answer.
- **Verify recovery and preservation.** Check a fresh qualifying input after
  the repair and check that unaffected cases retain their previous behavior.
  For retries, check the resulting state and absence of duplicate effects.
  For multi-step tasks, check that later results depend on state established
  by earlier steps in the same run.
- **Use one behavioral change if the shortcut persists.** Pick a requirement
  such as exact recovery scope, causal ordering, or durable state. State the
  observable contract and retain a valid route to completion. Keep prompt,
  environment, grader, and reference solution aligned with that change.

A recursive batch test can check that one invalid item leaves all source data
and existing destinations intact. An independent valid batch with similar
path prefixes should still complete. This tests the real boundary and catches
a blanket rejection that would also preserve all files.

## Prove, remeasure, and stop

1. In the isolated task fixture, prove that the baseline fails on the intended
   requirement. Verify that the reference solution and a legitimate alternative
   pass and that the tempting shortcut fails. If a test permits several correct
   answers, judge the stated behavior rather than literal wording. Run the
   structural, contract, and grader checks affected by the change.
2. Use the current track's validation plan on the exact new commit. Compare
   Codex and Muse on the same task version and environment when both are requested
   and authorized. Record each actual harness and model, valid passes and attempts,
   and any infrastructure or incomplete runs. Give solvers the same visible task
   materials and keep the reference solution, hidden grader, and prior traces in
   the reviewer workspace.
3. Let the authoritative run decide release. A deferred model stays pending
   until its jobs exist. Apply the official difficulty range and solvability
   checks. Use a measured upper bound and then a midpoint when the results
   bracket the range. Stop changing an in-range task. If valid rounds stall,
   follow the board's native retry policy and continue other eligible work.
