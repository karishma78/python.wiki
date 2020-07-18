# **PYTHON AND DEEP LEARNING-ICP4**

## **INTRODUCTION:**

Image classification with CNN.

## **OBJECTIVE:**
predicting image based on the samples that trained to the model.

## **SOFTWARE REQUIRED:**

Python3.

spyder.

Github

## **IMPLEMENTATION:**

i) Import required libraries keras, cifar10, numpy.

ii)Read the cifar10 data.


iii) Now Split the data into train and test.

iv)Change into float type and dividing it by 255 to normalize the data.

v)Change the categorical data to numerical data.

vi)Initialize the deep learning sequential model.

vii)Add below layers to the existing model


Add Conv2D layer is activation: Relu output-shape 64 feature maps with a size of 3×3

Adding dropout layer 0.2

Add Conv2D layer is activation: Relu output-shape 128 feature maps with a size of 3×3

Add MaxPooling2D layer of pool size (2,2)

viii)Flatting the layer

ix)No of neurons in the dense layer is 1024, activation: Relu and dropout of 0.2.

x)No of neurons in the dense layer is 512, activation: Relu and dropout of 0.2

xi)Add a final layer of softmax to generate the predicted outputs.

xii)No of epochs is 2, as per the system configurations constraints. 1.The loss function used is categorical_crossentropy and LR is 0.01, a metric used is accuracy.

xii)Accuracy is 43.35%.



## Saving the model in .h5:
![](https://github.com/karishma78/python/blob/master/dl%20icp4/Screenshot%20(177).png)
![](https://github.com/karishma78/python/blob/master/dl%20icp4/Screenshot%20(178).png)
## *QUESTION 2:*
![](https://github.com/karishma78/python/blob/master/dl%20icp4/Screenshot%20(179).png)

![](https://github.com/karishma78/python/blob/master/dl%20icp4/Screenshot%20(180).png)
## *QUESTION 3:*
![](https://github.com/karishma78/python/blob/master/dl%20icp4/Screenshot%20(181).png)
![](https://github.com/karishma78/python/blob/master/dl%20icp4/Screenshot%20(182).png)
![](https://github.com/karishma78/python/blob/master/dl%20icp4/Screenshot%20(183).png)
i) Get the history object by passing the train and test object to model.fit()

ii)Take accuracy and value_accuracy and plotted the graph.

iii)For loss, take loss and loss values using the history object from given code to plot object.

iv)Plot graph for both loss and accuracy



## **Video link:**http://youtu.be/TkNOlB2GR8Q?hd=1

