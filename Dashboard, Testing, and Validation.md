> [Wiki](Home) ▸ [[Documentation]] ▸ **Dashboard, Testing, and Validation**

The UVCDAT project is tested nightly by a variety of machines to ensure that the program builds and functions correctly. This page describes the process and documents both the existing tests and the wish lists of features that we need to cover.

## Resources
* [CDASH Dashboard] (https://open.cdash.org/index.php?project=UV-CDAT&display=project) - Continuous and Nightly Dashboard
* [Buildbot](Buildbot) - Continuous integration and testing system

## How it works
UVCDAT's CMake based build system includes a set of regression test targets. These targets, found in the testing subdirectory of the source tree are arbitrary scripts and programs that exercise various features and return status via their exit code. When UVCDAT is configured with the BUILD_TESTING flag turned on, these targets are built. To run them type "ctest" at a prompt from within the build directory.

A set of desktop machines have been configured via cronjobs to download the UVCDAT source code, build, run the tests, and submit the results every night to a [CDash](http://open.cdash.org/index.php?project=UV-CDAT) server running at kitware. By looking at the results one can easily see if any of the features described below are working properly on any given day.

### Technical Details

#### Testdata Repository

The [uvcdat-testdata repository](https://github.com/UV-CDAT/uvcdat-testdata) contains the baseline images for the regression tests. It is cloned by default to `${CMAKE_BINARY_DIR}/uvcdat-testdata`, though this can be configured to use another (possibly shared) location by changing the `UVCDAT_GIT_TESTDATA_DIR` cmake variable.

##### Fetching/Updating the baseline images
The "update-testdata" build target (e.g. `make update-testdata`) will:
1. Clone the testdata repo to the specified directory if the directory does not exist.
2. If the local directory is an existing, clean clone of the proper repository's master branch, the repository is updated.
3. A warning is printed if the update/clone fails, but the build will continue.

This target is executed every time make is invoked.

By default, history is not fetched for the testdata repo. The full repository history can be obtained by running `git clone --unshallow` in the uvcdat-testdata directory.

##### Adding/Updating a baseline image
To update a baseline image or add a new one, create a branch of the testdata repo and submit a pull request. Refer to the testdata pull request in any associated uvcdat pull requests to ensure that the repositories are updated appropriately.

```
git checkout -b new_branch_name
git add [files]
git commit
git push origin HEAD:new_branch_name
```

#### Dashboard setup
The dashboard submitter run jobs that run the cmake script located in the UVCDAT source code's CMake/dashboard/dashboard.cmake via a _crontab_ script like so:

> 0 5 * * * uvcdat_nightly.sh

And then the content of uvcdat_nighlty.sh would be (the exact PATH, DASHROOT, and DISPLAY may vary)
> export PATH=${PATH}:/Source/mpi/openmpi-1.4.4-install/bin:/Source/Qt/4.8.1/install/bin:/Users/demarle/bin:/opt/local/bin:/opt/local/sbin:/usr/bin:/bin:/urr/sbin:/sbin:/usr/local/bin:/usr/X11/bin;

> export DASHROOT=/Builds/CDAT; 

> export DASHTYPE=Nightly;

> export DISPLAY=:0;

> /opt/local/bin/ctest -S /Source/CDAT/improve_build/CMake/dashboard/dashboard.cmake,"improve_build;kargad_maclion;krishna.cmake" 2>&1 /Users/demarle/Desktop/cdatcdash.log

Other dashboard submitters choose to run top level scripts which encapsulate most of the above into a shorter cron entry. The important features though are the same. The job must run at a particular time (5 AM above), set up all the environment needed to run uvcdat unattended, and run UVCDAT's **dashboard.cmake** script via **ctest -S** and give it a git branch name such as **improve_build**, a submitting machine name such as **kargad_maclion**, and a sample customization script name such as **krishna.cmake** (which you can find in CMake/dashboards/).

#### Record a new test
The tests can run arbitrary scripts and executables.
It is anticipated that most of our tests will make use of UVCDAT's provenance based architecture to play back recorded actions taken in the UVCDAT GUI. To play back a recorded action we run uvcdat in scripted mode via:

> uvcdat -b recorded_vistrail_file.vt:chosen_state_tag_name\

> -a "datafile=${cdat_SOURCE_DIR}/path_to_datafile.nc\

> -e directory_to_place_resulting_imagefile.png

To make a new test:

1. Record a visualization:
Take some actions. 
2. Create aliases for any filenames you load so that we don't try to load full paths in your personal file system but instead can script a relative position to the cdat built to load them from.
   a. Vistrails->Builder
   b. Select CDMSVariable module, click configure
   c. In the Module Information tab, click on word "File" in the "file" parameter entry.
   d. Enter a parameter alias such as "datafile" in the Set Parameter popup dialog box
3. Create a tag for the current state so that we can play it back by name from script mode.
   a. Vistrails->Builder
   b. History tab
   c. Enter tag name such as "demonstrate_FOO" in the Tag field on the Properties tab.
4. From the file menu of the main uvcdat gui, click save project to save the vistrail in a file such as "testFOO.vt" in the source/testing directory.
5. Run UVCDAT and load the vistrail and ensure that you can play back the state.
6. Run it through the script interface described above as well.
   "cd install; bin/uvcdat -b "testFOO.vt:demonstrate_FOO -a datafile="filename.nc"
7. Add a new call to "add_test" to
${SRC}/testing/uvcdat/CMakeLists.txt, giving it your script and tag
name, your aliased datafile name, and a image result filename.
8. Run your test by compiling and running "ctest -V" (to just run your test instead of all of them, use "ctest -V -R \<name_of_your_test\>").
9. Copy the generated test image file from
${BLD}/Testing/Temporary/testname.pngstripped.png to ${BLD}/uvcdat-testdata/baselines/uvcdat/testname.png .
10. Rerun you test and make sure it passes locally.
11. Commit the modified CMakeList.txt file, your vistrail, the new
baseline image and any new data files required, and push it all to
github in the usual way. Note that the uvcdat-testdata repository is a separate repository from the source code and needs its own pull request.
12. Watch the nightly dashboards to see if the test fails on any other platforms.

## Existing Tests

0. successful build - indicated by 0 errors in the build Errors column of cdash.
The results of any of the remaining test are in the dashboard's Test:Pass|Fail columns. Click on the number of Passing/Failing tests to see details.
2. run_uvcdat - starts and quits the uvcdat GUI to verify that the built program will run
3. cdms_test - uses the VCS mesh fill operator to plot the testnc.nc file to verify we can do something meaningful
4. cdms_verify - runs cdms_test and compares the produced image against a known good result to verify that we are doing it correctly

## Test Wish List

?
* uvcdat basic import test: just try to import a lot of key modules (numpy, cdms2, cdtime, genutil, vcs, matplotlib) and others to make sure they are available and do not miss any supporting library
* cdms2 basic read test (no plots): import cdms2, open a file from sample_data, check that expected variables are here, read a subset of a masked variable, check the shape, the range and the number of unmasked points
* cdms2 basic write test: create a dummy variable with a time axis, write it to a file. Reopen and add one time step. Reopen and alter part of the file using a file variable
* vcs bg mode test: check that you can create a plot in bg=1 mode
* vcs projections test: check that you can make plots with at least 3 projection types (linear, mollweide, polar)
