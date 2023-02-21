# Background

This GitHub repository keeps "base" images-- [snapshots of each page](https://github.com/usds/website/tree/master/cypress/snapshots/base/visual.cy.js) in the site. 

When a pull request (PR) against the `staging` branch is created or updated, [GitHub workflows](https://github.com/usds/website/actions/workflows/visual_tests.yml) automatically compare the base images to "actual" page images generated from the PR. Detailed comparison results are attached to the workflow run, and a summary is written to the PR as a comment. 

By reviewing the results you can be confident that updates did not have unintentional side effects. (For example, some site elements are shared across many, even all, pages.)

Of course, updating the site means that some changes are intentional. To reflect this, you will need to update or "refresh" the base images to record the new normal.

# Instructions

_Click the `Actions` tab_ near the top of any page in this repository. 

***

Now you will run the action named "Visual regression testing".

<img width="100%" src="https://github.com/usds/website/blob/master/wiki-photos/refresh-visuals.png" alt="Image of GitHub workflow screen">

_1. Click the action's name_ in the left sidebar.

_2. Click the gray `Run workflow` button_ and a dropdown appears.

_3. Enter the number_ of the pull request that contains the intentional changes.

_4. Click the green `Run workflow` button_ and the process begins. Do *not* change the Branch setting to anything but `master`.

When the process completes, the pull request you identified will have a new commit that contains updated base images to be used for future comparisons.
