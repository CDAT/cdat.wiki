###Supporting Ubuntu 13.x and 14.x
Current Stable Release 1.5

---

##We strongly suggest installing from binaries

---

###System Requirements
**You must be Root**

    sudo apt-get install cmake wget libqt4-dev libpng12-dev libxml2-dev libxslt1-dev xorg-dev sqlite3 libsqlite3-dev libbz2-dev libgdbm-dev libxt-dev libssl-dev gfortran g++ qt4-dev-tools tcl-dev tk-dev libgdbm-dev libdb-dev libicu-dev libxi-dev libglu1-mesa-dev libgl1-mesa-dev libqt4-opengl-dev libbz2-dev 

---

##Installing the Binaries
From a bash shell

    cd /
    wget http://sourceforge.net/projects/cdat/files/Releases/UV-CDAT/1.5/UV-CDAT-1.5.1-Ubuntu-13.10-64bit.tar.bz2/download
    tar xvjf UV-CDAT-1.5.1-Ubuntu-13.10-64bit.tar.bz2
    source /uvcdat/bin/setup_runtime.sh

Now add `source /uvcdat/bin/setup_runtime.sh` to the bottom of your `~/.bashrc` file