
# Overview
The project, titled "Speed Limit Assist," aims to develop a prototype system to help drivers maintain appropriate speeds on highways. It utilizes the pytesseract which is an open-sorce Python wrapper for Tesseract OCR (Optical Character Recognition) engine to process static PNG images on a server Raspberry Pi to extract speed data from the sign board. This data is then sent over a socket to the client Raspberry Pi. The client Raspberry Pi receives the speed data, which, combined with the position of a switch, is used to notify the driver. A warning message is displayed if the speed limit is exceeded or if the speed is significantly lower than the limit. There are also LED indicators for further assistance.

# Contribution
* Developed a python script to take 4 different speed limit board PNG images as inputs, extract speed limit number from the image and call the server application every 10 seconds.
* Developed a server application to send the extracted speed number to the client over the socket.
* Additional activities: Enabled and verified the gstreamer in a client-server setup with two Raspberry Pi's. More information is available at [GStreamer setup for Raspberry Pi 3B+](https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/wiki/GStreamer-setup-for-Raspberry-Pi-3B)

# Video Outline
# Challenges
# Lessons Learnt
# References
