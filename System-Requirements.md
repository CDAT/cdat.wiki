## Ubuntu
### Ubuntu 12.04
1. libbz2-dev - required for scirun at compile time or you get:

/Builds/CDAT/install/vistrails/vistrails/core/packagemanager.py, line 530
Initialization of package <codepath scikit_learn> failed and will be disabled
Package 'Scikit-Learn' failed to initialize because of the following exceptions:
Traceback (most recent call last):
...
File "/Builds/CDAT/install/vistrails/vistrails/core/modules/package.py", line 260, in _import
    (name, globals, locals, fromlist, level))
ImportError: No module named bz2

at runtime when uvcdat starts up.

2. libxi-dev - required for VisIt at compile time, or you get

/Builds/CDAT/UVCDAT/builds/next/UVCDAT-Nightly-x86_64/build/VisIt/third_party_builtin/slivr/slivr/VideoCardInfo.c:45:35: fatal error: X11/extensions/XInput.h: No such file or directory
compilation terminated.

### Ubuntu 10.10
### Ubuntu 10.04

## RedHat

## CenOS

## SUSE

## Fedora

## Mac