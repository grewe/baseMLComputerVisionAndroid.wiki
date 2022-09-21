# [ClassifierActivity](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/classification/ClassifierActivity.java)
![image](https://user-images.githubusercontent.com/11790686/191135873-2a2589a8-5b97-471b-aad2-f8680fa677b7.png)

## The CNN classification Model file and Labels file
* The model file is found in /app/src/main)/assets/ folder and is called model.tflite  (it is a TFlite model and is NOT READABLE)
* The corresponding labels file  is in the same assets folder and is called [labels.txt](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/assets/labels.txt)

### This is the base Activity class in this application dealing with Classification.  See above for an example of this activity running.

## ClassifierActivity extends [edu.ilab.cs663.classification.CameraActivity] 
(https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/classification/CameraActivity.java) 

The CameraActivity class is responsible for actually capturing the images shown in the Preview in the interface.   The CameraActivity has a special callback method that is called whenever there is a new image captured and displayed in the preview called.  **It also calls the processImage method of the ClassifierActivity**. 


> ` /** Callback for android.hardware.Camera API */ `

> `  @Override`

> `  public void onPreviewFrame(final byte[] bytes, final Camera camera) {`

> > > `           **A bunch of code then calls ClassifierActivity's  processImage()  method** `




## processImage method - first step, grab image captures 

The **processImage ** method  is the MAIN method for any processing of the image.  As can be seen from the comments before this method it is using an ML model to perform classification.  The first part of this method grabs the rgbImage captured and being displayed in the preview as shown here.  This is the line of code that reads

**`rgbFrameBitmap.setPixels(getRgbBytes(),0,0,previewWidth, 0,0,previewWidth,previewHeight);`** 

**This line of code will read in the image being display (that was captured) AND it will be previewWidth x previewHeight in size.**

![image](https://user-images.githubusercontent.com/11790686/191138669-9d489ba9-e938-4e4b-a908-fa07a2f6295b.png)



## processImage method - second step optional add further preprocessing  & call the classifier model's recognizeImage method to run through model
NEXT, the following screenshot of the code shows that there is a place you might insert your own precprocessing code
and this is followed by calling the recognizeImage method of the [Classifier ](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/classification/tflite/Classifier.java)class
which returns a set of "results".   Read the code base more to understand.

> > > ####  **SPECIAL NOTE: The classifier.recognizeImage  will as part of its work will resize the image given it to the appropriately define input size needed by the model before running it through the model.  This is done by a call to the Classifier's  loadImage(final Bitmap bitmap, int sensorOrientation) which will not only correct for size but, rotate the image as necessary depending on the orientation of the mobile device**


![image](https://user-images.githubusercontent.com/11790686/191142838-775f7acf-b9d6-450a-8d89-a739e0fe2e91.png)



## processImage method - third step Display the recognition results
As can be seen the next block of code runs in its own thread to display the recognition results in the bottom of the
interface saying with what certainty it thinks the image is a daisy, etc. (our flower model).  It also writes out the image
to a file on the device (croppedImage.png) and rewrites it for each new processed image --this is only done for debugging and is not necessary

![image](https://user-images.githubusercontent.com/11790686/191143164-859b8c12-3e2a-4df6-b00a-3919c42699b6.png)



## processImage method - the rest of the method
The rest of the method was the start of some code I wrote to interface with Google cloud to store information on a backend --you can simply ignore that code, leave it alone (if you wondered this is why the application has a login button never discussed).
