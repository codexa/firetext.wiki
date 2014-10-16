Would you like to drive the future of document editing on Firefox OS? Get started by following a few easy steps!

# Get your own repo
It's time to make your own working mirror of the Firetext repository. To do this, click [Fork](https://github.com/codexa/firetext/fork).

After forking the repository, clone it to your local machine by running the following in a terminal/command line:
<br>`$ git clone https://github.com/<YOUR-USERNAME>/firetext`

Finally, add create a new remote that points to the base repository by running:
<br>`$ git remote add base https://github.com/codexa/firetext.git`

With this set up, you can fetch new commits from the base repository by running:
<br>`$ git pull base <BRANCH>`

# Set up a development environment
## Using a Device _(recommended)_
If you have a Firefox OS device, you can push Firetext to it by using the Firefox WebIDE. Mozilla has detailed instructions for how to do this on [their wiki page](https://developer.mozilla.org/docs/Tools/WebIDE).

This is the best option because there are some APIs that one cannot use without a device.

## Using the Simulator
Mozilla has provided a simulator for testing open web apps on the Firefox OS platform. Details can be found [here](https://developer.mozilla.org/docs/Tools/Firefox_OS_Simulator).

## Using Firefox Nightly
You can test Firetext in Firefox Nightly (available [here](https://nightly.mozilla.org/)). Currently, Firetext must be run from a server (so that it has an origin).

Suggested software for running a web server locally:
<br>Linux - [LAMP](http://lamphowto.com/)
<br>Mac, Windows - [MAMP](http://www.mamp.info)