# Barcode Scanning

## Purpose
The purpose of the barcode scanning is to allow users to identify the packaging of a specific object by scanning a barcode or QR code. This would serve as an alternative identification method to the waste classification feature. A [demo](https://drive.google.com/file/d/1xY4_ThbfzTtnlvdmOFAnm5wz6HRE7Vfv/view?usp=sharing) is linked here to provide a main overview on how the program works. 

## Setup
To run this program, [Python 3](https://www.python.org/downloads/) is needed. Additionally, the following packages are required. 
- [OpenCV](https://pypi.org/project/opencv-python/)
- [Pyzbar](https://pypi.org/project/pyzbar/)
- [Numpy](https://numpy.org/install/)
- [Google Translate](https://pypi.org/project/googletrans/)

To make it easier, you can run the following commands:
```bash
pip3 install cv2
pip3 install pyzbar
pip3 install numpy
```

As for Google Translate, unfortunately, there has been a lot of trouble running the package on Python. Running the following command will help install the package and run it successfully. 
```bash
pip3 install googletrans==3.1.0a0
```

## How to Run
The barcode scanning is a simple python script that can be run locally. It will use the camera installed on your computer. 

To prepare, we will need to clone the repository. To do this, run `git clone https://github.com/Jazmusic1234/Smart-Waste-Scanner.git`

The following steps are to run the script. 

1. To run the barcode scanning script, perform the following command into your terminal.
   ```bash
   py -3 basic.py
   ```

2. After a few seconds, you will notice that the command will be executed as a small window is launched on your computer. 
![popup.PNG](https://github.com/Jazmusic1234/Smart-Waste-Scanner/blob/master/documentation/images/popup.png)
The window simply shows what your computer's camera is seeing. From here, you are now able to scan.

3. Hold an object's barcode directly in front of the camera. Note: make sure you have decent lighting, and the barcode needs to be at a sufficient distance so that the scanner can read the barcode easier. 
![scan_barcode.PNG](https://github.com/Jazmusic1234/Smart-Waste-Scanner/blob/master/documentation/images/scan_barcode.PNG)

4. When successfully scanned, you noticed how a box surrounds the barcode and the encoded data is shown on the screen. This means the scanner was able to successfully identify the barcode.

5. You also notice that in the terminal, information regarding the product has been printed out. Information regarding the product's information is obtained from [Open Food Facts](https://world.openfoodfacts.org/), a free open-source database where food product's and their data are displayed. After the barcode scanner reads the data, an API call is made to obtain the packaging information of the scanned product. 
