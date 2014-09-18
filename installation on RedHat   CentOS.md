###Supporting RedHat6 / CentOS6
Current Stable Release 1.5

---

###System Requirements (Must be Root)
**You must have access to the EPEL Repos** [help link](http://www.thegeekstuff.com/2012/06/enable-epel-repository)

    sudo yum install cmake cmake-gui wget libpng-devel libxml2-devel libxslt-devel xorg* sqlite-devel bzip2 gdbm-devel libXt-devel openssl-devel gcc-gfortran libgfortran tcl-devel tk-devel libdbi-devel libicu-devel libXi-devel mesa-libGLU-devel mesa-libGL-devel PyQt4-devel gcc-c++ patch

---
###[Qt](http://qt-project.org) 
* **RedHat**

        cd /
        wget http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/qt-RH6-64bit-4.8.5.tar.bz2
        mv qt-RH6-64bit-4.8.5.tar.bz2 qt-RH6-64bit-4.8.5.tar
        tar xvjf qt-RH6-64bit-4.8.5.tar

  * please add Qt to your path (example in bash) add this to your .bashrc

          export Qt=/usr/local/Qt/4.8.5/bin/
          export PATH=$PATH:$Qt

* **CentOS**

        wget http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/qt-CentOS-6.3-64bit-4.8.4.tar.bz2
        tar xvjf qt-CentOS-6.3-64bit-4.8.4.tar.bz2

  * please add Qt to your path (example in bash) add this to your .bashrc

          export Qt=/usr/local/uvcdat/Qt/4.8.5/bin/
          export PATH=$PATH:$Qt

---

##Installing the Binaries (Strongly Suggested)
**You must be Root**
 
    sudo -s

From a bash shell

    cd /
    wget --no-check-certificate http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/UV-CDAT-1.5.1-RedHat6-64bit.tar.bz2
    tar xvjf UV-CDAT-1.5.1-RedHat6-64bit.tar.bz2
    source /usr/local/uvcdat/1.5.1/bin/setup_runtime.sh

* Bash users add `source /usr/local/uvcdat/1.5.1/bin/setup_runtime.sh` to your `~/.bashrc` file
* Csh users add  `source /usr/local/uvcdat/1.5.1/bin/setup_runtime.csh` to your `~/.cshrc` file

#####Skip to Running UV-CDAT GUI

---

##Building from Source (Any User)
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
* Csh users add  `source /usr/local/uvcdat/1.5.1/bin/setup_runtime.csh` to your `~/.cshrc` file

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