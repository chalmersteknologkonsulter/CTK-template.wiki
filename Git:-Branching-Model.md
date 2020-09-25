# Table of Contents
* [Introduction](#introduction)
* [Main Branches](#main-branches)
	* [Master](#master)
	* [Develop](#develop)
* [Supporting Branches](#supporting-branches)
	* [Development](#development)
		* [Feature](#feature)
		* [Bugfix](#bugfix)
	* [Production](#production)
		* [Release](#release)
		* [Hotfix](#hotfix)
***
# Introduction
The branching model for CTK-IT repositories is heavily inspired by the Gitflow model with small additions to branches and merging practices. The emphasis is put on the use of Github's Issue Tracker and Pull Requests as quality control and review measures. 

<a href="https://github.com/chalmersteknologkonsulter/CTK-template/blob/develop/docs/wiki/git/img/mis-git-model.jpg" target="_blank"><img src="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-model.jpg" width="497" height="604"></a>

# Main branches
The CTK-template repository holds two main branches with an infinite lifetime.

<a href="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-develop-master.jpg" target="_blank"><img src="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-develop-master.jpg" width="320" height="482"></a>
***
### Master
<kbd>origin/master</kbd>

This is the main branch where the source code of HEAD always reflects a production-ready state. Hence, it is often referred to as the "production" branch.
***
### Develop
<kbd>origin/develop</kbd>

This is the main branch where the source code of HEAD always reflects a state with the latest delivered development changes for the next release. Some would call this the “integration branch”. For the purposes of integration control, this branch is set as the default branch of the repository.
***
# Supporting Branches
Next, to the main branches master and develop, our development model uses a variety of branches to aid parallel development between team members, ease tracking of features, bugfixes, prepare for production releases and to assist in quickly fixing live production problems. Unlike the main branches, these branches always have a limited lifetime, since they will be removed eventually. The branches are separated into two categories: development and production branches.

## Development
These branches are considered to be the main working branches to be used in the development environment, incorporating new features or bugfixes that need to be implemented until the next release. These branches can only be created out of and integrated into develop branch. All integrations from prepared branches are to be done by pushing the ready version to the remote (origin) repository and integrated using Pull Requests.
***
### Feature
<kbd>origin/feature/xxx-#</kbd>  

Feature branches (or sometimes called topic branches) are used to develop new features for the upcoming or a distant future release. When starting development of a feature, the target release in which this feature will be incorporated may well be unknown at that point. The essence of a feature branch is that it exists as long as the feature is in development, but will eventually be merged back into develop (to definitely add the new feature to the upcoming release) or discarded (in case of a disappointing experiment).

<a href="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-feature.jpg" target="_blank"><img src="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-feature.jpg" width="160" height="428"></a>  

| Conventions  | Rules                                                                                     |
| -----------: |:-----------------------------------------------------------------------------------------:|
| Branch off   | <kbd>develop</kbd>                                                                        |
| Merge into   | <kbd>develop</kbd>                                                                        |
| Naming       | `feature/xxx-#`                                                                           |
| xxx-         | <kbd>app-</kbd><br><kbd>frontend-</kbd><br><kbd>backend-</kbd>                            |
| #            | # in the [tracker](https://github.com/chalmersteknologkonsulter/MIS/issues)               |
| Examples     | <kbd>feature/app-0</kbd><br><kbd>feature/frontend-0</kbd><br><kbd>feature/backend-0</kbd> |
***
### Bugfix  
<kbd>origin/bugfix/xxx-#</kbd>  

Bugfix branches are similar to feature branches in that they are work with the develop branch. They appear when an issue is identified in the development environment and needs to be fixed before the next release.

<a href="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-bugfix.jpg" target="_blank"><img src="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-bugfix.jpg" width="160" height="428"></a>  

| Conventions  | Rules                                                                                  |
| -----------: |:--------------------------------------------------------------------------------------:|
| Branch off   | <kbd>develop</kbd>                                                                     |
| Merge into   | <kbd>develop</kbd>                                                                     |
| Naming       | `bugfix/xxx-#`                                                                         |
| xxx-         | <kbd>app-</kbd><br><kbd>frontend-</kbd><br><kbd>backend-</kbd>                         |
| #            | # in the [tracker](https://github.com/chalmersteknologkonsulter/MIS/issues)            |
| Examples     | <kbd>bugfix/app-0</kbd><br><kbd>bugfix/frontend-0</kbd><br><kbd>bugfix/backend-0</kbd> |
***
## Production
These branches are considered to be release ready branches meant to bridge issue and releases between the [development](#develop) and [production](#master) branches.
***
### Release
<kbd>origin/release/#</kbd>  

Release branches support preparation of a new production release. They allow for last-minute dotting of i’s and crossing t’s. Furthermore, they allow for minor bug fixes and preparing meta-data for a release (version number, build dates, etc.). By doing all of this work on a release branch, the develop branch is cleared to receive features for the next big release.

The key moment to branch off a new release branch from develop is when develop (almost) reflects the desired state of the new release. At least all features that are targeted for the release-to-be-built must be merged in to develop at this point in time. All features targeted at future releases may not—they must wait until after the release branch is branched off.

It is exactly at the start of a release branch that the upcoming release gets assigned a version number—not any earlier. Up until that moment, the develop branch reflected changes for the “next release”, but it is unclear whether that “next release” will eventually become 0.3 or 1.0, until the release branch is started. That decision is made on the start of the release branch and is carried out by the project’s rules on version number bumping.

<a href="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-release.jpg" target="_blank"><img src="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-release.jpg" width="458" height="514"></a>  

| Conventions  | Rules                                                                      |
| -----------: |:--------------------------------------------------------------------------:|
| Branch off   | <kbd>develop</kbd>                                                         |
| Merge into   | <kbd>develop</kbd><br><kbd>master</kbd>                                    |
| Branch name  | `release/#`                                                                |
| #            | # in the [tracker](https://github.com/chalmersteknologkonsulter/MIS/issues)|
| Examples     | <kbd>release/0</kbd>                                                       |
***
### Hotfix
<kbd>origin/hotfix/#</kbd>  

Hotfix branches are very much like release branches in that they are also meant to prepare for a new production release, albeit unplanned. They arise from the necessity to act immediately upon an undesired state of a live production version. When a critical bug in a production version must be resolved immediately, a hotfix branch may be branched off from the corresponding tag on the master branch that marks the production version.

The essence is that work of team members (on the develop branch) can continue, while another person is preparing a quick production fix.

<a href="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-hotfix.jpg" target="_blank"><img src="https://github.com/chalmersteknologkonsulter/MIS/blob/develop/docs/wiki/git/img/mis-git-hotfix.jpg" width="380" height="511"></a>  


| Conventions  | Rules                                                                      |
| -----------: |:--------------------------------------------------------------------------:|
| Branch off   | <kbd>master</kbd>                                                          |
| Merge into   | <kbd>develop</kbd><br><kbd>master</kbd>                                    |
| Branch name  | `hotfix/#`                                                                 |
| #            | # in the [tracker](https://github.com/chalmersteknologkonsulter/MIS/issues)|
| Examples     | <kbd>hotfix/0</kbd>                                                        |