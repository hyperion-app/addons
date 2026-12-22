# Hyperion add-ons

This is the catalog that [Hyperion](https://github.com/hyperion-app/Hyperion) shows on its Add-ons page. Every add-on here has been read and tested by hand, so Hyperion marks it "Verified" and lets it use the internet if it asks for that.

* [How to write an add-on](https://github.com/hyperion-app/Hyperion/blob/main/docs/addons.md)
* [How to submit one](#submitting-an-add-on)

You don't need the catalog to share an add-on. Add the topic `hyperion-addon` to your repository, and it will show up in [the list of all add-ons](https://github.com/topics/hyperion-addon). Anyone can install a `.hyperion` file by opening it.

## Submitting an add-on

Open an issue with the [submission form](https://github.com/hyperion-app/addons/issues/new?template=submit.yml). You need:

* a public repository with the source code;
* a license that lets the add-on be shared from here;
* a release with the built `.hyperion` file.

To publish a new version, open the same form again.

## What to expect

One person checks submissions in their free time. There is no promised date: it usually takes up to a few weeks. Please don't ask when it will be done.

Not everything gets in. An add-on can be turned down even if it follows every rule below, and there may not be a detailed explanation. You can still share it as a file.

Every new version is checked again before it appears in the catalog. The previous one stays available in the meantime.

## What is checked

* The add-on does what its description says, and nothing else.
* It asks only for the permissions and servers it needs.
* It says plainly what it sends to the internet and why.
* The code is readable: not minified, not obfuscated, and it matches the `.hyperion` file.
* It survives errors and doesn't load the computer when it has nothing to do.
* The name, description and icon are your own and don't pass for Hyperion, Spotify or another add-on.

## What is not accepted

* Blocking ads, unlocking Premium features, or getting around regional and other limits.
* Downloading music or saving it to files.
* Faking plays, followers or likes, and any mass actions on the account.
* Collecting data about people, ads, trackers and mining.
* Asking for passwords, keys or codes from Spotify.
* Code or settings loaded from the internet that change what the add-on does.
* Anything illegal, or made to insult or deceive people.

An add-on that breaks these rules after it was accepted is removed from the catalog.

## Reporting a problem

If something is wrong with an add-on, write to its author first. If it does something harmful, [open an issue here](https://github.com/hyperion-app/addons/issues/new).
