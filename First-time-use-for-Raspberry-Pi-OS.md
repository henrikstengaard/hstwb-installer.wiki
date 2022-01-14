First time use steps for Raspberry Pi OS will help configure Amiga emulators and install HstWB Installer image as HstWB Installer doesn't come with any Amiga OS or Kickstart roms files.

This requires preparing a FAT32 formatted USB stick with Amiga OS and Kickstart files and can be done before continuing first time use steps.

## Preparation of USB self install files

Download and prepare USB self install files with following steps:
1. Download USB self install files from https://hstwb.firstrealize.com/download.

[<img src="screenshots/hstwb_installer_download.png" width="50%" alt="HstWB Installer download" />](screenshots/hstwb_installer_download.png)

2. Unzip to root of a FAT32 formatted USB stick (or any FAT32 formatted USB device: Harddisk, SSD).

[<img src="screenshots/hstwb_self_install_root.png" width="50%" alt="HstWB Self Install root" />](screenshots/hstwb_self_install_root.png)

3. Amiga OS and Kickstart files are required, see [Prepare Amiga OS and Kickstart](#Prepare-Amiga-OS-and-Kickstart) about how which Amiga OS and Kickstart to copy to USB stick.
   - **Kickstart 3.2, 3.1.4 or 3.1 for A1200 is required by Amiga emulators as HstWB Installer for Raspberry Pi uses A1200 configurations to run HstWB Installer image.**
4. For installation of WHDLoad games, demos and magazines, see [Prepare WHDLoad Packs](#Prepare-WHDLoad-Packs) about how to download and prepare WHDLoad packs on USB stick.

When ready, insert USB stick in Raspberry Pi before starting first time use steps.

## First time use steps

Go through first time use with following steps:
1. Select `Yes` to go through first time steps.

[<img src="screenshots/hstwb-installer_rpi_first_time_use_1_install.png" width="50%" alt="First time use steps" />](screenshots/hstwb-installer_rpi_first_time_use_1_install.png)

2. A success dialog should be displayed with a message that Kickstart 3.2.1, 3.2, 3.1.4 or 3.1 A1200 rom was successfully installed in kickstarts directory.
   - HstWB Installer will only install highest Kickstart rom version, if multiple Kickstart rom versions for A1200 are copied to `kickstart` directory on USB stick.

[<img src="screenshots/hstwb-installer_rpi_first_time_use_2_kickstart.png" width="50%" alt="Kickstart rom installed" />](screenshots/hstwb-installer_rpi_first_time_use_2_kickstart.png)

   - If HstWB Self Install was not found:
     1. Check FAT32 formatted USB stick with HstWB self install files is inserted in Raspberry Pi.
     2. Select `Yes` and press enter to retry find HstWB Self Install.
     3. If retry still doesn't find HstWB self install, See [manual mount FAT32 devices](#Manual-mount-FAT32-devices) below.
2. Select `Yes` to download and install latest HstWB Installer UAE4ARM image.

[<img src="screenshots/hstwb-installer_rpi_first_time_use_3_install_image.png" width="50%" alt="Install HstWB Installer image" />](screenshots/hstwb-installer_rpi_first_time_use_3_install_image.png)

   - Wait 5-10 minutes depending on internet connection to download image and installation of HstWB Installer UAE4ARM image.
3. A success dialog should be displayed with a message about latest HstWB Installer UAE4ARM image was successfully installed.

[<img src="screenshots/hstwb-installer_rpi_first_time_use_4_image_installed.png" width="50%" alt="HstWB Installer image installed" />](screenshots/hstwb-installer_rpi_first_time_use_4_image_installed.png)

Amiga emulators and HstWB Installer image is now installed and ready to use.

If something went wrong, first time use can always be started again.

First time use will start Amiga emulator when rebooted after installing HstWB Installer.

## Manual start of first time use

First time use steps can be started manually with following steps:
1. Type `hstwb` and press enter to start HstWB Installer.

[<img src="screenshots/hstwb_rpi_1_run_hstwb.png" width="50%" alt="Run HstWB" />](screenshots/hstwb_rpi_1_run_hstwb.png)

2. Select `Setup` and press enter.

[<img src="screenshots/hstwb_rpi_2_hstwb_main_menu.png" width="50%" alt="HstWB main menu" />](screenshots/hstwb_rpi_2_hstwb_main_menu.png)

3. Select `HstWB Installer` and press enter.

[<img src="screenshots/hstwb_rpi_3_hstwb_setup_menu.png" width="50%" alt="HstWB Installer menu" />](screenshots/hstwb_rpi_3_hstwb_setup_menu.png)

4. Select `First Time Use` and press enter.

[<img src="screenshots/hstwb_rpi_4_hstwb_installer_menu.png" width="50%" alt="HstWB Installer menu" />](screenshots/hstwb_rpi_4_hstwb_installer_menu.png)

See [first time use steps](#First-time-use-steps) to go through steps.

## Start building HstWB Installer image

Start building HstWB Installer image with following steps:
1. Type `hstwb` and press enter to start HstWB Installer.

[<img src="screenshots/hstwb_rpi_1_run_hstwb.png" width="50%" alt="Run HstWB" />](screenshots/hstwb_rpi_1_run_hstwb.png)

2. Select `Setup` and press enter.

[<img src="screenshots/hstwb_rpi_2_hstwb_main_menu.png" width="50%" alt="HstWB main menu" />](screenshots/hstwb_rpi_2_hstwb_main_menu.png)

3. Select `HstWB Installer` and press enter.

[<img src="screenshots/hstwb_rpi_3_hstwb_setup_menu.png" width="50%" alt="HstWB Installer menu" />](screenshots/hstwb_rpi_3_hstwb_setup_menu.png)

4. Select `Run Amiga emulator for HstWB Installer image`.

5. Select configurations in Amiga emulator.

6. Double-click `hstwb-build-030-jit.uae` to start building HstWB Installer image.

## Manual mount FAT32 devices

Start building HstWB Installer image with following steps:
1. Type `hstwb` and press enter to start HstWB Installer.

[<img src="screenshots/hstwb_rpi_1_run_hstwb.png" width="50%" alt="Run HstWB" />](screenshots/hstwb_rpi_1_run_hstwb.png)

2. Select `System` and press enter.

[<img src="screenshots/hstwb_rpi_2_hstwb_main_menu.png" width="50%" alt="HstWB main menu" />](screenshots/hstwb_rpi_2_hstwb_main_menu.png)

3. Select `Mount FAT32 devices` and press enter.
4. Select `Yes` and press enter to mount FAT32 devices.
5. A list of FAT32 devices and their mountpoints should now contain the attached FAT32 formatted USB device with matching size.
6. Repeat [manual start of first time use](#Manual-start-of-first-time-use), if HstWB Self install was not found.