(This is a work in progress.)

Content additions and changes will make their way to the `master` branch.

These changes are sent to the official `usds.gov` site by creating and publishing a GitHub Release.

# Background

GitHub Releases have two parts.
1. A *tag*, which is a kind of "bookmark" in the history of changes that GitHub tracks. This defines the exact content of the Release. BTW, tags are used for many purposes besides Releases.
2. A set of notes and other metadata about releasing that tag.

This repository is configured so that the contents of a Release are moved to `usds.gov` when the Release is published.

# Instructions

On the right side of the repository's main page, there is a link to existing Releases. IMAGE The URL is [https://github.com/usds/website/releases](https://github.com/usds/website/releases).

Near the top of the Releases page is a `Draft a new release` button. IMAGE (If you don't see the button, double check that you are at the URL that lists Releases; it's easy to click the link for one specific Release instead.)

Click the `Draft a new release` button to get the form shown here. IMAGE

First, you must "choose" a tag. This may be the most confusing part, especially because GitHub's user interface is a bit confusing here. Click the `Choose a tag` button and a dropdown appears. The dropdown shows a list of existing tags, along with a text input. 

Type your new tag name in the dropdown's text box. (More on tag names below). As you type, the page dynamically searches for existing tags that match your input. But in our workflow we don't create the tags ahead of time. When your input is a new name (not used for any existing tags), the text `Create new tag ... on publish` appears below the text input. Click this. You should see a small message `Excellent! This tag will be created from the target when you publish this release`. IMAGES

Enter the Release's title. See Guidance below.

In the large text area, enter a description of the Release. When you have finished, skip a blank line at the bottom of the text, then click the `Generate release notes` button. This expands the description with auto-generated details about the changes that have been made.

Finally, click the green `Publish release` button at the bottom. This will start automation that puts the contents identified by the new Release tag onto usds.gov. The process typically takes about 90 seconds.

# Checking results and automation details

[https://usds.gov/ref.txt](https://usds.gov/ref.txt) displays the tag name for the content that is on the site. When the automation completes, you can refresh this page to see the tag name you created for the newly published Release.

If the new content is problematic, broken, does not render as expected, etc. you can "undo" this process by following THESE INSTRUCTIONS.

You can also check the status by clicking the `Actions` tab near the top of any repo page. IMAGE A history of automation runs is shown. The top item should have your newly published Release's TITLE/TAG. A green checkmark indicates successful completion. OTHERS

Diagnosing and troubleshooting automation problems is beyond the scope of this document.

# Guidelines
