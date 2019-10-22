### Installations:   
* Java 8 needs to be installed on native machine.
* Scala needs to be installed on Native machine.
* Intellij with Scala Plugin needs to be installed.
* sbt installation required.
* Spark shell needs to be installed (not required for ICP though)

### Limitations:   
* Scala and apache-sparkcore dependencies are tightly coupled, any miss in the version will result in downloading dependecies error.
* All the implementation for the ICPs are done reading the local file, not from HDFS.
* unfamiliarity of scala code tends to takes good amount of time to deal with higher order functions.

### References:
https://www.hackerearth.com/practice/algorithms/sorting/merge-sort/tutorial/
https://medium.com/basecs/deep-dive-through-a-graph-dfs-traversal-8177df5d0f13

## Challenge 1 :
Merge Sort AlgorithmMerge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one   
### Algorithm:   
Merge is based on divide and conquer based algorithm's category. it basically involves on splitting array or list into smallest units possible and then sorting out from there. The below steps would be psuedocode for the same.   
* Step 1 − if it is only one element in the list it is already sorted, return.  
* Step 2 − divide the list recursively into two halves until it can no more be divided.  
* Step 3 − merge the smaller lists into new list in sorted order.  

Hand coded algorithm was to do it different varients using functions likes sortwith, sortBy, sorted  
### Source Code with Inputs:  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp2/Q1_mergesort_v1/Screenshot%20from%202019-10-22%2011-50-02.png)  

### Outputs with Logs:  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp2/Q1_mergesort_v1/Screenshot%20from%202019-10-22%2011-50-50.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp2/Q1_mergesort_v1/Screenshot%20from%202019-10-22%2011-51-24.png)
## Challenge 1 (With inbuilt code):  
### Algorithms:  
### Source Code with Inputs:  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp2/Q1_mergesort_v2/Screenshot%20from%202019-10-22%2011-53-42.png)
### Outputs with Logs:  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp2/Q1_mergesort_v2/Screenshot%20from%202019-10-22%2011-54-11.png)   
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp2/Q1_mergesort_v2/Screenshot%20from%202019-10-22%2011-54-20.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp2/Q1_mergesort_v2/Screenshot%20from%202019-10-22%2011-54-28.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp2/Q1_mergesort_v2/Screenshot%20from%202019-10-22%2011-54-37.png)  

## Challenge 2 :
Implement Depth First Search in Graph in Apache Spark  
### Algorithm:  
Depth first Search:   
Depth-first search (DFS) is an algorithm for traversing or searching tree or graph data structures. The algorithm starts at the root node (selecting some arbitrary node as the root node in the case of a graph) and explores as far as possible along each branch before backtracking   

Breadth-first search:   
Breadth-first search (BFS) is an algorithm for traversing or searching tree or graph data structures. It starts at the tree root (or some arbitrary node of a graph, sometimes referred to as a 'search key'[1]), and explores all of the neighbor nodes at the present depth prior to moving on to the nodes at the next depth level.

### Source Code with Inputs:  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp2/Q2_Graph_traversal/Screenshot%20from%202019-10-22%2011-56-55.png)
### Outputs with Logs:   
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp2/Q2_Graph_traversal/Screenshot%20from%202019-10-22%2011-58-11.png)