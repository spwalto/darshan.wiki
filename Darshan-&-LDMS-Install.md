Darshan and LDMSD Streams Installation Instructions
=======================================================
This page provides a brief step-by-step instructions on how to install Darshan on V.

This page contains the current installation process used to install Darshan with LDMS's library in order to implement the ldmsd\_streams functionality to the Darshan code. With this being said, the path directories to ldms install and darshan install can be modified/changed.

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

Current Status
===========================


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

```
cd /projects/ovis/darshanConnector/darshan/darshan-test/regression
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
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":0,"hostname":"nid00047","operation":"writes_segment_0","segment":[{"offset":0,"length":16777216,"start_time":"1.467232s","end_time":"1.646289s","start_epoch":"1630428318.006970","end_epoch":"1630428318.186024"}]}", msg_len: 360, entity: 0x2aaab4102770
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":0,"hostname":"nid00047","operation":"writes_segment_0","segment":[{"offset":0,"length":16777216,"start_time":"1.467197s","end_time":"1.654490s","start_epoch":"1630428318.006935","end_epoch":"1630428318.194228"}]}", msg_len: 360, entity: 0x2aaab4103740
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":2,"hostname":"nid00047","operation":"writes_segment_0","segment":[{"offset":33554432,"length":16777216,"start_time":"1.646392s","end_time":"1.824621s","start_epoch":"1630428318.186122","end_epoch":"1630428318.364349"}]}", msg_len: 367, entity: 0x2aaac0301f90
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":2,"hostname":"nid00047","operation":"writes_segment_0","segment":[{"offset":33554432,"length":16777216,"start_time":"1.467205s","end_time":"1.829088s","start_epoch":"1630428318.006936","end_epoch":"1630428318.368819"}]}", msg_len: 367, entity: 0x2aaac03030e0
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":3,"hostname":"nid00047","operation":"writes_segment_0","segment":[{"offset":50331648,"length":16777216,"start_time":"1.824726s","end_time":"2.004521s","start_epoch":"1630428318.364457","end_epoch":"1630428318.544249"}]}", msg_len: 367, entity: 0x2aaab8301f90
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":3,"hostname":"nid00047","operation":"writes_segment_0","segment":[{"offset":50331648,"length":16777216,"start_time":"1.467207s","end_time":"2.009493s","start_epoch":"1630428318.006938","end_epoch":"1630428318.549224"}]}", msg_len: 367, entity: 0x2aaab83030e0
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":1,"hostname":"nid00047","operation":"writes_segment_0","segment":[{"offset":16777216,"length":16777216,"start_time":"2.004610s","end_time":"2.165920s","start_epoch":"1630428318.544352","end_epoch":"1630428318.705659"}]}", msg_len: 367, entity: 0x2aaabc301f90
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"write","count":1,"rank":1,"hostname":"nid00047","operation":"writes_segment_0","segment":[{"offset":16777216,"length":16777216,"start_time":"1.467193s","end_time":"2.169991s","start_epoch":"1630428318.006935","end_epoch":"1630428318.709732"}]}", msg_len: 367, entity: 0x2aaabc3030e0
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":2,"hostname":"nid00047","operation":"reads_segment_0","segment":[{"offset":33554432,"length":16777216,"start_time":"2.179298s","end_time":"2.192075s","start_epoch":"1630428318.719029","end_epoch":"1630428318.731803"}]}", msg_len: 365, entity: 0x2aaac03030e0
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":0,"hostname":"nid00047","operation":"reads_segment_0","segment":[{"offset":0,"length":16777216,"start_time":"2.179280s","end_time":"2.192620s","start_epoch":"1630428318.719018","end_epoch":"1630428318.732355"}]}", msg_len: 358, entity: 0x2aaab4102770
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":3,"hostname":"nid00047","operation":"reads_segment_0","segment":[{"offset":50331648,"length":16777216,"start_time":"2.179301s","end_time":"2.192598s","start_epoch":"1630428318.719032","end_epoch":"1630428318.732327"}]}", msg_len: 365, entity: 0x2aaab83030e0
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_POSIX","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":1,"hostname":"nid00047","operation":"reads_segment_0","segment":[{"offset":16777216,"length":16777216,"start_time":"2.179291s","end_time":"2.192516s","start_epoch":"1630428318.719033","end_epoch":"1630428318.732256"}]}", msg_len: 365, entity: 0x2aaabc3030e0
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":2,"hostname":"nid00047","operation":"reads_segment_0","segment":[{"offset":33554432,"length":16777216,"start_time":"2.179275s","end_time":"2.200038s","start_epoch":"1630428318.719005","end_epoch":"1630428318.739768"}]}", msg_len: 365, entity: 0x2aaac03031c0
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":3,"hostname":"nid00047","operation":"reads_segment_0","segment":[{"offset":50331648,"length":16777216,"start_time":"2.179274s","end_time":"2.202231s","start_epoch":"1630428318.719005","end_epoch":"1630428318.741961"}]}", msg_len: 365, entity: 0x2aaab83031c0
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":1,"hostname":"nid00047","operation":"reads_segment_0","segment":[{"offset":16777216,"length":16777216,"start_time":"2.179264s","end_time":"2.202784s","start_epoch":"1630428318.719006","end_epoch":"1630428318.742526"}]}", msg_len: 365, entity: 0x2aaabc3031c0
Tue Aug 31 10:45:18 2021: CRITICAL  : stream_type: JSON, msg: "{ "module_name":"X_MPIIO","record_id":6222542600266098259,"file_name":"/projects/darshan/test/mpi-io-test.tmp.dat","type":"read","count":1,"rank":0,"hostname":"nid00047","operation":"reads_segment_0","segment":[{"offset":0,"length":16777216,"start_time":"2.179265s","end_time":"2.202232s","start_epoch":"1630428318.719003","end_epoch":"1630428318.741970"}]}", msg_len: 358, entity: 0x2aaab4103740
```

LDMS\_STREAMS\_STORE OUTPUT
--------------------

* To view the data stored in the generated CSV file from the streams store plugin, kill the ldmsd daemon first by running: ```killall ldmsd```
* Then ```cat``` the file in which the CSV file is located. Below is the stored DXT module data from LDMS's l2\_streams\_store plugin for the mpi-io-test-dxt.sh test case.  
```
>  cat streams/store/csv/darshanConnector.1629147672
#rank,file_name,record_id,type,hostname,count,operation,module_name,segment:start_epoch,segment:offset,segment:start_time,segment:end_epoch,segment:length,segment:end_time,store_recv_time
0,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00047",1,"writes_segment_0","X_POSIX","1630428318.006970",0,"1.467232s","1630428318.186024",16777216,"1.646289s",1630428318.196584
0,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00047",1,"writes_segment_0","X_MPIIO","1630428318.006935",0,"1.467197s","1630428318.194228",16777216,"1.654490s",1630428318.201409
2,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00047",1,"writes_segment_0","X_POSIX","1630428318.186122",33554432,"1.646392s","1630428318.364349",16777216,"1.824621s",1630428318.369779
2,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00047",1,"writes_segment_0","X_MPIIO","1630428318.006936",33554432,"1.467205s","1630428318.368819",16777216,"1.829088s",1630428318.378148
3,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00047",1,"writes_segment_0","X_POSIX","1630428318.364457",50331648,"1.824726s","1630428318.544249",16777216,"2.004521s",1630428318.550160
3,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00047",1,"writes_segment_0","X_MPIIO","1630428318.006938",50331648,"1.467207s","1630428318.549224",16777216,"2.009493s",1630428318.557225
1,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00047",1,"writes_segment_0","X_POSIX","1630428318.544352",16777216,"2.004610s","1630428318.705659",16777216,"2.165920s",1630428318.710790
1,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"write","nid00047",1,"writes_segment_0","X_MPIIO","1630428318.006935",16777216,"1.467193s","1630428318.709732",16777216,"2.169991s",1630428318.718211
2,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00047",1,"reads_segment_0","X_POSIX","1630428318.719029",33554432,"2.179298s","1630428318.731803",16777216,"2.192075s",1630428318.740663
0,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00047",1,"reads_segment_0","X_POSIX","1630428318.719018",0,"2.179280s","1630428318.732355",16777216,"2.192620s",1630428318.745569
3,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00047",1,"reads_segment_0","X_POSIX","1630428318.719032",50331648,"2.179301s","1630428318.732327",16777216,"2.192598s",1630428318.745889
1,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00047",1,"reads_segment_0","X_POSIX","1630428318.719033",16777216,"2.179291s","1630428318.732256",16777216,"2.192516s",1630428318.746148
2,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00047",1,"reads_segment_0","X_MPIIO","1630428318.719005",33554432,"2.179275s","1630428318.739768",16777216,"2.200038s",1630428318.749660
3,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00047",1,"reads_segment_0","X_MPIIO","1630428318.719005",50331648,"2.179274s","1630428318.741961",16777216,"2.202231s",1630428318.751244
1,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00047",1,"reads_segment_0","X_MPIIO","1630428318.719006",16777216,"2.179264s","1630428318.742526",16777216,"2.202784s",1630428318.751551
0,"/projects/darshan/test/mpi-io-test.tmp.dat",6222542600266098259,"read","nid00047",1,"reads_segment_0","X_MPIIO","1630428318.719003",0,"2.179265s","1630428318.741970",16777216,"2.202232s",1630428318.751872
```