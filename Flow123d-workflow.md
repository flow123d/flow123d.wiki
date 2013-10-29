# Centralized workflow
see : [ this part of gitbook]
(http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project#Private-Small-Team)


# Topic branches
Use topic branches in format `<developer>/<topic>` where `<developer>` is main developer of the branch and <topic> is descriptive name for the new feature.


* svn-export repository can be updated from original SVN repository with script ./svn-import import rebase
* flow123d repository has remote branches from svn-export, and copy of branches with active developement
  e.g. for master

> git branches master
> git rebase svn-export/master

This way we just repeat all commits in `svn-export/master` on `master` and keep history linear.