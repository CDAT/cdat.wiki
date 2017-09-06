> [Wiki](Home) ▸ [[Documentation]] ▸ **Install**

# UV-CDAT is installed via Anaconda

**For windows 10 and up see [here](https://github.com/UV-CDAT/uvcdat/wiki/CDAT-under-windows)**

## Installing from an environment file

The easiest way to install an official stable release of uvcdat is to download the corresponding conda environment

* [2.12](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12.yml) **Linux**
* [2.12](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12-osx.yml) **OSX**
* [2.12-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12-nox.yml) **Linux**
* [2.12-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12-nox-osx.yml) **OSX**
* [2.10](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.10.yml) **Linux and OSX**
* [2.10-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.10-nox.yml) **Linux and OSX**
* [2.8](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.8.yml) **Linux and OSX**
* [2.8-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.8-nox.yml) **Linux**
* [2.6](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.6.yml) **Linux**

Once downloaded simply run:

```
conda env create -f 2.12.yml
```

## Installing from conda channels

Alternatively, you can use regular conda commands to generate the environment


### Creating the environment

```
conda create -n myuvcdat uvcdat -c conda-forge -c uvcdat
source activate myuvcdat
```

For more details see:

* [[Install using Anaconda]] - Installation instructions for Anaconda users.

* [Obtain UV-CDAT nightly](https://github.com/UV-CDAT/uvcdat/wiki/Obtain-UV-CDAT-nightly-packages) - Install UV-CDAT nightlies. 

For older releases installation instructions see:

* [Older releases installation instructions](https://github.com/UV-CDAT/uvcdat/wiki/Installation-Instruction-pre-2.6)

