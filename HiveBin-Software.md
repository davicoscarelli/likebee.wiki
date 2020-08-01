<p align="center">
  <img src="https://user-images.githubusercontent.com/48040161/89069876-642e0680-d34a-11ea-9528-1d3182e29c2f.png">
</p>

## Introduction

HiveBin's internal system revolves around an artificial intelligence algorithm running on a Raspberry Pi. 

**The code works as follows:**

The user starts the process by clicking on the "START" button on the device interface. Then, the code performs a routine to open the compartment where the user will insert the garbage. After detecting the insertion of a material, the device automatically closes the compartment to process the object. First, it uses image processing to identify whether an object exists or not. If the image processing detects an object, a frame is collected and fed into a TensorFlow model, which runs a Convolutional Neural Network to recognize the object and define the score to be given to the user. As soon as the model identifies the type of material, it returns the value which is assigned to a QRCode and displayed to the user.

Content:
 * [Installing TensorFlow](https://github.com/davicoscarelli/likebee/wiki/HiveBin-Software#2-install-tensorflow)
 * [Installing OpenCV](https://github.com/davicoscarelli/likebee/wiki/HiveBin-Software#3-install-opencv)
 * [Setting up Object Detection Api](https://github.com/davicoscarelli/likebee/wiki/HiveBin-Software#4-compile-and-install-protobuf)
 * [Installing and running the code](https://github.com/davicoscarelli/likebee/wiki/HiveBin-Software#installing-and-running-the-devices-code)
 * [Online Interface Demo](https://app.moqups.com/NHvJw5IJ2i/view)

## Setting up Tensorflow and OpenCV (Tutorial written by [EdjeElectronics](https://github.com/EdjeElectronics/TensorFlow-Object-Detection-on-the-Raspberry-Pi))
### 1. Update the Raspberry Pi
First, the Raspberry Pi needs to be fully updated. Open a terminal and issue:
```
sudo apt-get update
sudo apt-get dist-upgrade
```
Depending on how long it’s been since you’ve updated your Pi, the upgrade could take anywhere between a minute and an hour.

<p align="center">
  <img src="https://github.com/EdjeElectronics/TensorFlow-Object-Detection-on-the-Raspberry-Pi/raw/master/doc/update.png">
</p>

### 2. Install TensorFlow

Next, we’ll install TensorFlow. The download is rather large (over 100MB), so it may take a while. Issue the following command:

```
pip3 install tensorflow
```

TensorFlow also needs the LibAtlas package. Install it by issuing the following command. (If this command doesn't work, issue "sudo apt-get update" and then try again).
```
sudo apt-get install libatlas-base-dev
```
While we’re at it, let’s install other dependencies that will be used by the TensorFlow Object Detection API. These are listed on the [installation instructions](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md) in TensorFlow’s Object Detection GitHub repository. Issue:
```
sudo pip3 install pillow lxml jupyter matplotlib cython
sudo apt-get install python-tk
```
Alright, that’s everything we need for TensorFlow! Next up: OpenCV.

### 3. Install OpenCV
TensorFlow’s object detection examples typically use matplotlib to display images, but I prefer to use OpenCV because it’s easier to work with and less error prone. The object detection scripts in this guide’s GitHub repository use OpenCV. So, we need to install OpenCV.

To get OpenCV working on the Raspberry Pi, there’s quite a few dependencies that need to be installed through apt-get. If any of the following commands don’t work, issue “sudo apt-get update” and then try again. Issue:
```
sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install libxvidcore-dev libx264-dev
sudo apt-get install qt4-dev-tools libatlas-base-dev
```
Now that we’ve got all those installed, we can install OpenCV. Issue:
```
sudo pip3 install opencv-python
```
Alright, now OpenCV is installed!

### 4. Compile and Install Protobuf
The TensorFlow object detection API uses Protobuf, a package that implements Google’s Protocol Buffer data format. You used to need to compile this from source, but now it's an easy install! I moved the old instructions for compiling and installing it from source to the appendix of this guide.

```sudo apt-get install protobuf-compiler```

Run `protoc --version` once that's done to verify it is installed. You should get a response of `libprotoc 3.6.1` or similar.

### 5. Set up TensorFlow Directory Structure and PYTHONPATH Variable
Now that we’ve installed all the packages, we need to set up the TensorFlow directory. Move back to your home directory, then make a directory called “tensorflow1”, and cd into it.
```
mkdir tensorflow1
cd tensorflow1
```
Download the tensorflow repository from GitHub by issuing:
```
git clone --depth 1 https://github.com/tensorflow/models.git
```
Next, we need to modify the PYTHONPATH environment variable to point at some directories inside the TensorFlow repository we just downloaded. We want PYTHONPATH to be set every time we open a terminal, so we have to modify the .bashrc file. Open it by issuing:
```
sudo nano ~/.bashrc
```
Move to the end of the file, and on the last line, add:
```
export PYTHONPATH=$PYTHONPATH:/home/pi/tensorflow1/models/research:/home/pi/tensorflow1/models/research/slim
```

<p align="center">
  <img src="https://github.com/EdjeElectronics/TensorFlow-Object-Detection-on-the-Raspberry-Pi/raw/master/doc/bashrc.png">
</p>

Then, save and exit the file. This makes it so the “export PYTHONPATH” command is called every time you open a new terminal, so the PYTHONPATH variable will always be set appropriately. Close and then re-open the terminal.

Now, we need to use Protoc to compile the Protocol Buffer (.proto) files used by the Object Detection API. The .proto files are located in /research/object_detection/protos, but we need to execute the command from the /research directory. Issue:
```
cd /home/pi/tensorflow1/models/research
protoc object_detection/protos/*.proto --python_out=.
```
This command converts all the "name".proto files to "name_pb2".py files. Next, move into the object_detection directory:
```
cd /home/pi/tensorflow1/models/research/object_detection
```
Now, we’ll download the SSD_Lite model from the [TensorFlow detection model zoo](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md). The model zoo is Google’s collection of pre-trained object detection models that have various levels of speed and accuracy. The Raspberry Pi has a weak processor, so we need to use a model that takes less processing power. Though the model will run faster, it comes at a tradeoff of having lower accuracy. For this tutorial, we’ll use SSDLite-MobileNet, which is the fastest model available. 

Google is continuously releasing models with improved speed and performance, so check back at the model zoo often to see if there are any better models.

Download the SSDLite-MobileNet model and unpack it by issuing:
```
wget http://download.tensorflow.org/models/object_detection/ssdlite_mobilenet_v2_coco_2018_05_09.tar.gz
tar -xzvf ssdlite_mobilenet_v2_coco_2018_05_09.tar.gz
```
Now the model is in the object_detection directory and ready to be used.

## Installing and Running the device's code 

First, you need to install the dependencies responsible for generating the QR Code and drawing the Interface. To do so, just run the following commands:
```
npm install qrcode
npm install pygame
```

Ok, now you have all dependencies needed. Let's download the code responsible for detecting the right type of garbage (in the case of this demonstration, it detects water bottles). Run the next code inside the folder `/home/pi/tensorflow1/models/research/object_detection`:
```
wget https://raw.githubusercontent.com/davicoscarelli/likebee/master/Device/likebee.py
```
You need to download the interface images. Just download all the content of the folder below and place it in the same path of the HiveBin Code.

https://github.com/davicoscarelli/likebee/tree/master/Device/likebee

The last configuration you need to do is enable the camera if you are using a camera module (what we are using) instead of a USB camera. Just enable it on the Raspberry Pi configuration menu

<p align="center">
  <img src="https://github.com/EdjeElectronics/TensorFlow-Object-Detection-on-the-Raspberry-Pi/raw/master/doc/camera_enabled.png">
</p>

Now you just need to run the code! Remember that some functionalities need the structure of the device, as well as its components. But you might at least have the setup detecting a water bottle and generating a qrcode. To test it, just issue:

```
python3 likebee.py
```
It'll firstly initialize the TensorFlow and if everything is set up correctly you should see this:

<p align="center">
  <img src="https://user-images.githubusercontent.com/48040161/89078212-4f596f00-d35a-11ea-84a4-63e8cca8b4aa.png">
</p>

To stop the code, just click on the `Esc` key.