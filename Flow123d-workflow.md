# Git repositories 
We use [GitHub workflow](http://scottchacon.com/2011/08/31/github-flow.html) where all developers push to common central [repository](https://github.com/flow123d/flow123d).  However, work on separate forks can be preferred for external collaborators or developers who has problem to stick to this rules.


### Topic branches
Use a topic branch for every change that can not be done in one day or in one commit. Then name convention is `<developer>_<topic>` where `<developer>` is shortcut (initials) of the main developer of the branch and `<topic>` is **descriptive name** for the new feature, e.g. `JB_richards_equation`.

**Never do formatting changes in topic branch.** This makes code reviewing very difficult. Do format changes directly in master within commit not containing anything else.

### Workflow ##
1. Read an issue you want to work on, assign it to yourself (if not done yet).
   **Simple issue** - make resolving commit, close it
   
   **Complex issue** - make topic branch, e.g. `git checkout -b XY_new_feature`
     mark issue with label **Working**. This approve that you
     understand the issue and start work on it. 

2. Make some work. Make commit (even if the code doesn't build).

### Commit rules
* Avoid white-space changes. Use `git diff --check` to check it.
* make refactoring: (renaming, code transfer, file rename) in separate commits from 
  changes in code logic
* commits that change reference results of tests must contain only source changes that
  directly require change of reference results; changes must be carefully explained.
  You must push to the shared repository before such commit in order to check that 
  tests are running on the CI server.
* Keep one commit concentrated at one subject. Use staging to split your changes into several commits.
* Use single line title of the commit. Starting with capital, ending with period, followed with empty line.
* Describe motivation for all changes.
* Use English. 
* Use imperative - command like description

# GitHub

## Tricks
### wider windows, 4 space tabs
Standard windows has width just 110 characters which may not by enough
for code reviews. Moreover it use 8 characters for a tab which makes it
even worse. You can consider following setting for Firefox:
	* install plugin Stylish
	* use [this simple] CSS file

  install 

## Issue labels

### Priority labels 
**bug** Bug report provided by a user or from tests. Good bug report contains:

* Contact to user or specification of failed test (link, ID).
* Whole stdout, including information about program version and full error message.
* Steps to reproduce the error.

**blocker** Issue that is prerequisity for other issue that is assigned to someone.

**prerequisty** Issue that is prerequisity but not blocker.

### Process labels 
**Idea** Issue with preliminary description. Has to be refined (as soon as possible).

**Todo** Work specific enough to allow assigning.

**Working** Someone actively work on the issue. Should be set to confirm that the developer understand the issue and start work on it. Has sense only for more complex issues with label "week" or even "day".

**Done** Used for closed issues that are approved by a reviewer.

### Complexity labels
These labels should be stick only to specific issues (Todo or assigned) when complexity can be estimated.

**hour** Simple change like: obvious bug fix, test modification, merge, or documentation enhancement. Up to 4 hours.

**day** Simple new feature, new method, simple class with testing. Up to 3 days.

**week** Whole new class or just part of it. Up to 2 weeks, but no more. Split larger issues.



***
## Export from SVN repository
Repository [svn-export](https://github.com/flow123d/svn-export) contains file `svn-import.sh`
with bundle of bash functions that where used to create the repository from original SVN repo.
Further it provides functions to update the repository from the SVN repo. We have `svn-export` repository as remote in `flow123d` and thus we can perform merge of changes in SVN. 

    git rebase master svn-export/master


This way we just repeat all commits in `svn-export/master` on `master` and keep linear history.