# Machine Learning Library (MLlib)
MLlib is Spark’s scalable machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives

As organizations create more diverse and more user-focused data products and services, there is a growing need for machine learning, which can be used to develop personalizations, recommendations, and predictive insights. Traditionally, data scientists are able to solve these problems using familiar and popular tools such as R and Python. But as organizations amass greater volumes and greater varieties of data, data scientists are spending a majority of their time supporting their infrastructure instead of building the models to solve their data problems.

To help solve this problem, Spark provides a general machine learning library -- MLlib -- that is designed for simplicity, scalability, and easy integration with other tools. With the scalability, language compatibility, and speed of Spark, data scientists can solve and iterate through their data problems faster

## Installation Requirements
1. Pyspark is chosen with 2.1.0.


## Challenges
  
### Classification
DataSet: https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp7/apps/datasets/adult.data  

* Naïve Bayes  
**Code**   
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Na%C3%AFve_Bayes/Screenshot%20from%202019-12-03%2012-31-30.png)  
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Na%C3%AFve_Bayes/Screenshot%20from%202019-12-03%2012-32-10.png)  
* Decision Tree  
**Code**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Decision_Tree/Screenshot%20from%202019-12-03%2012-34-46.png)  
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Decision_Tree/Screenshot%20from%202019-12-03%2012-35-12.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Decision_Tree/Screenshot%20from%202019-12-03%2012-34-46.png)  
* Random Forest  
**Code**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Random_Forest/Screenshot%20from%202019-12-03%2012-35-48.png)
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Random_Forest/Screenshot%20from%202019-12-03%2012-36-25.png)  

### Clustering
DataSet: https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp7/apps/datasets/dataset_diabetes/diabetic_data.csv  

* KMeans  
**Code**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/KMeans/Screenshot%20from%202019-12-03%2012-38-22.png)  
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/KMeans/Screenshot%20from%202019-12-03%2012-38-49.png)  

### Regression
DataSet: https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp7/apps/datasets/imports-85.data  

* Linear Regression  
**Code**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/LinearRegression/Screenshot%20from%202019-12-03%2012-39-29.png)  
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/LinearRegression/Screenshot%20from%202019-12-03%2012-39-50.png)  

* Logistic Regression  
**Code**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Logistic_Regression/Screenshot%20from%202019-12-03%2012-40-27.png)  
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Logistic_Regression/Screenshot%20from%202019-12-03%2012-40-47.png)  
