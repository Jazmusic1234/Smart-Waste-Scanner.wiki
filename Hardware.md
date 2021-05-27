# Hardware

## Overview
The camera module and Raspberry Pi capture a livestream which is then embedded on the website. This website is displayed on an old tablet so that kids can interact with the website and click on buttons.

## What you'll need:
* A Raspberry Pi 3
* A Raspberry Pi camera module
* An old tablet/iPad

## Setup
### [Setting Up Your Raspberry Pi with a Static IP Address](https://www.electrondust.com/2017/11/25/setting-raspberry-pi-wifi-static-ip-raspbian-stretch-lite/)

### [Connecting An Old Tablet/iPad to Your Raspberry Pi](https://raspberrytips.com/ipad-as-raspberry-pi-monitor/)

### [Getting Started with Raspberry Pi Camera Module](https://projects.raspberrypi.org/en/projects/getting-started-with-picamera)

## How to Run
Download or install [Python3](https://realpython.com/installing-python/).

Clone this repository to your local workspace.

`git clone https://github.com/Jazmusic1234/Smart-Waste-Scanner.git`

Change directory into the source folder.

`cd Smart-Waste-Scanner/source`

Run the live-stream.py program.

`python3 live-stream.py`

Go to the Smart Waste Scanner [website](https://jazmusic1234.github.io/Smart-Waste-Scanner/source/index.html) and navigate to the Scan page to see the video.
