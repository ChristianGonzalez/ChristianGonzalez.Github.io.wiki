![](https://www.atlassian.com/dam/jcr:e3bd4199-27ac-4bac-a5d2-3ff0fdb112d3/01.svg)

> This [Gitflow Workflow](http://nvie.com/posts/a-successful-git-branching-model/) is derived from Jonathan's work, which is serived from Vincent Driessen at [nvie](http://nvie.com/) and the [Atlassian comparing workflows guide](https://www.atlassian.com/git/tutorials/comparing-workflows).

The Gitflow Workflow defines a strict branching model designed around the project release, this provides a robust framework for managing larger projects.

This workflow assigns very specific roles to different branches and defines how and when they should interact. In addition to feature branches, it uses individual branches for preparing, maintaining, and recording releases. You also get to leverage the benefits of: pull requests, isolated experiments, and more efficient collaboration.

## How It Works

### Historical Branches
Instead of a single `master` branch, this workflow uses two branches to record the history of the project. The `master` branch stores the official release history, and the develop (`dev`) branch serves as an integration branch for features. It's also convenient to tag all commits in the `master` branch with a version number.

![](https://www.atlassian.com/dam/jcr:2e2315b0-d79a-403f-a981-4cb94599df1f/02.svg)

The rest of this workflow revolves around the distinction between these two branches.

### Feature Branches
Each new feature should reside in its own branch, which can be pushed to the central repository for backup/collaboration. But, instead of branching off of `master`, feature branches use `dev` as their parent branch. When a feature is complete, it gets merged back into `dev`. Features should never interact directly with `master`.

### Release Branches
![](https://www.atlassian.com/dam/jcr:3555a856-675e-453a-b49d-ba60667809e1/04.svg)
Once `dev` has acquired enough features for a release (or a predetermined release date is approaching), you fork a release branch off of `dev`. Creating this branch starts the next release cycle, so no new features can be added after this point—only bug fixes, documentation generation, and other release-oriented tasks should go in this branch. Once it's ready to ship, the release gets merged into `master` and tagged with a version number. In addition, it should be merged back into `dev`, which may have progressed since the release was initiated.

Using a dedicated branch to prepare releases makes it possible for one team to polish the current release while another team continues working on features for the next release. It also creates well-defined phases of development (e.g., it's easy to say, “this week we're preparing for version 4.0” and to actually see it in the structure of the repository).

Common conventions:
- branch off: `dev`
- merge into: `master`
- naming convention: `release-<VERSION>`

### Maintenance Branches
![](https://www.atlassian.com/dam/jcr:21cf772d-2ba5-4686-8259-fcd6fd2311df/05.svg)
Maintenance or “hotfix” branches are used to quickly patch production releases. This is the only branch that should fork directly off of `master`. As soon as the fix is complete, it should be merged into both `master` and `dev` (or the current release branch), and `master` should be tagged with an updated version number.

Having a dedicated line of development for bug fixes lets the team address issues without interrupting the rest of the workflow or waiting for the next release cycle. You can think of maintenance branches as ad hoc release branches that work directly with `master`.

## Example
The example below demonstrates how this workflow can be used to manage a single release cycle.

### Create a develop branch
![](https://www.atlassian.com/dam/jcr:c6c897ed-3b07-48a0-a78d-c62c0caebc50/06.svg)
The first step is to complement the default `master` with a develop branch. A simple way to do this is for one developer to create an empty `dev` branch locally and push it to the server:

```
git branch dev
git push -u origin dev
```

This branch will contain the complete history of the project, whereas `master` will contain an abridged version. Other developers should now clone the central repository and create a tracking branch for `dev`:

```
git clone ssh://user@host/path/to/repo.git
git checkout -b develop origin/develop
```

Everybody now has a local copy of the historical branches set up.

### Starting new features
![](https://www.atlassian.com/dam/jcr:57829b6b-1e6d-40ea-a15a-1a2fe6bf80f6/07.svg)
Our example starts with part of the team working on separate features. They need to create separate branches for their respective features. Instead of basing it on `master`, they should both base their feature branches on `dev`:

```
git checkout -b some-feature dev
```
 
They add commits to the feature branch in the usual fashion: edit, stage, commit:

```
git status
git add <some-file>
git commit
```
 
### A member finishes their feature
![](https://www.atlassian.com/dam/jcr:c711253f-b07c-4800-b85a-8629316d1500/08.svg)
After adding a few commits, A team member decides their feature is ready. This would be an appropriate time to open a **pull request** asking to merge their feature into `dev`. Note that features should never be merged directly into `master`.

### Pull Requests
When a feature is complete, create a pull request on GitHub so other team members can review the changes. When submitting a PR, make sure to add a detailed description of what changed and what other team members should do to test the feature.
> I say that, in general, when at least one of us approves a PR, we can merge it in. - Jonathan

### Preparing for release
![](https://www.atlassian.com/dam/jcr:f73e8e55-1141-4111-a2b7-ad4290dfc174/09.svg)
While a team member is still working on their feature, another team member starts to prepare the first official release of the project. Like feature development, they use a new branch to encapsulate the release preparations. This step is also where the release’s version number is established:

```
git checkout -b release-0.1 dev
```

This branch is a place to clean up the release, test everything, update the documentation, and do any other kind of preparation for the upcoming release. It’s like a feature branch dedicated to polishing the release.

As soon as that team member creates this branch and pushes it to the central repository, the release is feature-frozen. Any functionality that isn’t already in `dev` is postponed until the next release cycle.

### Finishing the release
![](https://www.atlassian.com/dam/jcr:7b1b52d5-1acc-4e6c-b1fe-fc7a1e7ee63c/10.svg)
Once the release is ready to ship, the team member merges it into `master` and `dev`, then deletes the release branch. It’s important to merge back into `dev` because critical updates may have been added to the release branch and they need to be accessible to new features. Again, for code review, this would be an ideal place for a pull request.

```
git checkout master
git merge release-0.1
git push
git checkout dev
git merge release-0.1
git push
git branch -d release-0.1
```

Release branches act as a buffer between feature development (`dev`) and public releases (`master`). Whenever you merge something into `master`, you should tag the commit for easy reference:

> I've discovered that it's easier to tag releases directly on GitHub; so I suggest we do that instead - Jonathan

```
git tag -a 0.1 -m "Initial public release" master
git push --tags
```

Git comes with several hooks, which are scripts that execute whenever a particular event occurs within a repository. It’s possible to configure a hook to automatically build a public release whenever you push the master branch to the central repository or push a tag.

### End-user discovers a bug
![](https://www.atlassian.com/dam/jcr:2dcfd391-bd73-459d-85e4-d46f7de26779/11.svg)
After shipping the release, the team member goes back to developing features for the next release with their team. That is, until an end-user opens a ticket complaining about a bug in the current release. To address the bug, a team member creates a maintenance branch off of `master`, fixes the issue with as many commits as necessary, then merges it directly back into `master`.

```
git checkout -b issue-#001 master
# Fix the bug
git checkout master
git merge issue-#001
git push
```

Like release branches, maintenance branches contain important updates that need to be included in `dev`, so the team member needs to perform that merge as well. Then, they're free to delete the branch:

```
git checkout dev
git merge issue-#001
git push
git branch -d issue-#001
```