# Why `git-ai` Can Make Git Slower on Windows

This is a code-inspection analysis, not a measured benchmark run.

## Short answer

The strongest implementation-level reason is that the wrapper adds extra Git subprocesses before it runs the user's real Git command, and Windows pays a much higher price for process creation than Unix-like systems.

On top of that, the hook-management path is noticeably more expensive on Windows because it uses copied binaries plus metadata/content checks instead of symlinks. That increases filesystem traffic and tends to interact badly with Windows Defender and file locking.

## Findings

- The wrapper does extra Git work before the real Git command even starts. In [`src/commands/git_handlers.rs`](../../../src/commands/git_handlers.rs), `handle_git()` resolves the repository with `find_repository()` before proxying to real Git. In [`src/git/repository.rs`](../../../src/git/repository.rs), `find_repository()` runs internal `git rev-parse` calls to discover `--is-bare-repository`, `--git-dir`, `--git-common-dir`, and then another `git rev-parse --show-toplevel` for non-bare repos. Those internal commands are executed via `exec_git_allow_nonzero_with_profile()`, which spawns a fresh `git` process with `Command::new(...)`. In practice, a short command like `git status` can turn into: wrapper process + internal `rev-parse` + internal `rev-parse` + the real `git status`.

- That extra subprocess count is especially painful on Windows. The same repository helper in [`src/git/repository.rs`](../../../src/git/repository.rs) uses `Command::new(config::Config::get().git_cmd())` for every internal Git call. The code also sets Windows-specific creation flags for non-interactive invocations. None of that is inherently wrong, but it means wrapper overhead scales with process-launch cost, which is usually much worse on Windows than on macOS/Linux.

- Commits pay a second layer of synchronous overhead before Git even commits anything. In [`src/commands/hooks/commit_hooks.rs`](../../../src/commands/hooks/commit_hooks.rs), `commit_pre_command_hook()` calls `pre_commit::pre_commit()`. In [`src/authorship/pre_commit.rs`](../../../src/authorship/pre_commit.rs), that immediately runs `checkpoint::run(...)`. In [`src/commands/checkpoint.rs`](../../../src/commands/checkpoint.rs), the checkpoint path then:
  - ensures repo-level hooks,
  - scans tracked files with `get_all_tracked_files()`,
  - snapshots file contents with `save_current_file_states()`,
  - computes attribution entries with `get_checkpoint_entries()`.
  This is meaningful work, not bookkeeping. If the complaint is mainly about slow `git commit`, this path is a likely contributor even before Windows-specific effects are considered.

- Hook maintenance is materially heavier on Windows than on Unix. In [`src/commands/git_hook_handlers.rs`](../../../src/commands/git_hook_handlers.rs), Windows installs managed hooks with `fs::copy(...)`, while Unix uses symlinks. The Windows path also uses `files_match_by_content(...)` to compare binaries when timestamps are ambiguous or inverted. That means more metadata reads, more file opens, and sometimes full byte-by-byte comparisons just to decide whether hook binaries need refresh.

- The hook ensure path touches a lot of files. In [`src/commands/git_hook_handlers.rs`](../../../src/commands/git_hook_handlers.rs), `ensure_repo_hooks_installed()` loops over all managed hooks and then `sync_non_managed_hook_entries()` walks the full core-hook set to add or remove forwarded entries. On Windows, each of those checks can mean `exists`, metadata inspection, file removal, file copy, or content comparison. That is exactly the sort of small-file churn that becomes slow under Defender, enterprise AV, or Windows filesystem locking.

- Checkpoints trigger hook revalidation too early and too often. In [`src/commands/checkpoint.rs`](../../../src/commands/checkpoint.rs), `ensure_repo_level_hooks_for_checkpoint()` is called before the pre-commit path even decides there are no AI edits to process. In [`src/commands/git_hook_handlers.rs`](../../../src/commands/git_hook_handlers.rs), that function may call `ensure_repo_hooks_installed()` synchronously and then spawn `maybe_spawn_repo_hook_self_heal()` in the background. So even a checkpoint that later skips real attribution work can still pay hook-maintenance cost first.

- Slow commits can continue after Git exits. In [`src/commands/hooks/commit_hooks.rs`](../../../src/commands/hooks/commit_hooks.rs), `commit_post_command_hook()` calls `repository.handle_rewrite_log_event(...)`. That feeds the post-commit authorship pipeline, and [`src/authorship/post_commit.rs`](../../../src/authorship/post_commit.rs) may still compute `stats_for_commit_stats(...)` for eligible commits. If users report that `git commit` feels slow after the commit itself succeeds, this is another plausible contributor.

## Most likely explanations by symptom

- If even simple commands like `git status` or `git branch` feel much slower on Windows: the best suspect is the wrapper's extra repository-discovery subprocesses in [`src/git/repository.rs`](../../../src/git/repository.rs).

- If `git commit` is the main pain point: the likely stack is checkpointing in [`src/commands/checkpoint.rs`](../../../src/commands/checkpoint.rs) plus post-commit rewrite/stats work in [`src/commands/hooks/commit_hooks.rs`](../../../src/commands/hooks/commit_hooks.rs) and [`src/authorship/post_commit.rs`](../../../src/authorship/post_commit.rs).

- If the slowdown appears worse in repos with managed hooks enabled: the best suspect is Windows hook maintenance in [`src/commands/git_hook_handlers.rs`](../../../src/commands/git_hook_handlers.rs), especially copy-based installs and content verification.

## Bottom line

If I had to pick one primary reason for "Git is much slower on Windows", it would be this: `git-ai` turns one Git invocation into several process launches and extra filesystem work, and Windows amplifies both costs.

The most suspicious code paths are:

- repository discovery in [`src/git/repository.rs`](../../../src/git/repository.rs)
- Windows hook installation/verification in [`src/commands/git_hook_handlers.rs`](../../../src/commands/git_hook_handlers.rs)
- synchronous checkpoint work on commit in [`src/commands/checkpoint.rs`](../../../src/commands/checkpoint.rs)
