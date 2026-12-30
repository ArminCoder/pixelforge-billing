---
description: Take the current branch from "code written" to "ready for human review"
argument-hint: "[review | browser | staging]"
---

# /ship

Take the current branch from "code written" to "ready for human review", fixing and rerunning
each stage until it passes.

Start from this stage if given: $ARGUMENTS (otherwise start at stage 0).

## Hard rules

- Never deploy to, write to, or run anything against production.
- Never merge the pull request, push to the base branch, or force push.
- Never install packages or add dependencies. Use what the project already has. If something
  is missing, stop and ask.
- Never delete, skip or weaken a test to make it pass. Fix the code. If a test is wrong, say
  why in the report and fix it to test the right thing.
- Never change CI config, deploy scripts, lint rules or type strictness to make a check pass.
- Never commit secrets, `.env` files or passwords.
- Never create, move or edit tickets.
- Stay inside the scope of this branch. No unrelated refactors.

## Proof at every stage

After each stage print one line: `STAGE <n> <name>: PASSED | <evidence>`.
Evidence is real output: test summary lines, exit codes, finding counts, the deployed commit.
Never write PASSED without evidence above it.

## Stage 0: Config

1. Read the `## Ship config` section of `CLAUDE.md`: base branch, lint, typecheck and test
   commands, dev server command and address, key flows, staging deploy method, staging URL,
   how to check the deployed version.
2. If it is missing or incomplete, work it out from the repo (package.json, composer.json,
   Makefile, CI files), ask once for the rest, then write the section.
3. If you are on the base branch, stop and ask.

## Stage 1: Commit, push, pull request

1. Run lint, typecheck and tests. Fix failures first.
2. Commit with a clear message and push the branch.
3. If there is no pull request yet, open one against the base branch with `[WIP]` at the start
   of the title. Print the link.

## Stage 2: Adversarial review (max 5 rounds)

Each round:

1. Start a fresh subagent that has not seen your reasoning. Give it only the diff and say:
   "Act as a hostile senior reviewer. Find real bugs: correctness, edge cases, null and
   undefined, race conditions, security, broken UI states, missing error handling,
   regressions. For each: file, line, severity (blocker, major, minor, nit) and a concrete
   failure scenario. No style nitpicks."
2. Fix every blocker, major and minor finding, or reject it with a one-line reason.
3. Rerun the checks, commit, push.
4. Print: `Round <k>: <found> found, <fixed> fixed, <rejected> rejected`.

Done when a fresh review finds no new blocker or major finding. After 5 rounds without that,
stop and report BLOCKED.

## Stage 3: Local browser checks (max 5 rounds)

1. Start the dev server if it is not running. Run the end-to-end tests if the project has them.
2. In the browser, check every flow this branch touches, plus the key flows:
   - the happy path works end to end
   - error and empty states show correctly
   - no console errors or failed requests caused by this branch
   - the layout works at desktop and mobile widths
3. Fix what fails, rerun the tests, commit, push, check again.
4. If you changed code here, run one more review round on the new changes.

## Stage 4: Deploy to staging

If no staging is configured, skip stages 4 and 5 and say so.

1. Deploy to staging only, with the method from the config.
2. Wait until it is live. Poll, do not guess. Give up after 30 minutes and report BLOCKED.
3. Print the deployed commit and show that it matches the latest commit.

## Stage 5: Staging tests (max 3 deploy cycles)

1. Test every flow this branch changes on staging.
2. Run the regression tests and the key flows.
3. Fix failures this branch caused (review, local checks, redeploy). Report the others as
   pre-existing, with evidence.

## Final report

End with `SHIP RESULT: ALL STAGES PASSED` or `SHIP RESULT: BLOCKED at stage <n>`, then:
the pull request and latest commit, what changed, review rounds and findings, what was checked
in the browser, staging results, and if blocked, the exact decision needed.

Do not remove `[WIP]` from the title. The author does that after their own review.
