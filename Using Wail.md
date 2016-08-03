## Contents
1. <a href="#default">WAIL</a>
2. <a href="#nav">Navigation Pannel</a>
3. <a href="#wayback">Wayback</a>
4. <a href="#heritrix">Heritrix</a>
5. <a href="#services">Service Status</a>
6. <a href="#misc">Miscelaneous</a>
7. <a href="#settings">Settings</a>

# Using Wail
In this section an overview of how to use WAIL is provided

<a name="default"/>
### WAIL
![Wail front](images/frontpage.png)

The WAIL is screen is the default screen of the application.
From here an [url](https://en.wikipedia.org/wiki/Uniform_Resource_Locator)
can be entered in.

Once an url has been entered in the archival process can be started
by clicking the _Archive Via Heritrix_ button. After the website has been archived it can
be viewed in OpenWayback by clicking the _View in Wayback_ button. To check if a url
has been archived and available for viewing click the _Check Archived Status_ button.
More details of the archival process for a url is displayed via the <a href="#heritrix"> Heritrix </a> portion of WAIL.

Access to the settings is also available by clicking the _Settings_ button.
By default for each url entered in the number of publicly available archived copies
is displayed. <a href="#nav"> Navigation </a> is available through clicking the three bar icon next to name of the section currently at in the application.

<a name="nav"/>
### Navigation
![Wail Nav Bar](images/wailSideBar.png)
Each part of the application is listed in this nav bar. Clicking on the different section
will take you to it. Clicking on the same section you are currently at does nothing.

<a name="#wayback"/>
### Wayback
![Wail OpenWayback interface](images/wayback.png)

The OpenWayback screen quick access to the OpenWayback web-ui and the location of the warc files.
Users can add warcs to this location to be added to local collection WAIL is creating for them.

The full configuration file of OpenWayback is opened in the default editor of
the system through this interface as well.

<a name="#heritrix"/>
### Heritrix
![Wail Heritrix Crawl Monitor](images/heritrix.png)

Detailed information about a currently running or previous crawls is shown here.
Each crawls: seed url, current status of the crawl, timestamp of update, how many urls in the seed(s)
web page have been processed or awaiting processing and control actions that can be performed.

The control actions provided per crawl are shown in the image below. The crawls configuration
is displayable via the view config option. Starting, restarting and termination of a crawl is done through this menu, as well as, deletion of the crawl. Deleting the crawl through this option
permanently deletes its.
![Wail Heritrix Crawl Control Actions](images/heritrixRunningCrawlOptions.png)


<a name="#services"/>
### Service Status

![Wail Service Status](images/services.png)
The status of Heritrix and Wayback are displayed here. If while using WAIL these services
are detected to have stopped running, a notification will be displayed, and restarting
the service that went down is done here.

The usability of the buttons here is dependent on the status of the services.
When the services are running the only option available is to to stop them, likewise for
when it is detected they have stopped running.

<a name="#misc"/>
### Miscelaneous

![Wail miscelaneous section](images/misc.png)
The miscelaneous section of WAIL provides access to the settings, archive location and the ability
to see if a new version of WAIL is available. The check for updates button when click opens
default browser to the release section of this project.

<a name="#settings"/>
### Settings

![Wail Configurable settings](images/settings.png)

Certain configurations WAIL uses are configurable to the user.
The location where WAIL stores the warc and cdx files as well as the list of
archives queried when checking to see how many copies are available publicly.

The port used when running Heritrix and Wayback is configurable here as well. It is not
recomened that users changes them unless they have services they are already running that use these
ports. If instances of either Heritrix or Wayback are already running and are desired to be used by WAIL changing the ports to the ones used by those instances is required.

The username and password for the Heritrix web-ui are also configurable here.
Usage of a username and password when accessing Heritrix's web-ui is a [requirement](https://webarchive.jira.com/wiki/display/Heritrix/Web-based+User+Interface) of
Heritrix itself. It must be noted that if the default browser on Mac OS is Safari then WAIL can not automatically log in for the user. By default WAIL sets the username to _lorem_ and the password to _ipsum_ which must be supplied when accessing the web-ui. If the default browser states that certificate is invalide or a phishing warning is displayed when accessing Heritrix's web-ui, this is [normal](https://webarchive.jira.com/wiki/display/Heritrix/Web-based+User+Interface) and it is safe to add the exception. 
