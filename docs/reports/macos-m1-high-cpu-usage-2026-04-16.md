## macOS M1 High CPU Usage Investigation

Date: 2026-04-16

### Symptom

Launching `omx --madmax --xhigh` on an Apple Silicon Mac caused `syspolicyd`
to spike, often alongside visible CPU churn in `sysmond`.

### Root Cause

The dominant trigger was not `syspolicyd` itself. OMX startup entered the
fallback watcher path in a repository with stale runtime state, which caused
`leader_nudge` polling to run roughly every 250 to 350 ms.

That polling path called `isLeaderRuntimeStale()`, which read leader git
activity by shelling out to multiple short-lived `git` processes:

- `git rev-parse --git-dir`
- `git symbolic-ref --quiet --short HEAD`
- `git rev-parse --git-path logs/HEAD`
- `git rev-parse --git-path logs/refs/heads/<branch>`
- `git show -s --format=%ct HEAD`

On macOS, each of those short-lived `git` execs triggered code-signing and
policy checks in `syspolicyd`. The repeated exec bursts were sufficient to
drive `syspolicyd` CPU well above normal idle levels during startup.

A follow-up clean-state reproduction in the same older repository showed a
second related trigger: before any leader runtime signal exists, a stale
branch reflog/HEAD timestamp can be the only valid signal. Treating that old
branch activity as sufficient stale-leader evidence makes a clean startup in an
older repo immediately enter the `leader_nudge` path. A fresh temporary repo
does not exhibit this because its branch activity is recent.

### Patch

File changed:

- `src/team/leader-activity.ts`

Implementation:

- Added a process-local cache for leader git activity lookups.
- Cache key is the repository root derived from `stateDir`.
- Cache TTL is bounded between `1000 ms` and `5000 ms`.
- TTL is computed as `thresholdMs / 4`, clamped to that range.
- `readLeaderRuntimeSignalStatuses()` now uses the cached git activity lookup
  instead of invoking the git-reading path on every poll cycle.
- `isLeaderRuntimeStale()` now requires at least one runtime signal (`hud` or
  `leader_runtime_activity`) before stale branch git activity can make a leader
  look stale. Branch git activity can still keep a leader fresh when runtime
  signals exist and are otherwise old.

### Why This Shape

- The fix targets the verified hotspot directly.
- It preserves stale-detection semantics.
- It avoids broader changes to watcher cadence or team lifecycle behavior.
- It keeps the diff small and reversible.

### Validation

Controlled reproduction before the patch:

- `omx --madmax --xhigh` in `GhostVMPriv`
- `notify-fallback-watcher` active with `poll_ms = 250`
- `leader_nudge` firing repeatedly
- `syspolicyd` observed around `66% CPU`
- `fs_usage -f exec` showed repeated `git` exec bursts

Controlled reproduction after the patch:

- Same repository and startup command
- Same `leader_nudge` loop still active
- 4-second post-start sampling window observed `0` `git` execs
- `syspolicyd` dropped to low single-digit CPU usage

Follow-up validation after requiring runtime evidence:

- Backed up the stale `.omx/state` directory and started from a fresh state
- Before the follow-up fix, the same older repo still produced
  `precomputed_leader_stale: true` because old branch git activity was the only
  signal
- After the follow-up fix, clean startup in the same repo produced
  `precomputed_leader_stale: false`, `effective_poll_ms: 1000`, and
  `last_cycle_activity: hud_state_incomplete`

### Remaining Risks

- Stale `.omx/state` can still keep `leader_nudge` polling active when real
  runtime evidence exists; this patch removes the dominant git-exec hotspot and
  prevents branch-only evidence from causing stale leader behavior at startup.
- Other synchronous git metadata reads still exist in separate paths such as
  operational event enrichment and HUD rendering, but they were no longer the
  dominant startup hotspot in the reproduced window.
- Git activity freshness is now cached briefly, so stale detection can lag by
  at most the configured cache TTL.
