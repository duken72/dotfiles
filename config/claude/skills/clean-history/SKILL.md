---
name: clean-history
description: Rewrite a pushed branch's history (drop TEMP: commits, fold follow-up commits into the ones they change, drop or edit commits) and force-push it with a lease. Run only when the user types /clean-history.
argument-hint: "[optional: <hash> drop | <hash> edit: <what> | <hash> into <hash>]"
disable-model-invocation: true
---

Decide the plan here from the arguments and the conversation, and the
branch's expected old tip (`git rev-parse origin/<branch>`). Arguments add to
the plan; with none, the plan still covers both jobs below. `/commit` keeps
commits small while you work; this skill compacts them before the PR.

- Drop every `TEMP:` commit.
- Compact. Fold a commit into an earlier one when it fixes, rewords, lints or
  redoes that commit's work, or touches the same files for the same purpose;
  squash a run of tiny steps of one change. Keep apart what a reviewer reads
  separately: different components or concerns, a pure rename (git must
  still record it as a 100% rename), code and generated data. A follow-up
  that touches the files of two earlier commits is split per file, one
  `git commit --fixup` per part, not folded whole.

Show the user the plan (old commits → new commits, the reason for each fold)
and wait for a yes: it force-pushes. Then do the steps below in one subagent
(`Agent` with `subagent_type: "general-purpose"`, `model: "sonnet"`), with the
plan and the exact edit text in its prompt, and relay its reply.

Force-push is allowed in this skill, and only here: always
`git push --force-with-lease=<branch>:<expected old tip> origin HEAD:<branch>`,
never plain `--force`. The lease makes the push fail, instead of overwriting,
if someone pushed to the branch in the meantime; if it fails, stop and report.

1. Check: `git status --short` (only untracked temp files), and that HEAD
   equals `origin/<branch>`, or holds only local commits on top of it. Never
   use bare `git stash`.
2. Copy the temp files (`SPEC.md`, `PLAN.md`, `TODO.md`,
   `TEMPORARY_CHANGES.md`, ...) to a scratch folder: dropping the commit that
   tracks them deletes them from the working tree.
3. Backup: `git branch backup/<branch>-before-<what> HEAD`.
4. Rebase from the merge base, so the branch doesn't move onto a newer base:
   `BASE=$(git merge-base HEAD origin/<default branch>)`. `-i` works only with
   a scripted editor: `GIT_SEQUENCE_EDITOR="sed -i '<script>'" git rebase -i
   "$BASE"` (`pick` → `drop`, `edit`, or `fixup`/`squash` after the line it
   folds into, moving lines as needed). To split a fixup: undo it with `git
   reset`, commit `git commit --fixup=<hash>` per part, then
   `GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash "$BASE"`. At an
   `edit` stop, amend; a reworded or squashed message keeps its trailers.
5. On a conflict you can't trace to the planned change: `git rebase --abort`,
   `git reset --hard backup/...`, and report.
6. Verify: `git log --oneline "$BASE"..HEAD` (no `TEMP:` or `fixup!` left),
   and `git diff --stat <old tip> HEAD` lists only the planned changes:
   only the dropped `TEMP:` files, or nothing at all when commits were only
   folded (folding must not change the tree).
7. Restore the temp files and check that they are untracked (`??`); don't add
   them to an exclude file. Then build and test if code changed.
8. Push with the lease above; check that `git rev-parse HEAD origin/<branch>`
   prints two equal hashes.
9. Notes: replace the rewritten hashes in `TODO.md`, `PLAN.md` and
   `TEMPORARY_CHANGES.md` (a dropped `TEMP:` commit: its files are now "local
   and untracked"), and in the project's branch notes (for adasvf,
   `~/WS/adle-vf/claude/adasvf-branches.md`): the new tip and the backup
   branch. A branch stacked on a dropped commit gets a note there:
   `git rebase --onto <branch> <dropped commit>`. Don't commit the notes.

Reply in 2-3 lines: old → new tip, the new commit list (short hash and
subject), the push result, the backup branch, and any stacked branch that now
needs a rebase.
