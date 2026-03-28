# Bug Report: git-repo-watcher CPU Spin on Empty Git Repository

**Date:** 2026-03-28
**App version:** 26.325.31654
**Electron version:** 40.0.0
**Platform:** macOS Darwin 25.4.0 (Apple Silicon, arm64)

---

## Symptoms

After launching Codex Desktop, the machine warms up noticeably within ~4 minutes.
No agent task or conversation is active.

| Process | CPU during issue | CPU after fix |
|---|---|---|
| `Codex` (main) | ~17% sustained | ~0.2% |
| `Codex Helper (Renderer)` | ~4–6% | ~0% |
| `codex app-server` | ~0% | ~0% |

The `app-server` subprocess is idle throughout — the heat is not from an LLM inference
task. The renderer and main process are the sole drivers.

---

## Root Cause

The `git-repo-watcher` module picked up a workspace directory containing a `.git`
folder created by `git init` but with **no commits and no remote**. It then ran two
git commands in a tight loop, both of which fail deterministically against this repo:

```
git config --get remote.origin.url
  cwd:      ~/Documents/<project>/
  exit code: 1   (key does not exist — no remote configured)
  duration:  ~7ms per invocation

git rev-parse --abbrev-ref HEAD
  cwd:      ~/Documents/<project>/
  exit code: 128  (fatal: not a valid object name 'HEAD' — no commits)
  duration:  ~26–34ms per invocation
```

Both appear in the logs with `failureReason=command_failed` and no increasing delay
between attempts. The watcher does not mark the repo as invalid or pause polling
after repeated failures.

A secondary observation: on this launch, a **second** renderer window loaded
~5 minutes after the first (`07:44` vs `07:39`), generating another full round of
startup IPC traffic (`account/read`, `config/read`, `experimentalFeature/list`, etc.).
This is likely a focus/re-open event and may amplify CPU if the git-watcher reset
coincides with renderer reload.

---

## Relevant Log Excerpts

### Git watcher failure loop (`logs/git-watcher-t1.log`)

```
[git-repo-watcher] Starting git repo watcher

git.command.complete
  command="git config --get remote.origin.url"
  cwd="~/Documents/<project>/.git"
  exitCode=1  failureReason=command_failed  durationMs=7

git.command.complete
  command="git rev-parse --abbrev-ref HEAD"
  cwd="~/Documents/<project>"
  exitCode=128  failureReason=command_failed  durationMs=26

git.command.complete
  command="git rev-parse --abbrev-ref HEAD"
  cwd="~/Documents/<project>"
  exitCode=128  failureReason=command_failed  durationMs=34
```

The same two commands appear multiple times within the same millisecond window
with no logged backoff between rounds.

### Startup IPC storm (`logs/main-process-t0.log`)

Between `07:39:24.811Z` and `07:39:25.348Z` (~537ms), the renderer fired
**60+ `account/read` requests** plus multiple `config/read`,
`experimentalFeature/list`, `plugin/list`, `skills/list`, and `collaborationMode/list`
calls, all before the UI finished mounting (routes mounted at `+710ms`).
This is a secondary concern — it resolves on its own — but could interact badly
with the git-watcher loop if the watcher is re-armed on each renderer-ready event.

---

## Reproduction Steps

```bash
# 1. Create an empty, commit-less git repo in a visible location
mkdir ~/Documents/test-project
cd ~/Documents/test-project
git init
# Do NOT make any commits or add a remote

# 2. Launch Codex Desktop
# 3. Monitor CPU
watch -n1 "ps aux | grep -E 'Codex$' | grep -v grep | awk '{print \$3\"%\"}'"

# 4. Expected: CPU climbs to ~15–20% on the main process and stays there
# 5. Confirm: check logs at:
#    ~/Library/Logs/com.openai.codex/<date>/codex-desktop-*-t1-*.log
#    for repeated "git.command.complete ... failureReason=command_failed" lines

# 6. Fix: delete the directory — CPU drops immediately, no restart needed
rm -rf ~/Documents/test-project
```

---

## Fix Suggestions

### Primary fix — git-repo-watcher

1. **Treat exit 128 from `git rev-parse` as a terminal failure** for that path.
   Exit 128 means git itself considers the directory not a valid repository.
   The watcher should mark the path as `invalid` and stop polling it, or at
   minimum require a filesystem event before retrying.

2. **Treat exit 1 from `git config --get remote.origin.url` as expected/non-fatal.**
   A local-only repo with no remote is a valid and common state. This should not
   trigger any retry logic.

3. **Add exponential backoff** (e.g. 1s → 2s → 4s → cap at 30s) for any
   `failureReason=command_failed` result before retrying the same command on the
   same path.

4. **Pre-validate before watching**: run `git rev-parse --git-dir` once before
   installing a watcher. If it fails, skip the directory silently.

### Secondary fix — startup IPC storm

The 60+ simultaneous `account/read` calls during renderer init suggest multiple
components independently trigger the same read on mount without deduplication.
Consider batching or caching `account/read` responses for the duration of the
startup sequence (e.g. share a single in-flight promise).

---

## Resolution Applied During Investigation

The workspace directory was deleted by the user. CPU immediately returned to
baseline (~0.2%). The Codex app remained running — no restart was required —
confirming the watcher stopped on its own once the inode disappeared.

---

## Notes

- The directory origin is unknown to the reporter; it may have been auto-created
  by a prior Codex session as a default workspace.
- The `app-server` process (`codex app-server --analytics-default-enabled`) was
  idle (0% CPU) throughout — this issue is entirely in the Electron layer.
- Three previous Codex session logs exist for the same date from earlier PIDs,
  suggesting the app had been restarted multiple times before this capture.
