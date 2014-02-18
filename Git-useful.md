## Git commands

**Issue:** "You asked me to pull without telling me which branch you..."

`git push -u `

-u/--set-upstream ... associates branch with remote for push and pull


**Issue:** Delete last commit.

1. delete commit, keep files

   `git reset --soft HEAD^`

1. delete commit

   `git revert HEAD^`

**Issue:** I moved files without `git mv` but `git status` shows deleted and new file.

`git status` does not compare files exactly like when commiting.

Try `git commit --dry-run -a` to see what will be done in real commit.

**Issue:** Split commit in history of topic branch XYZ.
```
git checkout XYZ
git rebase -i master
# editor opens
# replace 'pick' with 'edit' for desired commit
# let rebase go up to the selected commit, possibly resolving 
# conflicts in previous commits
git reset HEAD^
# this reset to the commit just before that you want to edit
# but keep changes in work tree
# make other commits as you want
git rebase --continue
# let rebase finish
```
## Git GUI tools

### history browsers
**gitk** - default history browser (minimalistic but useful)

**git gui** - default commit tool, not to bad

**qgit** - better browse in the history, minor support for commits

**giggle** - nice history and diffs for individual files (minimalistic)

**git-cola** - unpractical, both file browser and history browser accessible aoly in separate windows and in different styles

**gitg** - nice history browser and commit tool, but buggy

