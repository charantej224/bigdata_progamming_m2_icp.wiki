# Machine Learning Library (MLlib)
MLlib is Spark’s scalable machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives

As organizations create more diverse and more user-focused data products and services, there is a growing need for machine learning, which can be used to develop personalizations, recommendations, and predictive insights. Traditionally, data scientists are able to solve these problems using familiar and popular tools such as R and Python. But as organizations amass greater volumes and greater varieties of data, data scientists are spending a majority of their time supporting their infrastructure instead of building the models to solve their data problems.

To help solve this problem, Spark provides a general machine learning library -- MLlib -- that is designed for simplicity, scalability, and easy integration with other tools. With the scalability, language compatibility, and speed of Spark, data scientists can solve and iterate through their data problems faster

## Installation Requirements
1. Pyspark is chosen with 2.1.0.


## Challenges
  
### Classification
DataSet: https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp7/apps/datasets/adult.data  
***
_**Naïve Bayes**_  
***
In machine learning we are often interested in selecting the best hypothesis (h) given data (d).

In a classification problem, our hypothesis (h) may be the class to assign for a new data instance (d).

One of the easiest ways of selecting the most probable hypothesis given the data that we have that we can use as our prior knowledge about the problem. Bayes’ Theorem provides a way that we can calculate the probability of a hypothesis given our prior knowledge.
Bayes’ Theorem is stated as:
P(h|d) = (P(d|h) * P(h)) / P(d)  

**Code**   
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Na%C3%AFve_Bayes/Screenshot%20from%202019-12-03%2012-31-30.png)  
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Na%C3%AFve_Bayes/Screenshot%20from%202019-12-03%2012-32-10.png)  
***
_**Decision Tree**_  
***
**Code**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Decision_Tree/Screenshot%20from%202019-12-03%2012-34-46.png)  
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Decision_Tree/Screenshot%20from%202019-12-03%2012-35-12.png)  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Decision_Tree/Screenshot%20from%202019-12-03%2012-34-46.png)  
***
_**Random Forest**_  
***
**Code**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Random_Forest/Screenshot%20from%202019-12-03%2012-35-48.png)
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Random_Forest/Screenshot%20from%202019-12-03%2012-36-25.png)  

### Clustering
DataSet: https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp7/apps/datasets/dataset_diabetes/diabetic_data.csv  

***
_**k-means clustering**_  
*** 
**Code**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/KMeans/Screenshot%20from%202019-12-03%2012-38-22.png)  
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/KMeans/Screenshot%20from%202019-12-03%2012-38-49.png)  

### Regression
DataSet: https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/icp7/apps/datasets/imports-85.data  

***
_**Linear Regression**_  
***
**Code**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/LinearRegression/Screenshot%20from%202019-12-03%2012-39-29.png)  
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/LinearRegression/Screenshot%20from%202019-12-03%2012-39-50.png)  

***
_**Logistic Regression**_  
***
**Code**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Logistic_Regression/Screenshot%20from%202019-12-03%2012-40-27.png)  
**Results**  
![](https://github.com/charantej224/bigdata_progamming_m2_icp/blob/master/images/icp7/Logistic_Regression/Screenshot%20from%202019-12-03%2012-40-47.png)  
