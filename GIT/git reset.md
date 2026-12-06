```bash
git reset ORIG_HEAD
```
- moves your current branch's `HEAD` back to the commit referenced by `ORIG_HEAD`.
- it let's you undo certain Git operations and return to the previous branch state.

`ORIG_HEAD` - is a special Git reference that stores the previous position of `HEAD` before certain potentially disruptive operations.

git updates `ORIG_HEAD` before operations such as `git reset` `git merge` `git rebase` `git pull` (depends on how it updates the branch)