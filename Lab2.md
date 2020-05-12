## Introduction:
This lab mainly focuses whether we are fully aware of the concepts such as Convolution Neural Networks, Autoencoder, TensorBoard, Optimizers, Loss functions, LSTM and so on.

## Team members:
1. Eswar Valluru
2. Bhavya Sri Sirasanagandla
3. Manideep Nadimpelli

## Objective:
The main objective of this lab assignment is to get good experience in Keras library by using neural networks like LSTM, CNN and also machine learning algorithms like Logistic regression and Linear regression.

## DataSets:
* Boston Housing
* Heart
* 10 monkey species
* Movie review 
* Mnist

## Problem 1:
### Problem Statement
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/1.1.png)

**Step 1:**
 Importing all the packages that are necessary for the execution of linear regression sequential model.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/1.png)

**Step 2:**
Loading the boston data set.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/2.png)

**Step 3:**
Defining the required optimizer, and creating the sequential model. We have chosen relu and softmax as activation functions. We have complied the model using rmsprop as optimizer and mae as loss function.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/3.png)

**Step 4:**
Initialising the tensor board and fitting the model using the tensor board as call backs.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/4.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/5.png)

**Step 5:**
Using the following commands to load the tensor board logs and generate the graph.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/6.png)

**Step 6:**
Below are the tensor board graphs that are generated.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/7.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/8.png)

**Step 7:**
After changing the hyper parameters 
Leaning rate from 0.1 to 0.01, the loss got increased.
Batch size from 40 to 50, there is no much change in the loss.
Optimizer from adam to rmsprop, the loss is less.
Activation function from sigmoid to softmax, then the loss has increased.
Below are the plotted losses.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/9.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/10.png)
