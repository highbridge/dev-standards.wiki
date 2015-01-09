## Practice
https://try.github.io/levels/1/challenges/1

## Naming Conventions

#### Repositories
Lower case, hyphens replace white space: ie. “project-name”

#### Branches
Lower case, hyphens replace white space: ie. “branch-name”

#### Commits
Commit messages should be descriptive enough to understand what was changed in the commit, but should also avoid being too long. Commit messages should also sound professional in most cases (we never know who might end up looking at our commits).

Avoid unmeaningful messages: ie. “erggg…”, “misc changes”, “changed a thing”, etc.. - unless its significantly witty ;)

_small commit:_
Short and to the point.

`git commit -m 'Quick explanation of commit'`

_large commit:_
Using $ allows for new lines in a commit message. A large commit message should contain an overview on the first line, followed by a hyphen list of changes. Or simply use `git commit` without specifying a -m flag.

For example:
`git commit -m $'Changed this major component: \n - modified function x \n - modified function y'`

or simply:
`git commit`

would equate to:

```
Changed this major component:
    - modified function x
    - modified function y
```

#### Tags
Versions will always be in the format of vx.x.x ie. “v1.0.0”. When creating the version message, the version will be the heading, and will be underlined by a series of hyphens “-----”. The message should contain a comma delimited list of changes followed by which issues were resolved (if any).

version
`v1.0.1`

Version message
```
v1.0.1
--------
- Added new feature x
- Added new feature y
- Fixed: #123, #126, #12354, #54
```

# Workflow

1. Clone the repository directly (do not fork)
2. Work/branch off of the "dev" branch
3. For client side development: `grunt` can be used to watch sass and run a simple connect webserver at port 8080.
3. Push to "dev" when ready to display for staging (dev branch will autopull)

## Pulling / Merging
Pulling code should "almost" always be done with a rebase. This allows for the correct chronological order of commits and keeps any "merge" messages out of the repository.

The most simplistic way to accomplish this is to issue the following command when updating the "working" branch:

`git pull --rebase origin branch-name`

During a rebase, if a merge conflict is encountered, it is necessary to fix the conflict, add, then issue the following:

`git rebase --continue`

This allows for the rebase to continue with the commits in the correct order.

If you wish to revert to a state prior to the pull, you can issue:

`git rebase --abort`

## Commits
Commits should be made in short to medium intervals. It is best to avoid a commit (if possible) with one image added, or one line of code changed. It also good practice to avoid a commit that contains an excessive amount of changes ie. 50k lines of code and 700 images.

## Branching / Tagging
All production ready code will be on the master branch. All code in a development state will be on the dev branch. For more complex projects with large components of the application that might be worked on simultaneously, a new branch with a descriptive name followed by the Trello Card id for the feature will be used. Ex: feature-branch-127.

For staging purposes, a stage branch will be used. Any commits pushed to the stage branch will trigger a Github webhook and merge the commit to the stage branch on the staging server. If multiple components are being staged, coordination should be handled by the project lead.

Tags will be determined by the project lead, but should follow the basic convention of: x.x.x.
For example, first release will be 1.0.0 if a small hotfix or a patch is required the release should increment to 1.0.1. If a new minor feature has been added, the release should increment to 1.1.0. If a major change has been made to the code base ( ie. a revamp of the UI), the release will be incremented to 2.0.0.

Dev should always remain ahead of Master, unless an emergency hotfix/patch is required on a production environment - if this happens, a new hotifx/patch branch will be created off of master, then merged back into master. The hotfix branch can then be merged back to dev to ensure dev and master never diverge.

![Git Workflow](http://highbridgecreative.com/img/HBC%20Git.png)