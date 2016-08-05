# Development Roadmap

As stated in this blog [post](http://ws-dl.blogspot.com/2016/06/2016-06-03-lipstick-or-ham-next-steps.html) by the original creator of WAIL [Mat Kelly](https://twitter.com/machawk1) simply re-working the UI will add nothing
to the usefulness of WAIL. Also stated in the post was that moving forward with the development of WAIL was at a standstill due to technical issues which were compounded by drastic changes made by the operating systems supported.

So the question of moving forward became how to add to and maintain WAIL while making the overall
look and feel congruent across all operating systems. From this question [WAIL-Electron](http://www.slideshare.net/JohnBerlin3/are-wails-electric) was born.
Currently the [electron](http://electron.atom.io/) port of WAIL is still relatively still wearing "lipstick". This was inevitable as moving from python to Electron(powered by Node.js and Chromium) required a full reworking of the codebase.

Through this transition WAIL was prepared for its next stage of evolution.

## Splitting the codebase into two parts

Currently WAIL-Electron has hit the same wall as its predecessor "how to add features while still being maintainable". In order to overcome this problem WAIL will be split into two
separate modules: UI and Core(the backend).

This decision came from using Electron as its biggest feature is that you develop
cross-platform applications as if you were building a web-app. And what do most web-apps have with them?
A back-end which does most of the heavy lifting for them. Adoption of this paradigm
by WAIL allows the development of additional features to be separate from how they are reflected in the UI.

Another added benefit of this is that WAIL will be able to leverage the capabilities of both Electron and Node more through adherence to the design principal [_separation of concerns_](https://en.wikipedia.org/wiki/Separation_of_concerns).


## Planned features

1. Scheduling of crawls

  Both scheduling at a future date and at specified intervals will be added to
  the one-off crawls already available in WAIL

2. Integration with [WARCreate](http://warcreate.com/) and [Mink](https://github.com/machawk1/mink)
3.  Warc file analysis

## Features desired to be included

1. Better Heritrix crawl analytics
2. Google drive and sheets integration
3. Deeper Memgator integration
4. Heritrix crawls on websites that require user authentication
