# Lab 5 Report  
## 1. Create  your  own  dataset  for  Image  Classification  Problem.  Use  the  workflow  as  discussed  in  the Tutorial  4 Session  using  any  classification  algorithm  (e.g.,  Random  Forest,  Naïve  Bayes)  excluding Decision Tree. Report the accuracy and confusion matrix obtained.  
In this Tutorial I implemented the Image Classification for images in sports Category. I considered 5 different sports images as 5 classes and generated model using Random Forest.The 5 Classes are  
1. Basket Ball  
2. Boxing  
3. Cricket  
4. Swimming  
5. Tennis    
## Training and Testing the Model:    
Took 15 images in each category for training the model and 5 images in each category for testing the model.    
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab4/ScreenShots/trainingandtestingdata.JPG)    

### Sample Screen shots of the training data:    
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab4/ScreenShots/training1.JPG)  ![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab4/ScreenShots/training2.JPG)![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab4/ScreenShots/training3.JPG)  

## Results:(Accuracy and Confusion Matrix)   
The model generated using random forest has obtained 72% accuracy. Below is the screen shot for confusion matrix and accuracy.    
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab4/ScreenShots/RandomForest.JPG)  

## 2. Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial.  
For this task I used the model generated from the above tutorial and created a spark client API to test an image belongs to which sport.  
### Sample screen shots of the test images
1. Identified the cricket image as cricket  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/002.JPG)   
2. Identified the basketball image as boxing  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/005.JPG)  
3.Identified swiming as swimming:  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/004.JPG)    
A few more screen shots  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/001.JPG)
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/testimage2.JPG)   
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/testimage4.JPG)  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/testimage5.JPG) 

## 3. Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. Refer to Tutorial 5 Conversion Actions API tutorial.  
For this task I created a sample application using Google conversations API (API.AI) for the video summary and annotations created in the lab 3. This is a typical question and answering system where a user can ask a question about the tutorial and the application answers it. Sample questions can be asked by a user are:
1. Who Created the Tutorial?  
2. What was the Tutorial About?    
3. Give me Sample annotation of the video.  
4. Code location , etc.    
## Results and Screen shots:  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/conversation1.jpg)  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/conversation2.jpg)  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/conversation3.jpg)  
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab5%20ScreenShots/conversaition4.JPG)


   
