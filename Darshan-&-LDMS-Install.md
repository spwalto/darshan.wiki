Darshan and LDMSD Streams Installation Instructions
=======================================================
This page provides a brief step-by-step instructions on how to install Darshan on V.

This page contains the current installation process used to install Darshan with LDMS's library in order to implement the ldmsd\_streams functionality to the Darshan code. With this being said, the path directories to ldms install and darshan install can be modified/changes.

The following github repos for this installation process are being used: [OVIS-LDMS Github Repo (OVIS-4 branch)](https://github.com/ovis-hpc/ovis.git) and [Darshan Repo (main branch)](https://github.com/darshan-hpc/darshan.git)

The current code changes made to the Darshan Code (and it's makefiles) can be found under the [darshanConnector_1c1a31c branch](https://github.com/Snell1224/darshan/tree/darshanConnector_1c1a31c) where **1c1a32c** is the commit_id of the Darshan repo when these changes were implemented.

All code modifications were done within the following files:
*   darshan-dxt.c
*   darshan-dxt.h
*   darshan-mpiio.c
*   darshan-posix.c
*   darshan-runtime/lib/Makefile.am
*   darshan/configure.ac

An additional "check\_ldms.m4" file located in maint/configs/ was created to build the Darshan program against the LDMS library and check for libraries required to implement the ldms "ldmsd_streams" plugin. This check is done when adding the arguement ```--with-dxt-ldms=<path-to-LDMS-install>``` at the end of ```./configure``` (please see Configure & Install).

Additional information and instructions on this page include:

*   How to run an existing Darshan test.
*   How to run and ldmsd\_streams daemon with the current Darshan code changes. 
*   Current status of publishing the DXT module data to an ldmsd\_streams daemon.

Setup Environment Variables
===========================

Below are the ENV variables set in order to build and install Darshan. This file can be found in /projects/ovis/darshanConnector/setup-darshan.sh. Run "source" to set the Darshan and LDMS env variables.

**NOTE:** Please keep in mind the current LDMS\_install directory is a git branch version of OVIS-4 and is currently implemented to gather DXT module data.

* If you wish to install darshan by itself (without LDMS) then please remove "LD_LIBRARY_PATH".
```
module unload PrgEnv-intel/6.0.9
module load PrgEnv-gnu
export LD_PRELOAD=/projects/darshan/install/lib/libdarshan.so
export DXT_ENABLE_IO_TRACE=1
#set LDMS switch to 1 (true) to execute LDMS streams
export DXT_ENABLE_LDMS=1
export LD_LIBRARY_PATH=/projects/ovis/darshanConnector/ovis-sps/LDMS_install/lib/
#set env variables for ldms_streams daemon testing
export DARSHAN_LDMS_STREAM=darshanConnector
export DARSHAN_LDMS_XPRT=sock
export DARSHAN_LDMS_HOST=<hostname>
export DARSHAN_LDMS_PORT=<port-number>
export DARSHAN_LDMS_AUTH=none
```
# Setup LDMS Switch for DXT Darshan

The following sections with give step by step instructions on how to create the "switch" for enabling/disabling LDMS and for building Darshan with the LDMS library.

Modify Darshan Makefiles
-----------------------

*   Only the darshan-runtime/lib/Makefile.am will need to be modified to include LDMS's library. Please include the following to the darshan-runtime/lib/Makefile.am file.

**NOTE:** Please keep in mind the current LDMS\_install directory is a git branch version of OVIS-4 and is currently implemented to gather DXT module data.

*   If you wish to build and install darshan by itself (without LDMSD) then please skip this step. No changes will need to be made to the Makefile.am.
```
...
#line 97
if HAVE_DXT_LDMS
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

AC_ARG_WITH(dxt-ldms,
[  --with-dxt-ldms=DIR root directory path of ldms installation [defaults to
                    /usr/local or /usr if not found in /usr/local]
  --with-dxt-ldms to disable ldms usage completely],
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
        [AC_DEFINE([HAVE_DXT_LDMS],[1], [Define if standard LDMS library headers exist]) AM_CONDITIONAL([HAVE_DXT_LDMS],[test "x$ldms_found_stream_headers" = "xyes"])],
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

**NOTE:** Please keep in mind the current LDMS\_install directory is a git branch version of OVIS-4 and is currently implemented to gather DXT module data.

```
cd darshan/
./prepare.sh && ./configure --with-log-path=/projects/darshan/logs --prefix=/projects/darshan/install --with-jobid-env=PBS_JOBID CC=cc --with-dxt-ldms=/projects/ovis/darshanConnector/ovis-sps/LDMS_install
make && make install
```

Running A Test
--------------

*   To run all Darshan example tests, you will need to first edit the following file to assign the desired partition name for the sbatch command.

```cd /projects/ovis/darshanConnector/darshan/darshan-test/regression
vi cray-module-nersc/runjob.sh

\*INSIDE RUNJOB.SH\*
# submit job and wait for it to return
sbatch --wait -N 1 -t 10 -p <name-of-partition> $NODE_CONSTRAINTS --output $DARSHAN_TMP/$$-tmp.out --error $DARSHAN_TMP/$$-tmp.err $DARSHAN_TESTDIR/$DARSHAN_PLATFORM/slurm-submit.sl "$@"
```

*   Next, if you want to run all tests then run the following commands with in the directory: /darshan/darshan-test/regression:

```
cd /projects/ovis/darshanConnector/darshan/darshan-test/regression/
./run-all.sh /projects/darshan/install /projects/darshan/test cray-module-nersc
```

The sbatch output runs will be saved to /projects/darshan/test (this can be any directory) along with Darshan's output files (binary and parsed) for all Darshan tests located in darshan/darshan-test/regression/test-cases/....

**NOTE:** If you would only like to run a single test within /test-cases/ then please edit the following "\*.sh" (line 50) to _<name-of-test-from-test-case-dir.sh>_ in the "run-all.sh" file :

```
cd /projects/ovis/darshanConnector/darshan/darshan-test/regression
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
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":1,"hostname":"nid00052","operation":"writes_segment_0","segment":[{"offset":16777216,"length":16777216,"start_time":"4.521781s","end_time":"4.766447s"}]}", msg_len: 301, entity: 0x2aaabc002030
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":1,"hostname":"nid00052","operation":"writes_segment_0","segment":[{"offset":16777216,"length":16777216,"start_time":"4.521768s","end_time":"4.771655s"}]}", msg_len: 301, entity: 0x2aaabc003220
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":0,"hostname":"nid00052","operation":"writes_segment_0","segment":[{"offset":0,"length":16777216,"start_time":"4.521776s","end_time":"4.991493s"}]}", msg_len: 294, entity: 0x2aaab8301f90
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":0,"hostname":"nid00052","operation":"writes_segment_0","segment":[{"offset":0,"length":16777216,"start_time":"4.521763s","end_time":"4.993963s"}]}", msg_len: 294, entity: 0x2aaab8303090
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":3,"hostname":"nid00052","operation":"writes_segment_0","segment":[{"offset":50331648,"length":16777216,"start_time":"4.521781s","end_time":"5.197828s"}]}", msg_len: 301, entity: 0x2aaac4301f90
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":3,"hostname":"nid00052","operation":"writes_segment_0","segment":[{"offset":50331648,"length":16777216,"start_time":"4.521768s","end_time":"5.201153s"}]}", msg_len: 301, entity: 0x2aaac43030a0
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":2,"hostname":"nid00052","operation":"writes_segment_0","segment":[{"offset":33554432,"length":16777216,"start_time":"4.521783s","end_time":"5.403620s"}]}", msg_len: 301, entity: 0x2aaab4301f90
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":2,"hostname":"nid00052","operation":"writes_segment_0","segment":[{"offset":33554432,"length":16777216,"start_time":"4.521769s","end_time":"5.405605s"}]}", msg_len: 301, entity: 0x2aaab43030a0
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":0,"hostname":"nid00052","operation":"reads_segment_0","segment":[{"offset":0,"length":16777216,"start_time":"5.410855s","end_time":"5.420002s"}]}", msg_len: 292, entity: 0x2aaab8301f90
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":1,"hostname":"nid00052","operation":"reads_segment_0","segment":[{"offset":16777216,"length":16777216,"start_time":"5.410861s","end_time":"5.420410s"}]}", msg_len: 299, entity: 0x2aaabc003220
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":3,"hostname":"nid00052","operation":"reads_segment_0","segment":[{"offset":50331648,"length":16777216,"start_time":"5.410860s","end_time":"5.420570s"}]}", msg_len: 299, entity: 0x2aaac4301f90
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":2,"hostname":"nid00052","operation":"reads_segment_0","segment":[{"offset":33554432,"length":16777216,"start_time":"5.410861s","end_time":"5.420666s"}]}", msg_len: 299, entity: 0x2aaab4301f90
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":0,"hostname":"nid00052","operation":"reads_segment_0","segment":[{"offset":0,"length":16777216,"start_time":"5.410852s","end_time":"5.424730s"}]}", msg_len: 292, entity: 0x2aaab8301f90
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":1,"hostname":"nid00052","operation":"reads_segment_0","segment":[{"offset":16777216,"length":16777216,"start_time":"5.410856s","end_time":"5.426012s"}]}", msg_len: 299, entity: 0x2aaab0041390
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":3,"hostname":"nid00052","operation":"reads_segment_0","segment":[{"offset":50331648,"length":16777216,"start_time":"5.410856s","end_time":"5.427837s"}]}", msg_len: 299, entity: 0x2aaac4301f90
Mon Aug 16 15:01:48 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":2,"hostname":"nid00052","operation":"reads_segment_0","segment":[{"offset":33554432,"length":16777216,"start_time":"5.410856s","end_time":"5.428111s"}]}", msg_len: 299, entity: 0x2aaab4301f90

```

LDMS\_STREAMS\_STORE OUTPUT
--------------------

* To view the data stored in the generated CSV file from the streams store plugin, kill the ldmsd daemon first by running: ```killall ldmsd```
* Then ```cat``` the file in which the CSV file is located. Below is the stored DXT module data from LDMS's l2\_streams\_store plugin for the mpi-io-test-dxt.sh test case.  
```
>  cat streams/store/csv/darshanConnector.1629147672
#rank,file_name,record_id,type,hostname,count,operation,module_name,segment:offset,segment:start_time,segment:length,segment:end_time,store_recv_time
1,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00052",1,"writes_segment_0","X_POSIX",16777216,"4.521781s",16777216,"4.766447s",1629147708.254468
1,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00052",1,"writes_segment_0","X_MPIIO",16777216,"4.521768s",16777216,"4.771655s",1629147708.259501
0,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00052",1,"writes_segment_0","X_POSIX",0,"4.521776s",16777216,"4.991493s",1629147708.476706
0,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00052",1,"writes_segment_0","X_MPIIO",0,"4.521763s",16777216,"4.993963s",1629147708.482415
3,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00052",1,"writes_segment_0","X_POSIX",50331648,"4.521781s",16777216,"5.197828s",1629147708.683886
3,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00052",1,"writes_segment_0","X_MPIIO",50331648,"4.521768s",16777216,"5.201153s",1629147708.690396
2,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00052",1,"writes_segment_0","X_POSIX",33554432,"4.521783s",16777216,"5.403620s",1629147708.888339
2,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00052",1,"writes_segment_0","X_MPIIO",33554432,"4.521769s",16777216,"5.405605s",1629147708.894478
0,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00052",1,"reads_segment_0","X_POSIX",0,"5.410855s",16777216,"5.420002s",1629147708.907334
1,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00052",1,"reads_segment_0","X_POSIX",16777216,"5.410861s",16777216,"5.420410s",1629147708.912724
3,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00052",1,"reads_segment_0","X_POSIX",50331648,"5.410860s",16777216,"5.420570s",1629147708.913061
2,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00052",1,"reads_segment_0","X_POSIX",33554432,"5.410861s",16777216,"5.420666s",1629147708.913363
0,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00052",1,"reads_segment_0","X_MPIIO",0,"5.410852s",16777216,"5.424730s",1629147708.913640
1,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00052",1,"reads_segment_0","X_MPIIO",16777216,"5.410856s",16777216,"5.426012s",1629147708.916658
3,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00052",1,"reads_segment_0","X_MPIIO",50331648,"5.410856s",16777216,"5.427837s",1629147708.916955
2,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00052",1,"reads_segment_0","X_MPIIO",33554432,"5.410856s",16777216,"5.428111s",1629147708.917256
```