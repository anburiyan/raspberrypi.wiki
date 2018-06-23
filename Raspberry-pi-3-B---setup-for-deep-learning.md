I am sharing my experience which are faced during raspberry pi setup for deep learning. 
In this post will see how to setup a raspi to run deep learning model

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
~ $ sudo raspi-config
Make some required changes

[[/images/raspi-config.png|Raspi-config]]

Done!!

Now set up environment to run deep learning model

## Opencv installation
Kindly have look at this link https://www.pyimagesearch.com/2017/09/04/raspbian-stretch-install-opencv-3-python-on-your-raspberry-pi/ which explained well about the opencv installation
As mentioned in the link, it took long time than my patience at first time. At end, it was able to install in my board and installed it successfully. But, I could not import the installed opencv due to missed one step (virtualenv). Thought of virtual env creation missing, I prepared the raspi freshly again.
 
But, this time I cloned the latest both opencv and opencv_contrib from the link https://github.com/opencv instead he mentioned earlier version and I used my mobile SSH app to build the opencv instead my computer since the build will have long time. So, thought of power saving I used the mobile SSH :). I connected mobile and the raspi board all in my home network. I ran the build before go to bed and when I saw in morning it was built successfully.

I installed it and now able to import it 👍 


