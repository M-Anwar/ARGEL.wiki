This document highlights the procedures undertaken to setup and run OpenCV on the Raspberry PI 2 (Raspbian OS). The highlighted procedures are not comprehensive and may require a few more steps to get it completely working.

1. Download the latest .deb package of OpenCV. This includes the required pre-compiled libraries for OpenCV. It is possible to build OpenCV directly, but this process can take 3+ hours and nobody got time for that. 

 https://github.com/Nolaan/libopencv_24/releases

2. FTP the .deb package to any directory of the PI (the home directory works fine)

3. Install the .deb package by typing the following commands
 ```
sudo dpkg -i /path/to/deb/file
sudo apt-get install -f
```
4. The libraries should save to /usr/local/lib, if not move the extracted libraries to this folder
 ```
sudo cp -P * libopencv_* /usr/local/lib/
```

5. Modify the library config path file using
 ```
sudo sh -c 'echo "/usr/local/lib" > /etc/ld.so.conf.d/opencv.conf
sudo ldconfig
```

6. Copy the **cv.py and cv2.so** file to usr/local/lib/python2.7/dist-packages

7. Install required dependencies for OpenCV. Can copy paste this to a shell script and run it to install required dependencies or manually install the ones you need.
 ```
echo "Removing any pre-installed ffmpeg and x264"
sudo apt-get -y remove ffmpeg x264 libx264-dev
echo "Installing Dependenices"
sudo apt-get install ffmpeg
sudo apt-get install libjpeg8-dev libtiff4-dev libjasper-dev libpng12-dev
sudo apt-get install libgtk2.0-dev
sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt-get install libatlas-base-dev gfortran
pip install numpy
```

8. All required dependencies should be installed now, to test create in the python interactive console type
 ``` 
from cv2 import cv
```
and no errors should be observed.

9. Enjoy OpenCV on RPI!!
 