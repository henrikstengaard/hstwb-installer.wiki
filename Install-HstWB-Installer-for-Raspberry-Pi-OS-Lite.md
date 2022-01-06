Installation of HstWB Installer has been tested with following Raspberry OS Lite releases and Raspberry Pi models:
- Raspberry Pi OS Lite release date October 30th 2021:
  - Raspberry Pi 400 tested january 6th 2022.
  - Raspberry Pi 4 tested january 6th 2022.

## Prerequisites

HstWB Installer for Raspberry Pi OS Lite has following prerequisites:

- Raspberry Pi 400, 4 or 3 running with Raspberry Pi OS Lite.
- Internet connection: Wired or WiFi.

See [Install Raspberry Pi OS](Install-Raspberry-Pi-OS) for steps to install Raspberry Pi OS.

## Login

Raspberry Pi Lite is configured with a default user `pi`.

Login to Raspberry Pi OS with following steps:
1. Enter username `pi`
2. Enter password `raspberry`.

It's recommended to change the default password for security reasons with following steps:
1. Type `passwd` and press enter.
2. Enter current password and press enter.
3. Enter new password and press enter.
4. Enter new password again and press enter.

## Network

Configure network LAN or WiFi connection to install updates and HstWB Installer.

### LAN

Configure LAN by connecting ethernet cable and Raspberry Pi will automatically get an ip-address from local network DHCP server.

### WiFi

Configure WiFi with following steps:
1. Run `sudo raspi-config`.
2. Select `1 System Options`.
3. Select `S1 Wireless LAN`.
4. Select the contry where the Raspberry Pi is located.
5. Enter SID.
6. Enter password.
7. Exit raspi-config by pressing ESC key.

WiFi connection should be ready to use right after configuring it.

### Test internet connection

Verify internet connection with following command:
```
ping www.google.com
```

Ping output should look like this, when internet connection is working:
```
PING www.google.com (142.250.186.68) 56(84) bytes of data.
64 bytes from fra24s05-in-f4.1e100.net (142.250.186.68): icmp_seq=1 ttl=114 time=15.1 ms
64 bytes from fra24s05-in-f4.1e100.net (142.250.186.68): icmp_seq=2 ttl=114 time=14.7 ms
64 bytes from fra24s05-in-f4.1e100.net (142.250.186.68): icmp_seq=3 ttl=114 time=15.1 ms
64 bytes from fra24s05-in-f4.1e100.net (142.250.186.68): icmp_seq=4 ttl=114 time=14.9 ms
```

Press `CTRL + C` to stop pinging.

## Update Raspberry Pi OS Software Configuration Tool

Update Raspberry Pi OS Software Configuration Tool to latest version with following steps:
1. Run `sudo raspi-config`.
2. Select `8 Update`.
   - Wait a few minutes for updates to be downloaded and installed.
3. Exit raspi-config by pressing ESC key.

## Update package lists

To installing software on Raspberry Pi OS it's recommended to download the latest package lists from the repositories and "updates" them to get information on the newest versions of packages and their dependencies.

Update package lists with following command:
1. Run `sudo apt-get update`.

## Install HstWB Installer

Start installation of HstWB Installer with following steps:
1. Install git with command:
```
sudo apt-get --assume-yes install git
```
2. Change directory to home directory with command:
```
cd ~
```
3. Download HstWB Installer with git clone command:
```
git clone https://www.github.com/henrikstengaard/hstwb-installer.git
```
4. Install HstWB Installer with command:
```
./hstwb-installer/launcher/raspberry-pi/install.sh
```

This will install HstWB Installer and go through following steps:
1. Select `Yes` to install HstWB Installer.
2. Select `Yes` to change Raspberry Pi OS boot to use HstWB Installer.
   - This will enable auto-start of Amiga emulator on boot.
3. Select `Yes` to patch boot services.
   - This will improve boot speed.
4. Select `Yes` to enable autologin.
   - This will useful remove the need to login, when Raspberry Pi OS is booted.
   - This also helps to auto-start Amiga emulator.
5. Select `Yes` to delay network at boot.
   - This will improve boot speed.
6. Select `Yes` to install and patch usbmount.
   - This will enable automount of USB FAT32 formatted devices, when attached to Raspberry Pi and are accessible from /media/usb0, /media/usb1, and so on for each device and partition.
7. Select `Yes` to force 1080p HDMI resolution, if Raspberry Pi model is 4 / 400 and 4K displays are used.
   - This will improve performance of Amiga emulators as 4K HDMI resolutions causes slow downs in Amiga emulators.
8. Select `Yes` to install SDL2 KMSDRM from source code.
   - This will required for compiling Amiberry and will download, compile and install SDL2 KMSDRM.
   - Wait 10-30 minutes depending on Raspberry Pi model for SDL2 and related libraries to be compiled and installed.
9. Select `Yes` to install Amiberry from source code.
   - This will required for running Amiberry Amiga emulator and will download, compile and install Amiberry.
   1. Select `Stable (master)` Amiberry branch.
   2. Select `Latest version` of Amiberry.
   3. Select Raspberry Pi model matching your Raspberry Pi: 4 / 400, 3 (B+), 2, 1 / Zero.
   4. Select `SDL2` SDL2 target.
   - Wait 10-30 minutes depending on Raspberry Pi model for Amiberry to be compiled and installed.
10. Select `Yes` to reboot and go through first time use steps.

HstWB Installer is now installed and ready to use.

If something went wrong during install, installation can always be started again.

Continue with [First time use for Raspberry Pi OS](First-time-use-for-Raspberry-Pi-OS) for steps to configure Kickstart roms for Amiga emulators and install HstWB Installer image.

## Updating

HstWB Installer can be updated to latest version with following steps:
1. Start HstWB Installer. See [First time use for Raspberry Pi OS](First-time-use-for-Raspberry-Pi-OS).
2. Select 'Update' to update HstWB Installer to latest version.

HstWB Installer will restart itself after updating is complete.

## Uninstall

From shell HstWB Installer can be uninstalled with following steps:
1. Change directory to home directory with command:
```
cd ~
```
2. Uninstall HstWB Installer with command:
```
./hstwb-installer/launcher/amibian/uninstall.sh
```

When uninstalled it should show a dialog with successfully uninstall of HstWB Installer.