> [Wiki](Home) ▸ [[Build]] ▸ **Build on Ubuntu**

## System Requirements
Visit [[System Requirements]] for more information

## Building from Source using GIT
* From the command line using bash shell or if using C shell, then use setup_runtime.csh
in the instructions below.
* Change the YY-MM-DD format to current date.
* There are [more command options](https://github.com/UV-CDAT/uvcdat/wiki/Install-from-source-command-line-options)
* Follow the instructions below:
```
    export GIT_SSL_NO_VERIFY=1
    cd ~/
    git clone --branch uvcdat-2.0.0 https://github.com/UV-CDAT/uvcdat.git
    mkdir build-uvcdat
    cd build-uvcdat
    cmake ../uvcdat -DGIT_PROTOCOL=git:// -DCMAKE_INSTALL_PREFIX=~/uvcdat-latest/YY-MM-DD
    make -j4
    source ~/uvcdat-latest/YY-MM-DD/bin/setup_runtime.sh
```
## Build Issues
Visit [[Build Issues]] for more information

## Testing
Running the test suite
````
    cd ~/uvcdat-build
    ctest -j4
```

To post the results to the UV-CDAT Dashboard
```
    ctest -D Experimental
```
