# OneInchEye Quick Start Guide

This quick start guide will help you set up and start using your OneInchEye camera board for Raspberry Pi Compute Module 4. Please follow the steps outlined below to set up and start using your camera board.

## 1. Verify Compatibility

Make sure your Raspberry Pi Compute Module 4 board has a 22-pin FPC connector with the same pinout as the Raspberry Pi Compute Module 4 IO Board.

## 2. Assemble the Hardware

1. Attach the OneInchEye camera board to the Raspberry Pi Compute Module 4 board using the 22-pin FPC connector. The FPC contact should face up rather then down. [FPC Guide](https://github.com/will127534/OneInchEye/wiki/How-to-connect-the-FPC-connector)
2. Ensure that the camera board is securely connected and that the pins are properly aligned.

## 3. Set Up the Operating System

1. Download and flash the latest compatible Raspberry Pi OS for your Compute Module 4 board.
2. Insert the microSD card (with the flashed OS) into your Raspberry Pi Compute Module 4 board.

## 4. Power Up the Raspberry Pi

1. Connect your Raspberry Pi Compute Module 4 board to a power source and boot up the operating system.

# Compile and Install the Camera Driver

1. Clone the Raspberry Pi Linux kernel repository and switch to the rpi-6.1.y branch.  
`git clone --depth=1 --branch rpi-6.1.y https://github.com/raspberrypi/linux`

2. Change the current directory to the linux folder.  
`cd linux`

3. The patch done on a specific commit, so if the driver patch does not apply successfully, fetch the specific commit with the following cmd and check out the fetched commit.  
`git fetch --depth=1 origin 0afb5e98488aed7017b9bf321b575d0177feb7ed`  
`git checkout 0afb5e98488aed7017b9bf321b575d0177feb7ed`  

4. Apply the IMX283 camera driver patch to the kernel source code.  
`curl https://raw.githubusercontent.com/will127534/imx283-v4l2-driver/master/imx283.patch | git apply -v --index`  

5. Configure the kernel for the Raspberry Pi Compute Module 4 board (bcm2711_defconfig).  
`make bcm2711_defconfig`  

6. Compile the kernel image, modules, and device tree binaries using 4 concurrent jobs to speed up the process.  
`make -j4 Image.gz modules dtbs`  

7. Install the compiled kernel modules to the appropriate system directories.  
`sudo make modules_install`  

8. Copy the compiled kernel files.  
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

## 7. Reboot the Raspberry Pi

Run the following command to reboot the Raspberry Pi:

`sudo reboot`

## 8. Test the Camera

Once the Raspberry Pi has rebooted, open a terminal window and run the following command to test the camera:

`libcamera-vid -t 0`
