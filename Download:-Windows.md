## This wiki page is no longer mantained, please go to for latest information about the installation: https://github.com/pgRouting/pgrouting/wiki/Notes-on-Download,-Installation-and-building-pgRouting



## Winnie Bot Builds:

http://postgis.net/windows_downloads/

## Production Builds:

* Production builds are part of the Spatial Extensions/PostGIS Bundle available via Application StackBuilder
* Can also get PostGIS Bundle from http://download.osgeo.org/postgis/windows/


* Installing from binaries

Experimental binaries are available via PostGIS windows build bot - http://postgis.net/windows_downloads
Production builds are available via EDB Stackbuilder - PostGIS bundle and get installed when you install PostGIS.

* Issues 

For PostgreSQL 64-bit VC++ builds, there is an issue with trsp giving the wrong answer. This issue doesn't seem to exist with the 32-bit builds.  Refer to https://github.com/pgRouting/pgrouting/issues/339 for details



* Building from source

To get the dependencies, you can use the following script:
[makepgRoutingDependencies.sh](https://gist.github.com/robe2/5935101#file-makepgroutingdependencies-sh)

[[Back to Downloads |Notes on Download, Installation and building pgRouting]]