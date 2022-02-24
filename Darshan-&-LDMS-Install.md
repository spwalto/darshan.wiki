Darshan and LDMSD Streams Installation Instructions
=======================================================
This page provides a brief step-by-step instructions on how to install Darshan.

This page contains the current installation process used to install Darshan with LDMS's library in order to implement the ldmsd\_streams functionality to the Darshan code. With this being said, the path directories to ldms install and darshan install can be modified/changed.

* If you wish to run a simple test with an pre-existing Darshan-LDMS (darshanConnector) code installed on either of these machines then please see [[How To Execute Darshan LDMS]]

The following github repos for this installation process are being used: [OVIS-LDMS Github Repo (OVIS-4 branch)](https://github.com/ovis-hpc/ovis.git) and [Darshan Repo (main branch)](https://github.com/darshan-hpc/darshan.git)

The current code changes made to the Darshan Code (and it's makefiles) can be found under the [darshanConnector_1c1a31c branch](https://github.com/Snell1224/darshan/tree/darshan_343ca93) where **343ca93** is the commit_id of the Darshan repo when these changes were implemented.

**The Darshan-LDMS implemented code is using and has been tested with the most recent version of OVIS.**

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
    * HDF5 
    * MDHIM (needs to be tested)

DARSHAN INSTALL - Setup Environment Variables
===========================

Below are the ENV variables set in order to build and install Darshan. This file can be found in /projects/ovis/darshanConnector/setup-darshan-voltrino-env.sh. Run "source" to set the Darshan and LDMS env variables.

* **If you wish to install darshan by itself (without LDMS) then please remove "LD_LIBRARY_PATH".**
```
module swap PrgEnv-intel/6.0.9 PrgEnv-gnu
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
# Setup LDMS Switch for DXT Darshan

The following sections with give step by step instructions on how to create the "switch" for enabling/disabling LDMS and for building Darshan with the LDMS library.

Modify Darshan Makefiles
-----------------------

*   Only the darshan-runtime/lib/Makefile.am will need to be modified to include LDMS's library. Please include the following to the darshan-runtime/lib/Makefile.am file. 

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

```
#module swap PrgEnv-intel/6.0.9 PrgEnv-gnu
module load cray-hdf5-parallel
cd darshan/
./prepare.sh && cd build/
../configure --with-log-path=/projects/darshan/logs --prefix=/projects/darshan/install --with-jobid-env=PBS_JOBID CC=mpicc --with-ldms=/projects/ovis/darshanConnector/ovis/LDMS_install && make && make install
#../configure --with-log-path=/projects/darshan/logs --prefix=/projects/darshan/install --with-jobid-env=PBS_JOBID CC=cc --with-ldms=/projects/ovis/darshanConnector/ovis/LDMS_install --enable-hdf5-mod --with-hdf5=/opt/cray/pe/hdf5-parallel/1.12.0.0/gnu/8.2  && make && make install
```
* This can also be found in the /projects/ovis/darshanConnector/build-darshan.sh file. 
* To build HDF5 module for darshan, you must first load the module with ```module load cray-hdf5-parallel``` then run configure as follows: 
```
../configure --with-log-path=/projects/darshan/logs --prefix=/projects/darshan/install --with-jobid-env=PBS_JOBID CC=cc --with-ldms=/projects/ovis/darshanConnector/ovis/LDMS_install --enable-hdf5-mod --with-hdf5=/opt/cray/pe/hdf5-parallel/1.12.0.0/gnu/8.2  && make && make install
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
* Make sure to set the environment first (i.e. source set-darshan-voltrino-env.sh) before you run the above commands (if you are running Darshan with LDMS enabled).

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
* A script called "darshan-test-run.sh" found in /projects/ovis/darshanConnector/ contains the commands to run a Darshan example test. You will just need to execute the script with ```./darshan-test-run.sh```

Setting Up ldmsd\_streams
-------------------------

If you wish to build and install darshan with ldmsd\_streams and test the ldmsd\_streams log file output of the DXT module data then please follow the instructions below:

*   Clone the current OVIS-4 library: [OVIS-LDMS Github Repo (OVIS-4 branch)](https://github.com/ovis-hpc/ovis.git)
*   Clone forked Darshan code containing current LDMS implementation [darshan__343ca93](https://github.com/Snell1224/darshan/tree/darshan__343ca93).
*   Checkout to the correct branch →  LDMSD: **_git checkout OVIS-4_** Darshan: **_git checkout darshan__343ca93_** 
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
> cat /tmp/darshan_output.json
....
Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53023,"rank":3,"ProducerName":"nid00052","file":"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"POSIX","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.082951}]}", msg_len: 401, entity: 0x155544084aa0

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53023,"rank":3,"ProducerName":"nid00052","file":"N/A","record_id":1601543006480890062,"module":"POSIX","type":"MOD","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"closes_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.083581}]}", msg_len: 353, entity: 0x155544083f60

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53023,"rank":3,"ProducerName":"nid00052","file":"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"POSIX","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":2,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.083951}]}", msg_len: 401, entity: 0x155544388900

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53023,"rank":3,"ProducerName":"nid00052","file":"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"MPIIO","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.01,"timestamp":1645209323.084066}]}", msg_len: 401, entity: 0x155544084e30

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53021,"rank":1,"ProducerName":"nid00052","file":"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"POSIX","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.084113}]}", msg_len: 401, entity: 0x155544084aa0

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53021,"rank":1,"ProducerName":"nid00052","file":"N/A","record_id":1601543006480890062,"module":"POSIX","type":"MOD","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"closes_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.084230}]}", msg_len: 353, entity: 0x155544086030

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53021,"rank":1,"ProducerName":"nid00052","file":"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"POSIX","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":2,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.084294}]}", msg_len: 401, entity: 0x155544389620

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53021,"rank":1,"ProducerName":"nid00052","file":"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"MPIIO","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.01,"timestamp":1645209323.084340}]}", msg_len: 401, entity: 0x155544388b80

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53022,"rank":2,"ProducerName":"nid00052","file":"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"POSIX","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.084115}]}", msg_len: 401, entity: 0x15554438b030

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53022,"rank":2,"ProducerName":"nid00052","file":"N/A","record_id":1601543006480890062,"module":"POSIX","type":"MOD","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"closes_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.084236}]}", msg_len: 353, entity: 0x155544389d90

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53022,"rank":2,"ProducerName":"nid00052","file":"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"POSIX","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":2,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":1645209323.084300}]}", msg_len: 401, entity: 0x155544084020

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53022,"rank":2,"ProducerName":"nid00052","file":"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat","record_id":1601543006480890062,"module":"MPIIO","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.01,"timestamp":1645209323.084345}]}", msg_len: 401, entity: 0x155544388b8
.....
Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53020,"rank":0,"ProducerName":"nid00052","file":"N/A","record_id":1601543006480890062,"module":"POSIX","type":"MOD","max_byte":16777215,"switches":1,"flushes":-1,"cnt":1,"op":"reads_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":0,"len":16777216,"dur":0.00,"timestamp":1645209323.597673}]}", msg_len: 362, entity: 0x15554438afe0

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53020,"rank":0,"ProducerName":"nid00052","file":"N/A","record_id":1601543006480890062,"module":"MPIIO","type":"MOD","max_byte":-1,"switches":1,"flushes":-1,"cnt":1,"op":"reads_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":0,"len":16777216,"dur":0.00,"timestamp":1645209323.597729}]}", msg_len: 356, entity: 0x155544083f60

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53020,"rank":0,"ProducerName":"nid00052","file":"N/A","record_id":1601543006480890062,"module":"POSIX","type":"MOD","max_byte":-1,"switches":-1,"flushes":-1,"cnt":2,"op":"closes_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.01,"timestamp":1645209323.597767}]}", msg_len: 353, entity: 0x15554438afe0

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53020,"rank":0,"ProducerName":"nid00052","file":"N/A","record_id":1601543006480890062,"module":"MPIIO","type":"MOD","max_byte":-1,"switches":-1,"flushes":-1,"cnt":2,"op":"closes_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.01,"timestamp":1645209323.597794}]}", msg_len: 353, entity: 0x155544388fc0

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53020,"rank":0,"ProducerName":"nid00052","file":"<STDIN>","record_id":14734109647742566553,"module":"STDIO","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":0.000000}]}", msg_len: 348, entity: 0x155544389c30

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53020,"rank":0,"ProducerName":"nid00052","file":"<STDOUT>","record_id":15920181672442173319,"module":"STDIO","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":0.000000}]}", msg_len: 349, entity: 0x155544083f60

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53020,"rank":0,"ProducerName":"nid00052","file":"<STDERR>","record_id":7238257241479193519,"module":"STDIO","type":"MET","max_byte":-1,"switches":-1,"flushes":-1,"cnt":1,"op":"opens_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":-1,"len":-1,"dur":0.00,"timestamp":0.000000}]}", msg_len: 348, entity: 0x15554438c870

Fri Feb 18 11:35:23 2022: INFO  : stream_type: JSON, msg: "{ "job_id":53020,"rank":0,"ProducerName":"nid00052","file":"N/A","record_id":7238257241479193519,"module":"STDIO","type":"MOD","max_byte":54,"switches":-1,"flushes":0,"cnt":1,"op":"writes_segment","seg":[{"data_set":"N/A","pt_sel":-1,"irreg_hslab":-1,"reg_hslab":-1,"ndims":-1,"npoints":-1,"off":0,"len":55,"dur":0.00,"timestamp":1645209323.598175}]}", msg_len: 351, entity: 0x15554438afe0
...
```

streams\_csv\_store OUTPUT
--------------------

* To view the data stored in the generated CSV file from the streams store plugin, kill the ldmsd daemon first by running: ```killall ldmsd```
* Then ```cat``` the file in which the CSV file is located. Below is the stored DXT module data from LDMS's streams\_csv_\_store plugin for the mpi-io-test-dxt.sh test case.  
```
>  cat streams/store/csv/darshanConnector.1629147672
#module,ProducerName,switches,file,rank,flushes,record_id,max_byte,type,job_id,op,cnt,seg:off,seg:pt_sel,seg:dur,seg:len,seg:ndims,seg:reg_hslab,seg:irreg_hslab,seg:data_set,seg:npoints,seg:timestamp
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.082951
"POSIX","nid00052",-1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.083581
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",2,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.083951
"MPIIO","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.084066
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084113
"POSIX","nid00052",-1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084230
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",2,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084294
"MPIIO","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.084340
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084115
"POSIX","nid00052",-1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084236
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",2,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084300
"MPIIO","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.084345
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084788
"POSIX","nid00052",-1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084905
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",2,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.084974
"MPIIO","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.085486
"POSIX","nid00052",0,"N/A",0,-1,1601543006480890062,16777215,"MOD",53020,"writes_segment",1,0,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587543
"MPIIO","nid00052",0,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"writes_segment",1,0,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587651
"POSIX","nid00052",-1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.587721
"MPIIO","nid00052",-1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"closes_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.587761
"POSIX","nid00052",0,"N/A",2,-1,1601543006480890062,50331647,"MOD",53022,"writes_segment",1,33554432,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587685
"MPIIO","nid00052",0,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"writes_segment",1,33554432,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587750
"POSIX","nid00052",-1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.587802
"MPIIO","nid00052",-1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"closes_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.587832
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",3,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.590862
"POSIX","nid00052",0,"N/A",3,-1,1601543006480890062,67108863,"MOD",53023,"writes_segment",1,50331648,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587761
"MPIIO","nid00052",0,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"writes_segment",1,50331648,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587841
"POSIX","nid00052",-1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.587924
"MPIIO","nid00052",-1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"closes_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.587979
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",3,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.590402
"POSIX","nid00052",-1,"N/A",3,-1,1601543006480890062,-1,"MOD",53023,"closes_segment",3,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.591587
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",4,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592057
"MPIIO","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",3,-1,1601543006480890062,-1,"MET",53023,"opens_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592118
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",3,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.591192
"POSIX","nid00052",-1,"N/A",0,-1,1601543006480890062,-1,"MOD",53020,"closes_segment",3,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.591593
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",4,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592696
"MPIIO","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",0,-1,1601543006480890062,-1,"MET",53020,"opens_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592763
"POSIX","nid00052",-1,"N/A",2,-1,1601543006480890062,-1,"MOD",53022,"closes_segment",3,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.591591
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",4,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592359
"MPIIO","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",2,-1,1601543006480890062,-1,"MET",53022,"opens_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592418
"POSIX","nid00052",0,"N/A",1,-1,1601543006480890062,33554431,"MOD",53021,"writes_segment",1,16777216,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587891
"MPIIO","nid00052",0,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"writes_segment",1,16777216,-1,0.500000,16777216,-1,-1,-1,"N/A",-1,1645209323.587954
"POSIX","nid00052",-1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"closes_segment",1,-1,-1,0.000000,-1,-1,-1,-1,"N/A",-1,1645209323.588614
"MPIIO","nid00052",-1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"closes_segment",1,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.588670
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",3,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.591580
"POSIX","nid00052",-1,"N/A",1,-1,1601543006480890062,-1,"MOD",53021,"closes_segment",3,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592017
"POSIX","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",4,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592741
"MPIIO","nid00052",-1,"/lscratch/spwalto/darshan-output/mpi-io-test.tmp.dat",1,-1,1601543006480890062,-1,"MET",53021,"opens_segment",2,-1,-1,0.010000,-1,-1,-1,-1,"N/A",-1,1645209323.592786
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
```module:``` Name of the Darshan module data being collected.

```ProducerName:``` Name of the compute node the application is running on.

```switches:``` Number of times access alternated between read and write.

```file:``` Path to the filename of the I/O operations. Only set to the full path when the "type" metric is set to "MET". Otherwise it is set to N/A.

```rank:``` Rank of the processes at I/O

```flushes:``` Number of times the "flush" operation was performed. For H5F and H5D it is the HDF5 file flush and dataset flush operation counts, respectively.

```record_id:``` Darshan file record ID of the file the dataset belongs to.

```max_byte:``` Highest offset byte read and written.

```type:``` The type of json data being published. It is either set to MOD for gathering "module" data or MET for gathering static "meta" data (i.e. record id, rank ,etc.)

```job_id:``` The Job ID of the application run.

```op:``` Type of operation being performed (i.e. read, open, close, write).

```cnt:``` The count of the operation ("op" field) performed.

```seg:``` Contains the following array metrics from the operation ("op" field):
```off: Offset byte read and written.
pt_sel: HDF5 number of different access selections.
dur: Duration of each operation performed.
len: Size of the slowest read and write operations.
ndims: HDF5 number of dimensions in dataset's dataspace.
reg_hslab: HDF5 number of regular hyperslabs.
irreg_hslab: HDF5 number of irregular hyperslabs.
data_set: HDF5 dataset name. 
npoints: HDF5 number of points in dataset's dataspace.
timestamp: The end time of the operation in epoch time.
```
For all metric fields that don't apply to the module, a value of ```-1``` is given.