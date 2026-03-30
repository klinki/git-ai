# Recommended Windows Performance Improvements

This document turns the analysis in [analysis.md](./analysis.md) into a concrete implementation plan.

## Priorities

1. Reduce extra Git subprocesses on the wrapper path.
2. Make hook maintenance cheap on Windows.
3. Remove unnecessary synchronous work from `git commit`.
4. Add Windows-specific performance instrumentation so regressions are obvious.

## 1. Reduce wrapper subprocess count

- Stop using `git rev-parse` for repository discovery on the hot path when local filesystem discovery is sufficient.
- Prefer `discover_repository_in_path_no_git_exec()` in [`src/git/repository.rs`](../../../src/git/repository.rs) for common non-bare, non-submodule, non-worktree wrapper invocations.
- Keep the current `find_repository()` path as a fallback when local discovery is ambiguous.
- Cache repository discovery results per process invocation inside [`src/commands/git_handlers.rs`](../../../src/commands/git_handlers.rs) so later steps reuse the same resolved repo instead of rediscovering it.
- Avoid calling `resolve_child_git_hooks_path_override()` in cases where the command is known not to need hook forwarding.

### Why this is first

- This helps every wrapped Git command, not just commit.
- Windows process creation overhead is likely the biggest multiplier in the current design.

## 2. Make Windows hook maintenance cheaper

- Stop treating hook verification as “check every managed hook every time checkpoint runs”.
- Add a cheap fast-path in [`src/commands/git_hook_handlers.rs`](../../../src/commands/git_hook_handlers.rs):
  - if the saved binary path is unchanged,
  - and the saved binary modified time is unchanged,
  - and the hook state file is current,
  - then skip per-hook validation entirely.
- Persist a compact hook manifest in the repo hook state file:
  - binary path,
  - binary size,
  - binary modified timestamp,
  - managed hook set version.
- On Windows, avoid `files_match_by_content()` unless metadata says a refresh might be required.
- Consider switching Windows hook entries from full binary copies to tiny launcher files if operationally acceptable.
  - Example: `.cmd` or a tiny stable shim that dispatches to the current `git-ai` binary path.
  - That would remove large-copy refreshes and reduce Defender scans of duplicated executables.
- Do not run `sync_non_managed_hook_entries()` unless the forwarding target changed.

### Why this is second

- The current Windows path in [`src/commands/git_hook_handlers.rs`](../../../src/commands/git_hook_handlers.rs) does real file churn.
- This is exactly the kind of workload Windows antivirus and file locking penalize.

## 3. Stop re-ensuring hooks before every checkpoint

- Change [`src/commands/checkpoint.rs`](../../../src/commands/checkpoint.rs) so `ensure_repo_level_hooks_for_checkpoint()` is not called unconditionally at checkpoint start.
- Move the cheap “is hook setup stale?” decision ahead of expensive hook maintenance.
- Only run full `ensure_repo_hooks_installed()` when:
  - hooks are enabled,
  - the repo has not been initialized yet,
  - the binary path changed,
  - the hook manifest changed,
  - or a prior health check failed.
- If self-heal is kept, make it truly background-only and rate-limited per repo, not something every checkpoint can trigger.

### Expected effect

- This removes Windows hook overhead from checkpoints that later discover there is nothing meaningful to do.
- It shortens the `git commit` critical path because pre-commit calls checkpoint synchronously.

## 4. Shrink synchronous pre-commit checkpoint work

- In [`src/authorship/pre_commit.rs`](../../../src/authorship/pre_commit.rs), keep the early skip behavior, but move it even earlier if possible.
- Before `get_all_tracked_files()`, add a cheaper staged/dirty prefilter that answers:
  - are there any AI-touched files in the working log,
  - are any of those files currently staged or modified,
  - if not, exit immediately.
- Avoid whole-repo tracked-file scans for pre-commit when the working log already knows the candidate file set.
- Reuse prior file snapshots when content hashes are unchanged instead of calling `save_current_file_states()` for every candidate file.

## 5. Push more post-commit work off the critical path

- Revisit whether `repository.handle_rewrite_log_event(...)` in [`src/commands/hooks/commit_hooks.rs`](../../../src/commands/hooks/commit_hooks.rs) needs all of its current synchronous work in wrapper mode.
- Defer expensive stats in [`src/authorship/post_commit.rs`](../../../src/authorship/post_commit.rs) more aggressively on Windows.
- If the note must be written synchronously, make stats and secondary metrics explicitly asynchronous.
- Add a Windows-biased feature flag to skip inline stats by default until the core wrapper path is fast enough.

## 6. Add Windows-specific performance logging

- Add structured timing around:
  - repository discovery,
  - hook ensure fast-path decision,
  - per-hook validation,
  - checkpoint file discovery,
  - checkpoint snapshotting,
  - post-commit rewrite handling.
- Tag all events with platform so Windows regressions can be separated from Linux/macOS noise.
- Add a benchmark or integration test that asserts an upper bound on wrapper-only overhead for a trivial command like `git status`.

## 7. Recommended rollout order

1. Prototype local repository discovery fast-path and measure `git status`.
2. Add hook manifest fast-path and stop unconditional checkpoint-time hook ensure.
3. Reduce pre-commit candidate-file scanning.
4. Defer more post-commit stats work.
5. Add Windows-focused regression benchmarks.

## Suggested first patch

If only one change is made first, it should be:

- replace the wrapper’s hot-path `find_repository()` usage with a local no-subprocess discovery fast-path, with fallback to the current implementation only when needed.

That is the change most likely to improve all Git commands on Windows immediately.
