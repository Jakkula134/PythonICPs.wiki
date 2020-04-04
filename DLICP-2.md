ClassID– 26
Jakkula Vamshi Reddy

The dataset used for this ICP is MNIST dataset, it is a handwritten dataset. It consists of hand written digits. There are   10 output neurons in neural network as the digits in the dataset are from 0 to 9.

Program 1: plot the loss and accuracy for both training data and validation data

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson2/Documentation-2/question1.JPG)

The image above is the code to  plot the loss and accuracy for both training data and validation data.

output1:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson2/Documentation-2/output1.JPG)


program2:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson2/Documentation-2/question2.JPG)

Here we use  predict_classes function to predict. Now, we have predicted the target label.In the above  code I have used  the 30th test image.

output2:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson2/Documentation-2/output2.JPG)

The predection of the 30th in the test dataset is 3. so is the plotted image.

program3:

Change the hidden layers and activation and see what happens?

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson2/Documentation-2/question3.JPG)

output:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson2/Documentation-2/output3.JPG)

Observation: Before, Evaluation result on Test Data : Loss = 0.12154819017964567, accuracy = 0.9824.  and  After adding 2 hidden layers and changing activation the  Evaluation result on Test Data : Loss = 0.09858730807678076, accuracy = 0.9826. The performance is increased.Ofcouse,not by a big margin.

progarm4:

now without scaling the images and see the accuracy

output:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson2/Documentation-2/output4.JPG)

observation: Without scaling the accuracy has been reduced.
