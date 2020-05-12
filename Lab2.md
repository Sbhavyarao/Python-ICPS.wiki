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


## Problem 2:
### Problem Statement
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/11.png)

**Step 1:**
Importing all the packages that are required for the logistic regression.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/12.png)

**Step 2:**
Read the data from heart.csv using read csv method.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/13.png)

**Step 3:**
Here we are using sequential model by adding few dense layers with activation function as relu, and sigmoid in the output layer. Now we compile the built model using the binary crossentropy as the loss function and adam as the optimizer.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/14.png)

**Step 4:**
After compiling, we fit the model using epochs as 50 and batch size as 30. After running it, we got an accuracy of 85%.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/15.png)

**Step 5:**
We evaluate the model and the obtained score is loss of 43% and accuracy of 77%.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/16.png)

**Step 6:**
Below are the commands to plot the graphs using the tensor board.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/17.png)

**Step 7:**
Below are the graphs for the accuracy, loss, val_accuracy and val_loss after and before changing the hyper parameters.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/18.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/19.png)

## Problem 3:
### Problem Statement:
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/20.png)

**Step 1:**
Import all the required packages for image classification.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/21.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/22.png)

**Step 2:**
Load the data by reading the csv using pandas and read csv.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/23.png)

**Step 3:**
Here we are reading the image and plotting it by using matplotlib package.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/24.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/25.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/26.png)

**Step 4:**
As there are only few images, we have used imageDataGenerator to add few more images.

**Step 5:**
We have used a sequential model and conv2d layers, used relu and softmax as activation layers and maxPooling2D.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/27.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/28.png)

**Step 6:**
Have compiled the model using adam as optimizer and categorical_crossentropy as loss function. And have printed summary.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/29.png)

**Step 7:**
Now we have fit the model using fit_generator.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/30.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/31.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/32.png)

**Step 8:**
Plotted the training and testing accuracy and loss. At last have also printed the classification report.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/33.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/34.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/35.png)

## Problem 4:
### Problem Statement:
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/4.1.png)

**Step1 :**
First we have to import all the packages that are necessary for the LSTM model.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/36.png)

**Step 2:**
We use pandas read csv function to read the csv files into training and test data frames. Next we drop few unnecessary columns along with the target column. Now we apply lambda function which will get applied for all the rows of the mentioned column. Here this function changes all the phrases that come from movie dataset into the lower case.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/37.png)

**Step 3:**
We consider the phrase column along which contains the reviews, we now tokenize the sentences into words. Then we transform these tokens into sequences and add some padding to make every word to a constant or fixed size. And we print the shape.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/38.png)

**Step 4:**
Here in this step we add layers such as embedding, LSTM and output layers. While compiling we have used categorical crossentropy as loss function and adam as optimizer. We have used label encoder to transform the non-numeric data to numeric data and perform one hot encoding. Then we will split the data into training data and testing data. 
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/39.png)

**Step 5:**
Now we fit the model with all the above parameters, taking epochs as 5 and batch size as 40. After running the epochs, accuracy is obtained as 66%.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/40.png)

**Step 6:**
After fitting the model, we have to test it by predicting the sentiment. Now we take a phrase, predict the class of it, then compare it with the results provided in the sampleSubmission.csv. the actual and the predicted value is matched, which means our model is a good fit.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/41.png)

## Problem 5: 
### Problem Statement
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/42.png)

**Step1 :**
First we have to import all the packages that are necessary for the LSTM model.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/43.png)

**Step 2:**
We use pandas read csv function to read the csv files into training and test data frames. Next we drop few unnecessary columns along with the target column. Now we apply lambda function which will get applied for all the rows of the mentioned column. Here this function changes all the phrases that come from movie dataset into the lower case.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/44.png)

**Step 3:**
We consider the phrase column along which contains the reviews, we now tokenize the sentences into words. Then we transform these tokens into sequences and add some padding to make every word to a constant or fixed size. And we print the shape.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/45.png)

**Step 4:**
Here in this step we add layers such as embedding, LSTM and output layers. While compiling we have used categorical crossentropy as loss function and adam as optimizer. We have used label encoder to transform the non-numeric data to numeric data and perform one hot encoding. Then we will split the data into training data and testing data. 
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/46.png)

**Step 5:**
Now we fit the model with all the above parameters, taking epochs as 5 and batch size as 40. After running the epochs, accuracy is obtained as 65%.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/47.png)

**Step 6:**
After fitting the model, we must test it by predicting the sentiment. Now we take a phrase, predict the class of it, then compare it with the results provided in the sampleSubmission.csv. the actual and the predicted value is matched, which means our model is a good fit.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/48.png)

## Problem 6:
### Problem Statement:
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/6.1.png)

**Step 1:**
Have used the same code of problem 4, but have changed a few hyper parameters to tune the data. We have used CNN model here, changed the loss function to binary crossentropy, modified the classifier to adam with learning rate, decreased the embed dimension. Have also reduced the batch size. Using all this we have built the model. The accuracy has increased from 66% to 86.05%.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/49.png)

**Step 2:**
Have used the same code of problem 5 but have changed a few hyper parameters to tune the data. We have used LSTM model here, changed the loss function to binary crossentropy, modified the classifier to adam with learning rate, decreased the embed dimension and lstm_out. Have also reduced the batch size. Using all this we have built the model. The accuracy has increased from 65% to 86.21%.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/6.2.1.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/50.png)

## Problem 7:
### Problem Statement:
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/7.1.png)

Step1: 
From Keras Library Import the Input, Dense, Model packages
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/51.png)

Step 2:
Encode the input image and decoded is the lossy reconstruction of the input image. Create a separate encoder and decoder model. Compiling the model.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/52.png)

Step 3:
Import mnist and load data to test and train data respectively to x_train and x_test. We have scaled the training and testing data. After scaling we are reshaping the data and fitting the data using autoencoder. Here we have used batch size as 256 and epochs as 20.
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/53.png)
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/54.png)

Step 4:
Using the encoder and decoder models to get the encoded images and decoded images
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/55.png)

Step 5:
Display the original image which is in the dataset using imshow and decoded image using decoded_imgs[ ]
![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab2/Screenshots_Lab_2/56.png)

## Evaluation & Discussion:
Have performed all the objectives as mentioned and have met all the necessary criteria. All the programs were successfully executed.


## Conclusion:
We learned how to apply deep learning concepts and algorithms to analyze different machine learning problems. We have also learned how to do the predictions on different datasets using appropriate algorithms.

