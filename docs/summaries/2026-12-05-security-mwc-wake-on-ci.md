# Session: the merge-when-clean job wakes when CI ends

**Branch:** security/mwc-wake-on-ci
**Date:** 2026-12-05

## Prompt
> Add a trigger that starts each caller when CI ends, in all 24 caller files. Use a scoped
> zizmor ignore with a reason. Do not use a blanket ignore.

## Steps
- Listed the workflows of this repo with a `pull_request` trigger: `CI`, `Dependency review`, `PR Gate` and `zizmor`.
- Added `workflow_run` and `check_run` to the caller and widened the `if`.
- Added one `dangerous-triggers` entry to `.github/zizmor.yml`, for line 18 of the caller.
- actionlint and zizmor 1.31.1 pass locally.

## Decisions
- The zizmor entry names one line, not the file and not the rule. An inline ignore comment on
  that line also hid a second flagged trigger in a test, so it is not used.
- The `if` passes only `success`. A failed run cannot make a PR clean.
