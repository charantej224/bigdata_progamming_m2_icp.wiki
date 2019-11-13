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
1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.  
2.Concatenate chunks into list & convert to DataFrame  
3.Remove duplicates  
4.Name Columns  
5.Output DataFrame  
6.Create vertices  
7.Show some vertices  
8.Show some edges  
9.Vertex in-Degree  
10.Vertex out-Degree  
11.Apply the motif findings.  

## Bonus:   
1.Vertex degree  
2.What are the most common destinations in the dataset from location to location?  
3.What is the station with the highest ratio of in degrees but fewest out degrees? As in, what station acts as almost a pure trip sink? A station where trips end at but rarely start from.  
4.Save graphs generated to a file.  