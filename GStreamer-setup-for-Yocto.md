## Overview
This page includes the procedure involved in setting up the Yocto build to fetch the necessary contents required to support the GStreamer framework within the Yocto project. Once the build is successful with the GStreamer packages and plugins installed, it can be verified with some command-line examples and scripts provided in the test section of the page.

## Introduction
### GStreamer
GStreamer is a library for constructing graphs of media-handling components. The applications it supports range from simple Ogg/Vorbis playback, audio/video streaming to complex audio (mixing) and video (non-linear editing) processing.

GStreamer is released under the LGPL. The 1. x series is API and ABI stable and supersedes the previous stable 0.10 series. Both can be installed in parallel.

It works with all major operating systems like Linux, Windows, Android, and iOS. GStreamer uses its [plug-ins](https://gstreamer.freedesktop.org/documentation/plugins_doc.html?gi-language=c) to provide codecs, support for multiple container formats, filters, etc.

[Read more..](https://gstreamer.freedesktop.org/)


This page content is related to the build and use of GStreamer in Yocto Project distribution running on an ARM hardware architecture i.e, [Raspberry Pi 3B+](https://static.raspberrypi.org/files/product-briefs/Raspberry-Pi-Model-Bplus-Product-Brief.pdf)

This example deals with:
* [Yocto Project](https://www.yoctoproject.org/) (hardknott)
* [GStreamer 1.0](https://gstreamer.freedesktop.org/documentation/tutorials/basic/index.html?gi-language=c)


## Build a custom Linux distribution with Yocto Project to support the GStreamer multimedia framework

### Step 1: Setup Yocto build environment

Since we already have a Yocto build environment setup from [Assignment-6](https://github.com/cu-ecen-aeld/assignment-6-MaanasMDK/tree/e3cbb99a15da131f0563ab86f1c287edbde9b2f4), we'll just clone the working Assignment-6 repository locally or continue with the Assignment-6 local repository (if there is no modifications have occurred later Assignment-6)

Clone meta-layers of utility  

`$ git clone — branch hardknott https://github.com/openembedded/meta-openembedded.git`

`$ git clone — branch hardknott https://github.com/openembedded/openembedded-core.git`

`$ git clone — branch hardknott https://github.com/meta-qt5/meta-qt5.git`  
This adds the meta-layer which supports running Qt cross-platform applications on the device

Note: We can find all the multimedia recipes inside `poky/meta/recipes-multimedia`

### Step 2: Source Poky and the necessary layers to build the GStreamer 
`$ cd .. `    
`$ source poky/oe-init-build-env`


### Step 3: Modify the content of the 'bblayers.conf' file inside the 'conf' directory  

 `vim conf/bblayers.conf`

Modify the content as shown below and replace {PATH} with absolute path to your poky directory  

```
# POKY_BBLAYERS_CONF_VERSION is increased each time build/conf/bblayers.conf
# changes incompatibly
POKY_BBLAYERS_CONF_VERSION = "2"

BBPATH = "${TOPDIR}"
BBFILES ?= ""

BBLAYERS ?= " \
  /home/{path}/poky/meta \
  /home/{path}/poky/meta-poky \
  /home/{path}/poky/meta-yocto-bsp \
  /home/{path}/poky/meta-openembedded/meta-oe \
  /home/{path}/poky/meta-qt5 \
  /home/{path}/poky/meta-openembedded/meta-multimedia \
  /home/{path}/poky/meta-openembedded/meta-networking \
  /home/{path}/poky/meta-openembedded/meta-python \
  /home/{path}/poky/meta-aesd \
  "
```


### Step 4: Modify core-image-aesd.bb file inside the /meta-aesd/recipes-aesd-assignments/images directory to specify the features

To add wifi support:   
`"IMAGE_INSTALL:append = "wpa-supplicant""`



Add GStreamer-supported packages and plugins required to support GStreamer pipeline elements in the built Yocto Image:
```
IMAGE_INSTALL:append = " wireless-regdb-static v4l-utils python3 ntp fbida fbgrab ffmpeg imagemagick 
                         gstreamer1.0 gstreamer1.0-libav gstreamer1.0-plugins-base 
                         gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly 
                         gst-player gstreamer1.0-meta-base gst-examples gstreamer1.0-rtsp-server"
```
Set the wireless region to US to 
`WIRELESS_REGDOM = "US"`

Note: Complete [core-image-aesd.bb](https://github.com/cu-ecen-aeld/final-project-MaanasMDK/blob/main/meta-aesd/recipes-aesd-assignments/images/core-image-aesd.bb) script.    

### Step 5: Modify build.sh to specify the features


License:

```
#This is required so that gstreamer1.0-plugins-ugly can be added to the image
LICENCE="LICENSE_FLAGS_ACCEPTED  = \"commercial commercial_gstreamer1.0-plugins-ugly\""

cat conf/local.conf | grep "${LICENCE}" > /dev/null
local_licn_info=$?

if [ $local_licn_info -ne 0 ];then
    echo "Append ${LICENCE} in the local.conf file"
	echo ${LICENCE} >> conf/local.conf
else
	echo "${LICENCE} already exists in the local.conf file"
fi
```
Most of the plugins required for the basic video transmission pipelines are in [gst-plugins-good](https://gstreamer.freedesktop.org/modules/gst-plugins-good.html) and [gst-plugins-ugly](https://gstreamer.freedesktop.org/modules/gst-plugins-ugly.html) package.   
Read more about plugins [here](https://gstreamer.freedesktop.org/modules/).



If any plugins are missing from the packages we installed above.   
The individual plugins can be installed as below.   
Here we are installing three such plugins required for our pipeline i.e., x264, voaacenc, and RTMP.   

x264:
```
# Adding required gstreamer Package_configs for x264 to local.conf file
cat conf/local.conf | grep "x264" > /dev/null
local_licn_info=$?

if [ $local_licn_info -ne 0 ];then
    echo "Append x264 PACKAGECONFIG to local.conf file"
         echo "PACKAGECONFIG:append:pn-gstreamer1.0-plugins-ugly = \" x264\"" >> conf/local.conf
else
         echo " x264 package configurations already exist in local.conf"
fi
```
VOAACENC:
```
# Adding required Gstreamer Package_configs for voaacenc to local.conf file
cat conf/local.conf | grep " voaacenc" > /dev/null
local_licn_info=$?

if [ $local_licn_info -ne 0 ];then
    echo "Append voaacenc PACKAGECONFIG to local.conf file"
         echo "PACKAGECONFIG:append:pn-gstreamer1.0-plugins-bad = \" voaacenc\"" >> conf/local.conf
else
         echo " voaacenc package configurations already exist in local.conf"
fi
```

RTMP:
```
# Adding required Gstreamer Package_configs for rtmp to local.conf file
cat conf/local.conf | grep " rtmp" > /dev/null
local_licn_info=$?

if [ $local_licn_info -ne 0 ];then
    echo "Append rtmp PACKAGECONFIG to local.conf file"
         echo "PACKAGECONFIG:append:pn-gstreamer1.0-plugins-bad = \" rtmp\"" >> conf/local.conf
else
         echo " rtmp package configurations already exist in local.conf"
fi

```

To add meta open embedded layer to the build. Since we are using multimedia and other such supported sub-layers from meta openembedded. We need to add these layers to the build.   
```
#Add meta-oe from openembedded
bitbake-layers show-layers | grep "meta-oe" > /dev/null
layer_oe_info=$?

if [ $layer_oe_info -ne 0 ];then
	echo "Adding meta-oe layer"
	bitbake-layers add-layer ../meta-openembedded/meta-oe
else
	echo "meta-oe layer already exists"
fi
```

To add a meta networking layer to the build.
```
#Add meta-networking from openembedded
bitbake-layers show-layers | grep "meta-networking" > /dev/null
layer_networking_info=$?

if [ $layer_networking_info -ne 0 ];then
	echo "Adding meta-networking layer"
	bitbake-layers add-layer ../meta-openembedded/meta-networking
else
	echo "meta-networking layer already exists"
fi
```

Note: Complete [build.sh](https://github.com/cu-ecen-aeld/final-project-MaanasMDK/blob/main/build.sh) script.    

Yocto will look for these packages in the meta-layers specified in bblayer.conf and perform several tasks upon them, in the end, adding these as ready to use in the Yocto Image.

### Step 5: Build the Yocto Image 

Run the build script to build the Yocto Image  
`./build.sh`

### Step 6: Deploy the Image file to the micro SD card

Copy the Yocto .rootfs.rpi-sdimg image file locally and deploy the image to the micro SD card

Use any imager software for the same. Example:[Raspberry Pi Imager](https://www.raspberrypi.com/software/)

## Test GStreamer

### 1. Verify the plugins 
We can able to verify the presence of the required elements for the gst-pipelines with the gst-inspect command as below:   
`gst-inspect-1.0 | grep fakesrc`  

![a1](https://user-images.githubusercontent.com/89844896/236032113-abeb7be6-f8b9-43fd-be27-45fda0d8c67c.png)
![a2](https://user-images.githubusercontent.com/89844896/236032378-87f27ece-4a3d-4fac-a393-3256e15af9e9.png)
![a3](https://user-images.githubusercontent.com/89844896/236032493-c6a1c152-c65c-4117-a82e-44c8921ba88b.png)
![a4](https://user-images.githubusercontent.com/89844896/236032614-3323f024-633f-4f21-b95f-acb65f56e096.png)

### 2. Fakesink test  
We can verify the GStreamer pipeline working model with a basic pipeline with a fakesrc and a fakesink.

`gst-launch-1.0 -v fakesrc silent=false num-buffers=3 ! fakesink silent=false`

![a5](https://user-images.githubusercontent.com/89844896/236032677-47c7033f-285c-430f-bccf-79fd26f763c2.png)

If the output looks similar, then GStreamer is running correctly.

### 3. To stream live video feed from a USB camera source    
We can also use a custom video source by using the server pipeline as below:   

Server(on Raspberry Pi (Yocto image)):

`gst-launch-1.0 -v v4l2src device=/dev/video0! \
    video/x-raw,width=640,height=480,framerate=30/1 ! \
    videoconvert ! \
    jpegenc ! \
    rtpjpegpay ! \
    udpsink host=$CLIENT_IP port=5000`

Client (on Raspberry Pi (Yocto image)):

`gst-launch-1.0 -v udpsrc port=5000 ! \
    application/x-rtp,encoding-name=JPEG, payload=26 ! \
    rtpjpegdepay ! \
    jpegdec ! \
    videoconvert ! \
    autovideosink`

The output should look something like this:

Server:

![WhatsApp Image 2023-05-03 at 1 51 57 PM](https://user-images.githubusercontent.com/89844896/236034580-2c07b709-c51b-467f-b4b2-5195345d284c.jpeg)

Client:

![WhatsApp Image 2023-05-03 at 3 52 13 PM](https://user-images.githubusercontent.com/89844896/236058117-9621a480-7a1e-4a07-965d-8dff31f43e61.jpeg)



The JPEG encoding is used for this application since it's faster and gives better performance in terms of buffer dropping. 

For more info click [here](https://gstconf.ubicast.tv/protected/videos/v12561a512c11v03u9ecu2rilqcjcr/attachments/gstconf_2016_an_overview_of_video_encoding_benchmarks_with_gstreamer.pdf)

[Read more about application development](https://gstreamer.freedesktop.org/documentation/application-development/index.html?gi-language=c)
## Further reading 
[GStreamer setup for Yocto- starter page](https://github.com/cu-ecen-aeld/final-project-ajsanthosh14/wiki/GStreamer-setup-for-Yocto-Project)

[Advanced GStreamer topics](https://github.com/cu-ecen-aeld/final-project-ajsanthosh14/wiki/Gstreamer-Advanced-Topics)     
     

