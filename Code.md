# Code Explanation
This code is taken from a OLDER Tensorflow android example and modified.  

### There are 3 main operations this code will perform in terms of Computer Vision represented by the Interface's 3 buttons: "Flowers", "Localize" and "IP"  shown in the simple interface.  The ML models used here are not well trained but, are used for discussion of creating a base ML computer vision Android application that can launch a classification model, an object detection model and do some base image processing.


![image](https://user-images.githubusercontent.com/11790686/191135913-a36538d4-b1f6-4534-9860-43d2d5c8f155.png)


# Classification ("Flowers")
When this button is hit it brings up the [edu.ilab.cs663.localize.ClassifierActivity.java](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/classification/CameraActivity.java) Activity interface who's interface looks like:

![image](https://user-images.githubusercontent.com/11790686/191135873-2a2589a8-5b97-471b-aad2-f8680fa677b7.png)


What this shows is the application of a CNN model to detect "flowers" (daisy, dandelion,roses,sunflowers,tulips -- see [labels.txt](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/assets/labels.txt) in the assets folder)  on the images being captured by the application in the preview window.  NOTE at the bottom is the classification... this is saying I am a daisy with 45% and rose with 44% ---so it is kind of silly but, it is trying to say what are the most likely flowers (I guess I look most like a daisy --white shirt?).


### ![image](https://user-images.githubusercontent.com/11790686/191387852-d257d9d4-8a83-457e-95fe-4b97a92d1c1b.png) **Read about the [ClassifierActivity](https://github.com/grewe/baseMLComputerVisionAndroid/wiki/Classifier-Interface-Activity)**



# Detection ("Localize")
When this button is hit it brings up the [edu.ilab.cs663.localize.DetectorActivity.java](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/localize/DetectorActivity.java) Activity interface who's interface looks like:


![image](https://user-images.githubusercontent.com/11790686/191136330-df24b281-e1be-4799-846b-55011c780a54.png)


What this shows is the application of a Object Detection model (specifically MobileNet architecture-small network)  to detect one of the COCO objects like person, dog, airplane, etc (COCO is a dataset of common objects, the earlier version with only 80 objects)  (see [labelmap.txt](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/assets/labelmap.txt) in the assets folder)  on the images being captured by the application in the preview window.  NOTE in this case it is detecting not one but 2 people, actually this is the same person see how the bounding boxes over lap, but, it is including more of the person in one case and in the other just the head.  Oddly this (not so good model) thinks the large bounding box has a refrigerator in it. In all cases the certainty is not very high (but, it is more certain there is a refrigerator than a person--yikes!  someone retrain this model!)

### ![image](https://user-images.githubusercontent.com/11790686/191387954-5d40e25e-6fb9-44f4-9c91-2de2cb0f8fe6.png) **Read about the [DetectorActivity](https://github.com/grewe/baseMLComputerVisionAndroid/wiki/Object-Detection-Interface)DetectorActivity.**


# ImageProcessing ("IP")
When this button is hit it brings up the [edu.ilab.cs663.localize.EdgeDetectorActivity.java](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/edge/EdgeDetectorActivity.java) Activity interface who's interface looks like:

![image](https://user-images.githubusercontent.com/11790686/191137185-c3da3876-fd1d-4bf2-aaff-86af591c33f2.png)

This is doing some very SIMPLE image processing and simply is converting the color image to a greyscale image.  It is the Starting code to then continue to create an edge detected image of this grey scale image (something you can finish).

