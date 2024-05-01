# Overview
This page is created to setup the gstreamer support on Raspberry Pi 3B+.

# Introduction
The main purpose of this exercise is to use the gstreamer in the client-server environment with two Raspberry Pi's and Logitech C270 camera.
### Server: Custom builroot image built for Raspberry Pi
### Client: Raspberry Pi OS with desktop
Release date: March 15th 2024
System: 64-bit
Kernel version: 6.6
Debian version: 12 (bookworm)
Size: 1,105MB

# Setup Steps
`sudo apt-get install libx264-dev libjpeg-dev`

`sudo apt-get install libgstreamer1.0-dev`

`sudo apt-get install libgstreamer-plugins-base1.0-dev`

`sudo apt-get install libgstreamer-plugins-bad1.0-dev`

`sudo apt-get install gstreamer1.0-plugins-ugly`

`sudo apt-get install gstreamer1.0-tools`

`sudo apt-get install gstreamer1.0-gl`

`sudo apt-get install gstreamer1.0-gtk3`

# Testing
* The following command can be used to test the gstreamer installation:

`gst-launch-1.0 videotestsrc ! videoconvert ! autovideosink`

**Output:**
* The following command can be used to get the information about the resolution, FPS and formats supported by the camera:

`v4l2-ctl --list-formats-ext -d /dev/video0`

Note: Replace /dev/video0 with the video device detected.

**Output:**
![camera_formats](https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/assets/144068129/2ab357f0-9905-4f2a-8aeb-d04cff921db8)

There are many types of streaming possible with GStreamer. UDP and TCP are most used to connect two devices. The name of the streaming refers to the Ethernet protocol used.
The steps are provided below to use UDP based streaming. Both the Raspberry Pis are connected to the same network.

* The following command can be used on the server Raspberry Pi by choosing one supported configuration of width, height and framerate to start the streaming of camera feed:

`gst-launch-1.0 -v v4l2src device=/dev/video0 num-buffers=-1 ! video/x-raw, width=1280, height=720, framerate=10/1 ! videoconvert ! jpegenc ! rtpjpegpay ! udpsink host=192.168.178.84 port=5200`

**Output:**

* The following command can be used on the client Raspberry Pi to stream the camera feed received from the server 

`gst-launch-1.0 -v udpsrc port=5200 ! application/x-rtp, media=video, clock-rate=90000, payload=96 ! rtpjpegdepay ! jpegdec ! videoconvert ! autovideosink`

**Output:**