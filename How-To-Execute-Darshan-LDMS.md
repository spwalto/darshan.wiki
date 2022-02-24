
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
*   Once the "mpi-io-test-dxt.sh" has been executed, run ```cat /tmp/hello_stream_store.log``` on the terminal window where the ldmsd is running (compute node). You should see a similar output to the one below.
```
> cat /tmp/hello_stream_store.log
....
Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53023,"rank":3,"ProducerName":"nid00052","file":"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"POSIX","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.082951}]}", msg_len: 401, entity: 0x155544084aa0

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53023,"rank":3,"ProducerName":"nid00052","file":"N/A","record_id":1601543006480890062,"module":"POSIX","type":"MOD","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"closes_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.083581}]}", msg_len: 353, entity: 0x155544083f60

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53023,"rank":3,"ProducerName":"nid00052","file":"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"POSIX","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":2,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.083951}]}", msg_len: 401, entity: 0x155544388900

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53023,"rank":3,"ProducerName":"nid00052","file":"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"MPIIO","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.01,"timestamp":1645209323.084066}]}", msg_len: 401, entity: 0x155544084e30

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53021,"rank":1,"ProducerName":"nid00052","file":"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"POSIX","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.084113}]}", msg_len: 401, entity: 0x155544084aa0

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53021,"rank":1,"ProducerName":"nid00052","file":"N/A","record_id":1601543006480890062,"module":"POSIX","type":"MOD","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"closes_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.084230}]}", msg_len: 353, entity: 0x155544086030
...
```

* To view the data stored in the generated CSV file from the streams store plugin, kill the ldmsd daemon first by running: ```killall ldmsd```
* Then ```cat``` the file in which the CSV file is located. Below is the stored DXT module data from LDMS's streams\_csv_\_store plugin for the mpi-io-test-dxt.sh test case.  
```
>  cat streams/store/csv/darshanConnector.1629147672
#module,ProducerName,switches,file,rank,flushes,record_id,max_byte,type,job_id,op,cnt,seg:off,seg:pt_sel,seg:dur,seg:len,seg:ndims,seg:reg_hslab,seg:irreg_hslab,seg:data_set,seg:npoints,seg:timestamp
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.082951
"POSIX","nid00052",-1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.083581
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",2,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.083951
"MPIIO","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.084066
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084113
"POSIX","nid00052",-1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084230
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",2,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084294
"MPIIO","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.084340
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084115
"POSIX","nid00052",-1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084236
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",2,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084300
"MPIIO","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.084345
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084788
"POSIX","nid00052",-1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084905
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",2,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084974
"MPIIO","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.085486
"POSIX","nid00052",0,"N/A",0,-1,1601543006480890062,16777215,"MOD",53020,"writes_segment",1,0,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587543
"MPIIO","nid00052",0,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"writes_segment",1,0,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587651
"POSIX","nid00052",-1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.587721
"MPIIO","nid00052",-1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"closes_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.587761
"POSIX","nid00052",0,"N/A",2,-1,1601543006480890062,50331647,"MOD",53022,"writes_segment",1,33554432,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587685
"MPIIO","nid00052",0,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"writes_segment",1,33554432,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587750
"POSIX","nid00052",-1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.587802
"MPIIO","nid00052",-1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"closes_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.587832
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",3,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.590862
"POSIX","nid00052",0,"N/A",3,-1,1601543006480890062,67108863,"MOD",53023,"writes_segment",1,50331648,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587761
"MPIIO","nid00052",0,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"writes_segment",1,50331648,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587841
"POSIX","nid00052",-1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.587924
"MPIIO","nid00052",-1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"closes_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.587979
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",3,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.590402
"POSIX","nid00052",-1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"closes_segment",3,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.591587
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",4,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592057
"MPIIO","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592118
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",3,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.591192
"POSIX","nid00052",-1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"closes_segment",3,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.591593
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",4,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592696
"MPIIO","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592763
"POSIX","nid00052",-1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"closes_segment",3,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.591591
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",4,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592359
"MPIIO","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592418
"POSIX","nid00052",0,"N/A",1,-1,1601543006480890062,33554431,"MOD",53021,"writes_segment",1,16777216,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587891
"MPIIO","nid00052",0,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"writes_segment",1,16777216,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587954
"POSIX","nid00052",-1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.588614
"MPIIO","nid00052",-1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"closes_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.588670
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",3,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.591580
"POSIX","nid00052",-1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"closes_segment",3,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592017
"POSIX","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",4,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592741
"MPIIO","nid00052",-1,"/lscratch/<username>/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592786
"POSIX","nid00052",1,"N/A",1,-1,1601543006480890062,33554431,"MOD",53021,"reads_segment",1,16777216,-1,0.000000,16777216,-1,-1,-1,"N/A",-1,1645209323.597744
"MPIIO","nid00052",1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"reads_segment",1,16777216,-1,0.000000,16777216,-1,-1,-1,"N/A",-1,1645209323.597785
"POSIX","nid00052",-1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"closes_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.598093
"MPIIO","nid00052",-1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"closes_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.598132
"POSIX","nid00052",1,"N/A",0,-1,1601543006480890062,16777215,"MOD",53020,"reads_segment",1,0,-1,0.000000,16777216,-1,-1,-1,"N/A",-1,1645209323.597673
"MPIIO","nid00052",1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"reads_segment",1,0,-1,0.000000,16777216,-1,-1,-1,"N/A",-1,1645209323.597729
"POSIX","nid00052",-1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"closes_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.597767
"MPIIO","nid00052",-1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"closes_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.597794
"STDIO","nid00052",-1,"<STDIN>",0,-1,9223372036854775807,-1,"MET",53020,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,0.000000
"STDIO","nid00052",-1,"<STDOUT>",0,-1,9223372036854775807,-1,"MET",53020,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,0.000000
"STDIO","nid00052",-1,"<STDERR>",0,-1,7238257241479193519,-1,"MET",53020,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,0.000000
"STDIO","nid00052",-1,"N/A",0,0,7238257241479193519,54,"MOD",53020,"writes_segment",1,0,-1,0.000000,55,-1,-1,-1,"N/A",-1,1645209323.598175
"STDIO","nid00052",-1,"N/A",0,0,7238257241479193519,78,"MOD",53020,"writes_segment",2,55,-1,0.000000,24,-1,-1,-1,"N/A",-1,1645209323.598733
"STDIO","nid00052",-1,"N/A",0,0,7238257241479193519,159,"MOD",53020,"writes_segment",3,79,-1,0.000000,81,-1,-1,-1,"N/A",-1,1645209323.598748
"STDIO","nid00052",-1,"N/A",0,0,7238257241479193519,240,"MOD",53020,"writes_segment",4,160,-1,0.000000,81,-1,-1,-1,"N/A",-1,1645209323.598761
"STDIO","nid00052",-1,"N/A",0,0,7238257241479193519,280,"MOD",53020,"writes_segment",5,241,-1,0.000000,40,-1,-1,-1,"N/A",-1,1645209323.598775
"STDIO","nid00052",-1,"N/A",0,0,7238257241479193519,321,"MOD",53020,"writes_segment",6,281,-1,0.000000,41,-1,-1,-1,"N/A",-1,1645209323.598789
"POSIX","nid00052",1,"N/A",2,-1,1601543006480890062,50331647,"MOD",53022,"reads_segment",1,33554432,-1,0.000000,16777216,-1,-1,-1,"N/A",-1,1645209323.597645
"MPIIO","nid00052",1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"reads_segment",1,33554432,-1,0.000000,16777216,-1,-1,-1,"N/A",-1,1645209323.597704
"POSIX","nid00052",-1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"closes_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.597767
"MPIIO","nid00052",-1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"closes_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.597795
"POSIX","nid00052",1,"N/A",3,-1,1601543006480890062,67108863,"MOD",53023,"reads_segment",1,50331648,-1,0.000000,16777216,-1,-1,-1,"N/A",-1,1645209323.597687
"MPIIO","nid00052",1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"reads_segment",1,50331648,-1,0.000000,16777216,-1,-1,-1,"N/A",-1,1645209323.597743
"POSIX","nid00052",-1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"closes_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.597779
"MPIIO","nid00052",-1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"closes_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.597806
```
## Metric Definitions
* ```module:``` Name of the Darshan module data being collected.

* ```ProducerName:``` Name of the compute node the application is running on.

* ```switches:``` Number of times access alternated between read and write.

* ```file:``` Path to the filename of the I/O operations. Only set to the full path when the "type" metric is set to "MET". Otherwise it is set to N/A.

* ```rank:``` Rank of the processes at I/O

* ```flushes:``` Number of times the "flush" operation was performed. For H5F and H5D it is the HDF5 file flush and dataset flush operation counts, respectively.

* ```record_id:``` Darshan file record ID of the file the dataset belongs to.

* ```max_byte:``` Highest offset byte read and written.

* ```type:``` The type of json data being published. It is either set to MOD for gathering "module" data or MET for gathering static "meta" data (i.e. record id, rank ,etc.)

* ```job_id:``` The Job ID of the application run.

* ```op:``` Type of operation being performed (i.e. read, open, close, write).

* ```cnt:``` The count of the operation ("op" field) performed.

* ```seg:``` Contains the following array metrics from the operation ("op" field):
> ````off: Offset byte read and written.
> pt_sel: HDF5 number of different access selections.
> dur: Duration of each operation performed.
> len: Size of the slowest read and write operations.
> ndims: HDF5 number of dimensions in dataset's dataspace.
> reg_hslab: HDF5 number of regular hyperslabs.
> irreg_hslab: HDF5 number of irregular hyperslabs.
> data_set: HDF5 dataset name. 
> npoints: HDF5 number of points in dataset's dataspace
> timestamp: The end time of the operation in epoch time.
`````
For all metric fields that don't apply to the module, a value of ```-1``` is given.

## Extra Parameters
The environment variable ```export ENABLE_LDMS_EXTRA=``` in the set-darshan-<\machine-name\>.sh file is not part of the SOS store and has not been completely tested yet so please avoid enabling this variable. 
* This functionality will not be included in the final darshanConnector code pull request. It may only be added later on if there is demand for these metrics. Also, more "extra" parameters might be added.

### **For Documentation Purposes Only** 

* The current plan is to create a new json string with the following Darshan metrics and publish to a new streams:
* ```module:``` Name of the Darshan module data being collected.

* ```ProducerName:``` Name of the compute node the application is running on.

* ```file:``` Path to the filename of the I/O operations. Only set to the full path when the "type" metric is set to "MET". Otherwise it is set to N/A.

* ```rank:``` Rank of the processes at I/O

* ```record_id:``` Darshan file record ID of the file the dataset belongs to.

* ```type:``` The type of json data being published. It is either set to MOD for gathering "module" data or MET for gathering static "meta" data (i.e. record id, rank ,etc.)

* ```job_id:``` The Job ID of the application run.

* ```fast_rank:``` Fastest rank calculated of the application run.

* ```fast_rank_tm:``` Fastest rank time calculated of the application run.

* ```slow_rank:``` Slowest rank calculated of the application run.

* ```slow_rank_tm:``` Slowest rank time calculated of the application run.

* ```op:``` Type of operation being performed (i.e. read, open, close, write).

* ```seg:``` Following array metrics contains the aggregated "op" length for the following ranges:
> ```0_100
> 100_1K
> 1K_10K
> 10K_100K
> 100K_1M
> 1M_4M
> 4M_10M
> 10M_100M
> 100M_1G
> 1G_PLUS
> ```
