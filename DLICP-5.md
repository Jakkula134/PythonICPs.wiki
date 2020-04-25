Jakkula Vamshi Reddy-26

I have run the code in google collab.

program1:

Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)


1)Save the model:


![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_SourceCode5/Documentation/savemodel.JPG)


now on left top you can see the model is saved


![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_SourceCode5/Documentation/savedone.JPG)



program:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_SourceCode5/Documentation/program1.JPG)

After saving the model with h5 extension, we load the model so that it will be easier and requires less time for execution as all the weights and model is finalized.
here,we pre-process the data in the given new string and then predict its sentiment. And here are the results.


![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_SourceCode5/Documentation/output1.JPG)



program2:
 
Apply GridSearchCV on the source code provided in the class

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_SourceCode5/Documentation/program2.JPG)


Gridsearch CV generally auto-tunes the hyper parameters(batchsize and epochs) and gives the result of the  combination of hyperparameters with best accuracy.


output:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_SourceCode5/Documentation/output2.JPG)



program3:

Apply the code on spam dataset available in the source code.

Just change the dataset to spam

code:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_SourceCode5/Documentation/program3.JPG)


output:


![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_SourceCode5/Documentation/output3.JPG)



bonus question:

plot accuracy and loss using tensorflow.

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_SourceCode5/Documentation/bonus.JPG)


I have run the code in google colab the logs are as shown:

![](https://github.com/Jakkula134/PythonICPs/blob/master/DeepLearning_SourceCode5/Documentation/bonusoutput.JPG)