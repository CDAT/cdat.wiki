# CDAT "offline" installation:
<aside class="warning">

    Install a brand new Anaconda if you only want the packages needed for 
    CDAT and Anaconda on the "offline" machine 

</aside>

* Download the latest Anaconda on your online machine.
```bash
# This can be ran from any directory, we recommend $HOME or an empty directory
if [ `uname` = "Linux" ]; then wget -q https://repo.continuum.io/archive/Anaconda2-5.1.0-Linux-x86_64.sh -O anaconda.sh; fi
if [ `uname` = "Darwin" ]; then wget -q https://repo.continuum.io/archive/Anaconda2-5.1.0-MacOSX-x86_64.sh -O anaconda.sh; fi
bash anaconda.sh -b -p `pwd`/anaconda2
export PATH=`pwd`/anaconda2/bin:${PATH}
conda install -n base conda-build
cd anaconda2/pkgs
wget --no-check -i urls.txt  #To get all the anaconda original tarballs from continuum.io repository.
```

* Install CDAT on your "online" machine using the standard procedure.
       
  * [https://github.com/UV-CDAT/uvcdat/wiki/Install](https://github.com/CDAT/cdat/wiki/Install)

```bash
conda install -n base conda-build
conda create -n cdat -c conda-forge -c cdat cdat
source activate cdat
```

* Copy/Install Anaconda on your offline machine.
* Copy all the packages to your offline machine channel.

```bash
scp miniconda.sh offline.machine:$SOMEPATH/miniconda.sh
if [ `uname` = "Linux" ]; then scp anaconda2/pkgs/*.tar.bz2 offline.machine:$SOMEPATH/my_channel/linux-64 ; fi
if [ `uname` = "Darwin" ]; then scp anaconda2/pkgs/*.tar.bz2 offline.machine:$SOMEPATH/my_channel/osx-64 ; fi

# or any other means you have to transfer to the offline machine
# Now on the `offline` machine

```bash
cd $SOMEPATH
bash ./anaconda.sh -b -p `pwd`/anaconda2  # where -b stand for batch mode
export PATH=`pwd`/anaconda2/bin/:$PATH
```

* Create a index of your new channel using the "conda index" command.

```bash
conda index `pwd`/my_channel/osx-64/
mkdir `pwd`/my_channel/noarch/
conda index `pwd`/my_channel/noarch
```

* Create a cdat environment on your offline machine using your new local channel.

```bash
conda create -n cdat cdat -c file:/`pwd`/my_channel --offline
source activate cdat
```