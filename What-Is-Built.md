When you build UV-CDAT a LOT of packages are actually built for you. 
The build system will leave a file in your "build" directory named build_info.txt this file contains the list of all packages just built, their version and where the sources were fetched from.

See bellow for an example of such file (from a build of UV-CDAT 2.2 on OSX 10.10):

```
pkgconfig 0.28.0 http://uv-cdat.llnl.gov/cdat/resources/pkg-config-0.28.tar.gz 
readline 6.2 http://uv-cdat.llnl.gov/cdat/resources/readline-6.2.tar.gz 67948acb2ca081f23359d0256e9a271c
Python 2.7.9 http://uv-cdat.llnl.gov/cdat/resources/Python-2.7.9.tgz 5eebcaa0030dc4061156d3429657fb83
SIP 4.16.4 http://uv-cdat.llnl.gov/cdat/resources/sip-4.16.4.tar.gz a9840670a064dbf8f63a8f653776fec9
PyQt 4.11.3 http://uv-cdat.llnl.gov/cdat/resources/PyQt-mac-gpl-4.11.3.tar.gz 9bd050f1d0c91510ea8be9f41878144c
NUMPY 1.9.0 http://uv-cdat.llnl.gov/cdat/resources/numpy-1.9.0.tar.gz a93dfc447f3ef749b31447084839930b
setuptools 1.4 http://uv-cdat.llnl.gov/cdat/resources/setuptools-1.4.tar.gz 5710464bc5a61d75f5087f15ce63cfe0
pip 1.2.1 http://uv-cdat.llnl.gov/cdat/resources/pip-1.2.1.tar.gz db8a6d8a4564d3dc7f337ebed67b1a85
HDF5 1.8.13 http://uv-cdat.llnl.gov/cdat/resources/hdf5-1.8.13.tar.gz c03426e9e77d7766944654280b467289
NetCDF 4.3.2 http://uv-cdat.llnl.gov/cdat/resources/netcdf-4.3.2.tar.gz 2fd2365e1fe9685368cd6ab0ada532a0
jasper 1.900.1 http://uv-cdat.llnl.gov/cdat/resources/jasper-1.900.1.tgz b5ae85050d034555790a3ccbc2522860
g2clib 1.2.5 http://uv-cdat.llnl.gov/cdat/resources/g2clib-1.2.5.tar.gz f2b7ea610ec723dc269655b68b6bb7db
libcdms 1.0.0 http://uv-cdat.llnl.gov/cdat/resources/libcdms-1.0.0.tar.gz ce71f54616f755d67fbbb6c81ca4fd62
uuid 1.6.2 http://uv-cdat.llnl.gov/cdat/resources/uuid-1.6.2.tar.gz 5db0d43a9022a6ebbbc25337ae28942f
libcf 1.0-beta11 http://uv-cdat.llnl.gov/cdat/resources/libcf-1.0-beta11.tar.gz aba4896eab79d36c7283fc7b75fb16ee
PYOPENSSL 0.13 http://uv-cdat.llnl.gov/cdat/resources/pyOpenSSL-0.13.tar.gz 767bca18a71178ca353dff9e10941929
MyProxyClient 1.3.0 http://uv-cdat.llnl.gov/cdat/resources/MyProxyClient-1.3.0.tar.gz 829a299157f91f8ff8a6e5bc8ec1c09c
udunits2 2.2.17 http://uv-cdat.llnl.gov/cdat/resources/udunits-2.2.17.tar.gz b81ab8f24125ce18702ab7b3ca4d566f
freetype 2.4.10 http://uv-cdat.llnl.gov/cdat/resources/freetype-2.4.10.tar.gz 
YASM 1.2.0 http://uv-cdat.llnl.gov/cdat/resources/yasm-1.2.0.tar.gz 4cfc0686cf5350dd1305c4d905eb55a6
FFMPEG 0.11.1 http://uv-cdat.llnl.gov/cdat/resources/ffmpeg-0.11.1.tar.gz bded7c1e03c5b11a1d50fa1b5f07c653
VTK 6.3.0 git://github.com/UV-CDAT/VTK.git uvcdat-master
ESMF 6_3_0rp1 http://uv-cdat.llnl.gov/cdat/resources/esmp.ESMF_6_3_0rp1_ESMP_01.tar.bz2 a9be4fb51da1bc1fab027137297c5030
CDAT 2.2.0 N/A 
Cython 0.21.2 http://uv-cdat.llnl.gov/cdat/resources/Cython-0.21.2.tar.gz d21adb870c75680dc857cd05d41046a4
SCIPY dde07a64407ffaa9442b3d8298c6c26ff91fb384 http://uv-cdat.llnl.gov/cdat/resources/scipy-dde07a64407ffaa9442b3d8298c6c26ff91fb384.zip 03fed4942984c0220615fac2d8d675c7
IPYTHON 2.4.1 http://uv-cdat.llnl.gov/cdat/resources/ipython-2.4.1.tar.gz 70149981d6515d77ecb3d7507de2d7d9
sampledata   
UVCMETRICS  git://github.com/UV-CDAT/uvcmetrics.git uvcdat-2.2.0
vistrails uvcdat-2.1.0 git://github.com/UV-CDAT/VisTrails.git uvcdat-master
windspharm   
eof2   
eofs   
windfield   
```
