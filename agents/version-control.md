# Source control, version control, VCS, etc.

- For VCS, source control, etc. tasks, only use `jj` and do not use `git`
  - This includes read-only commands: use `jj log`, `jj diff` and `jj show` rather than their `git` equivalents
- You can use `gh` for GitHub-related work, but not `git` (only `jj`)
- Do not push or fetch commits, bookmarks, branches, tags, etc. unless permitted
- Default to making edits in the working copy
- Squash when solving conflicts

## CI and merge queues

- Keep changes small enough to test and land promptly through the project's existing checks
- When optimizing a merge queue, measure queue wait time and the longest chain of dependent checks separately. Compare enqueue-to-merge time with the project's target or, if none exists, its measured baseline
- When optimizing CI, parallelize independent checks and remove redundant work. Verify the improvement with comparable runs and preserve required coverage

## Splitting Changes

- When splitting a change, each change needs to be individually landable/mergeable, but it can depend on its ancestors in the stack

## Describing, Naming and Titling Commits

- Keep commit titles concise and accurate; aim for 50 characters or fewer when that reads naturally
- Some repositories need a prefix in the format "<domain>: " and others do not, so check recent titles with `jj log` and match what the repository already does
- The description should be concise, human readadble and lean on intent, purpose, goals, gotchas, considerations, etc. rather than describing what the change does line-by-line (the diff already does this)
- The description should be <=72 characters per line
- Keep commits clean of any agent attribution
