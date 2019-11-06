## Apache Spark Stream

Spark Streaming is an extension of the core Spark API that enables scalable, high-throughput, fault-tolerant stream processing of live data streams. Data can be ingested from many sources like Kafka, Flume, Kinesis, or TCP sockets, and can be processed using complex algorithms expressed with high-level functions like map, reduce, join and window. Finally, processed data can be pushed out to filesystems, databases, and live dashboards. In fact, you can apply Spark’s machine learning and graph processing algorithms on data streams.

### Installations:
* Dependency of spark streaming is required in SBT file.

### Limitations:
* the input streams are really converted into micro batches,so its really not a real time streaming

### References:
* https://medium.com/@anicolaspp/spark-streaming-and-twitter-sentiment-analysis-c860938d484
* https://spark.apache.org/docs/2.2.0/streaming-programming-guide.html

## Challenge 1:
Spark Streaming using log file generator. Use the instructions in the slides
### Algorithm
Use a Scala class to write the text files into log directory subsequently getting streamed by the other process. Its also observed that the process is not real time but its run the process in batch. 
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q1/Screenshot%20from%202019-11-04%2018-23-45.png)
### Inputs
Below is the utility code to generate the files for the streaming in the log directory. There will be 5 seconds delay between creation of files.
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q1/Screenshot%20from%202019-11-04%2018-23-13.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q1/Screenshot%20from%202019-11-04%2018-25-49.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q1/Screenshot%20from%202019-11-04%2018-34-27.png)

### Ouputs
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q1/Screenshot%20from%202019-11-04%2018-25-56.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q1/Screenshot%20from%202019-11-04%2018-36-39.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q1/Screenshot%20from%202019-11-04%2018-36-50.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q1/Screenshot%20from%202019-11-04%2018-36-57.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q1/Screenshot%20from%202019-11-04%2018-37-09.png)
## Challenge 2:
Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
### Algorithm
Writing from the console of netstat and then writing the values into console. 
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q2/Screenshot%20from%202019-11-04%2019-01-20.png)
### Inputs
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q2/Screenshot%20from%202019-11-04%2019-01-32.png)
### Ouputs
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q2/Screenshot%20from%202019-11-04%2018-50-19.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q2/Screenshot%20from%202019-11-04%2018-50-41.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/Q2/Screenshot%20from%202019-11-04%2018-50-50.png)

## Bonus Challenge:
Spark Streaming for Character Frequency using TCP Socket:
Output Example
Character  
Count =>List of Words (Distinct)  
2=>[to, in, go]   
3=>[the, law, and, can, how]   
4=>[java, data, file]  
### Algorithm
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/bonus/Screenshot%20from%202019-11-06%2015-31-57.png)
### Inputs
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/bonus/Screenshot%20from%202019-11-06%2015-30-03.png)
### Ouputs
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp4/bonus/Screenshot%20from%202019-11-06%2015-30-12.png)