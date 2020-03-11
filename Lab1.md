## Introduction:
Used Python concepts, Libraries like NumPy, matplotlib, pandas, Beautiful soup etc., ML algorithms like clustering, regression to solve the given tasks.
## Team members:
1.	Eswar Valluru
2.	Bhavya Sri Sirasanagandla
3.	Manideep Nadimpelli
## Objective:
Learn and apply the concepts of Python and Machine learning concepts such as Classification, Regression to solve the given problems:
1.	For finding all the possible subsets we can solve it by finding all the possible combinations of the given elements and then removing duplicates using set function and then list the subsets.
2.	Concatenating two given dictionaries and sorting them based on the value of the items.
3.	Airline Booking Reservation System.
4.	Web scrapping
5.	Perform three Classification Algorithms on a dataset and find the accuracy.
6.	Apply K means and find the best K value using elbow method.
7.	Program for summarizing a text file by tokenization, stemming, lemmatization, dividing into trigrams.
8.	Creating Multiple Regression by choosing a dataset , evaluating model using RMSE and R2 before and after Exploratory Data Analysis.
## Implementation:
Learn and apply the concepts of Python and Machine learning to solve the given problems.

###  1Q. 
1.	Taking user input to enter integers
2.	Created a function number_of_possibilities.
3.	Iterating through the list
4.	Check for duplicates
5.	Finally, append the sub list.

### Code:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/1_code.PNG?raw=true)

### Output:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/1_OP.PNG?raw=true)

###   2Q. 
1.	Created 2 dictionaries dist1, dist2.
2.	Created merge function to merge two dictionaries.
3.	Sorted the merged dictionary using sorted keyword in python.

### Code:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/2_code.PNG?raw=true)

### Output:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/2_op.PNG?raw=true)


### 3Q. 
1.	Flight Ticket Booking System
2.	Created Flight, employee, Passenger, Baggage, Fare, Ticket classes
3.	Passenger class will take the input from the user.
4.	Baggage class is the parent class for Fare Class.
5.	Using Multiple Inheritance concept ticket class will inherit the properties of Passenger Class and Fare class will calculate the final cost of the passenger’s ticket.



### Code:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/3.1.PNG?raw=true)

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/3.2.PNG?raw=true)

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/3.3.PNG?raw=true)

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/3.4.PNG?raw=true)

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/3.5.PNG?raw=true)

### Output:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/3.out.PNG?raw=true)


###  4Q. 
1.	Imported Beautifulsoup module.
2.	Getting the webpage using request.get method and storing response in a variable.
3.	Parsed the HTML content and then fetched the title.
4.	After that checked for all course titles and overviews.
5.	Iterating and printing 


### Code:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/4_code.PNG?raw=true)

### Output:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/4_op.PNG?raw=true)

### 5Q. 
1.	Imported the relevant modules.
2.	Used CC.csv file. Read the file using read.csv function.
3.	Used label encoder for transforming non-numeric data to numeric.
4.	Transforming non-numeric value to a numeric type.
5.	Filling the null values with mean values.
6.	Splitting the train and test data.
7.	Found the accuracy using KNN, SVM, Naïve Bayes


### Code:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/5.1.PNG?raw=true)


 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/5.2.PNG?raw=true)


 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/5.3.PNG?raw=true)


### Output:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/5.output.PNG?raw=true)


### 6Q. 
1.	Imported the relevant modules.
2.	Reading the file CC.csv. Replaced null values with mean values.
3.	Applied K-Means and plotted the Elbow graph.
4.	We can observe from the graph that is k=3.
6.	Found silhouette score for different k values.


### Code:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/6.1.PNG?raw=true)


 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/6.2.PNG?raw=true)


 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/6.3.PNG?raw=true)


### Output:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/6.output.PNG?raw=true)


 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/6.out.PNG?raw=true)


###  7Q. 
1.	Reading the input file and applied tokenization using nltk.word_tokenize.
2.	Performed lemmatization using wordnet Lemmetizer.
3.	Split into trigrams and getting the trigrams with frequency.
4.	Finding the top ten trigrams using most_common method.

### Code:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/7.1.PNG?raw=true)


 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/7.2.PNG?raw=true)


### Output:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/7.01.PNG?raw=true)


 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/7.02.PNG?raw=true)


 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/7.03.PNG?raw=true)


###  8Q. 
1.	Before applying EDA printed mean square error and r2 score.
2.	Removed null values. Filled it with mean values.
3.	Checked mean square error and r2 score again.

### Code:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/8.1.PNG?raw=true)


 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/8.2.PNG?raw=true)


### Output:

 ![](https://github.com/Sbhavyarao/Python-ICPS/blob/master/Lab%20Assignments/Lab1/Images/8.output.PNG?raw=true)


## Conclusion:
Learned Python data structures like list, dictionaries, understood how python supports Object Oriented Concepts, Learned Machine Learning algorithms like SVM, KNN, Naïve Bayes and plotting graphs. After completing the lab we got a good understanding on Python and ML
