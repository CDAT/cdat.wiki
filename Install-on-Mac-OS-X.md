> [Wiki](Home) ▸ [[Install]] ▸ **Install on Mac OS X**

## Supporting Mac OS X 10.8.x and 10.9.x 
---

## Installing the Binaries (Strongly Suggested)

### System Requirements (Must Be Root)

Download and install these files for your version only
* [Qt](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/2.0.0/qt-opensource-mac-4.8.6-1.dmg/download)
* [gfortran 10.8](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/2.0.0/gfortran-4.8.2-MountainLion.dmg/download)
* [gfortran 10.9](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/2.0.0/gfortran-4.9.0-Mavericks.dmg/download)
* [uvcdat 10.8](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/2.0.0/UV-CDAT-2.0.0-Darwin-10.8.tar.gz/download)
* [uvcdat 10.9](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/2.0.0/UV-CDAT-2.0.0-Mac-10.9.tar.gz/download)

### Installing uvcdat (Must Be Root)

From a bash shell

    sudo mv ~/Downloads/UV-CDAT-2.0.0-Mac-10.X.tar.gz /
    sudo -s
    cd /
    tar xvjf UV-CDAT-2.0.0-Mac-10.X.tar.gz
    source /usr/local/uvcdat/2.0.0/bin/setup_runtime.sh

**Skip to [Running UV-CDAT GUI](#running-uv-cdat-gui)**