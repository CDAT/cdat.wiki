# All
* CMake 2.8.8 or greater
* Qt 4.7 or greater
* gfortran 4.6 or greater

# Mac

## All Versions
 * Fink/MacPort
   Fink/MacPort while usefull are definitely polluting your system and  confusing build systems (other than themselves of course). You should remove ALL referecne to /sw and others from your environment.
The safest way to proceed is to actually move /sw before building UVCDAT.
`sudo mv /sw /sw_back`


## 10.8 (Mountain Lion) Specifics

* XCode
* Mountain Lion seems to put the SDk in a new location so please run:

`sudo ln -s /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.8.sdk  /Developer/SDKs/MacOSX10.8.sdk`

* Install XQuartz: http://xquartz.macosforge.org/
* create link as mentioned at: http://stackoverflow.com/questions/11924217/error-cannot-build-tcl-tk-apps-on-montain-lion-omnet
`sudo ln -s /opt/X11/include/X11 /usr/include`
* set the cmake flags: CMAKE_SHARED_LINKER_FLAGS to -headerpad_max
* Scipy error can be fixed as mentioned at: http://projects.scipy.org/scipy/ticket/1710

# Linux
The following are listed with their ubunutu names, but apply to all Linux distributions

* libqt4-dev (under RedHAT the system qt isn't working, you will need to get the binaries I built, again available form the binaries website)
* libpng-dev
* libxml2-dev
* libxslt2-dev
* xorg-dev
* sqlite3
* libsqlite3-dev
* libbz2-dev
* libgdbm-dev
* libxt-dev
* openssl-dev
* gfortran
* g++
* qt4-dev-tools
* tcl-dev
* tk-dev
* libgdbm-dev
* libdb4.8-dev
* Probably a few more, let us know if you run into one.
## Ubuntu

### Ubuntu 12.04

1. libbz2-dev - required for scirun at compile time or, at runtime you will get:

/Builds/CDAT/install/vistrails/vistrails/core/packagemanager.py, line 530
Initialization of package <codepath scikit_learn> failed and will be disabled
Package 'Scikit-Learn' failed to initialize because of the following exceptions:
Traceback (most recent call last):
...
File "/Builds/CDAT/install/vistrails/vistrails/core/modules/package.py", line 260, in _import
    (name, globals, locals, fromlist, level))
ImportError: No module named bz2

2. libxi-dev - required for VisIt at compile time, or you get

/Builds/CDAT/UVCDAT/builds/next/UVCDAT-Nightly-x86_64/build/VisIt/third_party_builtin/slivr/slivr/VideoCardInfo.c:45:35: fatal error: X11/extensions/XInput.h: No such file or directory
compilation terminated.

### Ubuntu 13.04

In 1.3.1 VisIt will fail from your <BUILD> directory do:
`cd build/VisIt
vi CMakeLists.txt`
after line 563:
`VIST_3RDPARTY_VAR(QT_BIN ....`
add
`SET(QT_BIN /usr/bin)`
save 
return to your <BUILD> directory and rerun make

## RedHat

## CentOS
### CentOS 6.3
 * bzip2-devel
 * dbus-devel
 * dbus-c++-devel
 * dbus-glib-devel
 * gtkglext-devel
 * mesalibGL
 * mesalibGLU
 * openGL
 * gstreamer-devel
 * gstreamer-plugins-base*devel
 * gstreamer-plugins-bad*devel
 * gstreamer-plugins-good*devel
 * libcurl4
 * openssl-devel

## SUSE

## Fedora