Submitted by:
Jakkula Vamshi Reddy – 26

Program 1:

Add few convolutional,Dropout and Max Pool layers then report how the performance changed.(apply all at once).
Did you notice any performance change?

Initially when we run the given code with 5 epochs the output is:
Initial Output:
![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson4/Documentation/Initial%20output.JPG)

we got an accuracy of 59% for the given dataset.

Program1:
![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson4/Documentation/program1.JPG)

when we the above layers the output is:
![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson4/Documentation/output1.JPG)

After adding the above layers to the code , the accuracy have reduced to 55%. It is clear that adding an extra layers , the complexity of the model increases. Hence, reducing the accuracy.


Program2:

 predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not?

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson4/Documentation/program2.JPG)

output:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson4/Documentation/output2.JPG)

The model predicted almost correct values.

program3:
 plot loss and accuracy using history object.
 code:
![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson4/Documentation/program3.JPG)

Output:
Loss and Accuracy plots:


![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson4/Documentation/output3.JPG)



Bonus Program:
Program the question 2 using the saved model (.h5 model)

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson4/Documentation/bonus%20question.JPG)


output:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_Lesson4/Documentation/output4.JPG)

we can see the model have been saved




