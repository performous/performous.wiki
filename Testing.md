# For Testers
Since release 1.2 every PR now gets build on _Github Actions_ and results in a downloadable zip file if all is building alright. So if you want to try out a PR just download the zip, extract it and run the file for your system. Within the PR it should be stated what has changed so you know what to test.

Each artifact is available for 90 days and then will expire as stated in the comment.

The developers will add labels to the PR's if it's in need of testing.

# For Developers

Usually not every developer has all by Performous supported platforms for compiling and testing available. But developers can use the CI for compiling the sources on all platforms.

1. Create a PR as _Draft Pull Request_, set yourself as assignee and add label: _In Progress_
2. Every push will start the CI.
3. Once your feature is finished youre free to download any of the produced binaries, unzip it and run it.
4. If the PR is ready for testing add the label: _needs testing_
5. If the PR has come through your testing add the label: _needs review_
6. If an open issue is linked also add a label there: _fix committed_

Developers should do so if they want to test compatibility between OS'ses.

**Not everyone has the permission to set labels. In this case ask for help on [discord](https://discord.gg/NS3m3ad).**

# Artifacts

Also if not all builds are successful one can download the artifacts of the successful parts. Go the the actions and select a workflow run. At the bottom of this page all available artifacts are listed and can be downloaded.

This enables you to download only selected platforms.

