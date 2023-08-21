Each script listed in this section can be run using
```shell
$ npm run <script-name>
```

## Building Individual Sections Of WAIL
WAIL creates single file bundles for each part of WAIL using [webpack](https://webpack.github.io/docs/).
<dl>
  <dt>build-main</dt>
  <dd>Create bundle for <b>wail-ui/ui-main.js</b> the Electron entry point of WAIL</dd>
  <dt>build-renderer</dt>
  <dd>Create bundle for <b>wail-ui/wail.js</b> the UI entry point of WAIL</dd>
  <dt>build-core</dt>
  <dd>Create bundle for <b>wail-core</b>, <b>wail-ui/loadingScreens</b>, and <b>wail-ui/background</b></dd>
  <dt>build-wail-for-tests</dt>
  <dd>Create the bundles for WAIL for usage when running the tests</dd>
</dl>

## Development Aids
WAIL utilizes webpack's [hot module reloading](https://webpack.github.io/docs/hot-module-replacement.html) to aid in developing the process.

This functionality is enabled through webpack's [cli](https://webpack.github.io/docs/cli.html) options for these commands from the `scripts` section of the projects `package.json`.

For development on Windows the suffix `win` is added to indicate which one to use.

<dl>
  <dt>dev-core, dev-core-win</dt>
  <dd>Start the webpack dev server w/ hmr for wail-core</dd>
  <dt>dev-ui, dev-ui-win</dt>
  <dd>Start the webpack dev server w/ hmr for wail-ui</dd>
  <dt>dev-ui-electron</dt>
  <dd>Start Electron using WAILs Electron entry point</dd>
  <dt>dev-only</dt>
  <dd>Start the webpack dev server w/ hmr for a specific part of WAIL</dd>
</dl>

## Running The Tests
<dl>
  <dt>run-tests</dt>
  <dd>Run the tests</dd>
</dl>


## Downloading External Dependancies
<dl>
  <dt>download-externals</dt>
  <dd>Download the required OpenJDK and MemGator for current operating systems</dd>
  <dt>download-externals-all</dt>
  <dd>Same as the above script but for all operating systems supported by WAIL</dd>
</dl>

## Packaging WAIL
To package the WAIL Electron application use the following scripts
<dl>
  <dt>package</dt>
  <dd>Package for the current operating system</dd>
  <dt>package-all</dt>
  <dd>Package for all supported operating systems</dd>
</dl>

To package for a specific platform only use
- package-windows
- package-linux
- package-osx

## Linting
WAIL conforms to the [Standard](https://github.com/feross/standard) style for JS.

To lint WAIL use `standard` which when complete will print a report to the console.

To fix basic issues run `standard-fix`.
