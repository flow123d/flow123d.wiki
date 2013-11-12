## Git commands

**Issue:** "You asked me to pull without telling me which branch you..."

`git push -u `

-u/--set-upstream ... associates branch with remote for push and pull


**Issue:** Delete last commit.

1. delete commit, keep files

   `git reset --soft HEAD^`

1. delete commit

   `git revert HEAD^`

## Git GUI tools

### history browsers
**gitk** - default history browser (minimalistic but usefull)

**git gui** - default commit tool, not to bad

**qgit** - better browse in the history, minor support for commits

**giggle** - nice history and diffs for individual files (minimalistic)

**git-cola** - unpractical, both file browser and history browser accessible aoly in separate windows and in different styles

**gitg** - nice history browser and commit tool, but buggy

