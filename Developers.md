##  Checkout developers source tree
* Clone
``` 
git clone git@github.com:UV-CDAT/uvcdat.git
```

* Setup developement environment
```
cd uvcdat
scripts/setup_for_development.sh
```

* Commit
```
git fetch --all -p  
git checkout master  
git reset --hard origin/master  
git checkout -b your_branch_name  
```
* Add/Remove/Change and then Commit
```
git commit  
git push origin HEAD  
```
* Visit [UV-CDAT Github] (https://github.com/UV-CDAT/uvcdat/pulls) to create a pull request

## Create release tarball

* Make a directory for the building of UV-CDAT
```
mkdir /Users/williams13/work/uvcdata
```
* Change directory to the newly created directory
```
cd /Users/williams13/work/uvcdata
```

* Get the master source code from the Git repository
```
git clone –b release-2.1.0 git://github.com/UV-CDAT/uvcdat.git
```

* Make a build directory to build UV-CDAT 
```
mkdir build_uvcdat
```

5
cd build_uvcdat
6
sudo rm –rf /usr/local/uvcdat/2.1.0




DO ONE OR THE OTHER TO BUILD BASIC OR FULL

7
BASIC BUILD

sudo cmake -DCMAKE_INSTALL_PREFIX=/usr/local/uvcdat/2.1.0 -DCDAT_DOWNLOAD_SAMPLE_DATA=OFF ../uvcdat
7
FULL BUILD

sudo cmake -DCDAT_BUILD_MODE=ALL 
-DCMAKE_INSTALL_PREFIX=/usr/local/uvcdat/2.1.0 -DCDAT_DOWNLOAD_SAMPLE_DATA=OFF ../uvcdat


8
sudo make -j4
9
rm $HOME/.uvcdat
10
source /usr/local/uvcdat/2.1.0/bin/setup_runtime.sh
11
which python
12
python
13
>>> import vcs   ### answer yes and exist python
14
sudo ctest -j4 -D Experimental
15
100% tests passed, 0 tests failed out of 342
16
100% tests passed, 0 tests failed out of 342


17
cd ../
18
tar -czPvf UV-CDAT-2.1.0-Ubuntu-13.10-64bit.tar.gz /usr/local/uvcdat/2.1.0

19
Using a browser (firefox), go to https://sourceforge.net/projects/cdat/ and login
20
Select “Files” in the tool bar, then select “Releases”, then “UV-CDAT”
If the release version number (e.g., 2.1.0) is not there, then add the release number (e.g., 2.1.0) folder by selecting the “Add Folder”. If the release version number is there, then select it
21
Upload your TARBALL from your directory by selecting the “Add File” button.
```