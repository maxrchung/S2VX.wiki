I'm planning to change our Git structure to something similar to Git Flow:

![](https://wac-cdn.atlassian.com/dam/jcr:b5259cce-6245-49f2-b89b-9871f9ee3fa4/03%20(2).svg?cdnVersion=1379)

I think this is pretty similar to what we're doing now, just with an extra branch added to handle periodic releases. This system has 3 primary parts: master, development, and feature branches. Master is for releases, development contains the most up to date stable changes, and feature branches are for working on new code.

When a new feature needs to be implemented, we, same as before, work in a localized feature branch. The difference is that instead of branching the feature branch off of master, we branch off of development. When we're finished with a change, we merge back into development, after passing our continuous integration pipeline and reviews.

When we're ready to release a build, we start a pull request from development into master. This pull request has a special pipeline that requires a major, minor, or patch label to be added to the PR. The label is necessary to increment the proper [Semantic Versioning](https://semver.org/) of our release. Once the dev to master PR has a proper label, is approved, and merged, a release pipeline runs that does a number of things:

1. Builds a zip that contains a win-x64 executable of S2VX and the sample Stories folder
2. Generates release notes from accumulated pull request titles since the last release, courtesy of [Release Drafter](https://github.com/release-drafter/release-drafter)
3. Publishes a GitHub release that contains the source code, game zip, and the releases notes to this location: https://github.com/maxrchung/S2VX/releases