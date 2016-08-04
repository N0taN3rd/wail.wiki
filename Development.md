## Contents
1.  <a href="#devenv">Setting Up The Environment</a>
2.  <a href="#dirs">Repository Structure</a>
3.  <a href="#devTools"> Development Tools </a>

# Development

<a name="#devenv"/>
### Setting Up The Environment

WAIL is built using [Electron](http://electron.atom.io/) and [Node.js](https://nodejs.org/en/download).
It is advised to use the same version of Node as packaged with the current version of Electron (as listed on the its [home page](http://electron.atom.io/)).

Any other environment requirements consult the requirments of [node-gyp](https://github.com/nodejs/node-gyp).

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
Our repository structure seen above shows the layout of the project. We do not inlcude the folders created when building or downloading external tools not included in this repository.

The folders archiveIndexes and archives are required as we use them to store the warc and cdx files in both the develeopment and release versions of wail.

Build and buildResources contain files used when packaging the application.

The bundledApps directory contains the versions of Heritrix, Tomcat and OpenWayback used by WAIL.
Config directory contains the archive list used by the [Memgator](https://github.com/oduwsdl/memgator) that is included.

The src directory contains WAIL itself and the sub-directories represent all the parts that compose WAIL.
Please consult this post on [stack-overflow](http://stackoverflow.com/questions/29945230/reactjs-flux-application-directory-structure)
for more information as to why the src tree is structured in this way.

In short WAIL uses [React](https://facebook.github.io/react/) as its ui-framework and React projects are recommended to use a particular directory structue, which expresses how the app works.
When moving from python to using Electron this style for the project made sense and we recommand that contributors follow this style as well. Along with the directory structure this project uses the [Standard](http://standardjs.com/) style for javascript as it enforces a uniform coding style and convention.

<a name="#devTools"/>
### Development Tools

This project uses [Webpack](https://webpack.github.io/) to provide hot reloading to the renderer process of Electron
and bundling of the code for packaging.

[Babel](https://babeljs.io/docs/usage/cli/) is used to allow ES6 compatability for this project.

We also use [electron-prebuilt](https://github.com/electron-userland/electron-prebuilt) for developement and [electron-packager](https://github.com/electron-userland/electron-packager) for packaging WAIL.






### NPM Scripts
Use `$ npm run-script <name>` to execute any of the script listed below

1. External Dependancies
    * download-externals: Download the required openjdk and memgator version for current operating systems
    * download-externals-all: Same as above script but for all operating systems supported by this tool

2. Development
    * start-dev: Runs both the dev and dev-electron commands
    * dev: Runs the webpack dev server with hot module replacement enabled.
    * dev-electron: Start the electron shell for wail-electron

3. Production
    * package: Build wail-electron for the current operating systems
    * package-all: Builds wail-electron for all supported operating systems
    * package-[windows,linux,osx]: Builds wail-electron for a specific operating systems


### Shell scripts

1. bootstrap.sh:

 Executes npm install and npm run-script download-externals.

 If you supply the argument build will also execute npm run-script package


2. doElectron.sh:

    Executes any of the listed npm scripts whose name is given as an argument

    Additional arguments
    * install-start: runs npm install and npm run-script start-dev
    * bootstrap: executes the script `bootstrap.sh`
    * bootstrap-build: executes the script `bootstrap.sh` with the argument build




### Running in development mode
If you have not done so all ready `npm install`, `npm run-script download-externals` and copy the downloaded openjdk
and memgator to the bundled apps directory and finally run `npm run-script start-dev`.

We use webpack-dev server with `--inline --hot` and requires port 9000 to be free.
