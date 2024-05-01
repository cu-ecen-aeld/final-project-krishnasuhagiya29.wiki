
# Overview
The project, titled "Speed Limit Assist," aims to develop a prototype system to help drivers maintain appropriate speeds on highways. It utilizes the pytesseract which is an open-sorce Python wrapper for Tesseract OCR (Optical Character Recognition) engine to process static PNG images on a server Raspberry Pi and Python Imaging Library (PIL) to extract speed data from the sign board. This data is then sent over a socket to the client Raspberry Pi. The client Raspberry Pi receives the speed data, which, combined with the position of a switch, is used to notify the driver. A warning message is displayed if the speed limit is exceeded or if the speed is significantly lower than the limit. There are also LED indicators for further assistance.

# Contribution
* Developed a python script to take 4 different speed limit board PNG images as inputs, extract speed limit number from them and call the server application every 10 seconds.
* Developed a server application to send the extracted speed number to the client over the socket.
* Additional activities: Enabled and verified the gstreamer in a client-server setup with two Raspberry Pi's. More information is available at [GStreamer setup for Raspberry Pi 3B+](https://github.com/cu-ecen-aeld/final-project-krishnasuhagiya29/wiki/GStreamer-setup-for-Raspberry-Pi-3B)

# Video Outline
The demo video is available at 

The demo video demonstrates:
* The python script implementation using pytesseract and PIL (Python Imaging Library)
    * pytesseract is a Python wrapper for Tesseract OCR, which is an open-source optical character recognition engine. It allows us to extract text from images using Tesseract OCR directly from the Python code.
    * The Python Imaging Library (PIL) is a library for opening, manipulating, and saving many different image file formats. It provides a wide range of image processing capabilities, including resizing, cropping, rotating, filtering, and more.
* The server application implementation
* How to run the project demo with the above implementation and the [client](https://github.com/cu-ecen-aeld/final-project-Suhas-Reddy-S/wiki/Suhas-Srinivasa-Reddys's-Contribution-to-Speed-Limit-Assist) implementation

# Challenges
* Switch to using the OCR due to time crunch as enabling the gstreamer option took longer than expected. 
    * autovideosink (sink to the screen) option was not fully functional due to some missing display related configuration. Could have explored more about filesink (sink to the file) option

# Lessons Learnt
* Explored a video streaming platform like gstreamer
* Explored and understood how the OCR engine can be used to extract the data from the images

# References
* https://github.com/h/pytesseract