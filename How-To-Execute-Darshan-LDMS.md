
This page will cover the basic steps on how to run a list of tests with a pre-existing (installed and built) LDMS implemented Darshan code (i.e. darshanconnector) on V and M. These application tests are part of the Darshan program and can be found under <darshan-prefix>/darshan-test/regression/test-cases/src/. 

Current darshanConnector Location
==========================================
Below are the current locations of the installed Darshan-LDMS integrated code (i.e. darshanConnector).
* M - darshanConnector code path --> /projects/ovis/\<machine-name\>/
* V - darshanConnector code path --> /projects/ovis/darshanConnector/ 

These paths also include the following scripts:
* set-darshan-\<machine-name\>-env.sh - Contains all the environment variables that need to be set before running an application test with the darshanConnector code.
```
module unload PrgEnv-intel/6.0.9
module load PrgEnv-gnu
export LD_PRELOAD=<path-to-darshan-install>/lib/libdarshan.so
#set LDMS switch to 1 (true) to execute LDMS streams
export LD_LIBRARY_PATH=<path-to-LDMS-install>/lib/
#set env variables for ldms streams daemon testing
export DARSHAN_LDMS_STREAM=darshanConnector
export DARSHAN_LDMS_XPRT=sock
export DARSHAN_LDMS_HOST=<hostname>
export DARSHAN_LDMS_PORT=<port-number>
export DARSHAN_LDMS_AUTH=none
# determine which modules we want to publish to ldms streams 
export DXT_ENABLE_LDMS=1 # posix and mpiio data will be collected
export MPIIO_ENABLE_LDMS=1 #optional -- if dxt is not enabled for Darshan.
export POSIX_ENABLE_LDMS=1 #optional -- if dxt is not enabled for Darshan.
export STDIO_ENABLE_LDMS=1
export HDF5_ENABLE_LDMS=0 #set this to 0 - in development
export EXTRA_ENABLE_LDMS=0 #set this to 0 - in development
```

* darshan-test-run.sh - Contains commands to ```make install``` the darshanConnector code and run a (or all) Darshan application tests. 
```
#compile code
cd <darshanConnector-code-path>/darshan/darshan-runtime/lib/
make
make install
cd <darshanConnector-code-path>/darshan-test/regression/
rm -rf <darshanConnector-code-path>/darshan/test/
./run-all.sh <darshanConnector-code-path>/darshan/install/ <darshanConnector-code-path>/darshan/test cray-module-nersc/
```

* build-darshan-\<machine-name\>.sh - script build and configure Darshan and link against an LDMS build on the system.
```
module unload PrgEnv-intel/6.0.9
module load PrgEnv-gnu
cd darshan/
./prepare.sh && ./configure --with-log-path=<darshanConnector-code-path>/darshan/logs --prefix=<darshanConnector-code-path>/darshan/install --with-jobid-env=PBS_JOBID CC=cc --with-ldms=<LDMS-install-path>  && make && make install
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
* To run the "mpi-io-test" test within /test-cases/src/ then please make sure the following "run-all.sh" file contains ```<mpi-io-test-dxt.sh>``` (line 50):

```
cd <darshan-prefix>/darshan-test/regression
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
*    Execute the script called "my-ovis-build-env.sh" to set up the environment for LDMS:
```
TOP=<ldms_install_path> #default is /opt/ovis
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
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36330,"rank":2,"ProducerName":"nid00052","file":"N/A","record_id":6222542600266098259,"module":"POSIX","type":"MOD","max_byte":50331647,"switches":1,"cnt":1,"op":"reads_segment_0","seg":[{"off":33554432,"len":16777216,"dur":0.01,"timestamp":1632852648.967514}]}", msg_len: 273, entity: 0x2aaab8303c40
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36327,"rank":0,"ProducerName":"nid00052","file":"N/A","record_id":6222542600266098259,"module":"MPIIO","type":"MOD","max_byte":-1,"switches":1,"cnt":1,"op":"reads_segment_0","seg":[{"off":0,"len":16777216,"dur":0.01,"timestamp":1632852648.967409}]}", msg_len: 260, entity: 0x2aaabc001d50
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36328,"rank":1,"ProducerName":"nid00052","file":"N/A","record_id":6222542600266098259,"module":"POSIX","type":"MOD","max_byte":33554431,"switches":1,"cnt":1,"op":"reads_segment_0","seg":[{"off":16777216,"len":16777216,"dur":0.01,"timestamp":1632852648.967518}]}", msg_len: 273, entity: 0x2aaab4303c40
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36330,"rank":2,"ProducerName":"nid00052","file":"N/A","record_id":6222542600266098259,"module":"MPIIO","type":"MOD","max_byte":-1,"switches":1,"cnt":1,"op":"reads_segment_0","seg":[{"off":33554432,"len":16777216,"dur":0.01,"timestamp":1632852648.967542}]}", msg_len: 267, entity: 0x2aaab8001d50
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36328,"rank":1,"ProducerName":"nid00052","file":"N/A","record_id":6222542600266098259,"module":"MPIIO","type":"MOD","max_byte":-1,"switches":1,"cnt":1,"op":"reads_segment_0","seg":[{"off":16777216,"len":16777216,"dur":0.01,"timestamp":1632852648.967543}]}", msg_len: 267, entity: 0x2aaab4001d50
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36333,"rank":3,"ProducerName":"nid00052","file":"N/A","record_id":6222542600266098259,"module":"POSIX","type":"MOD","max_byte":67108863,"switches":1,"cnt":1,"op":"reads_segment_0","seg":[{"off":50331648,"len":16777216,"dur":0.01,"timestamp":1632852648.969283}]}", msg_len: 273, entity: 0x2aaac0002860
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36327,"rank":0,"ProducerName":"nid00052","file":"<STDIN>","record_id":14734109647742566553,"module":"STDIO","type":"MET","max_byte":-1,"switches":-1,"cnt":1,"op":"opens_segment_0","seg":[{"off":-1,"len":-1,"dur":0.00,"timestamp":0.000000}]}", msg_len: 252, entity: 0x2aaabc002860
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36333,"rank":3,"ProducerName":"nid00052","file":"N/A","record_id":6222542600266098259,"module":"MPIIO","type":"MOD","max_byte":-1,"switches":1,"cnt":1,"op":"reads_segment_0","seg":[{"off":50331648,"len":16777216,"dur":0.01,"timestamp":1632852648.969310}]}", msg_len: 267, entity: 0x2aaac0002860
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36327,"rank":0,"ProducerName":"nid00052","file":"<STDOUT>","record_id":15920181672442173319,"module":"STDIO","type":"MET","max_byte":-1,"switches":-1,"cnt":1,"op":"opens_segment_0","seg":[{"off":-1,"len":-1,"dur":0.00,"timestamp":0.000000}]}", msg_len: 253, entity: 0x2aaabc003530
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36327,"rank":0,"ProducerName":"nid00052","file":"<STDERR>","record_id":7238257241479193519,"module":"STDIO","type":"MET","max_byte":-1,"switches":-1,"cnt":1,"op":"opens_segment_0","seg":[{"off":-1,"len":-1,"dur":0.00,"timestamp":0.000000}]}", msg_len: 252, entity: 0x2aaabc0032f0
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36327,"rank":0,"ProducerName":"nid00052","file":"N/A","record_id":7238257241479193519,"module":"STDIO","type":"MOD","max_byte":54,"switches":-1,"cnt":1,"op":"writes_segment_0","seg":[{"off":0,"len":55,"dur":0.00,"timestamp":1632852648.969440}]}", msg_len: 256, entity: 0x2aaabc001d50
Tue Sep 28 12:10:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "job_id":36327,"rank":0,"ProducerName":"nid00052","file":"N/A","record_id":7238257241479193519,"module":"STDIO","type":"MOD","max_byte":78,"switches":-1,"cnt":2,"op":"writes_segment_1","seg":[{"off":55,"len":24,"dur":0.00,"timestamp":1632852648.970028}]}", msg_len: 257, entity: 0x2aaabc002860
...
```

* To view the data stored in the generated CSV file from the streams store plugin, kill the ldmsd daemon first by running: ```killall ldmsd```
* Then ```cat``` the file in which the CSV file is located. Below is the stored DXT module data from LDMS's streams\_csv_\_store plugin for the mpi-io-test-dxt.sh test case.  
```
>  cat streams/store/csv/darshanConnector.1629147672
#module,ProducerName,switches,file,rank,record_id,max_byte,type,job_id,op,cnt,seg:off,seg:dur,seg:len,seg:timestamp,store_recv_time
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",3,6222542600266098259,-1,"MET",36333,"opens_segment_0",1,-1,0.000000,-1,1632852648.324623,1632852648.355635
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",0,6222542600266098259,-1,"MET",36327,"opens_segment_0",1,-1,0.000000,-1,1632852648.325017,1632852648.359765
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",2,6222542600266098259,-1,"MET",36330,"opens_segment_0",1,-1,0.000000,-1,1632852648.324153,1632852648.360210
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",1,6222542600266098259,-1,"MET",36328,"opens_segment_0",1,-1,0.000000,-1,1632852648.324833,1632852648.360659
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",3,6222542600266098259,-1,"MET",36333,"opens_segment_1",2,-1,0.000000,-1,1632852648.325738,1632852648.361046
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",0,6222542600266098259,-1,"MET",36327,"opens_segment_1",2,-1,0.000000,-1,1632852648.326514,1632852648.361490
"MPIIO","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",3,6222542600266098259,-1,"MET",36333,"opens_segment_0",1,-1,0.010000,-1,1632852648.326179,1632852648.361929
"MPIIO","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",0,6222542600266098259,-1,"MET",36327,"opens_segment_0",1,-1,0.010000,-1,1632852648.326977,1632852648.362216
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",2,6222542600266098259,-1,"MET",36330,"opens_segment_1",2,-1,0.000000,-1,1632852648.325510,1632852648.362744
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",1,6222542600266098259,-1,"MET",36328,"opens_segment_1",2,-1,0.000000,-1,1632852648.325934,1632852648.363186
"MPIIO","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",2,6222542600266098259,-1,"MET",36330,"opens_segment_0",1,-1,0.010000,-1,1632852648.325951,1632852648.363604
"MPIIO","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",1,6222542600266098259,-1,"MET",36328,"opens_segment_0",1,-1,0.010000,-1,1632852648.326409,1632852648.364037
"POSIX","nid00052",0,"N/A",2,6222542600266098259,50331647,"MOD",36330,"writes_segment_0",1,33554432,0.160000,16777216,1632852648.485910,1632852648.486861
"MPIIO","nid00052",0,"N/A",2,6222542600266098259,-1,"MOD",36330,"writes_segment_0",1,33554432,0.160000,16777216,1632852648.485994,1632852648.487165
"POSIX","nid00052",0,"N/A",3,6222542600266098259,67108863,"MOD",36333,"writes_segment_0",1,50331648,0.320000,16777216,1632852648.650194,1632852648.651178
"MPIIO","nid00052",0,"N/A",3,6222542600266098259,-1,"MOD",36333,"writes_segment_0",1,50331648,0.320000,16777216,1632852648.650270,1632852648.651481
"POSIX","nid00052",0,"N/A",0,6222542600266098259,16777215,"MOD",36327,"writes_segment_0",1,0,0.480000,16777216,1632852648.803317,1632852648.804191
"MPIIO","nid00052",0,"N/A",0,6222542600266098259,-1,"MOD",36327,"writes_segment_0",1,0,0.480000,16777216,1632852648.803368,1632852648.804492
"POSIX","nid00052",0,"N/A",1,6222542600266098259,33554431,"MOD",36328,"writes_segment_0",1,16777216,0.310000,16777216,1632852648.955848,1632852648.956705
"MPIIO","nid00052",0,"N/A",1,6222542600266098259,-1,"MOD",36328,"writes_segment_0",1,16777216,0.630000,16777216,1632852648.955911,1632852648.957013
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",3,6222542600266098259,-1,"MET",36333,"opens_segment_2",3,-1,0.310000,-1,1632852648.957084,1632852648.957649
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",0,6222542600266098259,-1,"MET",36327,"opens_segment_2",3,-1,0.160000,-1,1632852648.956879,1632852648.958015
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",2,6222542600266098259,-1,"MET",36330,"opens_segment_2",3,-1,0.320000,-1,1632852648.957296,1632852648.958403
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",1,6222542600266098259,-1,"MET",36328,"opens_segment_2",3,-1,0.330000,-1,1632852648.957507,1632852648.958768
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",2,6222542600266098259,-1,"MET",36330,"opens_segment_3",4,-1,0.320000,-1,1632852648.957879,1632852648.959173
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",0,6222542600266098259,-1,"MET",36327,"opens_segment_3",4,-1,0.160000,-1,1632852648.958088,1632852648.959568
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",3,6222542600266098259,-1,"MET",36333,"opens_segment_3",4,-1,0.310000,-1,1632852648.958324,1632852648.959954
"POSIX","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",1,6222542600266098259,-1,"MET",36328,"opens_segment_3",4,-1,0.330000,-1,1632852648.958529,1632852648.960339
"MPIIO","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",2,6222542600266098259,-1,"MET",36330,"opens_segment_1",2,-1,0.320000,-1,1632852648.957916,1632852648.960758
"MPIIO","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",0,6222542600266098259,-1,"MET",36327,"opens_segment_1",2,-1,0.160000,-1,1632852648.958150,1632852648.961160
"MPIIO","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",3,6222542600266098259,-1,"MET",36333,"opens_segment_1",2,-1,0.310000,-1,1632852648.958376,1632852648.961570
"MPIIO","nid00052",-1,"/projects/darshan/test/mpi-io-test.tmp.dat",1,6222542600266098259,-1,"MET",36328,"opens_segment_1",2,-1,0.010000,-1,1632852648.958574,1632852648.961904
"POSIX","nid00052",1,"N/A",0,6222542600266098259,16777215,"MOD",36327,"reads_segment_0",1,0,0.010000,16777216,1632852648.967381,1632852648.968204
"POSIX","nid00052",1,"N/A",2,6222542600266098259,50331647,"MOD",36330,"reads_segment_0",1,33554432,0.010000,16777216,1632852648.967514,1632852648.968589
"MPIIO","nid00052",1,"N/A",0,6222542600266098259,-1,"MOD",36327,"reads_segment_0",1,0,0.010000,16777216,1632852648.967409,1632852648.968969
"POSIX","nid00052",1,"N/A",1,6222542600266098259,33554431,"MOD",36328,"reads_segment_0",1,16777216,0.010000,16777216,1632852648.967518,1632852648.969371
"MPIIO","nid00052",1,"N/A",2,6222542600266098259,-1,"MOD",36330,"reads_segment_0",1,33554432,0.010000,16777216,1632852648.967542,1632852648.969735
"MPIIO","nid00052",1,"N/A",1,6222542600266098259,-1,"MOD",36328,"reads_segment_0",1,16777216,0.010000,16777216,1632852648.967543,1632852648.969989
"POSIX","nid00052",1,"N/A",3,6222542600266098259,67108863,"MOD",36333,"reads_segment_0",1,50331648,0.010000,16777216,1632852648.969283,1632852648.970221
"STDIO","nid00052",-1,"<STDIN>",0,9223372036854775807,-1,"MET",36327,"opens_segment_0",1,-1,0.000000,-1,0.000000,1632852648.970726
"MPIIO","nid00052",1,"N/A",3,6222542600266098259,-1,"MOD",36333,"reads_segment_0",1,50331648,0.010000,16777216,1632852648.969310,1632852648.971129
"STDIO","nid00052",-1,"<STDOUT>",0,9223372036854775807,-1,"MET",36327,"opens_segment_0",1,-1,0.000000,-1,0.000000,1632852648.971488
"STDIO","nid00052",-1,"<STDERR>",0,7238257241479193519,-1,"MET",36327,"opens_segment_0",1,-1,0.000000,-1,0.000000,1632852648.971843
"STDIO","nid00052",-1,"N/A",0,7238257241479193519,54,"MOD",36327,"writes_segment_0",1,0,0.000000,55,1632852648.969440,1632852648.972051
"STDIO","nid00052",-1,"N/A",0,7238257241479193519,78,"MOD",36327,"writes_segment_1",2,55,0.000000,24,1632852648.970028,1632852648.972255
"STDIO","nid00052",-1,"N/A",0,7238257241479193519,159,"MOD",36327,"writes_segment_2",3,79,0.000000,81,1632852648.970057,1632852648.972458
"STDIO","nid00052",-1,"N/A",0,7238257241479193519,240,"MOD",36327,"writes_segment_3",4,160,0.000000,81,1632852648.970084,1632852648.972661
"STDIO","nid00052",-1,"N/A",0,7238257241479193519,280,"MOD",36327,"writes_segment_4",5,241,0.000000,40,1632852648.970099,1632852648.972863
"STDIO","nid00052",-1,"N/A",0,7238257241479193519,320,"MOD",36327,"writes_segment_5",6,281,0.000000,40,1632852648.970114,1632852648.973064
```
