> [Wiki](Home) ▸ [[Documentation]] ▸ **Install**

 UV-CDAT is installed via Anaconda

Due to a bug in conda, the following version of conda will not install properly
`4.3.13` `4.3.14` `4.3.15` `4.3.16` .`4.3.17`
Hence please make sure your version of conda is not one of the above-metioned
To be safe run:

```
conda install -n root "conda<4.3.14"
```

```
conda create -n uvcdat uvcdat -c uvcdat -c conda-forge -c uvcdat
source activate uvcdat
```

For more details see:

* [[Install using Anaconda]] - Installation instructions for Anaconda users.

* [Obtain UV-CDAT nightly](https://github.com/UV-CDAT/uvcdat/wiki/Obtain-UV-CDAT-nightly-packages) - Install UV-CDAT nightlies. 

For older releases installation instructions see:

* [Older releases installation instructions](https://github.com/UV-CDAT/uvcdat/wiki/Installation-Instruction-pre-2.6)

