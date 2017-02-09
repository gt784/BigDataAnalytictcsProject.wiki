##  Tutorial Report 3:  
## Task1:   
### 1.Implement to build a linear regression model for selected two parameters for chimpanzee’s daily movement, activities and interaction. Define your own datasets.  
For this task, I implemented a linear regression algorithm to identify the relation between Chimpanzee behavior index and 5 other parameters. The chimpanzee behavior index ranges from 0 to 10 , “0” being normal and “10” being very strange behavior. The 5 parameters are no. of frames per second for the video recorded, no. of visitors/day, hours of sleep, pounds of food, no. fights/day.  
The equation used is.  
Y = β0 + β1X1+ β2X2 +β3X3+ β4X4+ β5X5 + €  
Where:  
Y = Behavior Index  
X1 = no. of frames/sec in the video  
X2 = no. of Visitors/day  
X3 Hours of sleep had by a chimp  
X4 = pounds of food eaten by chimp/day  
X5 = no. of fights/day of a chimp  
### Sample Data:  
2.9,289 216 8 14 1  
3.0,391 244 9 16 2  
3.0,424 246 9 18 2  
3.0,313 239 9 10 0  
3.5,243 275 9 30 2  
3.5,365 219 9 21 2  
4.35,396 267 10 39 3  
### Output:  
training Mean Squared Error = 23.793642342654344  
test Mean Squared Error = 20.862129489106298  

### 2. Implement K-Means clustering for the clusters of the chimpanzee’s activities. Define your own data sets.  
In this task used K-means clustering algorithms to classify chimp’s activities into 6 groups each group being an behavior of individual chimp. Class0 represents chimp1, class1 represents chimp2 and so on.   
Various behaviors considered for the data are:   
1.	no. of times fought,   
2.	no. of times moved from one place to another,   
3.	no. of times communicated with other chimps,   
4.	no. of times ate,   
5.	no. hours slept and   
6.	no. of time groomed.  Each activity is represented as one column.  
### Sample Input:  
29 289 216 8 14 1    
30 391 244 9 16 2  
30 424 246 9 18 2  
30 313 239 9 10 0  
35 243 275 9 30 2  
35 365 219 9 21 2  
43 396 267 10 39 3  
### Sample Output:  
Clustering on training data:   
([29.0,289.0,216.0,8.0,14.0,1.0],5)  
([30.0,391.0,244.0,9.0,16.0,2.0],2)  
([30.0,424.0,246.0,9.0,18.0,2.0],2)  
([30.0,313.0,239.0,9.0,10.0,0.0],0)  
([35.0,243.0,275.0,9.0,30.0,2.0],5)  
([35.0,365.0,219.0,9.0,21.0,2.0],0)  
([43.0,396.0,267.0,10.0,39.0,3.0],2)  
([43.0,356.0,274.0,7.0,19.0,2.0],0)  
([44.0,346.0,255.0,12.0,56.0,3.0],0)  
([44.0,156.0,258.0,9.0,28.0,0.0],1)  

## Task2: Video Annotation
For this tutorial, I took movie trailer video and extracted main key frames out of the video using xuggler . Then I generated a new summary video (short version of the main video) using generated image frames.
### Code for Creating Sample video using main frames detected:  
https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab3/Video%20summary%20and%20%20Annotations/src/main/java/VideoGenerator.java   
### Input Video Link:  
https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab3/Video%20summary%20and%20%20Annotations/input/inputvideo.mkv    
### Output of Video Summary:  
https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab3/Video%20summary%20and%20%20Annotations/output/SampleVideo.mp4  

In addition to that annotated every frame with the help of clarify API. Below are the few screen shots of annotations.
The annotations were very meaning full in most of the pictures for example,    
1.Annotations on image 1 clearly summarize that an adult person has serious facial expression and he is indoors.      
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab3/Screenshots/Image1.JPG)     
2. Another example would be annotations on image 3 clearly summarize that a beautiful girl who is brunette inside a room and also identifies as model.      
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab3/Screenshots/Image3.JPG)       
3.In the image 4 the annotations summarize that a soldier with a gun in the battle field and on the ground. It also annotated that image has a smoke.      
![](https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Source/Lab3/Screenshots/Image4.JPG)    

More Images can be found in the following full summary of the report.  
https://github.com/gt784/BigDataAnalytictcsProject/blob/master/Document/Lab3%20Report.pdf.
``

 




