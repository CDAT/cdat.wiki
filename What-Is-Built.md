When you build UV-CDAT a LOT of pacakges are actually built for you. 
The build system will leave a file in your "build" directory named build_info.txt this file contains the list of all packages just built, their version and where the sources were fetched from.

See bellow for an example of such file:

```
pkgconfig 0.23.0 http://uv-cdat.llnl.gov/cdat/resources/pkg-config-0.23.tar.gz
termcap 1.3.1 http://uv-cdat.llnl.gov/cdat/resources/termcap-1.3.1.tar.gz ffe6f86e63a3a29fa53ac645faaabdfa
readline 6.2 http://uv-cdat.llnl.gov/cdat/resources/readline-6.2.tar.gz 67948acb2ca081f23359d0256e9a271c
libXML2 2.7.8 http://uv-cdat.llnl.gov/cdat/resources/libxml2-2.7.8.tar.gz 8127a65e8c3b08856093099b52599c86
libXSLT 1.1.26 http://uv-cdat.llnl.gov/cdat/resources/libxslt-1.1.26.tar.gz e61d0364a30146aaa3001296f853b2b9
jpeg v8c http://uv-cdat.llnl.gov/cdat/resources/jpegsrc.v8c.tar.gz a2c10c04f396a9ce72894beb18b4e1f9
zlib 1.2.5 http://uv-cdat.llnl.gov/cdat/resources/zlib-1.2.5.tar.gz c735eab2d659a96e5a594c9e8541ad63
png 1.5.1 http://uv-cdat.llnl.gov/cdat/resources/libpng-1.5.1.tar.gz 220035f111ea045a51e290906025e8b5
tiff 3.9.4 http://uv-cdat.llnl.gov/cdat/resources/tiff-3.9.4.tar.gz 2006c1bdd12644dbf02956955175afd6
Python 2.7.4 http://uv-cdat.llnl.gov/cdat/resources/Python-2.7.4.tar.bz2 62704ea0f125923208d84ff0568f7d50
SIP 4.14.6 http://uv-cdat.llnl.gov/cdat/resources/sip-4.14.6.tar.gz d6493b9f0a7911566545f694327314c4
PyQt 4.10.1 http://uv-cdat.llnl.gov/cdat/resources/PyQt-x11-gpl-4.10.1.tar.gz e5973c4ec0b0469f329bc00209d2ad9c
freetype 2.4.10 http://uv-cdat.llnl.gov/cdat/resources/freetype-2.4.10.tar.gz
fontconfig 2.10.1 http://uv-cdat.llnl.gov/cdat/resources/fontconfig-2.10.1.tar.gz
pixman 0.30.0 http://uv-cdat.llnl.gov/cdat/resources/pixman-0.30.0.tar.gz ae7ac97921dfa59086ca2231621a79c7
Cairo  http://uv-cdat.llnl.gov/cdat/resources/cairo-1.12.14.tar.gz 4a55de6dbbd2d22eee9eea78e6bdbbfd
LAPACK 3.4.2 http://uv-cdat.llnl.gov/cdat/resources/lapack-3.4.2.tgz 61bf1a8a4469d4bdb7604f5897179478
NUMPY 1.7.1 http://uv-cdat.llnl.gov/cdat/resources/numpy-1.7.1.tar.gz 0ab72b3b83528a7ae79c6df9042d61c6
Matplotlib 1.2.0 http://uv-cdat.llnl.gov/cdat/resources/matplotlib-1.2.0.tar.gz c52e2c5a09eca910d8d166dcbd2d01ec
GEOS 3.3.5 http://uv-cdat.llnl.gov/cdat/resources/geos-3.3.5.tar.bz2 2ba61afb7fe2c5ddf642d82d7b16e75b
basemap 1.0.5 http://uv-cdat.llnl.gov/cdat/resources/basemap-1.0.5.tar.gz
HDF5 1.8.8 http://uv-cdat.llnl.gov/cdat/resources/hdf5-1.8.8.tar.gz 1196e668f5592bfb50d1de162eb16cff
CURL 7.22.0 http://uv-cdat.llnl.gov/cdat/resources/curl-7.22.0.tar.gz e8c36126d21c893f085aca233906b5cc
NetCDF 4.3.0.uvcdat http://uv-cdat.llnl.gov/cdat/resources/netcdf-4.3.0.uvcdat.tar.gz 599f71ada54240c8be77248b113e8cb7
uuid 1.6.2 http://uv-cdat.llnl.gov/cdat/resources/uuid-1.6.2.tar.gz 5db0d43a9022a6ebbbc25337ae28942f
udunits2 2.1.24 http://uv-cdat.llnl.gov/cdat/resources/udunits-2.1.24.tar.gz 6986545721747a51285c765644dcd9d8
CMOR 2.8.3 N/A
jasper 1.900.1 http://uv-cdat.llnl.gov/cdat/resources/jasper-1.900.1.tgz b5ae85050d034555790a3ccbc2522860
g2clib 1.2.5 http://uv-cdat.llnl.gov/cdat/resources/g2clib-1.2.5.tar.gz f2b7ea610ec723dc269655b68b6bb7db
YASM 1.2.0 http://uv-cdat.llnl.gov/cdat/resources/yasm-1.2.0.tar.gz 4cfc0686cf5350dd1305c4d905eb55a6
FFMPEG 0.11.1 http://uv-cdat.llnl.gov/cdat/resources/ffmpeg-0.11.1.tar.gz bded7c1e03c5b11a1d50fa1b5f07c653
libcf 1.0-beta11 http://uv-cdat.llnl.gov/cdat/resources/libcf-1.0-beta11.tar.gz aba4896eab79d36c7283fc7b75fb16ee
setuptools 1.4 http://uv-cdat.llnl.gov/cdat/resources/setuptools-1.4.tar.gz 5710464bc5a61d75f5087f15ce63cfe0
pip 1.2.1 http://uv-cdat.llnl.gov/cdat/resources/pip-1.2.1.tar.gz db8a6d8a4564d3dc7f337ebed67b1a85
PYOPENSSL 0.13 http://uv-cdat.llnl.gov/cdat/resources/pyOpenSSL-0.13.tar.gz 767bca18a71178ca353dff9e10941929
MyProxyClient 1.3.0 http://uv-cdat.llnl.gov/cdat/resources/MyProxyClient-1.3.0.tar.gz 829a299157f91f8ff8a6e5bc8ec1c09c
CDAT uvcdat-1.5.0rc2-112-g3056990 N/A
Cython 0.16 http://uv-cdat.llnl.gov/cdat/resources/Cython-0.16.tar.gz 79d33d53db4e0c5e9a7871ccec6cde2c
gui_support N/A N/A N/A
Numexpr 2.1 http://uv-cdat.llnl.gov/cdat/resources/numexpr-2.1.tar.gz 8c138e81fb4214d05453da0fc88bf0d5
lepl 5.1.3 http://uv-cdat.llnl.gov/cdat/resources/LEPL-5.1.3.tar.gz 5f653984c57ad8efad828c5153660743
pygments 1.6 http://uv-cdat.llnl.gov/cdat/resources/Pygments-1.6.tar.gz a18feedf6ffd0b0cc8c8b0fbdb2027b1
markupsafe 0.18 http://uv-cdat.llnl.gov/cdat/resources/MarkupSafe-0.18.tar.gz f8d252fd05371e51dec2fe9a36890687
jinja2 2.7 http://uv-cdat.llnl.gov/cdat/resources/Jinja2-2.7.tar.gz c2fb12cbbb523c57d3d15bfe4dc0e8fe
docutils 0.10 http://uv-cdat.llnl.gov/cdat/resources/docutils-0.10.tar.gz d8d4660c08302c791b2d71a155a2f4bc
Sphinx 1.2b1 http://uv-cdat.llnl.gov/cdat/resources/Sphinx-1.2b1.tar.gz 67bea6df63be8e2a76ebedc76d8f71a3
ZMQ 3.2.2 http://uv-cdat.llnl.gov/cdat/resources/zeromq-3.2.2.tar.gz df68431d9300da84a1a5f9a2784e33de
pyzmq 13.1.0 http://uv-cdat.llnl.gov/cdat/resources/pyzmq-13.1.0.tar.gz b54a2209a4efed93ed00282d949db8d9
spyder 2.2.5 http://uv-cdat.llnl.gov/cdat/resources/spyder-2.2.5.zip 1c9aa650dae9f883616e917803f8a3be
tornado 3.1 http://uv-cdat.llnl.gov/cdat/resources/tornado-3.1.tar.gz 2348d626095c5675753287e9af0c321f
IPYTHON 0.13.2 http://uv-cdat.llnl.gov/cdat/resources/ipython-0.13.2.tar.gz ead3b7eb70c653b537fb9d96d71b8b2a
NetCDFPLUS 4.2.1.1 http://uv-cdat.llnl.gov/cdat/resources/netcdf-cxx-4.2.tar.gz 0b09655cf977d768ced6c0d327dde176
R 2.15.1 http://uv-cdat.llnl.gov/cdat/resources/R-2.15.1.tar.gz fcdf247e707fdade82b78bcf911a54f1
ParaView 4.1.0 git://github.com/UV-CDAT/ParaView.git v4.1.0
pyspharm 1.0.7 http://uv-cdat.llnl.gov/cdat/resources/pyspharm-1.0.7.tar.gz e19897ec64d9e861ef6b93bf649a433c
PyTables 2.4.0 http://uv-cdat.llnl.gov/cdat/resources/tables-2.4.0.tar.gz ec20938fca8b579020c5a4cc567caf7c
SCIPY 0.12.0 http://uv-cdat.llnl.gov/cdat/resources/scipy-0.12.0.tar.gz 8fb4da324649f655e8557ea92b998786
scikits 0.12 http://uv-cdat.llnl.gov/cdat/resources/scikit-learn-0.12.tar.gz 0e1f6c60b43a4f447bf363583c1fc204
Shapely 1.2.14 http://uv-cdat.llnl.gov/cdat/resources/Shapely-1.2.14.tar.gz be8efc68e83b3db086ec092a835ae4e5
vistrails uvcdat-master git://vistrails.org/git/vistrails.git uvcdat-master
PYLIBXML2 2.7.8 http://uv-cdat.llnl.gov/cdat/resources/libxml2-2.7.8.tar.gz 8127a65e8c3b08856093099b52599c86
CDATLogger N/A N/A
pyclimate 1.2.3 http://uv-cdat.llnl.gov/cdat/resources/PyClimate-1.2.3.tar.gz 094ffd0adedc3ede24736e0c0ff1699f
scientificpython 2.8 http://uv-cdat.llnl.gov/cdat/resources/ScientificPython-2.8.tar.gz b87dd2b2c4be6b5421d906d39bcc59a7

```
