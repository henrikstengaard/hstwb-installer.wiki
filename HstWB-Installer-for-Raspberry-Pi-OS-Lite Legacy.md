HstWB Installer supports Raspberry Pi OS Lite and comes with a launcher menu to simplify Amiga emulation and installation of HstWB Installer images.

## Requirements

HstWB Installer for Raspberry Pi OS Lite has following requirements:

* Raspberry Pi 400, 4 or 3 running with Raspberry Pi OS Lite.

See [Install Raspberry Pi OS](Install-Raspberry-Pi-OS) for steps to install Raspberry Pi OS.

## Login

Login to Raspberry Pi OS with following steps:
1. Enter username `pi`
2. Enter password `raspberry`.

It's recommended to change the default password for security reasons with following steps:
1. 

## Network

Configure network LAN or WiFi connection to install updates and HstWB Installer.

### LAN

Configure LAN by connecting ethernet cable.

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

## Update Raspberry Pi OS

Update Raspberry Pi OS to latest version with following steps:
1. Run `sudo raspi-config`.
2. Select `8 Update`.
   - Wait a few minutes for updates to be downloaded and installed.
3. Exit raspi-config by pressing ESC key.

## Configure GL Driver

Configure Raspberry Pi OS to use Fake KMS GL Driver with following steps:
1. Run `sudo raspi-config`.
2. Select `6 Advanced Options`.
3. Select `A2 GL Driver`.
   - First time this is selected Raspberry Pi OS will install GL drivers before they can be selected.
4. Select `G2 GL (Fake KMS)`.
5. Exit raspi-config by pressing ESC key.
6. Reboot Raspberry Pi by typing `sudo reboot`.

## Install HstWB Installer

Install HstWB Installer with following steps:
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

Follow installation messages to complete installation.

Installation can always be started again, if needed.

## First time use

### Install SDL2 KMSDRM

Select Yes to Install SDL2 KMSDRM

Wait 10-30 minutes depending on Raspberry Pi model for SDL2 and related libraries to be compiled and installed.

### Install Amiberry from source

Choose to install Amiberry from source

1. Select `Stable (master)` branch.
2. Select `Latest version`.
3. Select Raspberry Pi model that matches your Raspberry Pi.
4. Select `SDL2 + DispmanX (Best performance, Raspberry Pi platforms only)`.

Wait 10-30 minutes depending on Raspberry Pi model for Amiberry to be compiled and installed.

## FAQ

**Question: ClassicWB shows vertical lines in every icon. How can this be fixed?**

Answer: Amiberry running with JIT enabled can cause side-effects with components enabled in ClassicWB. From Workbench try opening Run, Settings, Components, FBlit FText and select Disable. Wait 10 seconds and reboot (Run, System, Reboot). The vertical lines in icons should disappear.