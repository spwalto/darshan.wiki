
This page will cover the basic steps on how to run a list of tests with a pre-existing (installed and built) LDMS implemented Darshan code (i.e. darshanconnector) on Voltrino and M. These application tests are part of the Darshan program and can be found under <darshan-prefix>/darshan-test/regression/test-cases/src/. 

Current darshanConnector Location
==========================================
Below are the current locations of the installed Darshan-LDMS integrated code (i.e. darshanConnector).
* M - darshanConnector code path --> /projects/ovis/\<machine-name\>/
* Voltrino - darshanConnector code path --> /projects/ovis/darshanConnector/ 

These paths also include the following scripts:
* set-darshan-\<machine-name\>-env.sh - Contains all the environment variables that need to be set before running an application test with the darshanConnector code.
```
module unload PrgEnv-intel/6.0.9
module load PrgEnv-gnu
export LD_PRELOAD=<path-to-darshan-install>/lib/libdarshan.so
export LD_LIBRARY_PATH=<path-to-LDMS-install>/lib/
#set env variables for ldms streams daemon testing
export DARSHAN_LDMS_STREAM=darshanConnector
export DARSHAN_LDMS_XPRT=sock
export DARSHAN_LDMS_HOST=<hostname>
export DARSHAN_LDMS_PORT=<port-number>
export DARSHAN_LDMS_AUTH=none
# determine which modules we want to publish to ldms streams 
#export DXT_ENABLE_LDMS= # posix and mpiio data will be collected
#export MPIIO_ENABLE_LDMS= #optional only if DXT is not enabled.
#export POSIX_ENABLE_LDMS= #optional only if DXT is not enabled. 
#export STDIO_ENABLE_LDMS=
#export HDF5_ENABLE_LDMS= 
#export EXTRA_ENABLE_LDMS= 
```

* darshan-test-run.sh - Contains commands to ```make install``` the darshanConnector code and run a (or all) Darshan application tests. 
```
source set-darshan-voltrino-env.sh
cd ovis && source my-ovis-build-env.sh
#compile code
cd /projects/ovis/darshanConnector/darshan/build/darshan-runtime/lib/
make && make install
# run darshan tests
cd /projects/ovis/darshanConnector/darshan/darshan-test/regression/
#set output directory
DTDIR=/lscratch/<usernam>/darshan-output
rm -r $DTDIR
./run-all.sh /projects/darshan/install $DTDIR cray-module-nersc
```

* build-darshan-\<machine-name\>.sh - Script to build and configure Darshan and link against an existing LDMS library on the system.
```
module swap PrgEnv-intel/6.0.9 PrgEnv-gnu
cd darshan/ && mkdir build/
./prepare.sh && cd build/
../configure --with-log-path=/projects/darshan/logs --prefix=/projects/darshan/install --with-jobid-env=PBS_JOBID CC=cc --with-ldms=/projects/ovis/darshanConnector/ovis/LDMS_install && make && make install
```
* To build HDF5 module for darshan, you must first load the module with ```module load cray-hdf5-parallel``` then run configure as follows: 
```
../configure --with-log-path=/projects/darshan/logs --prefix=/projects/darshan/install --with-jobid-env=PBS_JOBID CC=cc --with-ldms=/projects/ovis/darshanConnector/ovis/LDMS_install --enable-hdf5-mod --with-hdf5=/opt/cray/pe/hdf5-parallel/1.12.0.0/gnu/8.2  && make && make install
```

Run A Single MPIIO Test With DXT 
==========================================
Below are the instructions to run a single test (mpi-io-test.c) with the current darshanConnector code and scripts explained above.

## Double Check Test Scripts
First, you will want to double check the test scripts are modified appropriately in order to run a successful test. Make sure the following file contains the desired partition name for the sbatch command.

```
cd <darshan-prefix>/darshan-test/regression
vi cray-module-nersc/runjob.sh

\*INSIDE RUNJOB.SH\*
# submit job and wait for it to return
sbatch --wait -N 1 -t 10 -p <name-of-partition> $NODE_CONSTRAINTS --output $DARSHAN_TMP/$$-tmp.out --error $DARSHAN_TMP/$$-tmp.err $DARSHAN_TESTDIR/$DARSHAN_PLATFORM/slurm-submit.sl "$@"
```
* To run Darshan's example "mpi-io-test" test within /test-cases/src/ then please make sure the following "run-all.sh" file contains ```<mpi-io-test-dxt.sh>``` (line 50):

```
cd /projects/ovis/darshan-connector/darshan/darshan-test/regression
vi run-all.sh

\*INSIDE RUN-ALL.SH (line 50-58)\*
for i in \`ls $DARSHAN_TESTDIR/test-cases/mpi-io-test-dxt.sh\`; do
echo Running ${i}...
$i
if \[ $? -ne 0 \]; then
echo "Error: failed to execute test case $i"
failure_count=$((failure\_count+1))
fi
echo Done.
done
```
**NOTE:** If you would like to run all tests within /test-cases/src/ then please edit the above "run-all.sh" file from "mpi-io-test-dxt.sh" to "\*.sh" (line 50).

## Run an LDMS streams daemon
Second, you will want to initialize an ldms streams daemon on a compute node as follows:
```
salloc -N 1 --time=2:00:00 -p <partition-name>
*ssh to node*
```
*   Once on the compute node (interactive session), make sure the following **"hello\_stream\_store.conf"** exists in the darshanConnector install path on V or M:

```
load name=hello_sampler
config name=hello_sampler producer=host1 instance=host1/hello_sampler stream=darshanConnector component_id=1
start name=hello_sampler interval=1000000 offset=0

#store data to csv under ./streams/store (this directory must already exist).
load name=l2_stream_csv_store
config name=l2_stream_csv_store path=./streams/store container=csv stream=darshanConnector
```
*    Execute the script called "my-ovis-build-env.sh" found in /projects/ovis/darshanConnector/ovis/ to set up the environment for LDMS:
```
TOP=/projects/ovis/darshanConnector/ovis/LDMS_install
#TOP=/opt/ovis/ #default is /opt/ovis
export LD_LIBRARY_PATH="$TOP/lib/:$TOP/lib:$LD_LIBRARY_PATH"
export LDMSD_PLUGIN_LIBPATH="$TOP/lib/ovis-ldms/"
export ZAP_LIBPATH="$TOP/lib/ovis-ldms"
export PATH="$TOP/sbin:$TOP/bin:$PATH"
export PYTHONPATH="$TOP/lib/python2.7/site-packages/"
export COMPONENT_ID="1"
export SAMPLE_INTERVAL="1000000"
export SAMPLE_OFFSET="0"
export HOSTNAME="localhost"
```
*   Next, run the ldms streams store daemon with the following:

```
ldmsd -x sock:10444 -c hello_stream_store.conf -l /tmp/hello_stream_store.log -v DEBUG -r ldmsd.pid
```

**NOTE:** To check that the ldmsd daemon is connected running please run ```ps auwx | grep ldmsd | grep -v grep```, ```ldms_ls -h <hostname> -x sock -p <port-number> -a none -v``` or ```cat /tmp/hello_stream_store.log```

## Execute The Test Script(s)
Once the test scripts have been checked and the LDMS daemon is running and connected do the following.
* Open another terminal window (login node) and make sure the environment variables listed in ```set-darshan-<machine-name>-env.sh``` are set up to the correct <port-number> and <host-name> of the current ldmsd daemon running (e.g. in this case it is port 10444 and the hostname is \<username\>@hostname).
* Next, run the following:
```
cd <path-to-darshanConnector-code>
source set-darshan-<machine-name>-env.sh
./darshan-test-run.sh
```
## Check Results
Please visit [[Darshan LDMS Expected Output]] to see the expected Darshan data published to an LDMS daemon.