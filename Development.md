## Contents
1. [Setting Up The Environment](#setting-up-the-environment)
2.  <a href="#dirs">Repository Structure</a>
3.  <a href="#devTools"> Development Tools </a>
4.  <a href="#devScripts"> Scripts </a>
5.  <a href="#runningDev"> Running in Development mode </a>
6.  <a href="#packaging"> Packaging WAIL </a>

# Development

<a name="#devenv"/>
### Setting Up The Environment

WAIL is built using [Electron](http://electron.atom.io/) and [Node.js](https://nodejs.org/en/download).
It is advised to use the same version of Node as packaged with the current version of Electron (as listed on the its [home page](http://electron.atom.io/)).

For any other environment requirements consult the requirments of [node-gyp](https://github.com/nodejs/node-gyp).

<a name="#dirs"/>
### Repository Structure
```
wail
├── archiveIndexes
├── archives
├── build
│   └── icons
├── buildResources
│   ├── linux
│   ├── osx
│   └── winLinux
├── bundledApps
│   ├── heritrix-3.3.0
│   ├── html
│   ├── jwat-tools
│   └── tomcat
├── config
├── src
│   ├── actions
│   ├── background
│   ├── childWindows
│   │   ├── newCrawl
│   │   └── settings
│   ├── componets
│   │   ├── advanced
│   │   │   └── heritrix
│   │   ├── basic
│   │   ├── editor
│   │   ├── informational
│   │   ├── layout
│   │   └── styles
│   ├── constants
│   ├── dispatchers
│   ├── icons
│   │   └── linux
│   ├── loadingScreens
│   │   ├── firstTime
│   │   ├── notFirstTime
│   │   └── shared
│   ├── logger
│   ├── menu
│   ├── settings
│   └── stores
├── support
└── tools
```
Our repository structure seen above shows the layout of the project. We do not include the folders created when building or downloading external tools not included in this repository.

The folders archiveIndexes and archives are required as we use them to store the warc and cdx files in both the development and release versions of wail.

The `build` and `buildResources` directories contain files used when packaging the application.

The `bundledApps` directory contains the versions of Heritrix, Tomcat and OpenWayback used by WAIL.
The `config` directory contains the archive list used by the [MemGator](https://github.com/oduwsdl/memgator) that is included.

The `src` directory contains the WAIL application binary and the sub-directories containing the WAIL application's components.
Please consult [this Stack Overflow post](http://stackoverflow.com/questions/29945230/reactjs-flux-application-directory-structure)
for more information as to why the src tree is structured in this way.

In short, WAIL uses [React](https://facebook.github.io/react/) as its ui-framework and React projects are recommended to use a particular directory structure, which expresses how the app works.
When moving from python to using Electron this style for the project made sense and we recommend that contributors follow this style as well. Along with the directory structure this project uses the [Standard](http://standardjs.com/) style for JavaScript, as it enforces a uniform coding style and convention.

<a name="devTools"/>
### Development Tools

This project uses [Webpack](https://webpack.github.io/) to provide hot reloading to the renderer process of Electron
and bundling of the code for packaging.

[Babel](https://babeljs.io/docs/usage/cli/) is used to allow ES6 compatibility for this project.

We also use [electron-prebuilt](https://github.com/electron-userland/electron-prebuilt) for development and [electron-packager](https://github.com/electron-userland/electron-packager) for packaging WAIL.

Please consult their documentation for more information.

The webpack configurations used are split into three parts:
 1. webpack.config.js:

  The development configuration where we place the entry points to WAIL.

 2. webpack.cofig.production.js:

  The config used when packaging WAIL.

  This file is essentially the same as the development version but in it we use compile time optimizations and minification.

 3. webpack.config.electron.js:

 Used to turn the electron-main-dev file to the one used for production.


<a name="devScripts"/>
### Scripts

If you are unfamiliar with npm or the concept of the package.json please read up on them before continuing on [here](https://docs.npmjs.com/).

To aid in the development process we have provided two shell scripts
1. bootstrap.sh:

 Executes ``npm install`` and ``npm run download-externals``.

 If you supply the argument build will also execute ``npm run package``

2. doElectron.sh:

    Executes any of the npm scripts listed in the package.json whose name is given as an argument

    Additional arguments
    * install-start: runs ``npm install`` and ``npm run start-dev``
    * bootstrap: executes the script `bootstrap.sh`
    * bootstrap-build: executes the script `bootstrap.sh` with the argument build

NPM Scripts

Use `$ npm run  <name>` to execute any of the script listed below

1. External Dependancies
    * download-externals: Download the required OpenJDK and MemGator for current operating systems
    * download-externals-all: Same as the above script but for all operating systems supported by WAIL

2. Development
    * start-dev: Runs both the dev and dev-electron commands
    * dev: Runs the webpack dev server with hot module replacement enabled.
    * dev-electron: Start the electron shell for wail-electron

3. Packaging
    * package: Packages wail-electron for the current operating systems
    * package-all: Packages wail-electron for all supported operating systems
    * package-[windows,linux,osx]: Packages wail-electron for a specific operating systems

<a name="#runningDev"/>
### Running in Development Mode
Before running in development mode be sure to execute  `npm run download-externals` which downloads the OpenJDK
and MemGator for the current operating system and copies them into the bundledApps directory.

We use webpack-dev server with `--inline --hot` enabled and use port 9000.

This can be changed to any open port by modifying the `--port 9000` argument in the *dev* command.

Once the webpack-dev server has started the files located in the src directory will be watched for changes
and on change the app be hot reloaded to reflect the changes.

The `dev-electron` command relies on the content served by web-pack meaning
it will start the electron-main-dev file but no content will be shown.

<a name="packaging"/>
### Packaging WAIL

Before starting the packaging process be sure to download the external dependancies
WAIL relies.

The means to start this process is listed in the <a href="#devScripts"> dev scripts </a>.

After the packaging is complete the executables will be placed in a directory
called releases(`wail/releases`).

The packaged releases follow this naming convention wail-(operating system)-(architecture).
In the case of building a dmg for Mac OS it is wail-darwin-dmg
