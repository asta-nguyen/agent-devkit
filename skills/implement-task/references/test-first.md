# Test-first tasks

Read this from `SKILL.md`'s `## During implementation` step 1 when a task's
`Verify` is a test or repeatable command that protects new or changed
behavior.

## Cycle

1. Write or extend only the test cases the task names, including any
   `## Review Focus` case pinned to it. Add one case at a time; do not write
   every failing case before making any pass.
2. Run the smallest command that runs them. A valid red fails on an assertion
   that names the missing behavior. An error from a typo, a missing import, or
   setup is not red yet: fix the test and run again. When the test imports a
   module or export the task creates, add only that empty export or a stub
   that returns nothing, so the test loads and fails on its assertion; name
   the stub in `Result:`. With no test runner, run the plan's repeatable
   command instead: a valid red is output that differs from its expected
   output in the way the missing behavior predicts.
3. If a new-behavior case passes before any production edit, it does not test
   the change. Fix the case; if the behavior truly exists already, record that
   in `Result:` and report it, because the plan assumed otherwise. A case the
   plan names as keeping existing behavior, with its source, may pass first:
   leave it unchanged, record it as `preserved` in `Result:`, and keep it green
   after the edit.
4. Make the smallest production change that turns it green (`## Implementation
   ladder`), then rerun the task's check and the checks of earlier `done` tasks
   that cover the same files or interfaces. A check that was green must stay
   green.
5. Record `Result: red <failing assertion or pre-edit command output>; green
   <check> — <outcome>`, and list any `preserved` case.

A case found while coding that keeps approved behavior gets a test in the same
task. A case that needs a new behavior decision stops editing and follows
`## Clarification decisions`.

## Exceptions

No red run is required, and `Result:` says why, for: a behavior-preserving
refactor (run the existing checks before and after); configuration,
documentation, or bootstrap work whose check is not a behavior test; and a
repeatable command (a CLI call, script, or request with its expected output)
that cannot show the missing behavior before the edit. When it can, its
pre-edit output is the red run, as step 2 says. Do not add a test runner to
satisfy this file; a `cannot verify` line stays a verification limit.

## Test integrity

- Never delete, skip, or loosen an assertion, and never edit an approved test
  case's input or expected result, to make a check pass. If the test conflicts
  with the design or source, stop and ask; do not work around it.
- Never copy the actual output into the expected value; the expected result
  comes from the plan, design, or contract.
- Never special-case test inputs, test names, or the test environment in
  production code.
- Assert on real behavior; mock only an external boundary, and never assert
  only that a mock was called.
