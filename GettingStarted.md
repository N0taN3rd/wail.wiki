## Contents
1. <a href="binaries">Getting WAIL </a>
2. <a href="running">Running WAIL</a>
3. <a href="using">Using WAIL</a>

<a name="#binaries">
## Getting WAIL
### Distribution
WAIL is distrubted through the projects github releases [page](https://github.com/N0taN3rd/wail/releases).<br>
Every time a new version of WAIL is released, application executables will be provided there.<br>
### Supported Operating Systems
WAIL supports the three major operating systems.<br>
* Mac OS: dmg installer or a portable .app
* Linux: compiled binary, debian packages coming soon
* Windows: exec

It must be noted for the **Linux and Windows users ** WAIL relies on the directory structure
the application is distrubted in. To make using the application easier create a shortcut to the application binary if your a Windows user or an [desktop entry](https://wiki.archlinux.org/index.php/Desktop_entries) for the Linux users.

Dockerized version coming soon.

<a name="#running">
## Running WAIL
Running the application is as simple as clicking on the binary. <br>
When the application is run for the first time, an automated setup screen will apear.
This screen happens only once and is neccessary as WAIL checks to see how much bootstraping is neccessary and does the neccessary steps in that process.<br>
For any other consecutive launches of WAIL a simpler loading screen appears in which WAIL uses  the time it is visible to ensure that Heritrix and OpenWayback are running.

If you are **Mac OS user** and **do not have Java** installed WAIL will guide you through the process of how to install it. This due Apples requirements for Java on its operating system. For all other supported operating sytems a build of the [OpenJDK](http://openjdk.java.net/) is packaged with the application.

<a name="using">
## Using Wail

### WAIL Screen
[[images/frontpage.png]]
