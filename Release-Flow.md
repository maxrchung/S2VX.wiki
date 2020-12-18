I'm planning to change our Git structure so that we can incorporate a release process through branching.

This is pretty much exactly what we're doing now, just with an extra branch added to handle periodic releases. This system has 3 primary parts: 
 feature branches, a master branch, and a release branch. Feature branches are for working on new code, master contains the most up to date stable changes, and release is for creating a release.

When a new feature needs to be implemented, we, same as before, work in a new feature branch that is branched off of master. When we're finished with a change, we merge back into master, after passing our continuous integration pipeline and reviews.

When we're ready to release a build, we start a pull request from master into release. This pull request has a special pipeline that requires a major, minor, or patch label to be added to the PR. The label is necessary to increment the proper [Semantic Versioning](https://semver.org/) of our release. Once the master to release PR has a proper label, is approved, and merged, a release pipeline runs that does a number of things:

1. Builds a zip that contains a win-x64 executable of S2VX and the sample Stories folder
2. Generates release notes from accumulated pull request titles since the last release, courtesy of [Release Drafter](https://github.com/release-drafter/release-drafter)
3. Publishes a GitHub release that contains the source code, game zip, and the releases notes to this location: https://github.com/maxrchung/S2VX/releases