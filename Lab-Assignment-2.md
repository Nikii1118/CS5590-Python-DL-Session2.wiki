# Python Lab Assignment-2


> ### Authors
***


### Lab ID-1
1.Nagababu Chilukuri, Class Id-26

2.Nikita Goyal, Class Id-7

3.Ronnie Dean Antwiler II, Class Id-1

> ### Introduction

This lab Assignment includes the  Data Analysis, Data Exploration ,Cleaning of the data , Handling the missing values and predicting some results using various Machine Learning Algorithms. The Natural language process has also been used to understand various text analysis concepts.

The Dataset we used in completing the Lab Assignment was:

1. Titantic
2. Wine Quality
3. Startups Sales and Profit

> ### Objective

The main Objective is to understand and learn the various Machine learning Algorithm and NLP concepts using scikit Learn:
1. KNN, SVM , Naive bayes Classifier
2. K-mean Clustering
3. Tokenization, Lemmatization,Trigrams
4. Linear and Multiple Regression

> ### Workflow
***

## Question-1
***

1. Pick any dataset from the dataset sheet in the class sheet or online which includes both numeric and non-numeric features
*  Perform exploratory data analysis on the data set (like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...) 
*  Apply the three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set and report which classifier gives better result. 

**Solution:**

 > ### Loading the Data

![Lab1_Q1_1](https://user-images.githubusercontent.com/47010164/54227419-ddb32380-44cd-11e9-9f2f-01bd05a260e3.PNG)

> ### Analyzing the Data through Visualization

![Lab2_Q1_2](https://user-images.githubusercontent.com/47010164/54227487-0509f080-44ce-11e9-8dab-508faa91f79f.PNG)

> ### Checking for Missing Values and Replacing it


![Lab2_Q1_3](https://user-images.githubusercontent.com/47010164/54227502-09360e00-44ce-11e9-9957-3910cba62055.PNG)

![Lab2_Q1_4](https://user-images.githubusercontent.com/47010164/54227511-0d622b80-44ce-11e9-8d1a-0d69716a11c0.PNG)

![Lab2_Q1_5](https://user-images.githubusercontent.com/47010164/54227519-12bf7600-44ce-11e9-8d7e-b3a90a48f020.PNG)


> ### Exploring the Data for analyzing it


![Lab2_Q1_6](https://user-images.githubusercontent.com/47010164/54227992-2a4b2e80-44cf-11e9-9946-123cbc679849.PNG)
![Lab2_Q1_7](https://user-images.githubusercontent.com/47010164/54228000-2f0fe280-44cf-11e9-9689-88c506f7c250.PNG)
![Lab1_Q1_8](https://user-images.githubusercontent.com/47010164/54228027-45b63980-44cf-11e9-8dff-dc4a9cb298cc.PNG)
![Lab2_Q1_9](https://user-images.githubusercontent.com/47010164/54228038-4b138400-44cf-11e9-9be2-3e2426f7b6a2.PNG)
![Lab2_Q1_10](https://user-images.githubusercontent.com/47010164/54228047-4fd83800-44cf-11e9-8072-6c89356f4ed9.PNG)
![Lab2_Q1_11](https://user-images.githubusercontent.com/47010164/54228291-dbea5f80-44cf-11e9-921a-d88081bb2565.PNG)
![Lab2_Q1_12](https://user-images.githubusercontent.com/47010164/54228298-e0af1380-44cf-11e9-98cc-bfb9d3fd429b.PNG)
![Lab2_Q1_13](https://user-images.githubusercontent.com/47010164/54228308-e3aa0400-44cf-11e9-9f50-7f7529266e44.PNG)
![Lab2_Q1_14](https://user-images.githubusercontent.com/47010164/54228316-e73d8b00-44cf-11e9-86e2-03f6b721849f.PNG)
![Lab2_Q1_15](https://user-images.githubusercontent.com/47010164/54228322-ec023f00-44cf-11e9-8f71-28f22d4ac655.PNG)
![Lab2_Q1_16](https://user-images.githubusercontent.com/47010164/54228331-f02e5c80-44cf-11e9-9cfe-ac29e9cab8bb.PNG)
![Lab2_Q1_17](https://user-images.githubusercontent.com/47010164/54228357-01776900-44d0-11e9-89b2-9825526c28f9.PNG)

> ### Split The Data for Validation

![Lab2_Q1_18](https://user-images.githubusercontent.com/47010164/54228438-253aaf00-44d0-11e9-9991-6e0c973e7876.PNG)

> ### Evaluating the model using three Classifier

We use three Classifiers that is SVM, Naive Bayes and KNN Classifier to evaluate the model

![Lab1_Q1_19](https://user-images.githubusercontent.com/47010164/54228602-7fd40b00-44d0-11e9-8f3d-42ad897f0527.PNG)

> ### Results

![lab2_Q1_20](https://user-images.githubusercontent.com/47010164/54228453-2e2b8080-44d0-11e9-8b6f-25d86ff1e36f.PNG)

**The SVM Classifier gives the highest accuracy score than other two Classifier.**


## QUESTION-2
***

Choose any dataset of your choice. Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn.
*  Report which K is the best using the elbow method.
*  Evaluate with silhouette score or other scores relevant for unsupervised approaches (before applying clustering clean the data set with the EDA learned in the class)

**Solution:**

> ### Loading the Data


![Lab2_Q2_1](https://user-images.githubusercontent.com/47010164/54229515-6df36780-44d2-11e9-816e-7f683c49bb05.PNG)

![Lab2_Q2_2](https://user-images.githubusercontent.com/47010164/54229527-7186ee80-44d2-11e9-975d-1dfcab65d61a.PNG)

![Lab2_Q2_3](https://user-images.githubusercontent.com/47010164/54229534-751a7580-44d2-11e9-879a-d1778c623c17.PNG)
> ### Data Exploration


![Lab2_Q2_4](https://user-images.githubusercontent.com/47010164/54229540-78156600-44d2-11e9-829f-bceae072c105.PNG)
![Lab2_Q2_19](https://user-images.githubusercontent.com/47010164/54230285-1a821900-44d4-11e9-84d4-caa060c23c29.PNG)
![Lab2_Q2_20](https://user-images.githubusercontent.com/47010164/54230293-1eae3680-44d4-11e9-92fe-7cb2cc3a2aa8.PNG)
![Lab2_Q2_5](https://user-images.githubusercontent.com/47010164/54229550-7ba8ed00-44d2-11e9-9538-09d88e335856.PNG)
![Lab2_Q2_6](https://user-images.githubusercontent.com/47010164/54229557-7f3c7400-44d2-11e9-91d9-b62172fbde44.PNG)
> ### Applying K-mean Clustering model


![Lab2_Q2_7](https://user-images.githubusercontent.com/47010164/54230326-2bcb2580-44d4-11e9-8f66-269f6107eb3d.PNG)

> ### Making Clusters of different Values and Calculating Silhoutte Score


![Lab2_Q2_8](https://user-images.githubusercontent.com/47010164/54230335-2f5eac80-44d4-11e9-9a44-7db990683d44.PNG)
![Lab2_Q2_9](https://user-images.githubusercontent.com/47010164/54230342-34236080-44d4-11e9-9ead-34bed0adbb08.PNG)
![Lab2_Q2_10](https://user-images.githubusercontent.com/47010164/54230348-384f7e00-44d4-11e9-9e61-ae2b48885fbc.PNG)
![Lab2_Q2_11](https://user-images.githubusercontent.com/47010164/54230354-3c7b9b80-44d4-11e9-9c8c-17d392be5bb7.PNG)

![Lab2_Q2_12](https://user-images.githubusercontent.com/47010164/54230485-81073700-44d4-11e9-93ba-2105d8a19174.PNG)
![Lab2_Q2_13](https://user-images.githubusercontent.com/47010164/54230502-85335480-44d4-11e9-9870-9c7b2ec6116e.PNG)
![Lab2_Q2_14](https://user-images.githubusercontent.com/47010164/54230512-8a909f00-44d4-11e9-8cee-f6f1ff8f27c4.PNG)
![Lab2_Q2_15](https://user-images.githubusercontent.com/47010164/54230521-8ebcbc80-44d4-11e9-88fc-e439c08c4bc4.PNG)
![Lab2_Q2_16](https://user-images.githubusercontent.com/47010164/54230528-941a0700-44d4-11e9-9e84-4509edaba113.PNG)
![Lab2_Q2_17](https://user-images.githubusercontent.com/47010164/54230541-9a0fe800-44d4-11e9-9201-c7d4dcbbe21e.PNG)
> ### Elbow Method Analysis


![Lab2_Q2_18](https://user-images.githubusercontent.com/47010164/54230552-9f6d3280-44d4-11e9-92e1-d83113fba586.PNG)


## QUESTION-3
***

Write a program in which take an Input file, use the simple approach below to summarize a text file:Link to input file: https://umkc.box.com/s/7by0f4540cdbdp3pm60h5fxxffefsvrwa.
* Read the data from a file
*  Tokenize the text into words and apply lemmatization technique on each word.
*  Find all the trigrams for the words.
*  Extract the top 10 of the most repeated trigrams based on their count.
* Go through the text in the file
* Find all the sentences with the most repeated tri-gramsg. Extract those sentences and concatenateh. Print the concatenated result

> **Solution**

> ### Read the data from File 

![Lab2_Q3_1](https://user-images.githubusercontent.com/47010164/54231056-c37d4380-44d5-11e9-8829-4c760eeb7187.PNG)

 > ### Tokenizing into words and applying lemmatization

![Lab2_Q3_2](https://user-images.githubusercontent.com/47010164/54231068-c841f780-44d5-11e9-9d1e-cdb8f71e87cb.PNG)
![Lab2_Q3_3](https://user-images.githubusercontent.com/47010164/54231071-cbd57e80-44d5-11e9-9986-5f7016bdb0ab.PNG)
> ### Finding Trigrams
![Lab2_Q3_4](https://user-images.githubusercontent.com/47010164/54231083-d09a3280-44d5-11e9-8927-189f745580f1.PNG)
![Lab2_Q3_5](https://user-images.githubusercontent.com/47010164/54231096-d5f77d00-44d5-11e9-9c20-c5fba0bbad3b.PNG)
![Lab2_Q3_6](https://user-images.githubusercontent.com/47010164/54231116-dc85f480-44d5-11e9-8fe6-b53274d486ee.PNG)
![lab2_rema](https://user-images.githubusercontent.com/47010164/54238309-16f78d80-44e6-11e9-8cc9-b2a7bf5be66b.PNG)
![Lab2_remainin](https://user-images.githubusercontent.com/47010164/54238953-dbf65980-44e7-11e9-8166-878959f3a7b3.PNG)
![lab2_rem2](https://user-images.githubusercontent.com/47010164/54238319-1e1e9b80-44e6-11e9-910f-5aed2d3758cc.PNG)



## QUESTION-4
***

Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model using RMSE and R2 and also report if you saw any improvement before and after the EDA.

**### Solution:**

> ### Loading the Data

![Lab2_Q4_1](https://user-images.githubusercontent.com/47010164/54231481-9a10e780-44d6-11e9-9ff6-87bc8de346c6.PNG)


> ### Exploring the Data

![Lab2_Q4_2](https://user-images.githubusercontent.com/47010164/54231488-9d0bd800-44d6-11e9-8ef4-916a5ae8cbea.PNG)

![Lab2_Q4_3](https://user-images.githubusercontent.com/47010164/54231501-a39a4f80-44d6-11e9-87f7-f079dde9686b.PNG)
![Lab2_Q4_4](https://user-images.githubusercontent.com/47010164/54231506-a72dd680-44d6-11e9-8e81-1782cf0ca6f8.PNG)
![Lab2_Q4_5](https://user-images.githubusercontent.com/47010164/54231512-aa28c700-44d6-11e9-9440-fd3a268d7d79.PNG)
![Lab2_Q4_6](https://user-images.githubusercontent.com/47010164/54231522-adbc4e00-44d6-11e9-9c26-0f7c335cd780.PNG)
> ### Detecting and Removing Outliers


![Lab2_Q4_7](https://user-images.githubusercontent.com/47010164/54231532-b0b73e80-44d6-11e9-8ed1-7fe2d63b72ef.PNG)
![Lab2_Q4_8](https://user-images.githubusercontent.com/47010164/54231537-b44ac580-44d6-11e9-89f1-fe3aec64cbca.PNG)
![lab2_Q4_9](https://user-images.githubusercontent.com/47010164/54231553-b90f7980-44d6-11e9-8077-bf64cf708010.PNG)
![lab2_Q4_10 1](https://user-images.githubusercontent.com/47010164/54231560-bca30080-44d6-11e9-980e-a1b089129c35.PNG)
![Lab2_Q4_10](https://user-images.githubusercontent.com/47010164/54231576-c4fb3b80-44d6-11e9-961a-944c1339c3ce.PNG)
> ### Split the Data for Validation

![Lab2_Q4_11](https://user-images.githubusercontent.com/47010164/54231582-c9bfef80-44d6-11e9-8f6c-137d3ab66d91.PNG)

![Lab2_Q4_12](https://user-images.githubusercontent.com/47010164/54232065-ced16e80-44d7-11e9-90c7-a3b08b8cc343.PNG)
![Lab2_Q4_13](https://user-images.githubusercontent.com/47010164/54232071-d1cc5f00-44d7-11e9-99f9-57ded48afb30.PNG)
![Lab2_Q4_15](https://user-images.githubusercontent.com/47010164/54232080-d729a980-44d7-11e9-8134-f2d986ba09f6.PNG)
![Lab2_Q4_16](https://user-images.githubusercontent.com/47010164/54232085-db55c700-44d7-11e9-8bee-5b4de06e5baf.PNG)
![Lab2_Q4_17](https://user-images.githubusercontent.com/47010164/54232147-004a3a00-44d8-11e9-9472-31cbd2b22828.PNG)
![lab2_Q4_18](https://user-images.githubusercontent.com/47010164/54232155-04765780-44d8-11e9-8126-8ccc7ffa5aa9.PNG)



















