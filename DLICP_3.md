

Jakkula Vamshi Reddy – 26

Sentiment Analysis on Imdb dataset

Program 1:
![](https://github.com/Jakkula134/PythonICPs/blob/master/deep%20learning3/Documentation/program1.JPG)
In the code given there are three mistakes; find those mistakes and explain why they need to be corrected to get the code run

The 3 mistakes in the code given are:

1)Input dimensions should be vocab_size.
2)Output neurons should be 3 for positive, negative, neutral in the target column of dataset.
3)Output layer activation function should be softmax as it works best for the multi class classification.

Program 2:

Add an embedding layer and whats the difference?
![](https://github.com/Jakkula134/PythonICPs/blob/master/deep%20learning3/Documentation/Program2main.JPG)

After the embedded layer, I have flattened because the output of an embbedding layer is a two dimensional output. In order to compatible for a dense layer we use flatten keyword.
output:
![](https://github.com/Jakkula134/PythonICPs/blob/master/deep%20learning3/Documentation/output2.JPG)


program3:

Apply the code on 20_newsgroup data set
![](https://github.com/Jakkula134/PythonICPs/blob/master/deep%20learning3/Documentation/pg3.JPG)

output3:
![](https://github.com/Jakkula134/PythonICPs/blob/master/deep%20learning3/Documentation/ouput3.JPG)


program4:
Plot the loss and accuracy using history object
![](https://github.com/Jakkula134/PythonICPs/blob/master/deep%20learning3/Documentation/4program.JPG)
plotted the loss and accuracy using history object

output4:![](https://github.com/Jakkula134/PythonICPs/blob/master/deep%20learning3/Documentation/output4.JPG)