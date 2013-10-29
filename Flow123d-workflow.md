# Git repositories 
We use [GitHub workflow](http://scottchacon.com/2011/08/31/github-flow.html) where all developers push to common central [repository](https://github.com/flow123d/flow123d).  However, work on separate forks can be preferred for external collaborators or developers who has problem to stick to this rules.


### Topic branches
Use a topic branch for every change that can not be done in one day or in one commit. Then name convention is `<developer>_<topic>` where `<developer>` is shortcut (initials) of the main developer of the branch and `<topic>` is **descriptive name** for the new feature, e.g. `JB_richards_equation`.

### Commit messages
* Avoid white-space changes. Use `git diff --check` to check it.
* Keep one commit concentrated at one subject. Use staging to split your changes into several commits.
* Use single line title of the commit. Starting with capital, ending with period, followed with empty line.
* Describe motivation for changes.
* Use English. 
* Use imperative - command like description

# GitHub

### Issue labels



***
## Export from SVN repository
Repository [svn-export](https://github.com/flow123d/svn-export) contains file `svn-import.sh`
with bundle of bash functions that where used to create the repository from original SVN repo.
Further it provides functions to update the repository from the SVN repo. We have `svn-export` repository as reomte in `flow123d` and thus we can perform merge of changes in SVN. 

    git checkout master
    git rebase svn-export/master


This way we just repeat all commits in `svn-export/master` on `master` and keep linear history.