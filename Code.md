# Code Explanation
This code is taken from a OLDER Tensorflow android example and modified.  

There are 3 main operations this code will perform in terms of Computer Vision represented by the Interface's 3 buttons:
"Flowers", "Localize" and "IP"  shown in the simple interface.


![image](https://user-images.githubusercontent.com/11790686/191135913-a36538d4-b1f6-4534-9860-43d2d5c8f155.png)


## Classification ("Flowers")
When this button is hit it brings up the edu.ilab.cs663.classification.ClassifierActivity.java Activity interface who's interface looks like:

![image](https://user-images.githubusercontent.com/11790686/191135873-2a2589a8-5b97-471b-aad2-f8680fa677b7.png)


What this shows is the application of a CNN model to detect "flowers" (tulips, daisies, roses,etc)  on the images being captured by the application in the preview window.  NOTE at the bottom is the classification... this is saying I am a daisy with 45% and rose with 44% ---so it is kind of silly but, it is trying to say what are the most likely flowers (I guess I look most like a daisy --white shirt?).

Read about the ClassifierActivity



## Detection ("Localize")
When this button is hit it brings up the edu.ilab.cs663.localize.DetectorActivity.java Activity interface who's interface looks like:


![image](https://user-images.githubusercontent.com/11790686/191136330-df24b281-e1be-4799-846b-55011c780a54.png)


What this shows is the application of a Object Detection model (specifically MobileNet architecture-small network)  to detect one of the COCO objects (COCO is a dataset of common objects)  (tulips, daisies, roses,etc)  on the images being captured by the application in the preview window.  NOTE at the bottom is the classification... this is saying I am a daisy with 45% and rose with 44% ---so it is kind of silly but, it is trying to say what are the most likely flowers (I guess I look most like a daisy --white shirt?).

Read about the ClassifierActivity
