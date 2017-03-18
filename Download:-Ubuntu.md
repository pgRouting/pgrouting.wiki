Downloading pgRouting binaries depends on your operative system

* [CentOS](#centos)
* [Ubuntu](#ubuntu)
* [Windows](#windows)

## CentOS 7/RHEL



## Ubuntu

pgRouting on Ubuntu can be installed using packages from a PostgreSQL repository:

Using a terminal window:

* Create `/etc/apt/sources.list.d/pgdg.list`. The distributions are called codename-pgdg.

```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
```

* Import the repository key, update the package lists

```

sudo apt install wget ca-certificates
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt update
```

* Install pgrouting based on your postgres Installation: for this example is 9.3

```
sudo apt install postgresql-9.3-pgrouting
```

This will also install all required packages such as PostgreSQL and PostGIS if not installed yet.

* To be up-to-date with changes and improvements

sudo apt-get update & sudo apt-get upgrade


## Windows

Winnie Bot Builds:

  * [Winnie Bot Builds](http://postgis.net/windows_downloads/)

Production Builds:

   * Production builds are part of the Spatial Extensions/PostGIS Bundle available via Application StackBuilder
   * Can also get PostGIS Bundle from http://download.osgeo.org/postgis/windows/

