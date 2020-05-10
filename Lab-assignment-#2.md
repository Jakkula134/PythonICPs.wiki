
_Name: Jakkula Vamshi_

_Class ID: 26_

_Name: Sai Shiva_

_Class ID: 16_

_Name: Sai Srinivas_

_Class ID: 17_

**Objective:**

The main objective of this lab tutorial is a walk through of  basics of deep learning, how to create a neural network, how tensorflow helps in plotting the loss and accuracy of the model, various hyper parameters required for the model, how changing the hyper parameters affect the model accuracy.

**Technologies/IDE's used:**

* Python 3.7
* Google Colab

**Libraries used:**

* Numpy
* Pandas
* Keras library

**Program 1:**

_Implement the Linear Regression with any data set of your choice except the datasets being discussed in the class or source code_.

_Plot the loss and then change the below parameter and report your view how the result changes in each case_
 
_a.learning rate_

_b.batch size_

_c.optimizer_

_d.activation function_

_Show the graph in TensorBoard_

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q1_1.PNG)

* Initially, the data is loaded is into pandas dataframe, using label encoder, converting all the non-numerical data into numerical data. In this step pre-processing of data is being done.
* Splitting the data using the train_test_split for validation and training data.
* Fitting the model and finding accuracy

Changing the hyperparameters.

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q1_2.PNG)

Plotting the graph

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q1_3.PNG)

**Results:**

Here are the results obtained:

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q1_output_1.PNG)

When hyper parameters are changed the results obtained are:
![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q1_output_2.PNG)

Tensorboard results:

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q1_output_3.PNG)


**Program 2:**

_Implement Logistic Regression with the data set given._

_a. Show the graph in TensorBoard_

_b. Show the Loss in TensorBoard_

_c. use score=model.evaluate(x_text,y_test)and then print(‘test accuracy’, score[1])to print the accuracy_

_d. Change three hyperparameter and report how the accuracy changes_

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q2_1.PNG)

* Initially, the data is loaded is into pandas dataframe, using label encoder, converting all the non-numerical data into numerical data. In this step pre-processing of data is being done.
* Splitting the data using the train_test_split for validation and training data.
* Fitting the model and finding accuracy

Changing the hyperparameters.

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q2_2.PNG)

**Results:**

Here are the results obtained:

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q2_Output_1.PNG)

When the hyper parameters change the result is as follows:

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q2_Output_2.PNG)

Tensorboard results:

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q2_output_3.PNG)

**Program 3:**

Implement the image classification with CNN model on anyone of the following datasets 

[https://www.kaggle.com/slothkong/10-monkey-species](https://www.kaggle.com/slothkong/10-monkey-species)

[https://www.kaggle.com/prasunroy/natural-images](https://www.kaggle.com/prasunroy/natural-images)

* Initially, load the dataset. We have choosen 10-monkey species.
* Make the train and test generator
* Create the sequential model, add dense layers
* fit the model and compile
* Find the scores

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q3_1.PNG)

Plot the graph for the given metrics

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q3_2.PNG)

_**Output:**_

The results obtained are:

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q3_Output_1.PNG)

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q3_Output_2.PNG)

**Program 4:**

 Implement the text classification with CNN model on the following movie reviews dataset   

[https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data](https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data)

* Initially, read the dataset.
* Convert non-numerical data into numerical data
* Create a CNN model, add the required layers.
* Fit and compile the model, get the accuracy score.

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q4_1.PNG)

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q4_2.PNG)

**Results:**

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q4_output.PNG)

**Program 5:**

 Implement the text classification with LSTM model on the following movie reviews dataset   

[https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data](https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data)

Same as the above code, just instead of CNN model, using RNN model.

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q5_1.PNG)

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q5_2.PNG)

**Results:**

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q5_output.PNG)

**Program 6:**

_Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results._

CNN Model proved to be more efficient

* RNN model gave 0.9675 accuracy
* CNN model gave 0.9987 accuracy

**Reason**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Reason.PNG)

**Program 7:**

_Apply Autoencoders on MNIST dataset and show the encoding and decoding on a particular image. Make sure you document each and every line of the code._

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q7_1.PNG)


![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q7_2.PNG)

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q7_3.PNG)

**Results:**

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q7_output_1.PNG)

![](https://github.com/Jakkula134/PythonICPs/blob/master/PythonLab_2/Screenshots/Q7_output_2.PNG)



