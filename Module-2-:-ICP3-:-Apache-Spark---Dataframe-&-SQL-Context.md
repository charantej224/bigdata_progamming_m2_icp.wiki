## Installations:  
1. Scala library for SQL Context needs to be added in addition to previous installations   

## Limitations:  
1. I had machine level limitations, as my machine tends to get slow despite having i7 processor. so I had to run some operations by taking a subset of the entire data, not to slowdown or hung state.  

## References:  
1. https://stackoverflow.com/questions/51689460/select-specific-columns-from-spark-  
2. https://jaceklaskowski.gitbooks.io/mastering-spark-sql/spark-sql-aggregate-functions.html  

## About Apache Spark - Dataframe and SQL Context:  
### Dataframe:  
In Spark, a DataFrame is a distributed collection of data organized into named columns. It is conceptually equivalent to a table in a relational database or a data frame in R/Python, but with richer optimizations under the hood. DataFrames can be constructed from a wide array of sources such as: structured data files, tables in Hive, external databases, or existing RDDs.

### SQL Context:  
SQLContext is your gateway to SparkSQL. Here is how you create a SQLContext using the SparkContext.
// sc is an existing SparkContext.
val sqlContext = new org.apache.spark.sql.SQLContext(sc)
Once you have the SQLContext you can start working with DataFrame, DataSet etc.

## Challenge 1: 
### Input Data:  
[https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp3/survey.csv](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp3/survey.csv)

### Algorithm :  
Load the file from the class path location. Load it using read CSV file from the inbuilt functions. then apply conditions likewise sql.  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q1/Screenshot%20from%202019-10-29%2015-30-25.png)  

### 1.Importthe dataset and create data framesdirectly on import.  
Used spark context to read as csv with options having inference and header true.  

![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q1/Q1_1_importdata.png)
### 2.Save data to file.  
 Using dataframe.write method to write the outfile into a path.
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q1/Q1_2_SaveDataToFile.png)
### 3.Check for Duplicate records in the dataset.  
Initially printed the count of the records, then dropped using dataframe dropDuplicates method and then followed by priting the duplicated count. Inference, would there are no duplicate values.
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q1/Q1_3_OriginalCount.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q1/Q1_3_DropDuplicateCount.png)
### 4.Apply Union operation on the dataset and order the output by CountryName alphabetically.   
Use the original dataset to split them into two, then run the operations of union to add them back.  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q1/Q1_4_unoin_orderby_country.png)  
### 5.Use Groupby Query based ontreatment.    
Used Groupby query using the dataframe.
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q1/Q1_5_groupBy.png)  

## Challenge 2:  
### Input Data:  
[https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp3/survey.csv](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp3/survey.csv)

### Algorithm :  
The dataframe is avaialble in the memory, register a temporary table and query using join conditions at dataframe level and as sql context.
Post that using group by condition to find out average age in each nation.
using minumum, maximum, average by code and direct operation on dataframe.
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q2/Screenshot%20from%202019-10-29%2016-00-41.png)
### 1.Apply the basic queries related to Joins and aggregate functions (at least 2)    
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q2/Screenshot%20from%202019-10-29%2015-43-17.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q2/Screenshot%20from%202019-10-29%2015-43-35.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q2/Screenshot%20from%202019-10-29%2015-45-12.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q2/Screenshot%20from%202019-10-29%2015-45-25.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q2/Screenshot%20from%202019-10-29%2015-45-33.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q2/Screenshot%20from%202019-10-29%2015-45-40.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q2/Screenshot%20from%202019-10-29%2015-45-53.png)

### 2.Write a query to fetch 13th Row in the dataset.     
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Q2/Screenshot%20from%202019-10-29%2015-46-02.png)

## Challenge 3:(bonus)  
### Input Data:  
[https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp3/survey.csv](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp3/survey.csv)

### Algorithm :  
Read the file as text file using spark context. Stream this file into filter to filter out the header and then map it against split method and then create a row field. This would create a resilent distributed dataset (RDD) which can then further be used to show the data. 
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Bonus/Screenshot%20from%202019-10-29%2015-31-21.png)
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Bonus/Screenshot%20from%202019-10-29%2015-31-35.png)

### 1.Write a parseLine method to split the comma-delimited row and create a Data frame. 
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Bonus/Screenshot%20from%202019-10-29%2015-47-57.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp3/Bonus/Screenshot%20from%202019-10-29%2015-48-05.png)
