# Bug Report: Codex Desktop — CPU Spike from git-repo-watcher on Invalid Repository

**App version:** 26.325.31654
**Electron version:** 40.0.0
**Platform:** macOS Darwin 25.4.0 (Apple Silicon, arm64)
**Date observed:** 2026-03-28

## Short Description

Codex Desktop sustains ~17% CPU on the main process after launch when it discovers
a `git init`-only directory (no commits, no remote) as a workspace. The CPU returns
to baseline the moment the directory is deleted. No active agent task is running
during the spike.

## Files in this Report

| File | Contents |
|---|---|
| `bug-report.md` | Full write-up: symptoms, root cause, reproduction steps, fix suggestions |
| `logs/main-process-t0.log` | Sanitized main-process log covering the full launch sequence |
| `logs/git-watcher-t1.log` | Sanitized git-watcher log showing the repeated failing git commands |

## Quick Summary of Root Cause

`git-repo-watcher` starts watching a directory that contains a `.git` folder but has
no commits. Two git commands fail in a tight loop with no backoff:

```
git config --get remote.origin.url   → exit 1   (no remote set)
git rev-parse --abbrev-ref HEAD       → exit 128  (no commits / invalid repo)
```

Deleting the directory drops CPU from ~17% to ~0.2% with no restart required.
