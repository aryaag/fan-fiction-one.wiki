* f.fic uses a mono-repo pattern. Here's a look into why - [link 1](https://hackernoon.com/one-vs-many-why-we-moved-from-multiple-git-repos-to-a-monorepo-and-how-we-set-it-up-f4abb0cfe469), [link 2](https://medium.com/@Jakeherringbone/you-too-can-love-the-monorepo-d95d1d6fcebe), [link 3](https://developer.atlassian.com/blog/2015/10/monorepos-in-git/)

* So commit messages have to follow the convention as below:

  `a long commit message here #database/server/client` (starts with a small letter)

* There are two main branches: `master` and `develop`. Pushing into these repositories is not permitted. The default branch is the *develop* branch and all new development branches should be created from it. Detailed branching model [link](https://nvie.com/posts/a-successful-git-branching-model/)

* One must create a pull-request with at least one approver to merge into master/develop.

* Branches should be named by function. Allowed prefixes are `hotfix`, `feature` and `release`.

* Unless necessary, delete the branches upon PR merging.