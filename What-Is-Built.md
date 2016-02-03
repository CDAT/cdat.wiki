UV-CDAT includes 3 build modes for toggling on/off many packages. This is a table of what gets built in each mode, and what version of that package is built (as of UV-CDAT 2.4.0).

To build in different modes, you can use 

```
cmake /path/to/uvcdat/source -DCDAT_BUILD_MODE=(LEAN|DEFAULT|ALL)
```


 Package | Version | LEAN | DEFAULT | ALL 
---------|---------|------|---------|-----
CDAT | uvcdat-2.4.0 | Yes | Yes | Yes
CFFI | 0.8.2 | Yes | Yes | Yes
CMOR | 2.9.2 | Yes | Yes | Yes
CRYPTOGRAPHY | 0.4 | Yes | Yes | Yes
Cycler | 0.9.0 | No | Yes | Yes
Cython | 0.23.4 | No | Yes | Yes
DATEUTILS | 2.2 | No | Yes | Yes
ESMF | 6_3_0rp1 | No | Yes | Yes
FFI | 3.1 | Yes | Yes | Yes
FFMPEG | 2.7 | No | Yes | Yes
GEOS | 3.3.5 | No | Yes | Yes
HDF5 | 1.8.15 | Yes | Yes | Yes
IPYTHON | 3.0.0 | Yes | Yes | Yes
MPI | 1.6.4 | No | No | Yes
Matplotlib | 1.5.0 | No | Yes | Yes
Mpi4py | 1.3 | No | No | Yes
MyProxyClient | 1.3.0 | Yes | Yes | Yes
NUMPY | 1.9.0 | Yes | Yes | Yes
NetCDF | 4.3.3.1 | Yes | Yes | Yes
Numexpr | 2.2.2 | No | No | Yes
PYCPARSER | 2.13 | Yes | Yes | Yes
PYOPENSSL | 0.14 | Yes | Yes | Yes
PYPARSING | 2.0.2 | No | Yes | Yes
PyQt | 4.11.3 | No | Yes | Yes
Python | 2.7.10 | Yes | Yes | Yes
R | 3.2.2 | No | No | Yes
RPY2 | 2.6.0 | No | No | Yes
SCIPY | 0.16.1 | No | Yes | Yes
SIP | 4.16.4 | No | Yes | Yes
SIX | 1.9.0 | Yes | Yes | Yes
Sphinx | 1.2.2 | No | No | Yes
UVCMETRICS |  | No | Yes | Yes
VTK |  | No | Yes | Yes
X264 | 20151006.2245 | No | Yes | Yes
ZMQ | 4.0.4 | No | No | Yes
basemap | 1.0.5 | No | Yes | Yes
configobj | 5.0.6 | No | No | Yes
docutils | 0.10 | No | No | Yes
eof2 |  | No | Yes | Yes
eofs |  | No | Yes | Yes
flake8 | 2.4.1 | Yes | Yes | Yes
freetype | 2.4.10 | No | Yes | Yes
g2clib | 1.4.0b | Yes | Yes | Yes
gsw | 3.0.3 | No | No | Yes
h5py | 2.5.0 | No | No | Yes
jasper | 1.900.1 | Yes | Yes | Yes
jinja2 | 2.7 | No | No | Yes
lepl | 5.1.3 | No | No | Yes
libcdms | 1.0.0 | Yes | Yes | Yes
libcf | 1.0-beta11 | Yes | Yes | Yes
markupsafe | 0.18 | No | No | Yes
mccabe | 0.3.1 | Yes | Yes | Yes
pep8 | 1.5.7 | Yes | Yes | Yes
pip | 7.1.0 | Yes | Yes | Yes
pkgconfig | 0.28.0 | Yes | Yes | Yes
pyclimate | 1.2.3 | No | No | Yes
pyflakes | 0.8.1 | Yes | Yes | Yes
pygments | 1.6 | No | No | Yes
pyspharm | 1.0.8 | No | No | Yes
pyzmq | 14.3.1 | No | No | Yes
readline | 6.2 | Yes | Yes | Yes
sampledata |  | Yes | Yes | Yes
seawater | 3.3.4 | No | No | Yes
setuptools | 17.1.1 | Yes | Yes | Yes
singledispatch | 3.4.0.3 | Yes | Yes | Yes
spyder |  | No | No | Yes
tornado | 3.1 | No | No | Yes
udunits2 | 2.2.17 | Yes | Yes | Yes
uuid | 1.6.2 | Yes | Yes | Yes
vacumm | 3.0.0 | No | No | Yes
vistrails | uvcdat-2.4.0 | No | Yes | Yes
windfield |  | No | Yes | Yes
windspharm |  | No | Yes | Yes