## Getting Started
Get this repo on your machine: `git clone git@github.com:Dabblr/Concurrent-Document-Editor.git`
### Git Cheat Sheet
#### Create a New Branch
Create a new branch **from `master`** whenever working on a new feature.
```
$ git checkout master
$ git checkout -b my_name/feature_name
```

#### Update Your Branch
To incorporate new changes in `master` to your branch, merge master into your branch:
```
# First, make sure your local copy of the master branch is up to date
$ git checkout master
$ git pull
# Then, merge it into your branch
$ git checkout my_name/feature_name
$ git merge master
```

#### Merge to `master`
**NOTE**: First, make sure you've updated your branch with the latest master (see previous section).

Open a PR to present your changes with a brief description as necessary. Approvals are always good, but no necessary: merge if no one has time to take a look. Use the big green button on the PR page.
