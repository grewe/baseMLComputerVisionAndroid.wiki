# [ClassifierActivity](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/classification/ClassifierActivity.java)
![image](https://user-images.githubusercontent.com/11790686/191135873-2a2589a8-5b97-471b-aad2-f8680fa677b7.png)

### This is the base Activity class in this application dealing with Classification.  See above for an example of this activity running.

#### Classifier Activity extends [du.ilab.cs663.classification.CameraActivity](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/classification/CameraActivity.java)

The CameraActivity class is responsible for actually capturing the images shown in the Preview in the interface.   The CameraActivity has a special callback method that is called whenever there is a new image captured and displayed in the preview called:


> ` /** Callback for android.hardware.Camera API */ `

> `  @Override`

> `  public void onPreviewFrame(final byte[] bytes, final Camera camera) {`

Inside this method it makes a call to ClassifierActivity's _**processImage **_method which is the MAIN method for any processing of the image.  As can be seen from the comments before this method it is using an ML model to perform classification.  The first part of this method grabs the rgbImage captured and being displayed in the preview as shown here.  This is the line of code that reads

**`rgbFrameBitmap.setPixels(getRgbBytes(),0,0,previewWidth, 0,0,previewWidth,previewWidth);`** 

**This line of code will read in the image being display (that was captured) AND resize it to previewWidth x previewWidth in size.**

![image](https://user-images.githubusercontent.com/11790686/191138669-9d489ba9-e938-4e4b-a908-fa07a2f6295b.png)



NEXT, the following screenshot of the code shows that there is a place you might insert your own precprocessing code
and this is followed by calling the recognizeImage method of the [Classifier ](https://github.com/grewe/baseMLComputerVisionAndroid/blob/master/app/src/main/java/edu/ilab/cs663/classification/tflite/Classifier.java)class
which returns a set of "results".   Read the code base more to understand.


![image](https://user-images.githubusercontent.com/11790686/191142838-775f7acf-b9d6-450a-8d89-a739e0fe2e91.png)







