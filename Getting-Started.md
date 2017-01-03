## Contents
1. <a href="#binaries">Getting WAIL </a>
2. <a href="#running">Running WAIL</a>

## Getting WAIL

<a name="binaries"/>
### Distribution

WAIL is distributed through the projects github [releases page](https://github.com/N0taN3rd/wail/releases).<br>
Every time a new version of WAIL is released, application executables will be provided there.<br>

### Supported Operating Systems

WAIL supports the three major operating systems.<br>

* OS X: dmg installer or a portable .app
* Linux: compiled binary, debian packages coming soon
* Windows: exec

For the *Linux and Windows users* WAIL relies on the directory structure
the application is distributed in. To make using the application easier create a shortcut to the application binary if you're a Windows user or an [desktop entry](https://wiki.archlinux.org/index.php/Desktop_entries) for the Linux users.

Dockerized version coming soon.

<a name="running"/>
## Running WAIL

Running the application is as simple as double clicking on the binary. <br>
When the application is run for the first time, an automated setup screen will appear.
This screen checks to see how much bootstrapping is necessary and performs steps to setup WAIL.<br>
On subsequent launches, WAIL displays a simpler loading screen that uses the time it is visible to ensure that Heritrix and OpenWayback are running.

If you are an *OS X user* and *do not have Java* installed, WAIL will guide you through the process of how to install it. This is due to Apple's requirements for Java on its operating system. Heritrix and OpenWayback required Java to run. For all other supported operating systems, a build of the [OpenJDK](http://openjdk.java.net/) is packaged with the application.
