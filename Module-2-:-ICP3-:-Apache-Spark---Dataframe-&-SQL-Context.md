Installations:  
1. Scala library for SQL Context needs to be added in addition to previous installations   

Limitations:  
1. No limitations has been observed within the ICP course.  

References:  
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
1.Importthe dataset and create data framesdirectly on import.  
2.Save data to file.  
3.Check for Duplicate records in the dataset.  
4.Apply Union operation on the dataset and order the output by CountryName alphabetically.   
5.Use Groupby Query based ontreatment.    

## Challenge 2:  
1.Apply the basic queries related to Joins and aggregate functions (at least 2)  
2.Write a query to fetch 13th Row in the dataset.    

## Challenge 3:(bonus)  
1.Write a parseLine method to split the comma-delimited row and create a Data frame.  
