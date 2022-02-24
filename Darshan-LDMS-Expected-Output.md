# Darshan-LDMS Output
This page goes over the different ways to view and compare your Darshan-LDMS output and the expected output when running an application test.

## LDMS DAEMON
* If you are running a streams daemon to collect the Darshan data then please compare the generated csv file to the one shown below in this section.

*   Once your application test has been executed, run ```cat /tmp/hello_stream_store.log``` on the terminal window where the ldmsd is running (compute node). You should see a similar output to the one below.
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
### streams_csv_store 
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
