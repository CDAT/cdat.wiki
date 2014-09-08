###Supporting Ubuntu 13.x and 14.x
Current Stable Release 1.5

---

###System Requirements 

    sudo apt-get install cmake cmake-curses-gui wget libqt4-dev libpng12-dev libxml2-dev libxslt1-dev xorg-dev sqlite3 libsqlite3-dev libbz2-dev libgdbm-dev libxt-dev libssl-dev gfortran g++ qt4-dev-tools tcl-dev tk-dev libgdbm-dev libdb-dev libicu-dev libxi-dev libglu1-mesa-dev libgl1-mesa-dev libqt4-opengl-dev libbz2-dev 

---

##Installing the Binaries (Strongly Suggested)
**You must be Root**

    sudo -s

From a bash shell

    cd /
    wget --no-check-certificate http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/UV-CDAT-1.5.1-Ubuntu-13.10-64bit.tar.bz2 
    tar xvjf UV-CDAT-1.5.1-Ubuntu-13.10-64bit.tar.bz2
    source /usr/local/uvcdat/1.5.1/bin/setup_runtime.sh

* Bash users add `source /usr/local/uvcdat/1.5.1/bin/setup_runtime.sh` to your `~/.bashrc` file
* Tsh users add  `source /usr/local/uvcdat/1.5.1/bin/setup_runtime.tsh' to your `~/tshrc` file

#####Skip to Running UV-CDAT GUI

---

##Building from Source (Any Users)
###Building & Install
From the command line using bash shell    
Change YY-MM-DD to todays date    
To install the full UV-CDAT add -DCDAT_BUILD_PARALLEL=ON    

    export GIT_SSL_NO_VERIFY=1
    cd ~/
    git clone git://github.com/UV-CDAT/uvcdat.git
    mkdir build-uvcdat
    cd build-uvcdat
    cmake ../uvcdat -DCMAKE_INSTALL_PREFIX=/usr/local/uvcdat/YY-MM-DD
    make -j4
    source /usr/local/uvcdat/YY-MM-DD/bin/setup_runtime.sh

* Bash users add `source /usr/local/uvcdat/1.5.1/bin/setup_runtime.sh` to your `~/.bashrc` file
* Tsh users add  `source /usr/local/uvcdat/1.5.1/bin/setup_runtime.tsh' to your `~/tshrc` file

---

###Testing
Running the test suite

    cd ~/uvcdat-build
    ctest -j4

To post the results to the UV-CDAT Dashboard

    ctest -D Experimental

---

###Running UV-CDAT GUI

    uvcdat

![alt text](http://uvcdat.llnl.gov/media/images/uv-cdat_new_window.png) 

Need help, view our [tutorials](http://uvcdat.llnl.gov/tutorials.html)