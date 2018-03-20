> [Wiki](Home) ▸ [[Install]] ▸ **Install using Anaconda**

Starting with 2.4.1 we offer an installation for anaconda users under linux-64 or osx-64.
Support for Windows is currently experimental.

## Windows Specific Requirements
  * Windows is supported via the [**Windows Subsystem for Linux**](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide) which comes with Windows 10. 
  * You will need to set things up as instructed [here](https://github.com/UV-CDAT/uvcdat/wiki/CDAT-under-windows) and then follow the regular instructions for Linux

## **All** Platforms System Requirements

  * [Anaconda](https://www.continuum.io/) or Miniconda
  * Make sure anaconda is in your PATH (assuming ananconda is installed in ${HOME}/anaconda
      * `export PATH=${HOME}/anaconda/bin:${PATH}` # for [ba]sh
      * `setenv PATH ${HOME}/anaconda/bin:${PATH}` # for [t]csh
  * Make sure you have no left over from an old UV-CDAT in your `PATH`/`PYTHONPATH`,`LD_LIBRARY_PATH` etc...

## Bypassing firewalls

  * If your institution has tight ssl certificate/security issues try:
      * `conda config --set ssl_verify false`
      * `binstar config --set ssl_verify False` # it's not a typo ssl and verify are reversed

## Installing
## Installing from environment file

The easiest way to install an official stable release of uvcdat is to download the corresponding conda environment

* [2.12](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12.yml) **Linux**
* [2.12](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12-osx.yml) **OSX**
* [2.12-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12-nox.yml) **Linux**
* [2.12-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.12-nox-osx.yml) **OSX**
* [2.10](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.10.yml) **Linux and OSX**
* [2.10-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.10-nox.yml) **Linux and OSX**
* [2.8](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.8.yml) **Linux and OSX**
* [2.8-nox](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.6.yml) **Linux**
* [2.6](https://raw.githubusercontent.com/UV-CDAT/uvcdat/master/conda/2.6.yml) **Linux**

Once downlowded simply run:

```
conda env create -f 2.12.yml
```

## Installing from conda channels

Alternatively you can regular conda commands to generate the environment

### Actual install

  * `conda create -n uvcdat-2.x.y uvcdat -c conda-forge -c uvcdat`
  * `source activate uvcdat-2..x.y`

## Partial Installation

If you're interested in a "cdat-lite", you can install just a few packages instead of everything:

  * `conda create -n myvcs vcs -c conda-forge -c uvcdat` will get you the `vcs` module (along with CDMS2, which is one of its dependencies)
  * `conda create -n mycdms2 cdms2 -c conda-forge -c uvcdat` will install just the `cdms2` module
  * `conda create -n cdat_lite cdms2 cdutil -c conda-forge -c uvcdat` will get you both `cdms2` and `cdutil`.


## Conda environment

  * `conda create -n [YOUR_ENV_NAME_HERE] uvcdat -c conda-forge -c uvcdat `
  * `source activate [YOUR_ENV_NAME_HERE]`
  * `conda env list` list your available conda envs
  * `conda create -n [YOUR_ENV_NAME_HERE] --clone ENV` to clone an environment and add to it
  * To learn more about conda environments see: http://conda.pydata.org/docs/using/envs.html

## Creating your own environment with additional packages

The beauty of anaconda is that it let you create and add enviroments at
will, you can create you own environment with whatever python package you
fancy using the following command
```
conda create -n [YOUR_ENV_NAME_HERE] uvcdat -c uvcdat/label/nightly -c conda-forge -c uvcdat [YOUR_DESIRED_ADDITIONAL_PACKAGES_HERE]
```
## Adding additional packages after the fact

Let's say you would like to add `jupyter` package *after* you installed uvcdat
Simply run (while in your environment)
```
source activate [YOUR_ENV_NAME_HERE]
conda install jupyter -c conda-forge
```

## Multi users environments

  * see [this page](Anaconda_Multi_Users)

## Offline installation
  * see [this page](Anaconda_Offline_Installation)