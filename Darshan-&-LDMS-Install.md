Darshan and LDMSD Streams Installation Instructions
=======================================================
This page provides a brief step-by-step instructions on how to install Darshan on V and M.

This page contains the current installation process used to install Darshan with LDMS's library in order to implement the ldmsd\_streams functionality to the Darshan code. With this being said, the path directories to ldms install and darshan install can be modified/changed.

* If you wish to run a simple test with an pre-existing Darshan-LDMS (darshanConnector) code installed on either of these machines then please see [[How To Execute Darshan LDMS]]

The following github repos for this installation process are being used: [OVIS-LDMS Github Repo (OVIS-4 branch)](https://github.com/ovis-hpc/ovis.git) and [Darshan Repo (main branch)](https://github.com/darshan-hpc/darshan.git)

The current code changes made to the Darshan Code (and it's makefiles) can be found under the [darshanConnector_1c1a31c branch](https://github.com/Snell1224/darshan/tree/darshanConnector_1c1a31c) where **1c1a32c** is the commit_id of the Darshan repo when these changes were implemented.

The OVIS-4 branch version used to link against Darshan can be found under the [sw_netlink_notifier branch](https://github.com/Snell1224/ovis/tree/sw_netlink-notifier). **Please keep in mind that this verion of OVIS is NOT the most recent version of the [OVIS-LDMS Github Repo](https://github.com/ovis-hpc/ovis.git). The Darshan-LDMS implemented code will soon be tested with the most recent version of OVIS.**

All code modifications were done within the following files:
*   darshan-dxt.c
*   darshan-dxt.h
*   darshan-mpiio.c
*   darshan-posix.c
*   darshan-hdf5.c
*   darshan-runtime/lib/Makefile.am
*   darshan/configure.ac

An additional "check\_ldms.m4" file located in maint/configs/ was created to build the Darshan program against the LDMS library and check for libraries required to implement the ldms "ldmsd_streams" plugin. This check is done when adding the argument ```--with-ldms=<path-to-LDMS-install>``` at the end of ```./configure``` (please see Configure & Install).

Additional information and instructions on this page include:

*   How to run an existing Darshan test.
*   How to run and ldmsd\_streams daemon with the current Darshan code changes. 
*   Current status of publishing the DXT module data to an ldmsd\_streams daemon.

Current Status
===========================
*   Implemented the "ldmsd_streams" plugin to collect and publish data from the following Darshan modules:
    * MPIIO
    * POSIX
    * STDIO
    * HDF5 (coming soon)

DARSHAN INSTALL - Setup Environment Variables
===========================

Below are the ENV variables set in order to build and install Darshan. This file can be found in /projects/ovis/darshanConnector/setup-darshan.sh. Run "source" to set the Darshan and LDMS env variables.

**NOTE:** Please keep in mind the current LDMS\_install directory is a git branch version of OVIS-4 and is currently implemented to gather DXT module data.

* **If you wish to install darshan by itself (without LDMS) then please remove "LD_LIBRARY_PATH".**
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
# Setup LDMS Switch for DXT Darshan

The following sections with give step by step instructions on how to create the "switch" for enabling/disabling LDMS and for building Darshan with the LDMS library.

Modify Darshan Makefiles
-----------------------

*   Only the darshan-runtime/lib/Makefile.am will need to be modified to include LDMS's library. Please include the following to the darshan-runtime/lib/Makefile.am file.

**NOTE:** Please keep in mind the current LDMS\_install directory is a git branch version of OVIS-4 (i.e. it is not the most recent version of OVIS-4). 

*   **If you wish to build and install darshan by itself (without LDMSD) then please skip this step. No changes will need to be made to the Makefile.am.**
```
...
#line 97
if HAVE_LDMS
libdarshan_la_LIBADD += -lldmsd_stream -lldms -lovis_json -lcoll -lldms_sps
libdarshan_la_CPPFLAGS += -I$(LDMS_HOME)/include
libdarshan_la_LDFLAGS = -L$(LDMS_HOME)/lib -Wl,-rpath=$(LDMS_HOME)/lib
endif
#line 103
....
```

Create an .m4 file
-------------------------------------
*   In order to implement the "switch" for enabling or disabling LDMS when building Darshan, you will need to make sure the "configure.ac" script located in darshan-runtime/ contains the necessary code to find the existing LDMS install path and link against it's library. This can be done by creating the following "check_ldms.m4" file within maint/config/ and then calling this function within "configure.ac".

**check_ldms.m4**
```
AC_DEFUN([CHECK_LDMS],
[

AC_ARG_WITH(ldms,
[  --with-ldms=DIR root directory path of ldms installation [defaults to
                    /usr/local or /usr if not found in /usr/local]
  --with-ldms to disable ldms usage completely],
[if test "$withval" != no ; then
  if test -d "$withval"
  then
    LDMS_HOME="$withval"
    LDFLAGS="$LDFLAGS -L${LDMS_HOME}/lib -Wl,-rpath=${LDMS_HOME}/lib"
    CPPFLAGS="$CPPFLAGS -I${LDMS_HOME}/include"
    __DARSHAN_LDMS_LINK_FLAGS="-L${LDMS_HOME}/lib"
    __DARSHAN_LDMS_INCLUDE_FLAGS="-I${LDMS_HOME}/include"
  else
    AC_MSG_WARN([Sorry, $withval does not exist, checking usual places])
  fi
else
  AC_MSG_ERROR(ldms installation path is required)
fi])

AC_CHECK_HEADERS([ldms/ldms.h ldms/ldmsd_stream.h ovis_json/ovis_json.h ldms/ldms_sps.h ovis_util/util.h],
        [ldms_found_stream_headers=yes; break;],
        [AC_MSG_ERROR(One or more LDMS headers not found)])

AS_IF([test "x$ldms_found_stream_headers" = "xyes"],
        [AC_DEFINE([HAVE_LDMS],[1], [Define if standard LDMS library headers exist]) AM_CONDITIONAL([HAVE_LDMS],[test "x$ldms_found_stream_headers" = "xyes"])],
        [AC_MSG_ERROR([Unable to find the standard LDMS headers for DXT])])
])
```

**configure.ac**
```
....
#line 87
CHECK_LDMS
#line 89
....
```
*   As you can see the function to check for the LDMS install path and library is defined and written in the "check_ldms.m4" file while the "configure.ac" file in darshan-runtime calls this function with "CHECK_LDMS". 

Configure & Install 
-------------------------------------

*   Below are the commands to configure and build all of Darshan (both darshan-runtime and darshan-util). Once the .m4 file has been created and the Makefile.am has been modified, then please run the following commands:

**NOTE:** Please keep in mind the current LDMS\_install directory is a git branch version of OVIS-4 (i.e. it is not the most recent version of OVIS-4).

```
cd darshan/
./prepare.sh && ./configure --with-log-path=/projects/darshan/logs --prefix=/projects/darshan/install --with-jobid-env=PBS_JOBID CC=cc --with-ldms=/projects/ovis/darshanConnector/ovis-sps/LDMS_install
make && make install
```

Running A Test
--------------

*   To run all Darshan example tests, you will need to first edit the following file to assign the desired partition name for the sbatch command.

```
cd <darshan-prefix>/darshan-test/regression
vi cray-module-nersc/runjob.sh

\*INSIDE RUNJOB.SH\*
# submit job and wait for it to return
sbatch --wait -N 1 -t 10 -p <name-of-partition> $NODE_CONSTRAINTS --output $DARSHAN_TMP/$$-tmp.out --error $DARSHAN_TMP/$$-tmp.err $DARSHAN_TESTDIR/$DARSHAN_PLATFORM/slurm-submit.sl "$@"
```

*   Next, if you want to run all tests then run the following commands with in the directory: /darshan/darshan-test/regression:

```
cd <darshan-prefix>/darshan-test/regression/
./run-all.sh <path-to-darshan-install> <path-to-darshan-test> cray-module-nersc
```

The sbatch output runs will be saved to /projects/darshan/test (this can be any directory) along with Darshan's output files (binary and parsed) for all Darshan tests located in darshan/darshan-test/regression/test-cases/....

**NOTE:** If you would only like to run a single test within /test-cases/ then please edit the following "\*.sh" (line 50) to _<name-of-test-from-test-case-dir.sh>_ in the "run-all.sh" file :

```
cd <darshan-prefix>/darshan-test/regression
vi run-all.sh

\*INSIDE RUN-ALL.SH (line 50-58)\*
for i in \`ls $DARSHAN_TESTDIR/test-cases/<name-of-test-from-test-case-dir.sh>\`; do
echo Running ${i}...
$i
if \[ $? -ne 0 \]; then
echo "Error: failed to execute test case $i"
failure_count=$((failure\_count+1))
fi
echo Done.
done
```

Setting Up ldmsd\_streams
-------------------------

If you wish to build and install darshan with ldmsd\_streams and test the ldmsd\_streams log file output of the DXT module data then please follow the instructions below:

*   Clone the current OVIS-4 library: [OVIS-LDMS Github Repo (OVIS-4 branch)](https://github.com/ovis-hpc/ovis.git)
*   Clone forked Darshan code containing current LDMS implementation [darshanConnector_1c1a31c](https://github.com/Snell1224/darshan/tree/darshanConnector_1c1a31c).
*   Checkout to the correct branch →  LDMSD: **_git checkout OVIS-4_** Darshan: **_git checkout darshanConnector_1c1a31c_** 
*   Install ldmsd and darshan by following the instructions above.
*   cd to the ldms install path and create the following .conf file **"hello\_stream\_store.conf"**:

```
load name=hello_sampler
config name=hello_sampler producer=host1 instance=host1/hello_sampler stream=darshanConnector component_id=1
start name=hello_sampler interval=1000000 offset=0

#store data to csv under ./streams/store (this directory must already exist).
load name=l2_stream_csv_store
config name=l2_stream_csv_store path=./streams/store container=csv stream=darshanConnector
```

*    In the same directory, allocate a commute node with ```salloc -N 1 --time=1:00:00 -p <partition-name>```
*    Create a script called "setup-ldms-env.sh" to set up the environment to execute an LDMS daemon:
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

**NOTE:** To check that the ldmsd daemon is running please run ```ps auwx | grep ldmsd | grep -v grep``` or ```cat /tmp/hello_stream_store.log```

*    Open another terminal window and make sure the ENV variables are set up to the correct <port-number> and <host-name> of the current ldmsd daemon running (e.g. in this case it is port 10444 and the hostname is <username>@hostname).
    *   cd to the installed darshan code from the darshanConnector branch and follow the instructions from **"Running A Test".**
*   Once the tests have been executed, run ```cat /tmp/hello_stream_store.log``` in the terminal window where the ldmsd daemon is running. You should see a similar output to the one below.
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

STREAMS\_CSV\_STORE OUTPUT
--------------------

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