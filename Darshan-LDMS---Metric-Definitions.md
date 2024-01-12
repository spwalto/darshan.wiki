# Metric Definitions
Below is a list of the current metrics being collected and published to LDMS streams. This is likely to change depending on the end users wants or needs.

```schema:``` Schema name of the data collected by the darshanConnector. This is an LDMS related metric and is only used for storing the data to the correct location in DSOS.

```module:``` Name of the Darshan module data being collected.

```uid:``` User ID of the job run.

```exe:``` Full path to the application executable. Only set to the full path when the "type" metric is set to "MET". Otherwise it is set to N/A.

```ProducerName:``` Name of the compute node the application is running on.

```switches:``` Number of times access alternated between read and write.

```file:``` Path to the filename of the I/O operations. Only set to the full path when the "type" metric is set to "MET". Otherwise it is set to N/A.

```rank:``` Rank of the processes at I/O

```flushes:``` Number of times the "flush" operation was performed. For H5F and H5D it is the HDF5 file flush and dataset flush operation counts, respectively.

```record_id:``` Darshan file record ID of the file the dataset belongs to.

```max_byte:``` Highest offset byte read and written (i.e. Darshan's "<MODULE\>\_MAX_BYTE_*" parameter).

```type:``` The type of json data being published. It is either set to MOD for gathering "module" data or MET for gathering static "meta" data (i.e. record id, rank ,etc.)

```job_id:``` The Job ID of the application run.

```op:``` Type of operation being performed (i.e. read, open, close, write).

```cnt:```  The count of the operations ("op" field) performed per module per rank. Resets to 0 after each "close" operation.

```seg:``` Contains the following array metrics from the operation ("op" field):
```pt_sel: HDF5 number of different access selections.
reg_hslab: HDF5 number of regular hyperslabs.
irreg_hslab: HDF5 number of irregular hyperslabs.
ndims: HDF5 number of dimensions in dataset's dataspace.
npoints: HDF5 number of points in dataset's dataspace.
off: Cumulative total bytes read and cumulative total bytes written, respectively, for each module per rank. (i.e. Darshan's "offset" DXT parameter)
len: Number of bytes read/written for the given operation per rank.
start: Start time (seconds) of each I/O operation performed for the given rank
dur: Duration of each operation performed for the given rank. (i.e. a rank takes "X" time to perform a r/w/o/c operation.)
total: Cumulative time since the application run after the I/O operation (i.e. start of application + dur)
timestamp: End time of given operation (i.e. "op" field) for the given rank (i.e. "rank" field). In epoch time.
```
For all metric fields that don't apply to a module, a value of ```-1``` is given.

All data fields which that not change throughout the entire application run (i.e. constant), unless the darshanConnector is reconnected/restarted, are listed below:

```
job_id
schema
exe
uid
ProducerName
```


***
# **SECTION BELOW IS OUTDATED AS OF 1/12/2024 - DO NOT REFER TO THIS!!!**
## Extra Parameters
The environment variable ```export ENABLE_LDMS_EXTRA=``` in the set-darshan-<\machine-name\>.sh file is not part of the SOS store and has not been completely tested yet
 so please avoid enabling this variable. 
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

* ```seg:``` Following array metrics contain the histogram of total sizes for read cand write operations.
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
