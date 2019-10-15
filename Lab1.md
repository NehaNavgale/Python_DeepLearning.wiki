# Lab 1 Report

## Team Members:

**Neha Navgale: 26**

**Anusha: 22**

**Sai Kumar: 29**

## INTRODUCTION:

Deep Learning is a sub-category of machine learning. Deep learning has supervised, unsupervised, and reinforcement learning in it. In this report we will apply some basic concepts of Python and deep learning algorithms to solve some problems.

## OBJECTIVE:

Our objective is to use some concepts of Python such as Dictionary, Lists, Tuples, OOPs concept, web scrapping etc to solve some of the problems. Also we will be applying machine learning concepts such as classification, regression, clustering etc and will draw useful insights from data. Using above given concepts in Python and deep learning we will solve below given tasks:

1. Find a longest substring without repeating characters.
2. Create a dictionary with keys as names and values from tuples.
3. Write  a  python  program  to  create following  management systems:
   * Airline   Booking   Reservation   System
   * Library Management System
4. Use Beautiful Soap to find comparison of the clustering algorithms from web page (https://scikit-learn.org/stable/modules/clustering.html#clustering)
5. Perform three classification algorithms Naïve Bayes, SVM and KNN on any dataset.
6. Apply  K-means  on  the  dataset and report which K is the best using the elbow method.
7. Write a program in which take an Input file, use the simple approach to summarize a text file, read the data, tokenize the text into words and apply lemmatization technique on each word, find all the trigrams for the words, extract the top 10 of the most repeated trigrams based on their count, find all the sentences with the most repeated trigrams, extract those sentences and concatenate and print the concatenated result.
8. Create Multiple Regression by choosing a dataset of your choice. Evaluate the model  using  RMSE  and  R2.

## APPROACHES/METHODS

### 1. Find a longest substring without repeating characters

**Steps:**

* Take input string from user and pass the string to function 'findLongestSubstring'.
* In function we are checking the length of string and declared a dictionary temp to store the substring.
* We are looping through the string till the length of string and checking if the character already exists in temp.
* If not exists then add the character to temp.
* If exists then increase the current length and again compare the index value with temp list.
* Perform this until find the max substring and display the output with the length.

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task1_code.png)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task1_output.png)

### 2. Create a dictionary with keys as names and values from tuples.

**Steps:**

* The input is given in the task.
* Initialized dictionary with list of tuples.
* Storing the values of the list into a dictionary with key as name and (subject, marks) tuple as the value in the list.
* Appending the key and value from list of tuples to dictionary.
* Displaying the dictionary.

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/ListofTuplestodict.PNG)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/Tupletodictoutput.PNG)

### 3. Write  a  python  program  to  create following  management systems:

### Airline   Booking   Reservation   System

**Steps:**

* Created following classes: flight, employee, passenger, baggage, fare and ticket. 
* Passenger class will take input from user through console.
* Baggage class will act as the parent class for Fare class to calculate cost of ticket. 
* Cost is fixed if purchasing at counter and varies if buying it online using random function. 
* Using multiple inheritance concept ticket class will inherit properties of both Passenger and Fare class will calculate final cost for passenger's ticket.

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task3_airline_booking_code1.png)

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task3_airline_booking_code2.png)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task3_airline_booking_output1.png)

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task3_airline_booking_output2.png)

### Library Management System

**Steps:**

* Created classes for Student, Library, Faculty.
* Developed code for returning, requesting and displaying of books.
* Initialized list of students, faculty and library with the values.
* validated the user using the name in the list.
* After validation displayed the options which redirects to the functionality of the library.

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/Libararymanagementsystem.PNG)

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/Libararymanagementsystem.PNG)

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/Libararymanagemnetsystem2.PNG)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/Libararymanagementsystemoutput.PNG)

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/Libararymanagementsystemoutput1.PNG)

### 4. Use Beautiful Soap to find comparison of the clustering algorithms from web page (https://scikit-learn.org/stable/modules/clustering.html#clustering)

**Steps:**

* Get the html from the link: https://scikit-learn.org/stable/modules/clustering.html#clustering
* Get the parsed text using Beautiful Soap library
* Get the table from the parsed html using 'table' tag
* Get the headings in table using 'thead' tag and display the headings by looping through all 'th' in 'thead'
* Get the content by checking 'tr' and display the contents by looping through all 'td' in each 'tr'

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task4_code.png)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task4_output.png)

### 5. Perform three classification algorithms Naïve Bayes, SVM and KNN on any dataset.

**Steps:**

* Took the adult dataset from link: https://archive.ics.uci.edu/ml/datasets/Adult. We took this dataset to predict whether income exceeds $50K/yr based on census data
* Extracted the training features and dependent variable (class) from the dataset
* Checked for missing values. In the dataset we found 0 missing values
* Added the code to eliminate the NAN values
* Converted categorical variable into dummy/indicator variables using 'get_dummies' method of pandas
* Split the data into test and training data.
* Trained the model by applying three classification methods ('Naive Bayes', SVM and KNN) and find the score by passing the test data to trained model
* KNN has score of .74.
* SVM linear has score 1.
* Naive bayes classification has score .76.

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task5_code1.png)

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task5_code2.png)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task5_output.png)

### 6. Apply  K-means  on  the  dataset and report which K is the best using the elbow method.

**Steps:**

* Took the winequality_white dataset from : https://www.kaggle.com/maitree/wine-quality-selection#winequality-white.csv, to find the quality of wine based on some features
* Handled null values, in this dataset we didn't find any null values
* Code to handle the missing values
* Then we find the most correlated features
* Preprocessed the data
* Using elbow method to know the number of clusters and we found that the number of clusters in this dataset is 2.

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task6_code.png)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task6_output.png)

### 7. Write a program in which take an Input file, use the simple approach to summarize a text file, read the data, tokenize the text into words and apply lemmatization technique on each word, find all the trigrams for the words, extract the top 10 of the most repeated trigrams based on their count, find all the sentences with the most repeated trigrams, extract those sentences and concatenate and print the concatenated result.

**Steps:**

* Reading an input text file
* Used tokenize() to split the text into word tokens and sentence tokens and stored it in tokenize txt file
* Used wordnetlemmatizer() function from natural language processing toolkit to split the words according to parts of speech  and stored it in lemmatize txt file.
* Performed trigram and split the sentences to the groups of 3 words and stored it in trigram txt file.
* Checked the frequency of trigrams and counted the occurrence, based on count we fetched the top 10 most repeated trigram.
* We took the most repeated trigram and found its occurrence in each sentence by iterating through the sentence and Concatenated the result and displayed it. 

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task7_code.png)

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task7_code2.png)

**Output:**

Input Text:

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task7_input.png)

Tokenize Text:

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task7_tokenize.png)

Trigram Text:

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task7_trigram.png)

Top 10 Trigram:

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task7_top10trigram.png)

Concatenated String :

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/task7_concatentedArray.png)

### 8. Create Multiple Regression by choosing a dataset of your choice. Evaluate the model using RMSE and R2.

**Steps:**

* Took the heart dataset from kaggle.
* Handled null values, in this dataset we didn't find any null values
* Code to handle the missing values
* Then we find the most correlated features
* Preprocessed the data
* Calculated the scores using R2 and RMSE.

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/MultipleRegression1.PNG)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/MultipleRegression2.PNG)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab1/Documentation/Screenshots/MultipleRegressionoutput.PNG)

## CONCLUSION:

We learned how to apply deep learning concepts and algorithms to draw beautiful insights from data and predict the  output. By performing all the tasks we got hands on experience on Python and deep learning concepts.

### Video: 

https://youtu.be/zu0DBYVBBc8

https://youtu.be/vjjW4_pDspg

https://youtu.be/NDWlrv1w2vA

https://youtu.be/W0z8vQaG9mI

### Github:

https://github.com/NehaNavgale/Python_DeepLearning/tree/master/Lab1