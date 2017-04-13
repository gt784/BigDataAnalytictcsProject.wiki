# Tutorial 11 Report  
## 1.TensorFlowProgramming  
### Write a TensorFlow program for the following Task.  
### a.Generate captions for your own dataset that is not covered in class tutorial using the model provided.  
### b.Generate 4 captions for each image. (Beam Search k=4)  
For this task I generated the the Image captions for sports which is related to my project domain. I used the model given in the tutorial class which was trained for only one phase. I did a little modification in the code such that it generates 4 captions instead of 3 captions. I tried for various categories of images. Among all this model could give better captions for Basket Ball and swimming sports images. When I used cricket image the results were not that effective. Screen shots of the captions for the images are given below.   


# 2.Web based Q and A  
## a.Develop a web based question and answering system similar to that covered in class.  
## b.Develop Q & A that is related to your project.
For this task I tried to generate a conversation app by integrating the Heroku services. First I deployed TensorFlow on Heroku. Then created a google conversation app by importing the zip file which contained intents and actions in JSON format. Then Used heroku Restful Services to connect to Conversation app as showed on tutorial. Then followed steps to build the UI locally. Screenshots are included below.