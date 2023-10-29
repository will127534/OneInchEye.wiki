# OneInchEye Quick Start Guide

This quick start guide will help you set up and start using your OneInchEye camera board for Raspberry Pi Compute Module 4. Please follow the steps outlined below to set up and start using your camera board.

## 1. Verify Compatibility

Make sure your Raspberry Pi Compute Module 4 board has a 22-pin FPC connector with the same pinout as the Raspberry Pi Compute Module 4 IO Board's CAM1 port.

## 2. Assemble the Hardware

1. Attach the OneInchEye camera board to the Raspberry Pi Compute Module 4 board using the 22-pin FPC connector to CAM1 connector. The FPC contact should face up rather then down. [FPC Guide](https://github.com/will127534/OneInchEye/wiki/How-to-connect-the-FPC-connector)
2. Ensure that the camera board is securely connected and that the pins are properly aligned.

## 3. Set Up the Operating System

1. Download and flash the latest 64bit Raspberry Pi OS for your Compute Module 4 board.
2. Insert the microSD card (with the flashed OS) into your Raspberry Pi Compute Module 4 board.

## 4. Power Up the Raspberry Pi

1. Connect your Raspberry Pi Compute Module 4 board to a power source and boot up the operating system.

# Compile and Install the Camera Driver
## 5. Setting Up the Tools

First, install the necessary tools (`linux-headers`, `dkms`, and `git`):

```bash 
sudo apt install linux-headers dkms git
```

## 6. Fetching the Source Code, Compiling and Installing the Kernel Driver

Clone the repository to your local pi and navigate to the cloned directory:

```bash
git clone https://github.com/will127534/imx283-v4l2-driver.git
cd imx283-v4l2-driver/
```

To compile and install the kernel driver, execute the provided installation script:

```bash 
sudo ./setup.sh
```

## 7. Updating the Boot Configuration

Edit the boot configuration file using the following command:

```bash
sudo nano /boot/config.txt
```

In the opened editor, locate the line containing `camera_auto_detect` and change its value to `0`. Then, add the line `dtoverlay=imx283`. So, it will look like this:

```
camera_auto_detect=0
dtoverlay=imx283
```

After making these changes, save the file and exit the editor.

Remember to reboot your system for the changes to take effect.


## 8. Compile Libcamera
We also need to recompile Libcamera and Libcamera-apps so that they recognize the IMX283 sensor. The following steps are similar to the [Libcamera Compile Guide](https://www.raspberrypi.com/documentation/computers/camera_software.html#building-libcamera-and-libcamera-apps), but the repository is changed to a forked version that supports IMX283 (https://github.com/will127534/libcamera).

First, install the required dependencies:  

`sudo apt install -y libcamera-dev libepoxy-dev libjpeg-dev libtiff5-dev`  
`sudo apt install -y libboost-dev libyaml-dev`  
`sudo apt install -y libgnutls28-dev openssl libtiff5-dev`  
`sudo apt install -y qtbase5-dev libqt5core5a libqt5gui5 libqt5widgets5`  
`sudo apt install -y meson`  
`sudo apt install -y cmake`  
`sudo apt install -y libgnutls28-dev openssl libtiff5-dev pybind11-dev`
`sudo apt install -y libglib2.0-dev libgstreamer-plugins-base1.0-dev`  

`sudo pip3 install pyyaml ply`  
`sudo pip3 install --upgrade meson`  

For Bookworm, pip won't work so we installed by apt:  
`sudo apt-get install python3-yaml `


Next, clone the forked Libcamera repository and compile it:  

`cd ~`  
`git clone https://github.com/will127534/libcamera.git`  
`cd libcamera`  
`meson build --buildtype=release -Dpipelines=raspberrypi -Dipas=raspberrypi -Dv4l2=true -Dgstreamer=enabled -Dtest=false -Dlc-compliance=disabled -Dcam=disabled -Dqcam=enabled -Ddocumentation=disabled`  
`ninja -C build`  
`sudo ninja -C build install`  

Finally, compile the libcamera-apps:  

`sudo apt install -y cmake libboost-program-options-dev libdrm-dev libexif-dev`  
`cd ~`  
`git clone https://github.com/raspberrypi/libcamera-apps.git`  
`cd libcamera-apps`  
`git checkout 8c94e5703e4bd0cf4ba1fa7f8c16c0dab421e235`  
`mkdir build`  
`cd build`  
`cmake .. -DENABLE_DRM=1 -DENABLE_X11=1 -DENABLE_QT=1 -DENABLE_OPENCV=0 -DENABLE_TFLITE=0`  
`make -j4`  
`sudo make install`  
`sudo ldconfig `  

## 9. Reboot the Raspberry Pi

Run the following command to reboot the Raspberry Pi:

`sudo reboot`

## 10. Test the Camera

Once the Raspberry Pi has rebooted, open a terminal window and run the following command to test the camera:

`libcamera-vid -t 0`
