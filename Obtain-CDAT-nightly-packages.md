Nightly (or near nightly) versions of CDAT can be obtained as follow:

Substitute `$PYVER` with your python version `3.6` or `2.7`

Linux
```
conda create -n nightly cdat python=$PYVER -c cdat/label/nightly -c conda-forge
```

Mac
```
conda create -n nightly cdat python=$PYVER  -c cdat/label/nightly -c conda-forge
```

This command creates a version named nightly which is used in the next command to activate it. It takes some of the packages from the nightly indicated in  ```-c cdat/label/nightly``` and some of them from the most recent release of CDAT indicated in ```-c cdat cdat```

```
source activate nightly
```
This commands sets up the environment for execution of python with the uvcdat packages.