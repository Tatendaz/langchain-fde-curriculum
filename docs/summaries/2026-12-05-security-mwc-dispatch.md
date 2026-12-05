# Session: workflows run after a merge by the merge-when-clean job

**Branch:** security/mwc-dispatch
**Date:** 2026-12-05

## Prompt
> After a robot merge, main runs its CI and deploys like after an owner merge.

## Steps
- Listed the workflows with a `push` trigger on the default branch: `ci.yml` and `zizmor.yml`.
- Read each one for jobs or steps that depend on `github.event_name`, the push payload or a
  third-party action that reads the event. None stops on `repository_dispatch`.
- Added the trigger. A script compared the parsed YAML before and after: only `on` changed.
- actionlint and zizmor pass locally.

## Decisions
- One trigger line per workflow, no job changes, so a run after a robot merge does what a run
  after a push does.
