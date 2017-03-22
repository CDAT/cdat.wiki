> [Wiki](Home) ▸ [[Install]] ▸ **Install using Anaconda**

Starting with 2.4.1 we offer an installation for anaconda users under linux-64 or osx-64.
Support for Windows is not available yet.

## MAC Specific Requirements
  * No Mac specific requirement since 2.6.1

## **All** Platforms System Requirements

  * [Anaconda](https://www.continuum.io/)
  * Make sure anaconda is in your PATH (assuming ananconda is installed in ${HOME}/anaconda
      * `export PATH=${HOME}/anaconda/bin:${PATH}` # for [ba]sh
      * `setenv PATH ${HOME}/anaconda/bin:${PATH}` # for [t]csh
  * Make sure you have no left over from an old UV-CDAT in your `PATH`/`PYTHONPATH`,`LD_LIBRARY_PATH` etc...

## Bypassing firewalls

  * If your institution has tight ssl certificate/security issues try:
      * `conda config --set ssl_verify false`
      * `binstar config --set verify_ssl False` # it's not a typo ssl and verify are reversed

## Installing

  * `conda create -n uvcdat-2.x.y -c uvcdat/label/2.8 -c conda-forge -c uvcdat uvcdat`
  * `source activate uvcdat-2..x.y`

## Partial Installation

If you're interested in a "cdat-lite", you can install just a few packages instead of everything:

  * `conda create -n vcs -c uvcdat/label/2.8 -c conda-forge -c uvcdat vcs` will get you the `vcs` module (along with CDMS2, which is one of its dependencies)
  * `conda create -n cdms2 -c conda-forge -c uvcdat cdms2 ` will install just the `cdms2` module
  * `conda create -n cdat_lite -c conda-forge -c uvcdat cdms2 cdutil ` will get you both `cdms2` and `cdutil`.


## Conda environment

  * `conda create -n [YOUR_ENV_NAME_HERE] -c conda-forge -c uvcdat uvcdat `
  * `source activate [YOUR_ENV_NAME_HERE]`
  * `conda env list` list your available conda envs
  * `conda create -n [YOUR_ENV_NAME_HERE] --clone ENV` to clone an environment and add to it
  * To learn more about conda environments see: http://conda.pydata.org/docs/using/envs.html

## Creating your own environment with additional packages

The beauty of anaconda is that it let you create and add enviroments at
will, you can create you own environment with whatever python package you
fancy using the following command
```
conda create -n [YOUR_ENV_NAME_HERE] -c conda-forge -c uvcdat/label/nightly -c uvcdat uvcdat  [YOUR_DESIRED_ADDITIONAL_PACKAGES_HERE]
```
## Adding additional packages after the fact

Let's say you would like to add `jupyter` package *after* you installed uvcdat
Simply run (while in your environment)
```
source activate [YOUR_ENV_NAME_HERE]
conda install -c conda-forge jupyter
```

## Multi users environments

  * see [this page](Anaconda_Multi_Users)

## Offline installation
  * see [this page](Anaconda_Offline_Installation)