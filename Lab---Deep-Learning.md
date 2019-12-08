## Team Members:
* Poonam Kankariya (Class ID: 38)

## Introduction:
The lab assignment is associated with programming of Deep Learning models to perform analysis across a varying range of data sets involving images, text, data sets etc. using Python language for coding.

## Objectives:
The lab work involves a collection of tasks to be accomplished listed as below.
* Build a linear regression sequential model on a chosen data set, display the results obtained using Tensor board analysis along with the accounting for any changes impacted from variations in learning rate, batch size, optimizer and activation function.
* Implementation of logistic regression analysis on heart disease related data using normalization of the data fed to the model, graphical representation of loss associated to the model using tensor flow analysis and evaluation of impact on loss and accuracy resulting in change in certain hyper parameters.
* Development of a CNN model to perform image classification on either the data set of 10 different monkey species or the natural images.
* Performing text classification leading to sentiment analysis on movie review data using CNN and LSTM models along with evaluation of the difference in the results based on the different model approaches.
* Using the MNIST data set, encode and decode specific images using Autoencoder.

## Concepts Incorporated:
The following concepts have been explored and utilized to work on data of different forms to accomplish different objectives.
* Dictionary, list and tuples
* String and sub-string concepts
* Class and their corresponding functions and approaches
* Multiple Regression along with RSME and R2 methods of performance evaluation
* Data Analysis
* Classification - Naive Bayes, Support Vector Machine (Linear SVM) and K-Nearest Neighbors
* K-Means Clustering along with silhouette score approach of performance evaluation and elbow method to determine optimal clusters

## Data Sets Used:
Multiple data sets have been to accomplish different objectives.
* Diabetes (Clustering)
* Boston Housing (Multiple Regression)
* Bank (Classification)

## Question 1:

### Workflow:
To accomplish the goal of creating a dictionary of keys and their corresponding values using a list of tuples containing information of students:
* Identify the list of tuples containing student information in an array form
* Evaluate if the dictionary created contains the student information
  * If student name exists in the dictionary, update their subject name and corresponding scores earned
  * If student name does not exist in the dictionary, append it to the same and then add its associated information of subject and score
* Display the updated dictionary with all the student information that is available in the list of tuples to the user

![Dictionary Code](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_1/Images/D.PNG)

### Parameters:
List of tuples containing student information is:
[("akash",('Physics',90)), ("gaurav",('Arts', 92)), (("anand", 14)),
        ("suraj",('History',20)), ("akhil",('Chemistry',25)),("akash",('Chemistry',95)), ("ashish",('Maths',30))]

### Evaluation:
The dictionary displayed to the user is:
{'akash': [('Physics', 90), ('Chemistry', 95)], 'gaurav': [('Arts', 92)], 'anand': [14], 'suraj': [('History', 20)], 'akhil': [('Chemistry', 25)], 'ashish': [('Maths', 30)]}

![Dictionary Output](https://github.com/pkankariya/Python-and-Deep-Learning-Programming/blob/master/Lab_Python/Question_1/Images/Output.PNG)