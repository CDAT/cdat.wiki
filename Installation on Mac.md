###Supporting Mac OS X 10.8.x and 10.9.x 
Current Stable Release 1.5

---

##We strongly suggest installing from binaries

---

##Installing the Binaries
###System Requirements
* **You must be Root**
* [Qt](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/qt-mac-opensource-4.8.5.dmg/download)
* [gfortran](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/gfortran-4.8.2-MountainLion.dmg/download)
* [uvcdat](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/UV-CDAT-1.5.1-Darwin-10.8.tar.bz2/download)

### Installing uvcdat
From a bash shell

    mv ~/Downloads/UV-CDAT-1.5.1-Darwin-10.8.tar.bz2 /
    tar xvjf UV-CDAT-1.5.1-Darwin-10.8.tar.bz2
    source /usr/local/uvcdat/1.5.1/bin/setup_runtime.sh

**Now add `source /usr/local/uvcdat/1.5.1/bin/setup_runtime.sh` to the bottom of your `~/.bashrc` file**
#####Skip to Running UV-CDAT GUI

---

##Building from Source
###System Requirements

1. [Xcode] - [download link](http://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12)
  * once Xcode is installed  --> start Xcode --> click Xcode in the Menu Bar --> choose Preferences --> click Downloads --> Under Components download Command Line Tools
  ![alt text](http://uvcdat.llnl.gov/media/images/wiki/commandline-tools.gif) 
2. [CMAKE]
  * [64 bit download link](http://www.cmake.org/files/v3.0/cmake-3.0.1-Darwin64-universal.dmg)
  * [32 bit download link](http://www.cmake.org/files/v3.0/cmake-3.0.1-Darwin-universal.dmg)
3. [Qt4] - [download link](http://download.qt-project.org/official_releases/qt/4.8/4.8.6/qt-opensource-mac-4.8.6-1.dmg)
4. Fortran - [download link](http://coudert.name/software/gfortran-4.8.2-MountainLion.dmg)

---

###Building & Install
From the command line using bash shell

    export GIT_SSL_NO_VERIFY=1
    cd ~/
    git clone git://github.com/UV-CDAT/uvcdat.git
    mkdir build-uvcdat
    cd build-uvcdat
    ccmake ../uvcdat
    make
    source /path/to/install/bin/setup_runtime.sh

**Now add `source /path/to/install/bin/setup_runtime.sh` to the bottom of your `~/.bashrc` file**

---

###Testing
Running the test suite

    cd ~/uvcdat-build
    ctest

To post the results to the UV-CDAT Dashboard

    ctest -D Experimental

To only test VCS

    ctest -VVV

---

###Running UV-CDAT GUI

    uvcdat

![alt text](http://uvcdat.llnl.gov/media/images/uv-cdat_new_window.png) 

Need help, view our [tutorials](http://uvcdat.llnl.gov/tutorials.html)

[Xcode]: https://developer.apple.com/xcode/downloads/
[CMAKE]: http://www.cmake.org
[Qt4]: http://qt-project.org