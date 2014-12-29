Would you like to drive the future of document editing on Firefox OS? Get coding by following a few easy steps!

# Before you begin
## Get your own repo
It's time to make your own working mirror of the Firetext repository. To do this, click [Fork](https://github.com/codexa/firetext/fork).

After forking the repository, clone it to your local machine by running the following in a terminal/command line:
<br>`$ git clone --recursive https://github.com/<YOUR-USERNAME>/firetext`
<br>`$ cd firetext`

If you forgot the `--recursive` flag above, run:
<br>`$ git submodule update --init --recursive`

Finally, add create a new remote that points to the base repository by running:
<br>`$ git remote add base https://github.com/codexa/firetext.git`

With this set up, you can fetch new commits from the base repository by running:
<br>`$ git pull base <BRANCH>`

## Set up a development environment
### Using a Device _(recommended)_
If you have a Firefox OS device, you can push Firetext to it by using the Firefox WebIDE. Mozilla has detailed instructions for how to do this on [their wiki page](https://developer.mozilla.org/docs/Tools/WebIDE#Connecting_a_Firefox_OS_device).

This is the best option because there are some APIs that one cannot use without a device.

### Using a Simulator
Mozilla has provided a simulator for the Firefox OS platform. Details can be found [here](https://developer.mozilla.org/docs/Tools/WebIDE#Adding_a_Simulator).

**Note:** Mozilla currently has [a bug](https://bugzilla.mozilla.org/show_bug.cgi?id=996619) that prevents DeviceStorage from working properly on a Simulator ([issue #177](https://github.com/codexa/firetext/issues/177)). To bypass this issue, you can follow the following steps:
- Navigate to ````about:support```` in Firefox.
- In the **Application Basics** section, click the button next to **Profile Folder**.
- A file browser window will appear. Navigate to ````extensions/fxos_{version}_simulator@mozilla.org/profile````.
- Create a ````fake-sdcard```` directory, and place a text file into it. 

### Using Firefox Nightly
You can test Firetext in Firefox Nightly (available [here](https://nightly.mozilla.org/)). Currently, Firetext must be run from a server (so that it has an origin).

Suggested software for running a web server locally:
<br>Linux - [LAMP](http://lamphowto.com/)
<br>Mac, Windows - [MAMP](http://www.mamp.info)

# How to contribute
## Find an issue
We have many features to be implemented, and bugs to be fixed. A complete list is available on our [GitHub issues](https://github.com/codexa/firetext/issues).

You can also find important issues at our [Issue labels](https://github.com/codexa/firetext/wiki/Issue-labels) page.

## Fix an issue
Once you have decided on an issue to fix, create a new branch, such as `issue-1`, in your local repo:
<br>`$ git branch <BRANCHNAME>`
<br>`$ git checkout <BRANCHNAME>`
<br>`$ git pull base develop`

You are now ready to hack. Good luck!

**Note:** As always, if you need assistance, please tag [@joshua-s](https://github.com/joshua-s) in a comment. 

## Submit your changes
Your code is ready for the limelight. It is time to merge it back into the base repository.

First, make sure your changes have been committed.  To do that from the Terminal or Command Line, run `$ git add --a` to include all files in the commit, or `$ git add <FILEPATH>` to include an individual file in the commit.

Double-check that the correct files will be included:
<br>`$ git status`

If everything looks okay, then go ahead and commit the files:
<br>`$ git commit -m "<MESSAGE>"`

Now, push the commit to your fork:
<br>`$ git push origin <BRANCHNAME>`

Create a new pull request to [codexa/firetext](https://github.com/codexa/firetext) by following [GitHub's help article](https://help.github.com/articles/using-pull-requests/).

The request will be reviewed as soon as possible, and you may be asked to make changes to the code. If changes are needed, you can update the pull request by committing and pushing changes to your fork. Once review is complete, your code will be merged into the base repository!