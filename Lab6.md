# Lab6 Report  
## Write a spark program for the following Machine Learning Task. Create   your   own   dataset   for   Image   Classification/Object   Detection   Problem.   Handle   fuzzy classification/object  detection  task  using  at  least  two  classification  algorithms  (e.g.,  Decision  Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained  
In this tutorial I implemented the Image Classification work flow for a movie trailer to classify IronMan, Captain America and human faces in a video. 
I have registered 3 images consisting Ironman, CaptainAmercia, and a normal human faces and used these registered images to detect the same in a video. once the objects have been detected extracted a SIFT features from them and generated a feature vector. Then, generated a model using Decision tree algorithm as well as the Random Forest model usimg the feature vector as training data.   
### Images used for registering the objects.
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab6%20Screenshots/ironman.jpg)  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab6%20Screenshots/captainamerica.jpg)  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab6%20Screenshots/human.jpg)  
### Screenshots of Object Detection  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab6%20Screenshots/ironmandetection.JPG)   
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab6%20Screenshots/humandetection.JPG)    
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab6%20Screenshots/captainamericadetection.JPG)  

### Accuracy and Confusion matrix using Decision Tree:  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab6%20Screenshots/decisiontreecm.JPG)  
### Accuracy and Confusion Matrix using Random Forest:  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab6%20Screenshots/RFconfusionmatrix.JPG)  

## Android Application using Spark API/Clarifei AP  
For this Task I tried to create an android application for object detection through spark API and Clarify API. But My laptop throws an error saying that it won't support creating a virtual device. I will submit this part after fixing this issue.  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab6%20Screenshots/error_AVd.JPG)