First time use steps for Raspberry Pi OS will help configure Amiga emulators and install HstWB Installer image as HstWB Installer doesn't come with any Amiga OS or Kickstart roms files.

This requires preparing a FAT32 formatted USB stick with Amiga OS and Kickstart files and can be done before continuing first time use steps.

## Preparation

Download and prepare USB self install files with following steps:
1. Download USB self install files from https://hstwb.firstrealize.com/download.

[<img src="screenshots/hstwb_installer_download.png" width="50%" alt="HstWB Installer download" />](screenshots/hstwb_installer_download.png)

2. Unzip to root of a FAT32 formatted USB stick (or any FAT32 formatted USB device: Harddisk, SSD).

[<img src="screenshots/hstwb_self_install_root.png" width="50%" alt="HstWB Self Install root" />](screenshots/hstwb_self_install_root.png)

3. Copy Amiga OS and Kickstart files to USB stick:
   1. Automatically using Cloanto Amiga Forever:
      - **Cloanto Amiga Forever only contains Amiga OS 3.1 adf files, Kickstart 3.1 rom for A1200 and kickstart roms for running WHDLoad!**
      1. Insert Cloanto Amiga Forever cd/dvd-rom or mount iso.
      2. Windows: Double-click "hstwb_image_setup.cmd" in Windows Explorer.
      3. macOS: Double-click "hstwb_image_setup.command" in macOS Finder.
      4. Ubuntu: Double-click "HstWB Image Setup" in Ubuntu Files.
      5. Linux: Type "./hstwb_image_setup.sh" and press enter in terminal. 
   2. Manually:
      - **For optimal Amiga OS installation, don't copy files for all Amiga OS'es. Only copy files for one Amiga OS to install!**
      - Amiga OS 3.9:
        - Copy Amiga OS 3.9 iso and Boing Bag update lha files to `amigaos`, `amiga-os-3.9` directory on USB stick for Amiga OS 3.9 installation. **Amiga OS 3.9 iso file must have filename `AmigaOS3.9.iso`.**
        - Optionally copy Amiga OS 3.9 Boing Bag 1 update lha file to `amigaos`, `amiga-os-3.9` directory on USB stick for Amiga OS 3.9 Boing Bag 1 update installation together with Amiga OS 3.9 installation. **Amiga OS 3.9 Boing Bag 1 update lha file must have filename `BoingBag39-1.lha`.**
        - Optionally copy Amiga OS 3.9 Boing Bag 2 update lha file to `amigaos`, `amiga-os-3.9` directory on USB stick for Amiga OS 3.9 Boing Bag 2 update installation together with Amiga OS 3.9 installation. **Amiga OS 3.9 Boing Bag 2 update lha file must have filename `BoingBag39-2.lha`.**
        - **Don't copy Kickstart 3.2.1, 3.2, 3.1.4 roms to USB stick for Amiga OS 3.1 installation.**
        
        [<img src="screenshots/hstwb_self_install_amigaos_3.9.png" width="50%" alt="HstWB Self Install Amiga OS 3.9" />](screenshots/hstwb_self_install_amigaos_3.9.png)

      - Amiga OS 3.2:
        - See `readme.txt` in `amigaos`, `amiga-os-3.2` directory on USB stick for Amiga OS 3.2 files to copy.
        - Copy Amiga OS 3.2 adf files to `amigaos`, `amiga-os-3.2` directory on USB stick for Amiga OS 3.2 installation.
        - See `readme.txt` in `amigaos`, `amiga-os-3.2.1` directory on USB stick for Amiga OS 3.2.1 files to copy.
        - Optionally copy Amiga OS 3.2.1 adf files to `amigaos`, `amiga-os-3.2.1` directory on USB stick for Amiga OS 3.2.1 installation together with Amiga OS 3.2 installation.

        [<img src="screenshots/hstwb_self_install_amigaos_3.2.png" width="50%" alt="HstWB Self Install Amiga OS 3.2" />](screenshots/hstwb_self_install_amigaos_3.2.png)

      - Amiga OS 3.1.4:
        - See `readme.txt` in `amigaos`, `amiga-os-3.1.4` directory on USB stick for Amiga OS 3.1.4 files to copy.
        - Copy Amiga OS 3.1.4 adf files to `amigaos`, `amiga-os-3.1.4` directory on USB stick for Amiga OS 3.1.4 installation.
        - Optionally copy Amiga OS 3.1.4 icon pack lha file to `amigaos`, `amiga-os-3.1.4` directory on USB stick for Amiga OS 3.1.4 icon pack installation together with Amiga OS 3.1.4 installation.
        - Optionally copy Amiga OS 3.1.4.1 adf file to `amigaos`, `amiga-os-3.1.4` directory on USB stick for Amiga OS 3.1.4.1 installation together with Amiga OS 3.1.4 installation.
        - **Don't copy Kickstart 3.2.1, 3.2 roms to USB stick for Amiga OS 3.1.4 installation.**

        [<img src="screenshots/hstwb_self_install_amigaos_3.1.4.png" width="50%" alt="HstWB Self Install Amiga OS 3.1.4" />](screenshots/hstwb_self_install_amigaos_3.1.4.png)

      - Amiga OS 3.1:
        - See `readme.txt` in `amigaos`, `amiga-os-3.1` directory on USB stick for Amiga OS 3.1 files to copy.
        - Copy Amiga OS 3.1 adf files to `amigaos`, `amiga-os-3.1` directory on USB stick for Amiga OS 3.1 installation.
        - **Don't copy Kickstart 3.2.1, 3.2, 3.1.4 roms to USB stick for Amiga OS 3.1 installation.**

        [<img src="screenshots/hstwb_self_install_amigaos_3.1.png" width="50%" alt="HstWB Self Install Amiga OS 3.1" />](screenshots/hstwb_self_install_amigaos_3.1.png)

      2. Copy Kickstart roms to "kickstart" directory on USB stick:
        - **Kickstart 3.2, 3.1.4 or 3.1 for A1200 is required by Amiga emulators as HstWB Installer for Raspberry Pi uses A1200 configurations to run HstWB Installer image.**
        - See `readme.txt` in `kickstart` directory on USB stick for kickstart rom files to copy.
        - Amiga OS 3.2:
          - Copy Kickstart 3.2.1 or 3.2 A1200 rom to `kickstart` directory on USB stick located in `ROM` directory with Amiga OS 3.2 cd-rom and Amiga OS 3.2.1 update.
        - Amiga OS 3.1.4:
          - Copy Kickstart 3.1.4 rom to `kickstart` directory on USB stick located in `ROM` directory with Amiga OS 3.2 cd-rom and Amiga OS 3.2.1 update.
        - Amiga OS 3.1:
          - Copy Kickstart 3.1 A1200 rom to `kickstart` directory on USB stick.
        - WHDLoad Kickstart roms either Coanto Amiga Forever or own dumps of kickstart roms.

        [<img src="screenshots/hstwb_self_install_kickstart.png" width="50%" alt="HstWB Self Install Amiga OS 3.1" />](screenshots/hstwb_self_install_kickstart.png)

4. Insert USB stick in Raspberry Pi before starting first time use steps.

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