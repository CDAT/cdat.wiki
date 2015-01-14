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
* Change directory to the newly created build directory
```
cd build_uvcdat
```

*  Make sure to remove the old 2.1.0 installation (the version you are building)
```
sudo rm –rf /usr/local/uvcdat/2.1.0
```

* Choose which option to build in ccmake: DEFAULT or FULL
```
CMAKE_BUILD_MODE=<LEAN,DEFAULT,ALL>
```

* BASIC BUILD: Create the BASIC makefile from the Cmake command
```
sudo cmake -DCMAKE_INSTALL_PREFIX=/usr/local/uvcdat/2.1.0 -DCDAT_DOWNLOAD_SAMPLE_DATA=OFF ../uvcdat
```

* FULL BUILD
```
sudo cmake -DCDAT_BUILD_MODE=ALL 
-DCMAKE_INSTALL_PREFIX=/usr/local/uvcdat/2.1.0 -DCDAT_DOWNLOAD_SAMPLE_DATA=OFF ../uvcdat
```

* Make the installation 
```
sudo make -j4
```

* Make sure to remove all traces of any old UV-CDAT settings
```
rm $HOME/.uvcdat
```

* Source the setup to make sure the environment variables are set properly
```
source /usr/local/uvcdat/2.1.0/bin/setup_runtime.sh
```

* Verify that you are pointing to the newly created python in the /usr/local/uvcdat/2.1.0 subdirectory
```
which python
```

* Run Python
```
python
```

* Import vcs to create a new $HOME/.uvcdat for testing. Also remember to answer “yes” to the question
```
>>> import vcs   ### answer yes and exist python
```

* Run Ctest to verify that UV-CDAT is installed properly
```
sudo ctest -j4 -D Experimental
```

* If you do not get 100% tests passed, then report all errors to the team to fix the errors and stop the process. Do not proceed until ALL errors have been fixed, then proceed back to step 1
```
100% tests passed, 0 tests failed out of 342
```

* Total Test time (real) = 595.29 sec 
100% tests passed, 0 tests failed out of 342

* Change directory up one level to the easily find the TARBALL. 
```
cd ../
```

* Create the TARBALL.
```
tar -czPvf UV-CDAT-2.1.0-Ubuntu-13.10-64bit.tar.gz /usr/local/uvcdat/2.1.0
```

* If you do not have an admin account then you will not be able to upload the TARBALL
```
Using a browser (firefox), go to https://sourceforge.net/projects/cdat/ and login
```

* Go to (or create) the release version number
```
Select “Files” in the tool bar, then select “Releases”, then “UV-CDAT”
If the release version number (e.g., 2.1.0) is not there, then add the release number (e.g., 2.1.0) folder by selecting the “Add Folder”. If the release version number is there, then select it
```

* Upload TARBALL
```
Upload your TARBALL from your directory by selecting the “Add File” button.
```
