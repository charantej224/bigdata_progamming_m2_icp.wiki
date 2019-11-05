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
### Inputs

### Ouputs

## Challenge 2:
Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.
### Algorithm
Writing from the console of netstat and then writing the values into console. 
### Inputs
### Ouputs
