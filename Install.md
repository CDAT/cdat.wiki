> [Wiki](Home) ▸ [[Documentation]] ▸ **Install**

# CDAT is installed via Anaconda

**For windows 10 and up see [here](https://github.com/UV-CDAT/uvcdat/wiki/CDAT-under-windows)**

## Bypassing firewalls

  * If your institution has tight ssl certificate/security issues try:
      * `conda config --set ssl_verify false`
      * `binstar config --set ssl_verify False`

## Installing from an environment file

The easiest way to install an official stable release of CDAT is to download the corresponding conda environment.

We provide env files for both Mac and Linux and for Python2 and Python3.

For each of these we also provide a **mesalib-enabled** version which is especially useful for users running batch jobs remotely on "headless" machines that do not have a graphics card or display attached.  In the mesalib-enabled version plot will **NOT** require a X11 connection and images will be rendered in memory rather than onscreen. A user will not see any results until he or she saves the output to a .png file.

### Python 2

#### Linux (and Windows)
* [8.1 Linux Py2](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v81_py2.7.Linux.yaml)
* [8.1 Linux Py2 Mesalib](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v81-nox_py2.7.Linux.yaml)

#### Mac OSX
* [8.1 OSX Py2](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v81_py2.7.Darwin.yaml)
* [8.1 OSX Py2 Mesalib](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v81-nox_py2.7.Darwin.yaml)

### Python 3

#### Linux (and Windows)
* [8.1 Linux Py36](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v81_py3.6.Linux.yaml)
* [8.1 Linux Py36 Mesalib](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v81-nox_py3.6.Linux.yaml)

#### Mac OSX
* [8.1 OSX Py36](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v81_py3.6.Darwin.yaml)
* [8.1 OSX Py36 Mesalib](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v81-nox_py3.6.Darwin.yaml)

Once downloaded simply run:

```
conda env create -n cdat8 -f cdat-v81_py3.6.Linux.yaml
conda activate cdat8
```

On older conda versions you might need:

```
source activate cdat8
```

### Earlier Releases
* [8.0 Linux Py2](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v80_py2.Linux.yaml)
* [8.0 Linux Py2 Mesalib](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v80-nox_py2.Linux.yaml)
* [8.0 OSX Py2](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v80_py2.Darwin.yaml)
* [8.0 OSX Py2 Mesalib](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v80-nox_py2.Darwin.yaml)
* [8.0 Linux Py36](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v80_py3.Linux.yaml)
* [8.0 Linux Py36 Mesalib](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v80-nox_py3.Linux.yaml)
* [8.0 OSX Py36](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v80_py3.Darwin.yaml)
* [8.0 OSX Py36 Mesalib](https://raw.githubusercontent.com/cdat/cdat/master/conda/cdat-v80-nox_py3.Darwin.yaml)

### Earlier Releases (UV-CDAT)
* [2.12](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12.yml) **Linux**
* [2.12](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12-osx.yml) **OSX**
* [2.12-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12-nox.yml) **Linux**
* [2.12-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12-nox-osx.yml) **OSX**
* [2.10](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.10.yml) **Linux and OSX**
* [2.10-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.10-nox.yml) **Linux and OSX**
* [2.8](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.8.yml) **Linux and OSX**
* [2.8-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.8-nox.yml) **Linux**
* [2.6](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.6.yml) **Linux**

## Installing from conda channels

Alternatively, you can use regular conda commands to generate the environment.


### Creating the environment

```
conda create -n cdat8 -c cdat/label/v81 -c conda-forge -c cdat python=2.7 cdat
conda activate cdat8
```
For Python3 use:
```
conda create -n cdat8 -c cdat/label/v81 -c conda-forge -c cdat python=3.6 cdat
conda activate cdat8
```

On older versions of anaconda you might need:

```
source activate cdat8
```

If you wish to obtain the **mesalib-enabled** version (headless display) simply add `mesalib` at the end of the install line:
```
conda create -n cdat8 -c cdat/label/v81 -c conda-forge -c cdat python=2.7 cdat mesalib
```
For Python3 use:
```
conda create -n cdat8 -c cdat/label/v81 -c conda-forge -c cdat python=3.6 cdat mesalib
```

or simply install it after the fact.

```
conda install -c cdat/label/v81 -c conda-forge mesalib vtk-cdat
```



For more details see:

* [[Install using Anaconda]] - Installation instructions for Anaconda users.

* [Obtain CDAT nightly](https://github.com/CDAT/cdat/wiki/Obtain-CDAT-nightly-packages) - Install CDAT nightlies. 

For installation instructions for older releases see:

* [Older releases installation instructions](https://github.com/CDAT/cdat/wiki/Installation-Instruction-pre-2.6)

