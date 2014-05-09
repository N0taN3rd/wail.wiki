# WAIL Development wiki

The state of the source code, especially in regard to the assets that the WAIL user interface utilizes, is disarray. Because of this, the active development/reorganization is being done on the `osagnostic` branch. The reorganization hierarchy (for OS X) will be as-follows with the hope of squashing some long outstanding platform variances:

`/Application/`
`- WAIL.app (executable)`
`-- Contents/ (the core WAIL code/functionality)`
`-- build/ (pyinstaller and icons)`
`-- bundledApps/`
`--- heritrix-3.1.2/`
`---- bin/ (the Heritrix executables are in here)`
`---- jobs/ (poll this directory for current/past jobs`
`--- html/ (a remnant from warc-proxy)`
`--- phantomjs/ (support for executing Heritrix jobs using the web interface)`
`--- tomcat/`
`---- webapps/`
`----- ROOT/ (wayback src dir)`
`----- bin/ (wayback support)`
`----- lib/ (wayback support)`
`----- ...etc... (wayback support)`
`--- warc-proxy/`
`-- support`

This will allow a single `icon` for WAIL in OS X but something similar should be done with Windows; however, Windows does not have this folder-is-an-app concept (via bundles), so something creative and aesthetic should be done.
