###Supporting Mac OS X 10.8.x and 10.9.x 
Current Stable Release 1.5

---

##Installing the Binaries (Strongly Suggested)
####System Requirements (Must Be Root)
Download and install these files 
* [Qt](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/qt-mac-opensource-4.8.5.dmg/download)
* [gfortran](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/gfortran-4.8.2-MountainLion.dmg/download)
* [uvcdat](http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/UV-CDAT-1.5.1-Darwin-10.8.tar.bz2/download)

#### Installing uvcdat (Must Be Root)
From a bash shell

    sudo mv ~/Downloads UV-CDAT-1.5.1-Darwin-10.8.tar.bz2 /
    sudo -s
    cd /
    tar xvjf UV-CDAT-1.5.1-Darwin-10.8.tar.bz2
    source /usr/local/uvcdat/1.5.1/bin/setup_runtime.sh

* Bash users add `source /usr/local/uvcdat/1.5.1/bin/setup_runtime.sh` to your `~/.bash_profile` file
* Tsh users add  `source /usr/local/uvcdat/1.5.1/bin/setup_runtime.tsh' to your `~/tsh_profile` file

#####Skip to Running UV-CDAT GUI

---

##Building from Source 
####System Requirements (Must Be Root)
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

####Building & Install (Any User)
From the command line using bash shell    
Change YY-MM-DD to todays date    
To install the full UV-CDAT add -DCDAT_BUILD_PARALLEL=ON    

    export GIT_SSL_NO_VERIFY=1
    cd ~/
    git clone git://github.com/UV-CDAT/uvcdat.git
    mkdir uvcdat-build
    cd uvcdat-build
    cmake ../uvcdat -DCMAKE_INSTALL_PREFIX=~/uvcdat-app/YY-MM-DD -DGIT_PROTOCOL=http://
    make -j4
    source ~/uvcdat-app/YY-MM-DD/bin/setup_runtime.sh

* Bash users add `source ~/uvcdat-app/YY-MM-DD/bin/setup_runtime.sh` to your `~/.bash_profile` file
* Tsh users add  `source ~/uvcdat-app/YY-MM-DD/bin/setup_runtime.tsh' to your `~/tsh_profile` file
* [Which remote URL should I use](https://help.github.com/articles/which-remote-url-should-i-use)

---

###Testing
Running the test suite (Don't forget to source setup_runtime.sh)

    cd ~/uvcdat-build
    ctest -j4

To post the results to the UV-CDAT Dashboard

    ctest -D Experimental

---

###Running UV-CDAT GUI (Don't forget to source setup_runtime.sh)

    uvcdat

![alt text](http://uvcdat.llnl.gov/media/images/uv-cdat_new_window.png) 

Need help, view our [tutorials](http://uvcdat.llnl.gov/tutorials.html)

[Xcode]: https://developer.apple.com/xcode/downloads/
[CMAKE]: http://www.cmake.org
[Qt4]: http://qt-project.org