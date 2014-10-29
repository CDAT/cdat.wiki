### Supporting Mac OS X 10.8.x and 10.9.x 
Current Stable Release 2.0

---

## Installing the Binaries (Strongly Suggested)

#### System Requirements (Must Be Root)

Download and install these files for your version only
* [Qt](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/2.0.0/qt-opensource-mac-4.8.6-1.dmg/download)
* [gfortran 10.8](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/2.0.0/gfortran-4.8.2-MountainLion.dmg/download)
* [gfortran 10.9](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/2.0.0/gfortran-4.9.0-Mavericks.dmg/download)
* [uvcdat 10.8](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/2.0.0/UV-CDAT-2.0.0-Darwin-10.8.tar.gz/download)
* [uvcdat 10.9](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/2.0.0/UV-CDAT-2.0.0-Mac-10.9.tar.gz/download)

#### Installing uvcdat (Must Be Root)

From a bash shell

    sudo mv ~/Downloads/UV-CDAT-2.0.0-Mac-10.X.tar.gz /
    sudo -s
    cd /
    tar xvjf UV-CDAT-2.0.0-Mac-10.X.tar.gz
    source /usr/local/uvcdat/2.0.0/bin/setup_runtime.sh

**Skip to [Running UV-CDAT GUI](#running-uv-cdat-gui)**

---

## Building from Source

#### System Requirements (Must Be Root)

Download and install these files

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
Change YY-MM-DD to todays date    
There are [more command options](https://github.com/UV-CDAT/uvcdat/wiki/Install-from-source-command-line-options)

    export GIT_SSL_NO_VERIFY=1
    cd ~/
    git clone --branch uvcdat-2.0.0 https://github.com/UV-CDAT/uvcdat.git
    mkdir build-uvcdat
    cd build-uvcdat
    cmake ../uvcdat -DCMAKE_INSTALL_PREFIX=~/uvcdat-2.0.0/YY-MM-DD
    #repeat this line
    cmake ../uvcdat -DCMAKE_INSTALL_PREFIX=~/uvcdat-2.0.0/YY-MM-DD
    make -j4
    source /usr/local/uvcdat/YY-MM-DD/bin/setup_runtime.sh

* Bash users add `source ~/uvcdat-2.0.0/YY-MM-DD/bin/setup_runtime.sh` to your `~/.bashrc` file
* Csh users add  `source ~/uvcdat-2.0.0/YY-MM-DD/bin/setup_runtime.csh` to your `~/.cshrc` file
---

### Testing

Running the test suite (Don't forget to source setup_runtime.sh)

    cd ~/uvcdat-build
    ctest -j4

To post the results to the UV-CDAT Dashboard

    ctest -D Experimental

---

### Running UV-CDAT GUI

(Don't forget to source setup_runtime.sh)

    uvcdat

![alt text](http://uvcdat.llnl.gov/media/images/uv-cdat_new_window.png) 

Need help, view our [tutorials](http://uvcdat.llnl.gov/tutorials.html)

[Xcode]: https://developer.apple.com/xcode/downloads/
[CMAKE]: http://www.cmake.org
[Qt4]: http://qt-project.org