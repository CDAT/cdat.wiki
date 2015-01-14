##  Checkout developers source tree
1 . Clone
``` 
git clone git@github.com:UV-CDAT/uvcdat.git
```
2 Setup developement environment
```
cd uvcdat
scripts/setup_for_development.sh
```
3. Commit
```
git fetch --all -p  
git checkout master  
git reset --hard origin/master  
git checkout -b your_branch_name  
```
4. Add/Remove/Change and then Commit
```
git commit  
git push origin HEAD  
```
5. Visit [UV-CDAT Github] (https://github.com/UV-CDAT/uvcdat/pulls) to create a pull request

## Create release tarball

6. Make a directory for the building of UV-CDAT
```
mkdir /Users/williams13/work/uvcdata
```
7. Change directory to the newly created directory
```
cd /Users/williams13/work/uvcdata
```
8. Get the master source code from the Git repository
```
git clone –b release-2.1.0 git://github.com/UV-CDAT/uvcdat.git
```
9. Make a build directory to build UV-CDAT 
```
mkdir build_uvcdat
```
10. Change directory to the newly created build directory
```
cd build_uvcdat
```
11.  Make sure to remove the old 2.1.0 installation (the version you are building)
```
sudo rm –rf /usr/local/uvcdat/2.1.0
```
12. Choose which option to build in ccmake: DEFAULT or FULL
```
CMAKE_BUILD_MODE=<LEAN,DEFAULT,ALL>
```
13. BASIC BUILD: Create the BASIC makefile from the Cmake command
```
sudo cmake -DCMAKE_INSTALL_PREFIX=/usr/local/uvcdat/2.1.0 -DCDAT_DOWNLOAD_SAMPLE_DATA=OFF ../uvcdat
```
14. FULL BUILD
```
sudo cmake -DCDAT_BUILD_MODE=ALL 
-DCMAKE_INSTALL_PREFIX=/usr/local/uvcdat/2.1.0 -DCDAT_DOWNLOAD_SAMPLE_DATA=OFF ../uvcdat
```
15. Make the installation 
```
sudo make -j4
```
16. Make sure to remove all traces of any old UV-CDAT settings
```
rm $HOME/.uvcdat
```
17. Source the setup to make sure the environment variables are set properly
```
source /usr/local/uvcdat/2.1.0/bin/setup_runtime.sh
```
18. Verify that you are pointing to the newly created python in the /usr/local/uvcdat/2.1.0 subdirectory
```
which python
```
19. Run Python
```
python
```
20. Import vcs to create a new $HOME/.uvcdat for testing. Also remember to answer “yes” to the question
```
>>> import vcs   ### answer yes and exist python
```
21. Run Ctest to verify that UV-CDAT is installed properly
```
sudo ctest -j4 -D Experimental
```
22. If you do not get 100% tests passed, then report all errors to the team to fix the errors and stop the process. Do not proceed until ALL errors have been fixed, then proceed back to step 1
```
100% tests passed, 0 tests failed out of 342
```
23. Total Test time (real) = 595.29 sec 
100% tests passed, 0 tests failed out of 342

24. Change directory up one level to the easily find the TARBALL. 
```
cd ../
```
25. Create the TARBALL.
```
tar -czPvf UV-CDAT-2.1.0-Ubuntu-13.10-64bit.tar.gz /usr/local/uvcdat/2.1.0
```

26. If you do not have an admin account then you will not be able to upload the TARBALL
```
Using a browser (firefox), go to https://sourceforge.net/projects/cdat/ and login
```

27. Go to (or create) the release version number
```
Select “Files” in the tool bar, then select “Releases”, then “UV-CDAT”
If the release version number (e.g., 2.1.0) is not there, then add the release number (e.g., 2.1.0) folder by selecting the “Add Folder”. If the release version number is there, then select it
```

28. Upload TARBALL
```
Upload your TARBALL from your directory by selecting the “Add File” button.
```

