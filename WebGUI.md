## The problem

Current GUI (version 0.10.X) is web-based, using AngularJS and [NW.js](http://nwjs.io/)

NW.js, though promising, shows important drawbacks w.r.t. packaging and memory use:

* packaging for Linux seems almost infeasible yet. NW.js proposed way is simply to pack NW.js binaries with application files. NW.js is not packaged for Linux and will probably not be.
* running the application just to get a desktop notification area (aka systray) icon requires approximately 100M memory (may be less, but probably not less than 40M)

## The proposed solution

is to move to a 100% web GUI:

* no more NW.js neither node.js
* a minimalist http server in the service/daemon
* a REST API for the GUI, that may be used as well for other goals
* a minimalist application in C for the desktop notification area icon (aka systray)

Pros:

* easy packaging: a tarball with html, javascript and images, installation in /usr/share/armadito/gui
* minimal memory footprint when not using the GUI (memory footprint is then just the footprint of the desktop notification area icon applicatin)
* no installation of another browser, just use the default browser

Cons:

* some features may be more difficult to get, for instance selecting a local folder for on-demand scan (but this seems feasible for instance with a chromium extension)
* GUI window size cannot be controlled, so a small GUI redesign is needed
* security issue: the small http server embedded in the service/daemon must listen on localhost only

A first POC using [libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/) is under implementation.

