### Why LGPL v2.1?
* Allow linking of the SDK with proprietary libraries and applications
* This SDK and eventually OS are nothing special, i.e. there are many other like it available. Therefore there is no value in making it exclusive to the Free Software community. Making it usable by proprietary software while ensuring the SDK/OS itself stays free, will allow it to generate the most value for everyone.

### Why SCons?
* everything build related can be implemented using Python
* build system consists of Python files and can therefore be distributed as part of the project source
* although it seems to be quite complex it is also very flexible
* fast enough
* I want to learn how it works ... it looks interesting
* Python is it's only dependency

``Make`` flavors and build systems that were considered: [GNU Make](https://www.gnu.org/software/make/), GNU Build System aka Autotools, and CMake

If SCons turns out to be to complex/ cumbersome/ unfit for my purposes, I will try GNU Make next.

More information on SCons:
* [Official website](http://scons.org/)
* [Wiki](https://bitbucket.org/scons/scons/wiki/Home)