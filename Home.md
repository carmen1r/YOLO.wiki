Welcome to the YOLO wiki!
# Installation and Use of YOLO on Linux and Raspberry Pi

[comment]: <[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)>

### Table of Contents

1. Installation of the Darknet as the Base System
2. Compilation with OpenCV
3. Real-time Detection
4. Imagery Object Recognition
4. Training YOLO on COCO

### 1. Installation of Darknet as the Base System

Clone the Darknet repository using the commands below:

```python
git clone https://github.com/pjreddie/darknet.git
cd darknet
make
```

Then, run Darknet by typing in the following command:

```python
./darknet
```

If everything worked correctly, the output below should be expected:

```python
usage: ./darknet <function>
```

### 2. Compilation with OpenCV

By default, Darknet uses *stb_image.h* for images, while OpenCV is an optional dependency enabling the use of a wider variety of image types. The following steps present the installation of OpenCV 3.4.1 with Python 3.

Update the necessary packages by inserting the commands:

```python
sudo apt-get update
sudo apt-get upgrade
```

When performing the installation on Raspberry Pi, update the firmware with the following command:

```python
sudo rpi-update
```

For the installation of the dependencies, use the following:

```python
sudo apt-get install build-essential cmake pkg-config
sudo apt-get install libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install libxvidcore-dev libx264-dev
sudo apt-get install libgtk2.0-dev libgtk-3-dev
sudo apt-get install libatlas-base-dev gfortran
```

To set up the development tools for Python3, add:

```python
sudo apt-get install python3 python3-setuptools python3-dev
```

For setting up the *pip* tool, use the following:

```python
wget https://bootstrap.pypa.io/get-pip.py
sudo python3 get-pip.py
```

In order to get OpenCV 3.4.1 and the OpenCV-contrib archives, use:

```python
cd
wget -O opencv.zip https://github.com/Itseez/opencv/archive/3.4.1.zip
wget -O opencv_contrib.zip
https://github.com/Itseez/opencv_contrib/archive/3.4.1.zip
unzip opencv.zip
unzip opencv_contrib.zip
```

Install *numpy* by typing in the following:

```python
sudo pip3 install numpy
```

In order to build OpenCV, insert the commands below. 

```python
cd  /opencv-3.4.1/
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D INSTALL_PYTHON_EXAMPLES=ON -D OPENCV_EXTRA_MODULES_PATH=∼/opencv_contrib-3.4.1/modules -D ENABLE_PRECOMPILED_HEADERS=OFF -D BUILD_EXAMPLES=ON ..
```

To  compile  the  program  on  all  of  the  four  cores  of  Raspberry  Pi,  type  in  the following:

```python
make -j4
```

The same command is used when compiling OpenCV on laptops and PCs. Number **4** at  the  end  of  the  command  signifies  the  number  of cores available to the machine, which can be checked using:

```python
nproc
```

To install OpenCV, use the following commands:

```python
sudo make install
sudo ldconfig
```

Using the command line, open up the Python interpreter and insert the following lines of code:

```python
import cv2
cv2.__version__
```

The output should be *3.4.1*, showing that the installation has taken place correctly. Next, the *zip* files can be removed in order to free up space:

```python
cd ∼
rm -rf opencv.zip opencv_contrib.zip
```

The installation is now complete, and the next step is to change *Makefile* to read **OPENCV = 1**. Remake the project  by typing in the following command:

```python
make
```

### 3. Real-Time Detection

At this step, a webcam needs to be connected to the computer, or a camera module to Raspberry Pi.  Take note that in case of working with Raspberry Pi, the camera needs to be enabled. Then, run the following command:

```python
./darknet detector demo cfg/coco.data cfg/yolov3.cfg yolov3.weights
```

As an alternative for faster compilation, use instead:

```python
./darknet detector demo cfg/coco.data cfg/yolov3-tiny.cfg yolov3-tiny.weights
```

**Note:** Should any *segmentation failures* be encountered during the process, one solution would be to clone the following git repository:

```python
git clone https://github.com/AlexeyAB/darknet
```

### 4. Imagery Object Recognition

Imagery analysis can be performed as well, and objects can be detected using the following command:

```python
./darknet detect cfg/yolov3.cfg yolov3.weights image_name.jpg
```

As a faster alternative, the command below can be used:

```python
./darknet detector test cfg/coco.data cfg/yolov3-tiny.cfg yolov3-tiny.weights image_name.jpg
```

**Note:** *image-name.jpg* can be either downloaded, or it can be an image taken with the camera module of the user. In either case, make sure the path to the image is correctly specified, i. e. if the image is placed in a different location other than the working directory, the entire path must be included. Take as an example:

```python
./darknet detector test cfg/coco.data cfg/yolov3-tiny.cfg yolov3-tiny.weights data/image_name.jpg
```

Object detection can be performed on videos too, with the use of:

```python
./darknet detector demo cfg/coco.data cfg/yolov3-tiny.cfg yolov3-tiny.weights video_file
```

### 5. Training YOLO on COCO

To start training, all of the COCO data and labels need to be downloaded. This can be performed with the following commands:

```python
cp scripts/get_coco_dataset.sh data
cd data
bash get_coco_dataset.sh
```

Modify the *cfg/coco.data* file so as to point to the desired data:

```python
1 classes=80
2 train = <path-to-coco>/trainvalno5k.txt
3 valid = <path-to-coco>/5k.txt
4 names = data/coco.names
5 backup = backup
```

The model also needs to be modified for training instead of testing, socfg/coco.datashould look as follows:

```python
[net]
Testing
batch = 1
subdivisions = 1
Trainingbatch = 64
subdivisions = 8
....
```

To start training, run the command below:

```python
./darknet detector train cfg/coco.data cfg/yolov3.cfg darknet53.conv.74
```