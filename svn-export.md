* svn-export repository can be updated from original SVN repository with script ./svn-import import rebase
* flow123d repository has remote branches from svn-export, and copy of branches with active developement
  e.g. for master

> git branches master
> git rebase svn-export/master

This way we just repeat all commits in `svn-export/master` on `master` and keep history linear.