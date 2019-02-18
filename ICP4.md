Q1  Implement Naïve Bayes method using scikit-learn 
Use iris dataset available in https://umkc.box.com/s/pm3cebmhxpnczi6h87k2lwwiwdvtxyk8Use
 cross validation to create training and testing part
Evaluate the model on testing part

**Solution 1:**
Naive Bayes is one of the simplest supervised learning algorithm. It is a statistical classification technique. It is fast,accurate and reliable algorithm.

# Loading the data into from Iris.csv
***

![capture1q1](https://user-images.githubusercontent.com/47010164/52963032-5bb75b00-3364-11e9-813f-5f6a4a478f33.PNG)

**OUTPUT:-**
***

![output1](https://user-images.githubusercontent.com/47010164/52963060-6d006780-3364-11e9-9fcf-47d283a3733c.PNG)

# Train, Testing and Evaluating the Naive bayes using GuassianNb.
***

![capture2q2](https://user-images.githubusercontent.com/47010164/52963041-640f9600-3364-11e9-8eb8-03ffec686c2e.PNG)

**OUTPUT:**
***

![output12](https://user-images.githubusercontent.com/47010164/52963067-72f64880-3364-11e9-9a59-152b2f7015a1.PNG)


Q2. Implement linear SVMmethodusing scikit libraryUse the samedataset above.

**Solution 2:**
We use Linear SVM that is support Vector machine. 

# Using SVM we are training, testing and evaluating the data.
***

![icp4_2](https://user-images.githubusercontent.com/47010164/52963072-78539300-3364-11e9-8bc9-7f61e6f8c532.PNG)

**Output**
***

![output21](https://user-images.githubusercontent.com/47010164/52963080-7e497400-3364-11e9-8bda-65212ccbd7b7.PNG)



Q3. Compare the results and report accuracy, precision, F-measure and Recall
Solution 3 is already implemented in solution 1 and solution 2 code. 
# Results:- 
**Naive Bayes algorithm:** The model is very accurate in calculating precision score of iris setosa and  versicolor that is Positive/All=1.0. For virginica it is low that is 0.9/14. But accuracy score is 0.97.

**SVM:** The model is very accurate in claculating the precision score of setosa and virginica that is Positive/ALL=1.0. For versicolor, it is very low. Accuracy score also differs with test size that is 0.96



