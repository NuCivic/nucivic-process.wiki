If you are reading this you are working with us using a modified version of the [Shared Repository Model](https://help.github.com/articles/using-pull-requests#shared-repository-model).

The basic idea is that for each ticket a new branch is created. When the ticket is ready for review a pull request is created.

### Creating a new local branch and creating a pull request
* Update your master branch: `git checkout master; git pull;`
* Create new local branch: `git checkout -b new_feature_branch`
* Do your work.
* Commit your work `git add my_work; git commit -m "Issue #N Update to X Y Z"`
* Update master `git fetch --all`
* Rebase to the tip of master `git rebase master`
* Push local branch `git push origin new_feature_branch`
* Create pull request on Github

### Reviewing Pull Requests
To grab a local version of a remote branch: `git git fetch origin; git checkout -b teos_awesome_feature origin/teos_awesome_feature`

### Gotchas
* Make sure to start from the master or current development branch when starting a new local feature branch

