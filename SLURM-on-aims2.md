# Running with SLURM on aims2
## aims2 configuration and accounts
aims2 has 8 nodes named greyworm1, ..., greyworm8. These nodes are only available through aims2. Once your account is available you can login into them even though you rarely need to do so. There is also has an nfs mounted drive on /opt/nfs. You'll need a directory setup for your own use. See Tony for an account. 
## setup uv-cdat
Once your account login to aims2 with

ssh -Y aims2

This will pass your X environment to aims2.  Note that it does not pass to any greyworm, which is a problem if you're running an app that creates png files.  Diagnostics do just that.  This issue is solved with the subsequent build. Once your /opt/nfs/username directory is setup, go there and clone uvcdat in a directory named uvcdat.  The goal is to create a version that runs in this nfs directory.  Next create a build directory such as build_nfs and move into this directory. Run

cmake ../uvcdat/ -DCMAKE_INSTALL_PREFIX=../nfs_uvcdat -DCDAT_BUILD_GUI=OFF -DCDAT_BUILD_PARALLEL=ON -DCDAT_BUILD_OFFSCREEN=ON

Once complete run

make -j8

A version of uvcdat is now available by running

source /opt/nfs/username/nfs_uvcdat/bin/setup_runtime.csh

Three features are available: parallel processing, creating png files offline and no gui.  Note the last 2 features are related. To view png files you'll need a second session to run

gthumb filename

## Setup uvcmetrics
The version of uvcmetrics in uvcdat is whatever version that was included at the time of the release. To get a later version in /opt/nfs/username create uvcmetrics and go into this directory.  Clone a branch from github
#!/bin/bash
echo hello
source /opt/nfs/username/11_03_15/bin/setup_runtime.sh
mpirun -n 2 python /opt/nfs/username/uvcmetrics/src/python/mpi_examples/simple.py

setenv UVCDAT_ANONYMOUS_LOG no
## Interacting with SLURM
SLURM has 2 basic interfaces: srun and sbatch. Run srun with
srun -N1 mpirun -n 2 /opt/nfs/username/uvcmetrics/src/python/mpi_examples/simple.py