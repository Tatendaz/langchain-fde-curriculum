# Feature: workflows run after a merge by the merge-when-clean job

**Branch:** security/mwc-dispatch
**Date:** 2026-12-05

## Summary
`ci.yml` and `zizmor.yml` now also run on the `repository_dispatch` event `merge-when-clean`. The shared
merge-when-clean job sends that event after each merge (v1.1.0).

## Why
The job merges with `GITHUB_TOKEN`. GitHub starts no `push` run from an event that this token
made, so the merge commit on the default branch got no run of these workflows. A merge by a
person did get one. GitHub's docs name two events the token may start: `workflow_dispatch` and
`repository_dispatch`.

## What changed
- `ci.yml` and `zizmor.yml`: new trigger `repository_dispatch` with `types: [merge-when-clean]`. No job changes.
- The run uses the default branch's newest commit: the merge commit, unless another commit landed first.

## Notes
No job in these files is limited to `push`, so each job runs the same way on the new event.
Design and payload: `docs/merge-when-clean.md` in `Tatendaz/coderabbit-failover`.
