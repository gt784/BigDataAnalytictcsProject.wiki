# Lab 9 Report
## a.Implement a CNN model for image classification for the datasets that you consider relevant to your project.  
For this tutorial I actually tried to create a Constitutional Neural Network from scratch using Tensorflow for image Classification. I tried to implement this for sports image as it was related to our project. I considered 5 different categories of sports image as 5 different classes. First the image data in both training and testing is transformed into Ubyte data and used for generating the model using CNN and testing the model respectively. This conversion of data is done using OpenCV library. This model has 3 hidden layers. The code for model generation works fine but it is taking a lot of time to run. Accuracy is very low for as less number of iterations are involved. accuracy can be improved upto 95% if we use around 10000 iterations which is still incomplete.  
The code can be found here.  
https://github.com/gt784/BigDataAnalytictcsProject/tree/master/Source/Lab9/ImageClassificationCNN   

Also, As the above mentioned project is still incomplete. I have implemented the tutorial task using the code given in tutorial. I used the converted training and testing image data set which is converted from images to ubyte data as MNIST data. Then generated the models using 15 images as training data and 5 images as testing data. I considered cricket images as it is related to our project.

Code link: https://github.com/gt784/BigDataAnalytictcsProject/tree/master/Source/Lab9/MNIST_CNN

### screen shots of the data and code.
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab9%20Screenshots/screenshots/cricketdata2.png)    
## b.Report accuracy and time to build the CNN model.   
The accuracy of the model is very good. Screen shots are included below.   
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab9%20Screenshots/screenshots/cricketdata1.png) 
### c.Visualizations (Tensor Board): training, loss, weights etc.  
screenshots for Visualization of the logs using tensor board is included below.   
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab9%20Screenshots/screenshots/graphs_CNN.png)  

### References.

[1] https://github.com/rdcolema/tensorflow-image-classification/blob/master/cnn.ipynb  
[2] https://www.tensorflow.org/tutorials/image_recognition






