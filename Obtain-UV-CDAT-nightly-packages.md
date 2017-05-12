Nightly (or near nightly) versions of UV-CDAT can be obtained as follow:

Due to a bug in conda, the following version of conda will not install properly
`4.3.13` `4.3.14` `4.3.15` `4.3.16` .`4.3.17`
Hence please make sure your version of conda is not one of the above-metioned
To be safe run:

```
conda install -n root "conda<4.3.13"
```

```
conda create -n nightly -c uvcdat/label/nightly -c conda-forge -c uvcdat uvcdat
```
This command creates a version named nightly which is used in the next command to activate it. It takes some of the packages from the nightly indicated in  ```-c uvcdat/label/nightly``` and some of them from the most recent release of uvcdat indicated in ```-c uvcdat uvcdat```

```
source activate nightly
```
This commands sets up the environment for execution of python with the uvcdat packages.

We also recommend installing jupyter into your environment, this can be done either at creation time:
```
conda create -n nightly -c uvcdat/label/nightly -c conda-forge -c uvcdat uvcdat jupyter
```

or after the fact
```
source activate nightly
conda install jupyter
```
