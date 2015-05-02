# Git repositories 
We use [GitHub workflow](http://scottchacon.com/2011/08/31/github-flow.html) where all developers push to common central [repository](https://github.com/flow123d/flow123d).  However, work on separate forks can be preferred for external collaborators or developers who has problem to stick to these rules.

### Master branch
The master branch is the most advanced but still stable branch. That means, we want to merge all completed topic branches there, but any changes to this branch should not break builds or tests. Developers should not commit to the master directly, but rather use topic branch, check that it pass integration tests, underway pull request and review and finally merge the topic branch to the master. Direct commit to the master is possible only for simple fixes, changes in directory structure or in the build and integration configurations. The integration server test release builds and produce installation packages for the master.

### Topic branches
Use a topic branch for every change that can not be done in one day or in one commit. Then name convention is `<developer>_<topic>` where `<developer>` is a shortcut (initials) of the main developer of the branch and `<topic>` is **descriptive name** for the new feature, e.g. `JB_richards_equation`.

**Avoid formatting changes** in topic branch. This makes code reviewing very difficult. Do format changes directly in master within commit not containing anything else.

**Avoid changes in directory structure** in topic branch. This also worsen reviewing and more over may need changes in the build setup. These changes should be done in master or release and propagate to topic branches as soon as possible.


### Release branches
Release branches include release candidate branches (named by scheme X.Y.Z_rc) and finished branches (named like X.Y.Z). Release candidate branches should be also stable like the master, but they merge only selected
features. A topic branch should be preferably merged to the release branch if the topic is planed to come int that release. Later the whole release branch is merged into the master. Keep in mind that, we can never merge the master to the release. The integration server test release builds and produce installation packages for the release branches (this must be setup for every release branch).


### Git Submodules
A git submodule is another repository mapped to a subdirectory of the main repository. In particular, the flow123d repository use sumbodules:

| submodule | dir        | repo                           |
|-----------|------------|--------------------------------|
| dealii    | src/dealii | git@github.com/flow123d/dealii |

Submodules are configures in the file `.gitmodules`. However this file is not processed automatically after `git clone`. 
One have to call 
```
    git submodule update --init
```
This performs two tasks: first, it set git configuration according to `.gitmodules`; second, it updates all submodules from their remote repositories.
However, in order to simplify this, the main makefile contains mechanism to perform this step automatically. Main work is done in rule `update-submodules`.
We actually use also configuration file `.gitmodules_https` to force submodules to use HTTPS access whenever the main repository do so.
Note, that git stores particular commit for every submodule and update submodule dirctories to that commit, i.e. to DETACHED HEAD.

#### Submodule workflow
- To force update of submodules:
```
	make update-submodules
```
- To change the commit of a submodule (e.g. in developement branch), e.g. for dealii submodule:
```
	cd src/dealii
	git checkout <PARTICULAR_COMMIT>
	cd ../..
	git add src/dealii
	git commit ...
```
   So, the changes in submodule link is part of the commit to the flow123d repository. And so it is just part of particular branch.

- In order to move all submodules to the HEAD of the branch they track:
```
    git submodule update --remote
    git add src/dealii
    git commit ...
```  
  NOT TESTED YET!

- Set submodules to HEAD of the branches they track and resolve Detached Head (useful for direct changes in submodules):
```
    make checkout-submodule-branches
```

#### Submodule versions
Changes in the submodule should be referred to by specific branches. Consider the example of the deal.II library:
* The repository flow123d/dealii has the branch fork_v8.2.1 which is derived from the release 8.2.1 and contains necessary changes in the CMake scripts for integration into Flow123d.
* For any change in the library code there should be a branch named fork_v8.2.1_modX.Y.Z, where the numbers X,Y,Z reflect:
X = changes in interface,
Y = added functionality,
Z = patch

Modification version is just a version of the fork and therefore independent of the deal.ii version. Possible future branches:
```
fork_v8.2.1_mod0.1.0 - add some functionality
fork_v8.2.1_mod0.1.1 - change implementation, fix error
fork_v8.3.2_mod1.1.0 - merge newer deal.ii release which implies change in the library interface (need changes in flow123d)
```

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