Our development process has a Feature->Master->Release flow that is enforced through pipeline checks.

![image](https://user-images.githubusercontent.com/3955187/102612963-8bf9ed00-40e6-11eb-9bf3-b65190c30756.png)

This process has 3 parts:
- Feature branches for working on new functionality
- A master branch that contains the most up to date stable changes
- A release branch for creating periodic GitHub releases.

Adding new functionality follows these steps:

1. Create a monthly milestone that has a general concept we would like to reach.
2. Create an issue in the appropriate column of our [Kanban board](https://github.com/maxrchung/S2VX/projects/1).
3. Flesh out the issue description with a proper "As a [certain person], I want to [do something], so that [we get a certain result]." structure. Provide additional notes or references in the issue description if applicable.
4. If applicable, add the issue to a milestone.
5. Create a feature branch that is branched off of master with the same name as the issue. Name the branch a reasonably short title. Change the issue title if you have to.
6. Make changes and push to the feature branch.
7. When ready, create a pull request from the feature branch to master.
8. Add "Closed #[Issue name]" in the pull request description.
9. Add a feature or bug label to the pull request depending if, respectively, the change is adding new functionality or fixing existing functionality.
10. Get 2 approvals from the other developers.
11. Merge change into master.
12. Verify that the feature branch is deleted.

Periodically, we want to create a GitHub release that contains an updated S2VX executable and release notes detailing what's happened since the last release. Typically this would happen after a milestone is finished, but we may have to make intermittent releases to address bugs. To create a new release:

1. Create an issue in the appropriate column of our [Kanban board](https://github.com/maxrchung/S2VX/projects/1).
2. Flesh out the issue description with a proper "As a [certain person], I want to [do something], so that [we get a certain result]." structure. Provide additional notes or references in the issue description if applicable.
3. If applicable, add the issue to a milestone.
4. Create a pull request from master to the release branch.
5. Add "Closed #[Issue name]" in the pull request description.
6. Add a major, minor, or patch label to increment the appropriate [Semantic Version](https://semver.org/). In our case, a major change represents a breaking change to the story file format, a minor change represents a 
10. Get 2 approvals from the other developers.

When we're ready to release a build to GitHub, we start a pull request into release from master. This pull request has a special pipeline that requires a major, minor, or patch label to be added to the PR. The label is necessary to increment the proper [Semantic Versioning](https://semver.org/) of our release. Once the master to release PR has a proper label, is approved, and merged, a release pipeline runs that does a number of things:

1. Builds a zip that contains a win-x64 executable of S2VX and the sample Stories folder
2. Generates release notes with [Release Drafter](https://github.com/release-drafter/release-drafter) from accumulated pull request titles since the last release
3. Publishes a new GitHub release that contains the source code, game zip, and the releases notes to this location: https://github.com/maxrchung/S2VX/releases

Note that there is just a single reused release branch. We don't need to create a new release branch for each release. Also, we should never be making feature branches off of release or merging release back to master. In this flow, all bug, hotfix, new changes must go through master first and then to the release branch. There is a pipeline workflow (validate-pull-requests) that verifies that a pull request meets these requirements.