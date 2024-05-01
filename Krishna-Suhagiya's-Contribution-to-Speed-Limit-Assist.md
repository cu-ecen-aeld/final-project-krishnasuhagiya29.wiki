
# Overview
The project, titled "Speed Limit Assist," aims to develop a prototype system designed to help drivers maintain appropriate speeds on highways. It utilizes the pytesseract which is an open-sorce Python wrapper for Tesseract OCR (Optical Character Recognition) engine to process static PNG images on a server Raspberry Pi to extract speed data from the sign board. This data is then sent over a socket to the client Raspberry Pi. The client Raspberry Pi receives the speed data, which, combined with the position of a switch, is used to notify the driver. A warning message is displayed if the speed limit is exceeded or if the speed is significantly lower than the limit. There are also LED indicators for further assistance.

# Contribution
# Video Outline
# Challenges
# Lessons Learnt
# References
