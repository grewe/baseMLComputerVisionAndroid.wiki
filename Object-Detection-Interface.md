# [DetectorActivity](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/localize/DetectorActivity.java)


![image](https://user-images.githubusercontent.com/11790686/191136330-df24b281-e1be-4799-846b-55011c780a54.png)


What this shows is the application of a Object Detection model (specifically MobileNet architecture-small network)  to detect one of the COCO objects like person, dog, airplane, etc (COCO is a dataset of common objects, the earlier version with only 80 objects)  (see [labelmap.txt](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/assets/labelmap.txt) in the assets folder)  on the images being captured by the application in the preview window.  NOTE in this case it is detecting not one but 2 people, actually this is the same person see how the bounding boxes over lap, but, it is including more of the person in one case and in the other just the head.  Oddly this (not so good model) thinks the large bounding box has a refrigerator in it. In all cases the certainty is not very high (but, it is more certain there is a refrigerator than a person--yikes!  someone retrain this model!)




## The Object Detection API Model file and Labels file
* The model file is found in /app/src/main)/assets/ folder and is called [detect.tflite](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/assets/detect.tflite)  (it is a TFlite model and is NOT READABLE)
* The corresponding labels file  is in the same assets folder and is called [labelmap.txt](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/assets/labelmap.txt)

### This is the base Activity class in this application dealing with Detection (called localization by the Button interface).  See above for an example of this activity running.   All of the code is available in the [localize](https://github.com/grewe/baseMLComputerVisionAndroid/tree/master/app/src/main/java/edu/ilab/cs663/localize) package. 

## DetectorActivity creates an instance of Detector representing the Object Detection Model

The follow line of code from DetectorActivity shows how the [TFLiteObjectDetectionAPIModel](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/localize/tflite/TFLiteObjectDetectionAPIModel.java)   instance is created from the [detect.tflite](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/assets/detect.tflite) model file.
` detector =
          TFLiteObjectDetectionAPIModel.create(
              getAssets(),
              TF_OD_API_MODEL_FILE,
              TF_OD_API_LABELS_FILE,
              TF_OD_API_INPUT_SIZE,
              TF_OD_API_IS_QUANTIZED);`

## DetectorActivity extends [edu.ilab.cs663.localize.CameraActivity](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/localize/CameraActivity.java)  
> > ### --note while it is more or less the same as the CameraActivity class in classify package it is a different class.

The CameraActivity class is responsible for actually capturing the images shown in the Preview in the interface.   The CameraActivity has a special callback method that is called whenever there is a new image captured and displayed in the preview called.  **It also calls the processImage method of the DetectorActivity**. 


> ` /** Callback for android.hardware.Camera API */ `

> `  @Override`

> `  public void onPreviewFrame(final byte[] bytes, final Camera camera) {`

> > > `           **A bunch of code then calls DetectorActivity's  processImage()  method** `




## processImage method - first step, grab image captures and resize

The **processImage ** method  is the MAIN method for any processing of the image.  As can be seen from the comments before this method it is using an ML model to perform classification.  The first part of this method grabs the rgbImage captured and being displayed in the preview as shown here.  This is the line of code that reads

**`rgbFrameBitmap.setPixels(getRgbBytes(),0,0,previewWidth, 0,0,previewWidth,previewHeight);`** 

**This line of code will read in the image being display (that was captured).**

NEXT, the lines of code found in the orange box are a somewhat unusual way (using Java's Canvas class) to resize the image to the necessary input size (cropsize x cropsize) for processing by the Object Detection model and stores it in croppedBitmap.


![image](https://user-images.githubusercontent.com/11790686/191390611-d4a1e588-0bbd-4a3d-8be1-54def3e9d178.png)



## processImage method - second step optional add further preprocessing  & call the detectors model's recognizeImage 
FIRST as shown in blue, the following screenshot of the code shows that there is a place you might insert your own precprocessing code
and this is followed by the line of code in the green box calling the recognizeImage method of the [Detector ](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/classification/tflite/Classifier.java)class
which returns a set of "results".   Read the code base more to understand.

NEXT, in purple, there is code setup to draw bounding boxes of any detections in a Java Canvas window that will be overlayed on top of the displayed image.

LAST, in this code block in purple is code to read in the threshold that will be used to select if detections are good based on their confidence/certainty levels.


![image](https://user-images.githubusercontent.com/11790686/191391571-f2c4a8de-6625-45b7-ac89-e45a53b1b730.png)



## processImage method - third step Display the recognition results
As can be seen the next block of code runs in its own thread to display the recognition results in the bottom of the
interface saying with what certainty it thinks the image is a daisy, etc. (our flower model).  It also writes out the image
to a file on the device (croppedImage.png) and rewrites it for each new processed image --this is only done for debugging and is not necessary

![image](https://user-images.githubusercontent.com/11790686/191143164-859b8c12-3e2a-4df6-b00a-3919c42699b6.png)



## processImage method - the rest of the method
The rest of the method was the start of some code I wrote to interface with Google cloud to store information on a backend --you can simply ignore that code, leave it alone (if you wondered this is why the application has a login button never discussed).
