I am sharing my experience which are faced during raspberry pi setup for deep learning. 

Kindly bare with my English:)

## Raspi board setup with raspian stretch lite OS
https://www.youtube.com/watch?v=5t7Tbm0hAg8
Follow the above link to install os into SD card.
Once copied the OS file insert the SD card backside of the raspi board
Connect with your home router LAN
Go to home router login screen and give credentials 
Go to LAN option and you can find the all devices which are connected with the router
Copy the ip address
Login to the ip address via putty
Use the default credential for raspi as mentioned in the official site https://www.raspberrypi.org/documentation/linux/usage/users.md
Now you can change the configuration by simply execute the below command
create ssh file
```
C:\> echo >>shh
```
~ $ sudo raspi-config

Make some required changes
[[https://github.com/anburiyan/raspberrypi/blob/master/images/raspi-config.png|Raspi-config]]

To resolve opencv cannot open shared object file, install below packages
```
sudo apt-get install libatlas-base-dev
sudo apt-get install libjasper-dev
sudo apt-get install libqtgui4
sudo apt-get install python3-pyqt5
sudo apt install libqt4-test 
sudo apt install libwebp-dev
```
Done!!

# Install Miniconda
https://qiita.com/jpena930/items/eac02cb4e635bfba83d8

Now set up environment for run a deep learning model

## Opencv installation
Kindly have look at this link https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/ which explained well about the opencv installation
As mentioned in the link, it took long time than my patience at first time. At end, it was able to install in my board and installed it successfully. But, I could not import the installed opencv due to missed one step (virtualenv). Thought of virtual env creation missing, I prepared the raspi freshly again.
 
But, this time I cloned the latest both opencv and opencv_contrib from the link https://github.com/opencv instead he mentioned earlier version and I used my mobile SSH app to build the opencv instead my computer since the build will have long time. So, thought of power saving I used the mobile SSH :). I connected mobile and the raspi board all in my home network. I ran the build before go to bed and when I saw in morning it was built successfully.

Make sure the cmake build config details as shown below or installed version of your python
![cmake-config](https://github.com/anburiyan/raspberrypi/blob/master/images/cmake-build-config.jpeg)

I installed it and now able to import it 👍 

## Keras installation
Follow the link http://www.instructables.com/id/Installing-Keras-on-Raspberry-Pi-3/ to install pre-requisites package in order to install keras with NO error for python 3+. Here I installed tensorflow instead theano. Install backend as your wish.
Make sure you ran the below commands

~ $ sudo pip install cython
~ $ sudo apt-get install libhdf5-dev
~ $ sudo pip install h5py 

## Tensorflow installation
Raspian official site is not yet provided python 3+ supporting tensforflow package. So, you can install tensorflow 1.8 version binary file (tensorflow-1.8.0-cp35-none-linux_armv7l.whl) from the link https://github.com/lhelontra/tensorflow-on-arm/releases. *if you install earlier version of tensorflow 0.10 (as of now raspian providng default), then will get keras + tensorflow incompatibility issue*

~ $ sudo pip install [download whl file]

All done!!

Now we are ready to run a deep learning model. I took squeezenet since it has < 0.5MB model size. So, we can run the model with limited processor speed like raspi.

# More about SqueezeNet..
SqueezeNet was first introduced by Iandola et al. in their 2016 paper, [SqueezeNet: AlexNet-level accuracy with 50x few parameters and <0.5MB model size](https://github.com/DeepScale/SqueezeNet).




 
