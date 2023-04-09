# OneInchEye Quick Start Guide

This quick start guide will help you set up and start using your OneInchEye camera board for Raspberry Pi Compute Module 4. Please follow the steps outlined below to set up and start using your camera board.

## 1. Verify Compatibility

Make sure your Raspberry Pi Compute Module 4 board has a 22-pin FPC connector with the same pinout as the Raspberry Pi Compute Module 4 IO Board's CAM1 port.

## 2. Assemble the Hardware

1. Attach the OneInchEye camera board to the Raspberry Pi Compute Module 4 board using the 22-pin FPC connector. The FPC contact should face up rather then down. [FPC Guide](https://github.com/will127534/OneInchEye/wiki/How-to-connect-the-FPC-connector)
2. Ensure that the camera board is securely connected and that the pins are properly aligned.

## 3. Set Up the Operating System

1. Download and flash the latest 64bit Raspberry Pi OS for your Compute Module 4 board.
2. Insert the microSD card (with the flashed OS) into your Raspberry Pi Compute Module 4 board.

## 4. Power Up the Raspberry Pi

1. Connect your Raspberry Pi Compute Module 4 board to a power source and boot up the operating system.

# Compile and Install the Camera Driver

The following steps are almost the same as [RPI Linux Compile Guide](https://www.raspberrypi.com/documentation/computers/linux_kernel.html#building-the-kernel), the only difference is here we need to apply a patch to the kernel before bcm2711_defconfig.

1. Install necessory tools to build kernel.  
`sudo apt install git bc bison flex libssl-dev make`  

2. Clone the Raspberry Pi Linux kernel repository and switch to the rpi-6.1.y branch.  
`git clone --depth=1 --branch rpi-6.1.y https://github.com/raspberrypi/linux`  

3. Change the current directory to the linux folder.  
`cd linux`  

4. The patch done on a specific commit, so if the driver patch does not apply successfully, fetch the specific commit with the following cmd and check out the fetched commit.  
`git fetch --depth=1 origin 0afb5e98488aed7017b9bf321b575d0177feb7ed`  
`git checkout 0afb5e98488aed7017b9bf321b575d0177feb7ed`  

5. Apply the IMX283 camera driver patch to the kernel source code.  
`curl https://raw.githubusercontent.com/will127534/imx283-v4l2-driver/master/imx283.patch | git apply -v --index`  

6. Configure the kernel for the Raspberry Pi Compute Module 4 board (bcm2711_defconfig).  
`KERNEL=kernel8`  
`make bcm2711_defconfig`  

7. Compile the kernel image, modules, and device tree binaries using 4 concurrent jobs to speed up the process.  
`make -j4 Image.gz modules dtbs`  

8. Install the compiled kernel modules to the appropriate system directories.  
`sudo make modules_install`  

9. Copy the compiled kernel files.  
`sudo cp arch/arm64/boot/dts/broadcom/*.dtb /boot/`  
`sudo cp arch/arm64/boot/dts/overlays/*.dtb* /boot/overlays/`  
`sudo cp arch/arm64/boot/dts/overlays/README /boot/overlays/`  
`sudo cp arch/arm64/boot/Image.gz /boot/$KERNEL.img`  


## 6. Update the Boot Configuration

Run the following command to edit the boot configuration file:

`sudo nano /boot/config.txt`

Locate the line containing camera_auto_detect and change its value to 0. And add the line `dtoverlay=imx283` so it looks like this:

```
camera_auto_detect=0
dtoverlay=imx283
```

Save the changes and exit the editor.


## 7. Compile Libcamera
We also need to recompile Libcamera and Libcamera-apps so that they recognize the IMX283 sensor. The following steps are similar to the [Libcamera Compile Guide](https://www.raspberrypi.com/documentation/computers/camera_software.html#building-libcamera-and-libcamera-apps), but the repository is changed to a forked version that supports IMX283 (https://github.com/will127534/libcamera).

First, install the required dependencies:  

`sudo apt install -y libcamera-dev libepoxy-dev libjpeg-dev libtiff5-dev`  
`sudo apt install -y libboost-dev`  
`sudo apt install -y libgnutls28-dev openssl libtiff5-dev`  
`sudo apt install -y qtbase5-dev libqt5core5a libqt5gui5 libqt5widgets5`  
`sudo apt install -y meson`  
`sudo apt install -y cmake`  
`sudo pip3 install pyyaml ply`  
`sudo pip3 install --upgrade meson`  
`sudo apt install -y libglib2.0-dev libgstreamer-plugins-base1.0-dev`  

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
`mkdir build`  
`cd build`  
`cmake .. -DENABLE_DRM=1 -DENABLE_X11=1 -DENABLE_QT=1 -DENABLE_OPENCV=0 -DENABLE_TFLITE=0`  
`make -j4`  
`sudo make install`  
`sudo ldconfig `  

## 8. Reboot the Raspberry Pi

Run the following command to reboot the Raspberry Pi:

`sudo reboot`

## 9. Test the Camera

Once the Raspberry Pi has rebooted, open a terminal window and run the following command to test the camera:

`libcamera-vid -t 0`
