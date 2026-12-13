---
name: merge-back
description: "Use when the user asks to merge a base branch (typically `development` or `main`) back into the current feature branch and push. Rebases instead when the repository bans merge commits in a PR. Handles stash, conflict resolution, post-merge install, typecheck, and push. Not for a merge that is already in progress and conflicted, which is resolving-merge-conflicts. Portable fallback: prefer the repository's own merge-back skill when it ships one."
metadata: {cluster: "pr-lifecycle", siblings: "manage-pr, address-pr, ensure-pr-readiness, babysit-prs"}
---

# merge-back

## Steps

1. Find the repository's own rule for updating a branch. Look for a `sync` script in `package.json`, a CI step that blocks merge commits, and a rule in `AGENTS.md`, `CLAUDE.md`, or `ENGINEERING.md`. If the repository bans merge commits in a PR, stop here and follow [When the repository bans merge commits](#when-the-repository-bans-merge-commits).
2. `git status`. If the working tree is dirty, stash with a label: `git stash push -m "pre-merge-back" <paths>`. Pop after pushing.
3. `git fetch origin <base>`. Resolve the base from the repository's own default, do not assume `main`.
4. `git merge origin/<base> --no-edit`.
5. On conflict, resolve file by file. Pick the side that reflects the newer intentional code, usually the incoming base side when it represents a refactor or a new abstraction. Then verify nothing survived: `grep -rn '<<<<<<<\|=======\|>>>>>>>' <changed-paths>`.
   More than a couple of conflicted files, or a conflict where both sides changed the same logic: use `resolving-merge-conflicts` and work hunk by hunk from each side's intent instead of picking a side per file.
6. If the manifest or lockfile changed in the merge, take the base branch's version and re-run the install.
7. Typecheck every affected project. Do not skip this.
8. `git add` the resolved files and `git commit --no-edit`, keeping the default merge message.
9. Pop the stash if you made one.
10. `git push`.

## When the repository bans merge commits

1. Use the repository's own sync script when it has one, for example `npm run sync`.
2. If it has none, run `git rebase origin/<base>`. Resolve each conflict, then run `git rebase --continue`.
3. If the branch already carries a merge of the base, reset to the last commit before that merge, then rebase.
4. Typecheck every affected project.
5. Before the push, confirm that the remote head is still a commit that you pushed.
6. Push with the sync script, or with `git push --force-with-lease=<branch>:<remote sha>`.

## Rules

- Never `--no-verify`, never a blanket `-X ours` or `-X theirs`.
- Never force-push a merge. A clean fast-forward or a true merge commit pushes normally. After a rebase, push only with `--force-with-lease`.
- Do not rebase instead of merging unless the user asks, or the repository bans merge commits.
- If the merge surfaces a pre-existing build break, such as a workspace package failing to resolve, re-run the install once before reporting it as a real failure.
