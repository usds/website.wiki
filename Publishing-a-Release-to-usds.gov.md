(This is a work in progress.)

Content additions and changes will make their way to the `master` branch.

These changes are sent to the official `usds.gov` site by creating and publishing a GitHub Release.

# Background

GitHub Releases have two parts.
1. A *tag*, which is a kind of "bookmark" in the history of changes that GitHub tracks. This defines the exact content of the Release. BTW, tags are used for many purposes besides Releases.
2. A set of notes and other metadata about releasing that tag.

This repository is configured so that the contents of a Release are moved to `usds.gov` when the Release is published.

# Instructions

On the right side of the repository's main page, _click the link_ to existing Releases. (The URL is [https://github.com/usds/website/releases](https://github.com/usds/website/releases)).

<img alt="Repo main page highlighting link to Releases" src="https://github.com/usds/website/blob/master/wiki-photos/releases-summary.png" width="20%">

***

_Click the button_ labelled `Draft a new release`. (If you don't see the button, double check that you are at [https://github.com/usds/website/releases](https://github.com/usds/website/releases); it's easy to click the link for one specific Release instead.)

***

On the new Release page, you must first "choose" a tag. This may be the trickiest part, because GitHub's user interface is a bit confusing here. 

_Click the `Choose a tag` button_ and a dropdown appears. The dropdown shows a list of existing tags, along with a text input. 

<img width="30%" alt="Repo main page highlighting link to Releases" src="https://github.com/usds/website/blob/master/wiki-photos/choose-release-tag.png">

_Type your new tag name in the dropdown's text box._ (See Guidance for more on tag names). As you type, the page dynamically searches for existing tags that match your input. But in our workflow we don't create the tags ahead of time. When your input is a new name (not used for any existing tags), the text at the bottom of the dropdown will change.

_Click the `Create new tag ... on publish` text_ that appears at the bottom of the dropdown. You should see a small message `Excellent! This tag will be created from the target when you publish this release`.

<img alt="Repo main page highlighting link to Releases" src="https://github.com/usds/website/blob/master/wiki-photos/release-details.png" width="20%">

Enter the Release's title. (See Guidance for more on titles.)

In the large text area, enter a description of the Release. When you have finished, skip a blank line at the bottom of the text, then click the `Generate release notes` button. This expands the description with auto-generated details about the changes that have been made.

Finally, click the green `Publish release` button at the bottom. This will start automation that puts the contents identified by the new Release tag onto usds.gov. The process typically takes about 90 seconds.

# Checking results and automation details

[https://usds.gov/ref.txt](https://usds.gov/ref.txt) displays the tag name for the content that is on the site. When the automation completes, you can refresh this page to see the tag name you created for the newly published Release.

If the new content is problematic, broken, does not render as expected, etc. you can "undo" this process by following THESE INSTRUCTIONS.

You can also check the status by clicking the `Actions` tab near the top of any repo page. IMAGE A history of automation runs is shown. The top item should have your newly published Release's TITLE/TAG. A green checkmark indicates successful completion. OTHERS

Diagnosing and troubleshooting automation problems is beyond the scope of this document.

# Guidelines
