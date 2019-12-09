# Lab 2 Report

## Team Members:

**Neha Navgale: 26**

**Anusha: 22**

**Sai Kumar: 29**

## INTRODUCTION:

Neural networks, a beautiful biologically-inspired programming paradigm which enables a computer to learn from observational data. Deep learning, a powerful set of techniques for learning in neural networks. Neural networks and deep learning currently provide the best solutions to many problems in image recognition, speech recognition, and natural language processing. In this report we will apply some concepts deep learning and neural network like Logistic Regression, CNN, LSTM, RNN, autoencoder etc, to solve below problems.

## OBJECTIVE:

Our objective is to use machine learning concepts such as neural network, word embedding, autoencoders etc and will draw useful insights from data. Using above given concepts in Python and deep learning we will solve below given tasks:

1. Build a Sequential model using keras to implement Linear Regression with any data set of your choice except the datasets being discussed in the class or used before
 
  a. Show the graph on TensorBoard

  b. Plot the loss and then change the below parameter and report your view how the result changes in each case
  * learning rate
  * batch size
  * optimizer
  * activation function

2. Implement Logistic Regression on following dataset https://www.kaggle.com/ronitf/heart-disease-uci.
a. Normalize the data before feeding it to the model
b. Show the Loss on TensorBoard
c. Change three hyperparameter and report how the accuracy changes

3. Implement the image classification with CNN model on anyone of the following datasets https://www.kaggle.com/slothkong/10-monkey-species
https://www.kaggle.com/prasunroy/natural-images

4. Implement the text classification with CNN model on the following movie reviews dataset   https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data.

5. Implement the text classification with LSTM model on the following movie reviews dataset. https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data

6. Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results. Tune the hyperparameters to attain good accuracy and show the results.

7. Apply Autoencoders on MNIST dataset and show the encoding and decoding on a particular image. Make sure you document each and every line of the code. 

## APPROACHES/METHODS

### 1. Build a Sequential model using keras to implement Linear Regression

**Steps:**
* The dataset we took here is boston housing dataset. The Boston data frame has 506 rows and 14 columns.
* We constructed a Keras sequential model. 
* We added two layers with activation functions 'relu'. 
* The optimizer we used is SGD() with learning rate 0.1 
* We took epochs as 50 and batch size as 64.

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_1_code.png)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_1_output.png)

**TensorBoard**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_1_original.png)

**We changed learning rate from 0.1 to 0.01 and observed that loss has been decreased slightly.**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_1_lr.png)

**We changed batch size from 64 to 256 and observed that loss has been decreased**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_1_bs.png)

**By changing optimizer from sgd to adam, loss has been increased.**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_1_optimizer.png)

**Changing activation function from relu to sigmoid decreased loss**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_1_af.png)

### 2. Implement Logistic Regression

**Steps:**
* We used heart dataset. This database contains 76 attributes. 
* We normalized the data between [0,1] before fitting it to model. 
* Keras sequential model is created with 3 dense layers with activation function as 'relu' and 'sigmoid'.
* We used Adam optimizer and epochs 30.

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task2_code.png)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_2_output.png)

**Tensorboard**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_2_original.png)

**Changed epoch to 20 from 30. Loss increased, accuracy decreased**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_2_e.png)

**Changed batch size from 256 to 32. Observed good performance. Loss decreased and accuracy increased.**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_2_bs.png)

**Changed activation function from sigmoid to Softmax. Loss increased, accuracy decreased.**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_2_af.png)

### 3. Implement the image classification with CNN model

**Steps:**
* Out of two dataset given we took monkey species dataset.
* Dataset contains images in the training folder and validation folder.
* Loaded the training dataset and the validation dataset into the pandas.
* Created CNN model and used softmax activation function, batch-size: 32, optimizer: adam, epoch: 2.

**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_3_code.png)

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_3_code2.png)

**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_3_output.png)

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_3_acc.png)

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task_3_loss.png)

### 4. Implement the text classification with CNN model

**Steps:**

1.Loading test and train datasets and basic visualization.

2.Adding sentiment column to test dataset.

3.Preprocessing and cleaning review.

4.Seperating train and test dataset.

5.Building the model and adding the convolutional layers.

6.Fitting the model and Visualizing the loss and accuracy.


**Code:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task4%20Code1.PNG)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/task4%20Code2.PNG)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task4%20code3.PNG)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task4code4.PNG)


**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task4%20screenshot1.PNG)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task4%20Screenshot2.PNG)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task4%20Screenshot3.PNG)


### 5. Implement the text classification with LSTM model

**Steps:**
1. Clean the dataset then tokenize the sentences ,lemmatize the words and created list of unique words
2. padding done to equalize the lengths of all input reviews because LSTM networks needs all inputs to be same.
  length.
3. Created the model and added the LSTM hidden layers.
4. Created count of the number of epochs.
5. Visualize learning curve. Here learning curve is not ideal. It should be much smoother as it decreases.
As mentioned before, altering different hyper parameters especially learning rate can have a positive impact
on accuracy and learning curve.

**Code:**
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/1.png)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/2.png)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/3.png)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/4.png)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/5.png)

**Output:**
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/result.png)

### 6. Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results. Tune the hyperparameters to attain good accuracy and show the results.

Results of task4 and task5:
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/result.png)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/result2.png)

Initially i have observed that CNN performs better than LSTM for this movie review dataset based on various factors like Epochs and size of dataset is small.However,LSTM is better than CNN for text classification. finally, when i have changed the epochs as same for both then LSTM performs better than CNN.


### 7. Apply Autoencoders on MNIST dataset and show the encoding and decoding on a particular image. Make sure you document each and every line of the code. 

**Steps:**

1.Setting dimensions for input, encoder and decoder.

2.Using model to map input to its reconstruction.

3.Using model to map input to its encoded representation.

4.Creating the decoder layer.

5.Compiling the model and training the data set.

6.Introducing noise into the model.

7.Fitting the autoencoder model and plotting the encoding and decoding.


**Code:**
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task7%20Code1.PNG)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task7%20code2.PNG)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task7%20Code3.PNG)


**Output:**

![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task7%20Screenshot1.PNG)
![](https://github.com/NehaNavgale/Python_DeepLearning/blob/master/Lab2/Documentation/Screenshots/Task7%20screenshot2.PNG)

## CONCLUSION:

We learned how to apply deep learning concepts and algorithms to draw beautiful insights from data and predict the  output. By performing all the tasks we got hands on experience on Python and deep learning concepts.

### Video: 
**Task 1, 2, 3**: https://www.youtube.com/watch?v=7P_d-_tzAWA

**Task 4 and 7**: https://www.loom.com/share/44968897890b481ca3a7584eafd43943

**Task 5 and 6**:https://youtu.be/0MXnNg0fTqg



### Github: https://github.com/NehaNavgale/Python_DeepLearning/tree/master/Lab2