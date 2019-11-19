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
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-36-16.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-37-05.png)  
2. Triangle Count  
  
Algorithm  
* every vertices would be listed for neighbor vertices based on connected edges. 
* loop through each of the neighbor vertices and find its neighbor vertex.
* find the intersection between vertex from step1 and vertex from step2, that should give connected triangles. 
outputs  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-39-10.png)  
3. Find Shortest Paths w.r.t. Landmarks  
* shortest path algoritms are usually greedy in nature. at the first step calculate the distance between current node to next node. 
* move the pointer with weight added to all neighbor nodes. keep doing the same until the result node is arrived. 
* having sum of values between all nodes, we should be able to find out shortest of all paths until the last node is met.  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-39-41.png)  
4. Apply Page Rank algorithm on the dataset.  
Algorithm:  
* Initialize each page’s rank to 1.0.
* On each iteration, have page p send a contribution of rank(p)/numNeighbors(p) to its neighbors (the pages it has links to).
* Set each page’s rank to 0.15 + 0.85 * contributionsReceived.
*The last two steps repeat for several iterations, during which the algorithm will con‐ verge to the correct PageRank value for each page. In practice, it’s typical to run about 10 iterations.  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-40-18.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-40-29.png)   
5. Save graphs generated to a file.  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-41-22.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-41-36.png)   
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-41-43.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-41-48.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-42-08.png)  
## Bonus:  
1. Apply Label Propagation Algorithm  
It is a semi-supervised algorithm that assigns labels to previously unlabeled data points. That is what we call as Label Propagation. Initially, a (generally small) subset of the data points has labels. Afterwards, those labels propagate to further unlabeled points throughout the algorithm.  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-46-30.png)  
2. Apply BFS algorithm  
algorithm:  
Breadth first search is that, from the root node, visit all the neighbor nodes first, before moving to the next layer of nodes. this is graph traversal technique. There is also another possibility of the search as depth first search.  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp6/Screenshot%20from%202019-11-18%2021-46-49.png)