## **ICP10:**

## **OBJECTIVE:**
1.In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run
## **IMPLEMENATION:**

The three mistakes that are given in the code are:

i)Input dimensions or input_dim is not given the input dimension should be equal to the number of columns of the train dataset after performing train test split, which is 2000.

ii)The neurons in the output layer should be 3 as there are three classes [pos, neg, unsup] in the column(label) of dataset which is the target.

iii)The activation function in the output layer should be softmax as it works best for the multi class classification since there are different classifications in the target column.

iv)Calculated the data loss and accuracy

v)Plotted the loss and accuracy
![](https://github.com/karishma78/python/blob/master/icp10/video%20link/Screenshot%20(170).png)

2. Add embedding layer to the model, did you experience any improvement?

i)Prepare the data for embedding layer by tokenizing it and performing the padding after the tokenization.Encode the data in the target column using label encoder and then split the data using train test split.

ii)Next step is adding the embedding layer. After embedding layer flatten is used to get a compatible dense layer as the output of an embedding layer is a two dimensional output
![](https://github.com/karishma78/python/blob/master/icp10/video%20link/Screenshot%20(171).png)
iii)Plotted the loss and accuracy

3. Apply the code on 20_newsgroup data set we worked in the previous classes
1.We follow the same procedure as we did for the previous program, except that here we are using 20newsgroup data and the change the output neurons to 20.
![](https://github.com/karishma78/python/blob/master/icp10/video%20link/Screenshot%20(172).png)
Bonus Question1

 Plotting loss and accuracy
![](https://github.com/karishma78/python/blob/master/icp10/video%20link/Screenshot%20(173).png)
Bonus Question2 : Predicting the fourth sample

## **CONCLUSION:**  

with ICP we learned the use of embedded layer and how it helps predicting the results with more accuracy and less loss.

## **Video Link:**http://youtu.be/BwyO1SM7SIc?hd=1