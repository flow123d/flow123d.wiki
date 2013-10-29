# Git repositories 
We use [GitHub workflow](http://scottchacon.com/2011/08/31/github-flow.html) where all developers push to common central [repository](https://github.com/flow123d/flow123d).  However, work on separate forks can be preferred for external collaborators or developers who has problem to stick to this rules.


# Topic branches
Use a topic branch for every change that can not be done in one day or in one commit. Then name convention is `<developer>-<topic>` where `<developer>` is shortcut (initials) of the main developer of the branch and `<topic>` is **descriptive name** for the new feature. 


* svn-export repository can be updated from original SVN repository with script ./svn-import import rebase
* flow123d repository has remote branches from svn-export, and copy of branches with active developement
  e.g. for master

> git branches master
> git rebase svn-export/master

This way we just repeat all commits in `svn-export/master` on `master` and keep history linear.