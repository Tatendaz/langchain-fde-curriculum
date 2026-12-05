# Feature: the merge-when-clean job wakes when CI ends

**Branch:** security/mwc-wake-on-ci
**Date:** 2026-12-05

## Summary
`.github/workflows/merge-when-clean.yml` has a new trigger, `workflow_run` and `check_run`. A PR whose CI
ends after its review now merges when CI ends.

## Why
The job started on `status`, `pull_request_review`, `schedule` and `workflow_dispatch`. An
Actions job reports as a check run, and a check run sends no `status` event. So nothing woke
the job when CI ended after the review, and the PR waited for the schedule. The cron asks for
48 runs a day; from 2026-12-01 to 2026-12-05 GitHub started 1 to 5 a day.

## What changed
- `workflow_run` with `types: [completed]` for the workflows that run on a pull request: `CI`, `Dependency review`, `PR Gate` and `zizmor`.
- `check_run` with `types: [completed]`: the job also starts when an app's check run ends `success`.
  CodeRabbit's review is such a check run.
- The `if` skips a run or a check run that did not end `success`.
- `.github/zizmor.yml`: zizmor flags `workflow_run` as high (`dangerous-triggers`). One entry
  allows line 18 of `merge-when-clean.yml` and nothing else.

## Notes
Why the trigger is safe here: the shared job is one inline script that calls the GitHub API. It
has no checkout and no artifact download, and it reads nothing from the event. On every event
it reads all open PRs and applies the same rules. Tests and reasoning:
`docs/merge-when-clean.md` and `tests/merge_when_clean/test_caller.py` in
`Tatendaz/coderabbit-failover`.

A new workflow with a `pull_request` trigger needs its name in the `workflows` list. When the
`workflow_run:` line moves, change the line number in `.github/zizmor.yml`; zizmor fails until
the number is right.
