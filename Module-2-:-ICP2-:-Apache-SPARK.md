### Installations:   
* Java 8 needs to be installed on native machine.
* Scala needs to be installed on Native machine.
* Intellij with Scala Plugin needs to be installed.
* sbt installation required.
* Spark shell needs to be installed (not required for ICP though)

### Limitations:   
* Scala and apache-sparkcore dependencies are tightly coupled, any miss in the version will result in downloading dependecies error.
* All the implementation for the ICPs are done reading the local file, not from HDFS.

### References:
https://www.hackerearth.com/practice/algorithms/sorting/merge-sort/tutorial/
https://medium.com/basecs/deep-dive-through-a-graph-dfs-traversal-8177df5d0f13

## Challenge 1 :
Merge Sort AlgorithmMerge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one  

## Challenge 2 :
Implement Depth First Search in Graph in Apache Spark  