Nightly (or near nightly) versions of UV-CDAT can be obtained as follow:

```
conda create -n nightly uvcdat -c uvcdat/label/nightly -c conda-forge -c uvcdat
```
This command creates a version named nightly which is used in the next command to activate it. It takes some of the packages from the nightly indicated in  ```-c uvcdat/label/nightly``` and some of them from the most recent release of uvcdat indicated in ```-c uvcdat uvcdat```

```
source activate nightly
```
This commands sets up the environment for execution of python with the uvcdat packages.

Nightlies also come with Python3 as a possibility

esmpy for python3 is not in conda-forge yet, so you will need a special channel added for with Linux or Mac OSX

Linux

```
conda create -n nightly -c nesii/channel/dev-esmf  -c uvcdat/label/nightly -c conda-forge -c uvcdat vcs vcsaddons matplotlib ipython jupyter nb_conda mesalib "python>3"
```

Mac OSX

```
conda create -n nightly  -c uvcdat/label/nightly -c nadeau1  -c conda-forge -c uvcdat vcs vcsaddons matplotlib ipython jupyter nb_conda mesalib "python>3"
```
