Welcome to the aircraft_nc_utils wiki!

### Documentation ###

Documentation is available on a per-program basis.

asc2cdf - The users manual can be found online at https://www.eol.ucar.edu/raf/Software/asc2cdf.html.

### Environment ###

The aircraft NC utilities are written in C. They require **netCDF** library 3.0 or later.

The utilities build and run on any Unix/Linux operating system, including Mac OS X.

### Installation ###

To compile this code for your platform:
* install netCDF, if needed
* git clone --recursive http://github.com/ncar/aircraft_nc_utils
* cd aircraft_nc_utils
* scons install --site-dir=vardb/site_scons
(If you get the error: fatal error: 'raf/vardb.h' file not found, copy vardb/lib/vardb.h* to vardb/raf)

Tool will be installed in aircraft_nc_utils/bin