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

## Challenges:
1. Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.  
2. Triangle Count  
3. Find Shortest Paths w.r.t. Landmarks  
4. Apply Page Rank algorithm on the dataset.  
5. Save graphs generated to a file.  

## Bonus:  
1. Apply Label Propagation Algorithm  
2. Apply BFS algorithm  