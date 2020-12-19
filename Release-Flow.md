I'm planning to change our Git structure just a bit so that we can incorporate a release process through branching:

![image](https://user-images.githubusercontent.com/3955187/102612963-8bf9ed00-40e6-11eb-9bf3-b65190c30756.png)

This is pretty much exactly what we're doing now, just with an extra release branch added to handle periodic releases. This system has 3 parts: 
 feature branches, a master branch, and a release branch. Feature branches are for working on new code/bug fixes, master contains the most up to date stable changes, and release is for explicitly creating a release to publish on GitHub.

When a new feature needs to be implemented, we, same as before, work in a new feature branch that is branched off of master. When we're finished with a change, we merge back into master after passing our continuous integration pipeline and reviews.

When we're ready to release a build to GitHub, we start a pull request into release from master. This pull request has a special pipeline that requires a major, minor, or patch label to be added to the PR. The label is necessary to increment the proper [Semantic Versioning](https://semver.org/) of our release. Once the master to release PR has a proper label, is approved, and merged, a release pipeline runs that does a number of things:

1. Builds a zip that contains a win-x64 executable of S2VX and the sample Stories folder
2. Generates release notes with [Release Drafter](https://github.com/release-drafter/release-drafter) from accumulated pull request titles since the last release
3. Publishes a new GitHub release that contains the source code, game zip, and the releases notes to this location: https://github.com/maxrchung/S2VX/releases

Note that there is just a single reused release branch. We don't need to create a new release branch for each release. Also, we should never be making feature branches off of release or merging release back to master. In this flow, all bug, hotfix, new changes must go through master first and then to the release branch. There is a pipeline workflow (validate-pull-requests) that verifies that a pull request meets these requirements.