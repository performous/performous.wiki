**Note:** While these versions contain new features and/or bug fixes compared to the official releases, they are works-in-progress. Our bleeding edge code is generally quite stable, but sometimes new problems arise. These builds are provided so you can help us find those bugs so that we can squeeze them.

# Windows testing versions

There are currently no nightly Windows builds available.

# Ubuntu PPA 

We have a [Launchpad PPA] where .deb binary packages are being built from git for both i386 and amd64 architectures. You can add the repository to your software sources and install the package by issuing the following command:

    $ sudo add-apt-repository ppa:performous-team/daily && sudo apt-get update && sudo apt-get install performous

We currently support Trusty (14.04), Vivid (15.04), Wily (15.10) and Xenial (16.04).

**WARNING:** Users of Trusty should also add ppa:tobix/epoxy or Performous will just crash.

[Launchpad PPA]: https://launchpad.net/~performous-team/+archive/ubuntu/daily 

# Mac OS X

We currently don't have an automated build system for OS X, sorry.

# Other systems

Would you like to contribute with packages for other operating systems / distributions? Feel free to add links here. Even better if you have a way of building and uploading the binaries in an automated way periodically.