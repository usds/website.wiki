# Background

In a situation where the content placed on `usds.gov` through [this process](./publishing-a-release-to-usds.gov) is problematic for some reason, the following steps will change `usds.gov` back to the previously published Release. 

Remember that https://usds.gov/ref.txt can be used to determine what Release is currently on the site.

# Instructions

_Click the `Actions` tab_ near the top of any page in this repository. 

***

Now you will run the action named "Revert to preceding release publication".

<img width="100%" src="https://github.com/usds/website/blob/master/wiki-photos/revert.png" alt="Image of GitHub workflow screen">

_1. Click the action's name_ in the left sidebar.

_2. Click the gray `Run workflow` button_ and a dropdown appears.

_3. Click the green `Run workflow` button_ and the process begins. Do *not* change the Branch setting to anything but `master`.

This will start automation that puts the contents of the second most recently published Release onto `usds.gov`. The process typically takes about 90 seconds.