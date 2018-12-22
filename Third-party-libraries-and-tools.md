# Third Party Libraries and Tools

This page lists all of the tools, libraries, APIs, etc, that we use in Pi Gazing.

### Languages and runtimes

> Tools that we do not distribute, but which are required at build or runtime.

 * [Python 3.6](https://www.python.org/) - runs on the servers to provide the database and API server modules, used by the API client.
 
 * Javascript
   * [Node.js](https://nodejs.org/) (used to run some of the build tools, in particular those for the web UI)
   * Web Browser Javascript VM (the primary UI is browser based)

### Build tools
> Necessary software to build the Pi Gazing software, including Python modules, web UI and image processing logic.

 * Standard Python tooling (included in Python platform)
   * Setuptools
 * [Virtualenv](https://virtualenv.pypa.io/en/latest/) - Virtualenv is a tool to create isolated Python environments. (not required, but extremely helpful)
 * [Bower](http://bower.io/) - A package manager for the web.
 * [Nose](https://nose.readthedocs.org/en/latest/) - Unit testing for Python.
 * [Scons](http://www.scons.org/) - SCons is a replacement for GNU Make.

### Python libraries and server-side components

 * [Flask](http://flask.pocoo.org/) - Flask is a microframework for Python based on Werkzeug, Jinja 2 and good intentions.
 * [Tornado](http://www.tornadoweb.org/en/stable/) - Tornado is a Python web framework and asynchronous networking library, originally developed at FriendFeed. (we use this during development, we will almost certainly use LightHTTPD and Apache or similar on the production cameras and central server respectively)

## Location determination

 * gpsd

## Video processing and analysis
> Tools run on the Raspberry Pi in the camera to perform image analysis and registration.

 * libpng
 * libgsl
 * libav
 * libx264
 * [astrometry.net](astrometry.net) - Automatic determination of camera orientation by star recognition
 * [luvcview](http://sourceforge.net/projects/v4l-lib/files/Luvcview/) - luvcview. We don't depend on this, but we do use source code from it.

## Web client libraries 
> Distributed to client browsers by the camera and central servers. These aren't stored in our source code, they're pulled in by Bower during the build.

 * [RequireJS](http://requirejs.org/) (choice of MIT or new BSD, see [license on github](https://github.com/jrburke/requirejs/blob/master/LICENSE)) - RequireJS is a JavaScript file and module loader. 
 * [JQuery](https://jquery.com/) ([custom license](https://github.com/jquery/jquery/blob/master/LICENSE.txt)) - jQuery is a fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and Ajax much simpler with an easy-to-use API that works across a multitude of browsers.
 * [Crossroads.js](https://millermedeiros.github.io/crossroads.js/) ([MIT](http://www.opensource.org/licenses/mit-license.php)) - Crossroads.js is a routing library inspired by URL Route/Dispatch utilities present on frameworks like Rails, Pyramid, Django, CakePHP, CodeIgniter, etc.
 * [Hasher](https://github.com/millermedeiros/hasher/) ([MIT](http://www.opensource.org/licenses/mit-license.php)) - Hasher is a set of JavaScript functions to control browser history for rich-media websites and applications.
 * [Bootstrap](http://getbootstrap.com/) ([MIT](http://www.opensource.org/licenses/mit-license.php)) - Bootstrap is a sleek, intuitive, and powerful front-end framework for faster and easier web development.
 * [Kendo UI Core](https://github.com/telerik/kendo-ui-core) ([ASL2.0](http://www.apache.org/licenses/LICENSE-2.0.html)) - Kendo UI is everything you need to build sites and apps with HTML5 & JavaScript. Kendo UI Core is the free and open-source version of Kendo UI that provides access to the web's best UI widgets and key framework features, essential for developing great experiences for the web and mobile.
