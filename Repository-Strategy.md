**Please stick to these guidelines. Rogue commits will not be rejected.**

## Preventing Time Consuming Merge-Conflicts

To prevent time consuming merge-conflicts we'll have to prevent creation of unnecessary feature branches.
So if you work is related to another feature, consider pulling in that feature and working on it at the same time. This will allow us to sniff out conflicts in the early stage where conflicts are resolved without time loss.

[Source: Read up on this git strategy](http://nvie.com/posts/a-successful-git-branching-model/)

## Main Git Branches

We'll have two infinite lifetime git branches. These branches should not hold any commits, only merges from other branches.

### Master
This is origin/master, this should always reflect production ready, well tested and documented code.

### Develop
This is our development branch, our latest integration branch, when this branch has stable code it can be merged with 'master'.

**PLEASE REFRAIN FROM MERGING WITH THESE MAIN BRANCHES WITHOUT CONSULTING THE LEAD DEVELOPER(S)**

## Supporting Git Branches

These branches all have finite lifetime.

### Feature

- these branches are for development of new features
- **must branch off from 'develop'**
- **must merge back into 'develop'**
- naming convention 'ft-_<your-feature-name_>'
- creating a feature branch 
  - `git checkout -b ft-myfeature develop`
- merging a feature branch
  - switch to develop branch first
    - `git checkout develop`
  - merge feature into develop
    - `git merge --no-ff ft-myfeature` (--no--ff flag prevents feature branch existence loss)
  - delete feature branch
    - `git branch -d ft-myfeature`
  - push changes to repo
    - `git push origin develop`

### Release Branch

This is the branch where we'll prepare for releases.

- must branch off from 'develop'
- must merge into 'develop' and 'master'
- naming convention 'rs-_<version-number>_'
- creating a release branch
  - `git checkout -b rs-1.2 develop`
- merging with 'master' and 'develop'
  - switch to master
    - `git checkout master`
  - merge with master
    - `git merge --no-ff rs-1.2`
  - tag master with releasenr
    - `git tag -a 1.2`
  - switch to develop
    - `git checkout develop`
  - merge with develop
    - `git merge --no-ff rs-1.2`
  - delete release branch
    - `git branch -d rs-1.2`

### Hotfixes

Branch for hotfix on master.

- must branch of from 'master'
- must merge into 'master' and 'develop'
- naming convention 'hf-_<current-version-number + 0.0.1>_'
- create hotfix branch
  - `git checkout -b hf-1.2.1 master`
- merging with 'master' and 'develop'
  - switch to master
    - `git checkout master`
  - merge with master
    - `git merge --no-ff hf-1.2.1`
  - tag master with releasenr
    - `git tag -a 1.2.1`
  - switch to develop
    - `git checkout develop`
  - merge with develop
    - `git merge --no-ff hf-1.2.1`
  - delete release branch
    - `git branch -d hf-1.2.1`

