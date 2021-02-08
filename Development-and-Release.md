Our development process has a Feature->Master->Release flow that is enforced through pipeline checks.

![image](https://user-images.githubusercontent.com/3955187/102612963-8bf9ed00-40e6-11eb-9bf3-b65190c30756.png)

This process has 3 parts:
1. Feature branches for working on new functionality
2. A master branch that contains the most up to date stable changes
3. A release branch for creating periodic GitHub releases

# New Functionality

Adding new functionality follows these steps:

1. Create a monthly milestone that has a general concept we would like to reach.
2. Create an issue in the appropriate column of our [Kanban board](https://github.com/maxrchung/S2VX/projects/1).
3. Flesh out the issue description with a proper "As a [certain person], I want to [do something], so that [we get a certain result]." structure. Provide additional notes or references in the issue description if applicable.
4. If applicable, add the issue to a milestone.
5. Create a feature branch that is branched off of master with the same name as the issue. Name the branch a reasonably short title. Change the issue title if you have to.
6. Make changes and push to the feature branch.
7. When ready, create a pull request from the feature branch to master.
8. Add "Closes #[Issue number] " in the pull request description. Note the space after the number. Also add any relevant notes that would be useful to a reviewer.
9. Add a feature, bug, or BIGBUG label to the pull request depending if, respectively, the change is adding new functionality, fixing existing functionality, or fixing a catastrophic game crashing issue. These labels are used to categorize changes in the release notes.
10. Get 2 approvals from the other developers.
11. Merge change.
12. Verify that the feature branch is deleted.


# Releases

Periodically, we want to publish a new [GitHub release](https://github.com/maxrchung/S2VX/releases) that contains an updated S2VX executable and release notes detailing what's happened since the last release. Typically this would happen after a milestone is finished, but we may make intermittent releases to fix bugs. To create a new release:

1. Create an issue in the appropriate column of our [Kanban board](https://github.com/maxrchung/S2VX/projects/1).
2. Flesh out the issue description with a proper "As a [certain person], I want to [do something], so that [we get a certain result]." structure. This may not exactly make sense for a release, but it helps provide some context, e.g. if this release is for a milestone or a bug fix.
3. If applicable, add the issue to a milestone.
4. Create a pull request from master to release. The pull request name can be flexible as long as it starts with "Release", e.g. "Release for [some milestone]" or "Release [#.#.#]" or "Release [current date]".
5. Add "Closes #[Issue name]" in the pull request description.  Note that this step is required even though this will not close the issue automatically due to a step in our workflow check [(Github only closes issues when merges target the default branch)](https://stackoverflow.com/questions/14154054/closing-a-github-issue-while-on-a-different-branch).
6. Add a label to increment the appropriate [Semantic Version](https://semver.org/). In our case, a major (breaking) change represents any breaking change, a minor (feature) change represents a backwards compatible feature change, and a patch (bug, BIGBUG) change represents a backwards compatible bug fix. See [Determining Release Version](#Determining-Release-Version) for more details.
7. Get 2 approvals from the other developers.
8. Merge change.
9. After Release has been made, manually close the pull request with a comment to the release page.
![image](https://user-images.githubusercontent.com/12549910/107185989-4ba54580-6998-11eb-9280-3b650f8cde0b.png)
![image](https://user-images.githubusercontent.com/12549910/107184623-cae54a00-6995-11eb-9441-d53db3ad274e.png)

Most of the pull request rules should be enforced by the [validate-pull-requests](https://github.com/maxrchung/S2VX/blob/master/.github/workflows/validate-pull-request.yml) workflow, so if you read and fix the pipeline errors you should be able to resolve any problems.

## Determining Release Version

When we are incrementing the semantic version in a release, we want to clearly define the differences between a major (breaking), minor (feature), and patch (bug, BIGBUG) change. The team will always decide and make a release issue together, so there's always a group discussion before making a type of release. Any edge cases or grey areas will be ironed out in this group discussion. Below are general guidelines we can use to determine what release label to use.
* Major (breaking label) contains any breaking changes. By breaking, we mean if the new version of the game has different `scoring, story format, or gameplay` functionality. Major can also contain minor and patch changes.
* Minor (feature label) only contains non-breaking features and patch changes.
* Patch (bug or BIGBUG label) only contains bug fixes, that is, changes that fixes the application to its intended functionality.

A few examples:
* We add a new kind of note into the story. This is a major change because we modify the story format and change gameplay.
* We change the default value of the Grid Alpha. Since this is a change that affects all existing maps, I would lean towards making this a major change as it could affect visual gameplay. I'd only lower this to a minor or patch if we make a very slight adjustment to change the alpha to our originally intended value.
* We add support for viewing camera commands in the editor. Since this new functionality is a quality of life editor improvement and does not affect gameplay, this would be classified as a minor change.