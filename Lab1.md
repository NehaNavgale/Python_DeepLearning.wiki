# Lab 1 Report

## Team Members:

**Neha Navgale: 26**

**Anusha: 22**

**Sai Kumar: 29**

## INTRODUCTION:

Deep Learning is a sub-category of machine learning. Deep learning has supervised, unsupervised, and reinforcement learning in it. In this report we will apply some basic concepts of Python and some deep learning algorithms to solve classification and regression problems.

## Objective:

Our objective is to use some concepts of Python such as Dictionary, Lists, Tuples, OOPs concept, web scrapping etc to solve some of the problems. Also we will be applying machine learning concepts such as classification, regression, clustering etc and will draw useful insights from it. Using above given concepts in Python and deep learning we will solve below given tasks:

1. Find a longest substring without repeating characters.
2. Create a dictionary with keys as names and values from tuples.
3. Write  a  python  program  to  create following  management systems:
   * Airline   Booking   Reservation   System
   * Library Management System
4. Use Beautiful Soap to find comparison of the clustering algorithms from web page (https://scikit- learn.org/stable/modules/clustering.html#clustering)
5. Perform three classification algorithms Naïve Bayes, SVM and KNN on any dataset.
6. Apply  K-means  on  the  dataset and report which K is the best using the elbow method.
7. Write a program in which take an Input file, use the simple approach below to summarize a text file:Link to input file: https://umkc.box.com/s/7by0f4540cdbdp3pm60h5fxxffefsvrwa. Read the data from a fileb. Tokenize the text into words and apply lemmatization technique on each word.c. Find all the trigrams for the words.d. Extract the top 10 of the most repeated trigrams based on their count.e. Go through the text in the filef. Find all the sentences with the most repeated tri-gramsg. Extract those sentences and concatenateh. Print the concatenated result
8. Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model  using  RMSE  and  R2  and  also  report  if  you  saw  any  improvement before and after the EDA.

## Approaches/Methods

### 1. Find a longest substring without repeating characters

**Steps:**

* Take input string from user and pass the string to 
* dictionary to store the substring by creating temp
* checking whether the character was already in temp if not add to temp if yes increasing the current length and again comparing that index value with temp list until finding max length of unique string storing as a tuple with length.
