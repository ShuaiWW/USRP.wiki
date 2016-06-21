#Welcome to the USRP simple tutorial!

## Let's learn USRP from first person view in a simple way.
# What is USRP ?
Universal Software Radio Peripheral (USRP) is a range of software-defined radios designed and sold by Ettus Research and its parent company, National Instruments. Developed by a team led by Matt Ettus, the USRP product family is intended to be a comparatively inexpensive hardware platform for software radio, and is commonly used by research labs, universities, and hobbyists. (cited from WiKi pedia)

Don't be afraid about this definition. To my understanding, USRP is only a device which can recieve wireless signal and output signal as complex format. Here is a figure can illustrate how USRP works:

# Installation
A simple way to control USRP is to use gnuradio which is a software for processing signal on PC. It’s pretty easy to use gnuradio through connecting several signal processing blocks in a flow diagram which is called GRC in gnuradio:
![](https://github.com/ShuaiWW/USRP/blob/master/example1.png)
 
After installing linux OS (for example UBUNTU 14.04) on PC, we need to install Gnuradio and UHD which is a driver of USRP on our computer. Actually, the only correct sequence is to install UHD first and Gnuradio later. This is because installing gnuradio would also install some depencies including UHD which is not latest stable version and might cause some strange issues. 

##let’s install UHD.
[http://files.ettus.com/manual/](http://files.ettus.com/manual/) In this webpage, we should determine installing binaries or building and installing UHD manually. My suggestion is to build UHD from source. If we installed via UHD packages from UBUNTU repositories, the version of UHD would be 003.005 which is rather old and could not support USRP well. 
Building and installing UHD from source is easy, we can follow this page: http://files.ettus.com/manual/page_build_guide.html.  

## After getting UHD, we should start to install Gnuradio

After browsing gnuradio website http://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGR,
we should decide installing gnuradio via the gnuradio package from OS's standard repositories or building source code. The differences between these 2 ways are:

1. Via Ubuntu software repository.

  In this way, we would get gnuradio after typing “apt-get install gnuradio” into terminal. Then we could use some build-in applications such as “uhd-fft” which could monitor raw signal received by USRP.  In addition, we could use “gnuradio-companion” to build our own GRC flow diagram like:

  ![](https://github.com/ShuaiWW/USRP/blob/master/example1.png)

  However, we could not modify build-in blocks/modules because we do not have gnuradio source code. In most time, functions of build-in blocks are insufficient for us to implement our design and we need to build our own blocks and even modify gnuradio source code. For instance, if we want to switch center frequency as we control, we need to modify source code of USRP_SOURCE block which is a part of gnuradio. 

  In conclusion, if we only want to try some build-in applications and do some trivial experiments we can use this way to install gnuradio.

2. Building and installing Gnuradio from source code.
 
At first, we should download source code of gnuradio from this website: http://gnuradio.org/redmine/projects/gnuradio/wiki/Download. 
Then we should follow this page: http://gnuradio.org/redmine/projects/gnuradio/wiki/UbuntuInstall to build and install Gnuradio on Ubuntu. This webpage seems a little complex. No worries, it’s pretty easy to build Gnuradio as following:

###we need to install dependencies via following command:
`    sudo apt-get -y install git-core cmake g++ python-dev swig \
pkg-config libfftw3-dev libboost1.55-all-dev libcppunit-dev libgsl0-dev \
libusb-dev libsdl1.2-dev python-wxgtk2.8 python-numpy \
python-cheetah python-lxml doxygen libxi-dev python-sip \
libqt4-opengl-dev libqwt-dev libfontconfig1-dev libxrender-dev \
python-sip python-sip-dev    `

Maybe some of above dependencies ( libboost1.55-all-dev )  would cause some exceptions and failure. Don’t worry, we can remove libboost1.55-all-dev from above command and execute above command again.

 Then set QT environment via:

`export PYTHONPATH=/opt/qt/lib/python2.7/dist-package`

 Now, we have already finished installing all dependencies!
 
###we should can build Gnuradio now:
 After downloading gnuradio source code, we should enter the directory of source code:
Configure and build GNU Radio:

`cd gnuradio`

`mkdir build`

`cd build`

`cmake ../`

`make`

`sudo make install`

 Now, we have already finished installing Gnuradio. Let’s test our Gnuradio. We should turn on USRP (N210) and connect USRP with PC through Ethernet cable. And we should set IP address of our PC to 192.168.10.1 or other IP addresses except 192.168.10.2 which is the address of USRP.
 
 "uhd_fft" is a build-in application in Gnuradio and it can show us frequency information of received signal. We can run following command to start monitoring signal on 2.412Ghz:

 `uhd_fft –f 2.412G.`

 In most cases, this command would not run successfully and print following errors:

`Linux; GNU C++ version 4.6.3; Boost_104800; UHD_003.010.002-168-gddae9468` 

`-- Opening a USRP2/N-Series device...` 

`-- Current recv frame size: 1472 bytes `

`-- Current send frame size: 1472 bytes `

`RuntimeError: `

`Please update the firmware and FPGA images for your device. `

`See the application notes for USRP2/N-Series for instructions. `

`Expected FPGA compatibility number 11, but got 10: `

`The FPGA build is not compatible with the host code build. `

`Please run: `

` "/usr/local/lib/uhd/utils/uhd_images_downloader.py" `

`"/usr/local/lib/uhd/utils/usrp_n2xx_simple_net_burner" \ `

`    --addr="192.168.10.2"`



No worries, this error is easy to be handled. In most cases, the version of FPGA image in USRP device is old because that image was burned since it was produced in factory. Now we have already installed latest version of UHD not matching with FPGA image on USRP. Hence, we should download firmware and FPGA images of same version and burn FPGA image into USRP.  

So we can run:  `sudo python /usr/local/lib/uhd/utils/uhd_images_downloader.py` which would download firmware and FPGA images. Then we would run:  `  usrp_n2xx_simple_net_burner --addr="192.168.10.2" ` which would burn FPGA image into USRP.

Now let’s test uhd_fft –f 2.412G again. But somehow we may get the same error. Don’t worry, at this time, problem results from the firmware and FPGA images we downloaded. Sometimes, version of firmware and FPGA images were messed up by uhd_image_downloader program. Consequently, we should download firmware and image manually from http://files.ettus.com/binaries/images/. 

Attention! We should download one package whose version is the same as our UHD from above webpage. Version is our UHD could be seen on the first line of error :

`  Linux; GNU C++ version 4.6.3; Boost_104800; UHD_003.010.002-168-gddae9468 .`

After downloading firmware and images, we should copy these files into directory: "/usr/local /share/uhd/images” and run “   usrp_n2xx_simple_net_burner --addr="192.168.10.2"   ” again.
Now, we can execute “uhd_fft –f 2.412G” successfully. If we want to get gnuradio IDE, we can run “gnuradio-companion” in terminal and would get: 
 
![](https://github.com/ShuaiWW/USRP/blob/master/gnuradio-companion.png)


With USRP we can do anything.

## Some hints about programming on USRP

1.	Connecting blocks in GRC.

  We can implement our trivial design via connecting some DSP blocks in GRC diagram. We can read this tutorial:
http://gnuradio.org/redmine/projects/gnuradio/wiki/Guided_Tutorial_GRC
 
2.	Building our own module/block

  Sometimes, we need some functions beyond what gnuradio could provide. We can browse this website:
http://gnuradio.org/redmine/projects/gnuradio/wiki/OutOfTreeModules. It would help us to learn how to create our own blocks.

3.	Communication between blocks:

  When we need to make blocks communicate with each other, in other words, get some data from other blocks, we should read:
http://gnuradio.org/doc/doxygen/page_msg_passing.html and 
http://gnuradio.org/doc/doxygen/page_stream_tags.html
Gnuradio uses 2 ways to pass messages between blocks: one is msg_passing, the other is stream_tag.

I can't wait to play USRP right now!

***

#Let's explore how to use USRP!
To be established.
***

To be established.
##Project 1: Bandpass Filter
*** 
We are going to use Gnuradio-companion to build a band pass filter and extract  



##Project 2 : Recording received Signal power into a file.
 Let's move on to a tough project，at this time, our goal is to 

1. First step is to  
# After finishing above 2 easy projects, let's play a difficult game: switching center frequency of USRP as we control
##How to switch center frequency?



##Project 3 : Recording power value of signal received in last project.
We are so smart. But we have to do this complicated project. Okay, let's see what we need to do in this project. 
If we use the previous method to record power of received signal, record file would not contain center frequency of signal. That's not what we want.


## 802.15.4 and 802.11 Implementation

 

 https://github.com/bastibl/gr-ieee802-15-4 is a implementation of 802.15.4. It can work so well on USRP and get correct ZigBee packets. We can install this implementation very easy. If we want to do some research about packets recovery or interference on ZigBee, this implementation would help us a lot.

 https://github.com/bastibl/gr-ieee802-11 is a implementation of 80211 protocol. Actually, it only works well when bandwidth is set to10Mhz (802.11P) while it can get only a few packets when bandwidth is set to 20Mhz.




## We win!
We can speak out loudly that we are familiar with USRP right now! We have already learned how to use this device. Even we just did some simple experiment, that's enough for us to start working with USRP.

##[Let's go to TOP](https://github.com/ShuaiWW/USRP/wiki#welcome-to-the-usrp-simple-tutorial)