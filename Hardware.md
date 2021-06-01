# Hardware

## Overview
The camera module and Raspberry Pi capture a livestream which is then embedded on the website. This website is displayed on an old tablet so that kids can interact with the website and click on buttons.

## What you'll need:
* A Raspberry Pi 3
* A Raspberry Pi camera module
* An old tablet/iPad
* Empty cardboard box

## Setup
1. Connect the power cable and ethernet cable to your Raspberry Pi.

2. [Set Up Your Raspberry Pi with a Static IP Address](https://www.electrondust.com/2017/11/25/setting-raspberry-pi-wifi-static-ip-raspbian-stretch-lite/)

3. [Connect An Old Tablet/iPad to Your Raspberry Pi](https://raspberrytips.com/ipad-as-raspberry-pi-monitor/)
![Pi to Tablet](https://github.com/Jazmusic1234/Smart-Waste-Scanner/blob/master/documentation/project_specs/images/Pi_to_tablet.jpg)

4. [Getting Started with Raspberry Pi Camera Module](https://projects.raspberrypi.org/en/projects/getting-started-with-picamera)

And to house the components of the project, you take an empty box and cut a door in the back so you can place the Raspberry Pi inside. Then, cut a window in the front to put the camera ribbon through and pin the camera in place. Lastly, cut a slightly diagonal slit in the top of the box for your tablet to sit in. Click [here](https://drive.google.com/drive/folders/1GVg3Qad5ST9IKaczTUfZ8sCfGE-YpYmm?usp=sharing) to see what the finished product looks like.

[Demo video](https://drive.google.com/file/d/1ZGm2u_wvHuNqAMaxdvSKl3YfWqtGQKhX/view?usp=sharing)

## How to Run
Download or install [Python3](https://realpython.com/installing-python/).

Clone this repository to your local workspace on the Pi.

`git clone https://github.com/Jazmusic1234/Smart-Waste-Scanner.git`

Change directory into the source folder.

`cd Smart-Waste-Scanner/source`

Run the server2.py program.

`python3 server2.py`

Go to the Smart Waste Scanner [website](https://jazmusic1234.github.io/Smart-Waste-Scanner/source/index.html) and navigate to the Scan page to see the video.
