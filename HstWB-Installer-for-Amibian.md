HstWB Installer supports Amibian v1.5 and v1.4.1001 and comes with a launcher menu to simplify Amibian usage and installation of HstWB Installer images.

## Prerequisites

HstWB Installer for Amibian has following prerequisites:
- Internet connection: Wired or WiFi configured with ```wifi``` command.

## Optional preparation

Amibian doesn't come with any prepared emulator configurations or Amiga hard drives. HstWB Installer for Amibian can  install HstWB Installer image to simplify such installation and this requires preparing a FAT32 formatted USB stick with Amiga OS and Kickstart files.

This is optional and is only required for installation of new emulator configurations or Amiga hard drives using prebuild HstWB Installer images.

Download and prepare USB self install to install HstWB Installer image
1. Download [USB self install](https://hstwb.firstrealize.com/releases/hstwb-installer_1.4.2/usb_self_install.zip).
2. Unzip to root of a FAT32 formatted USB stick.
3. Copy Amiga OS and Kickstart files to USB stick:
   1. Automatically using Cloanto Amiga Forever:
      1. Insert Cloanto Amiga Forever cd/dvd-rom or mount iso.
      2. Windows: Double-click "hstwb_image_setup.cmd" in Windows Explorer.
      3. macOS: Double-click "hstwb_image_setup.command" in macOS Finder.
      4. Ubuntu: Double-click "HstWB Image Setup" in Ubuntu Files.
      5. Linux: Type "./hstwb_image_setup.sh" and press enter in terminal. 
   2. Manually:
      1. Copy Amiga OS 3.9 iso, Amiga OS 3.1.4 or 3.1 adf files to "amigaos" directory on USB stick.
      2. Copy Kickstart roms to "kickstart" directory on USB stick. **Kickstart 3.1.4 or 3.1 is required for Amiga emulators as HstWB Installer uses A1200 configurations to run HstWB Installer. Kickstart 1.3 and others required for WHDLoad should also be copied for automated inatallation.**
4. Insert USB stick in Raspberry Pi before starting installation of HstWB Installer for Amibian.

## Installation

From Amibian console HstWB Installer can be installed with following steps:
1. Change directory to home directory:
```
cd ~
```
2. Download HstWB Installer with git clone command:
```
git clone https://github.com/henrikstengaard/hstwb-installer.git
```
3. Install HstWB Installer with command:
```
./hstwb-installer/launcher/amibian/install.sh
```

Follow the dialog messages to complete installation of HstWB Installer for Amibian.

## Usage

Start HstWB Installer for Amibian by type ```hstwb``` and press enter in shell. This will show a dialog menu with options to run emulator, setup Amibian and HstWB Installer.

## Updating

HstWB Installer for Amibian can be updated to latest version with following steps:
1. Start HstWB Installer for Amibian by type ```hstwb``` and press enter in shell.
2. Select 'Update'.

## FAQ

**Q: I selected 'No' to go through first time use steps. How can I go through those steps again?**
A: Start HstWB Installer for Amibian and select 'Setup', 'HstWB Installer' and 'First Time Use'.

**Q: When running Amiga emulator HstWB Installer image doesn't detect any Amiga OS iso or adf files?**
A: Amiga OS iso and adf files are installed from attached FAT32 USB device with HstWB self install files and HstWB self install mountpoint needs to be updated prior to manually starting HstWB Installer image in Amiga emulator. Try following steps to update HstWB self install mountpoint:
1. Quit Amiga emulator, if it's running by pressing F12 and click 'Quit' button.
2. Start HstWB Installer for Amibian.
3. Select 'Setup', 'HstWB Installer' and 'Find HstWB Self Install'. This should show a successful message about mountpoint has been updated.
4. Select 'Run Amiga emulator' to start Amiga emulator.
5. Press F12 and double click on 'hstwb-installer-020-jit' configuration to start HstWB Installer image.
4. 