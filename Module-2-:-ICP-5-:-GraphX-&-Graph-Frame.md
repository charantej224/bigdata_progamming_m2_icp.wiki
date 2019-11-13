## GraphFrames Overview
GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. It aims to provide both the functionality of GraphX and extended functionality taking advantage of Spark DataFrames. This extended functionality includes motif finding, DataFrame-based serialization, and highly expressive graph queries.

### What are GraphFrames?
GraphX is to RDDs as GraphFrames are to DataFrames.

GraphFrames represent graphs: vertices (e.g., users) and edges (e.g., relationships between users). If you are familiar with GraphX, then GraphFrames will be easy to learn. The key difference is that GraphFrames are based upon Spark DataFrames, rather than RDDs.

GraphFrames also provide powerful tools for running queries and standard graph algorithms. With GraphFrames, you can easily search for patterns within graphs, find important vertices, and more. Refer to the User Guide for a full list of queries and algorithms.

## Installation requirements  
1. Required dependency Graphx, GraphFrame

## Limitations:  
1. Issues encountered with version of the Scala being that graph frame has got compatibility issues
2. Graphframe requires resolver group to resolve the required dependency.

## Logs generated:
https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Logs/logs.txt

## Challenges:  
### Source  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-08-48.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-08-58.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-09-09.png)  


### Outputs  
1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-10-36.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-10-44.png)  

2.Concatenate chunks into list & convert to DataFrame  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-11-09.png)   
3.Remove duplicates  (removed duplicates and printed limited)   
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2021-40-10.png)  
4.Name Columns  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-11-43.png)
5.Output DataFrame  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-11-43.png)
6.Create vertices  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2021-23-32.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2021-23-23.png)
7.Show some vertices  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2021-23-23.png)  
8.Show some edges  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2021-40-10.png)  
9.Vertex in-Degree  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-12-34.png)  
10.Vertex out-Degree  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-12-43.png)  
11.Apply the motif findings.  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-17-58.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-18-17.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-18-27.png)

## Bonus:   
1.Vertex degree  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-18-48.png)  
2.What are the most common destinations in the dataset from location to location?  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2020-19-07.png)   
3.What is the station with the highest ratio of in degrees but fewest out degrees? As in, what station acts as almost a pure trip sink? A station where trips end at but rarely start from.   
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2021-32-26.png)
4.Save graphs generated to a file.   
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp5/Q_BONUS/Screenshot%20from%202019-11-12%2021-33-20.png)