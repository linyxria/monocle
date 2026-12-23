# Comparing Git changes

Use native Git at the repository or submodule root. Respect the requested paths, revisions and staging scope. For a full local review, check staged, unstaged and untracked changes separately. When edits overlap, compare HEAD, index and working tree to distinguish staged-only risks from regressions still present in the working tree. An upstream alone does not establish a review target.

## Read-only queries

Use this prefix for Git reads (requires Git 2.45+).

```sh
git --no-optional-locks --no-lazy-fetch -c core.fsmonitor=false -c diff.autoRefreshIndex=false
```

Never enable repository helpers. For untrusted repositories or configurations, or tracing that may write into the checkout, use offline read-only isolation or a supplied patch.

- Before index reads in writable repositories, check for `sharedindex.*` in the directory returned by `rev-parse --absolute-git-dir`. If present, protect Git data against writes first. Reads can refresh timestamps.
- For pathspec magic, including exclusions and literal matches, unset conflicting `GIT_*_PATHSPECS` variables for that command. `GIT_LITERAL_PATHSPECS=1` disables magic even for `:(exclude,...)`.
- Before status or working-tree comparisons, check once per repository with `env -u GIT_CONFIG git config --includes --name-only --get-regexp '^filter\..*\.(clean|process)$'` (exit 1 means none). Disable each driver before the subcommand, e.g. `-c filter.lfs.clean= -c filter.lfs.process= -c filter.lfs.required=true`.
  - For historical `blame`, specify the revision. Apply the same filter protections when omitting the revision or using `--contents` (even with a revision). `--no-textconv` does not disable clean filters.
  - If conversion fails, keep protections. For status and diff, exclude affected paths together, e.g. `':(top,exclude,attr:filter=lfs)'`. Inspect them separately, including staged and untracked files in scope. For LFS check pointer SHA-256 and size against the file, allowing for unexpanded pointers.

## Comparisons

| Scope | Subcommand |
| --- | --- |
| Local changes | `status --porcelain=v1 -z -uall --ignore-submodules=dirty` |
| HEAD to index | `diff --cached --raw -z --no-abbrev --no-renames --ignore-submodules=dirty` |
| Indexed file | `cat-file blob ':0:app/[id].tsx'` |
| Index to working tree | `diff --no-ext-diff --no-textconv --ignore-submodules=dirty --submodule=short` |
| Two commits | `diff --no-ext-diff --no-textconv --ignore-submodules=dirty --submodule=short BASE HEAD` |

Avoid verbose status. Use `--no-ext-diff --no-textconv` for patches, including `log`, `show` and `blame`. For an exact pathspec append `-- ':(top,literal)app/[id].tsx'`. Use plain paths for `blame` and `<revision>:<path>`.

- For **staged changes**, compare modes and object IDs from the raw entries. Skip status and working files for staged-only reviews. For content changes, read the relevant blobs with `cat-file blob OID` or `cat-file --batch`. Cached patches can reuse working files and blob diffs can consult working-tree attributes.
- If an expected **unstaged edit** is missing or appears binary, compare the index blob and working file directly, accounting for filters and line endings. Restored timestamps can hide equal-size edits.
- Read **untracked** regular files as `"./$file"` (including `-`). Inspect symlinks with `readlink` without following them.
- `--ignore-submodules=dirty` hides nested edits. For local reviews recursively check in-scope initialized **submodules** (mode 160000 in `ls-files --stage`) with the same precautions. Compare changed pointers inside each submodule. Use `--ignore-submodules=all` for explicit exclusions.

Verify coverage before trusting an empty diff. For source marked binary by attributes, read blobs directly. For missing blobs try `diff --name-status --no-renames` on the same range. Continue with available evidence and report gaps.

## Commits and merges

Use explicit revisions in bare repositories and `BASE...HEAD` for changes since the merge base. Inspect individual commits when requested. Read callers and tests from the same snapshot.

For a merge commit, default to the first parent and say so. A first-parent diff cannot isolate manual edits. Run remerge diffs only in an isolated disposable repository with writable object storage. For merge readiness, check interacting target changes since the merge base and verify combined behavior or explain remaining uncertainty.
