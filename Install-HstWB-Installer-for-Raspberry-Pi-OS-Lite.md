Installation of HstWB Installer has been tested with following Raspberry OS Lite releases and Raspberry Pi models:
- Raspberry Pi OS Lite release date October 30th 2021:
  - Raspberry Pi 400 tested January 11th 2022.
  - Raspberry Pi 4 tested January 11th 2022.

## Prerequisites

HstWB Installer for Raspberry Pi OS Lite has following prerequisites:

- Raspberry Pi 400, 4 or 3 running with Raspberry Pi OS Lite.
- Internet connection: Wired or WiFi.

See [Install Raspberry Pi OS](Install-Raspberry-Pi-OS) for steps to install Raspberry Pi OS.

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

[<img src="screenshots/hstwb-installer_rpi_1_install.png" width="50%" alt="Install HstWB Installer" />](screenshots/hstwb-installer_rpi_1_install.png)

2. Select `Yes` to change Raspberry Pi OS boot to use HstWB Installer.
   - This will enable auto-start of Amiga emulator on boot.

[<img src="screenshots/hstwb-installer_rpi_2_change_boot.png" width="50%" alt="Change boot" />](screenshots/hstwb-installer_rpi_2_change_boot.png)

3. Select `Yes` to patch boot services.
   - This will improve boot speed.

[<img src="screenshots/hstwb-installer_rpi_3_patch_boot_services.png" width="50%" alt="Patch boot services" />](screenshots/hstwb-installer_rpi_3_patch_boot_services.png)

4. Select `Yes` to enable autologin.
   - This will useful remove the need to login, when Raspberry Pi OS is booted.
   - This also helps to auto-start Amiga emulator.

[<img src="screenshots/hstwb-installer_rpi_4_enable_autologin.png" width="50%" alt="Enable auto-login" />](screenshots/hstwb-installer_rpi_4_enable_autologin.png)

5. Select `Yes` to delay network at boot.
   - This will improve boot speed.

[<img src="screenshots/hstwb-installer_rpi_5_delay_network.png" width="50%" alt="Delay network at boot" />](screenshots/hstwb-installer_rpi_5_delay_network.png)

6. Select `Yes` to install and patch usbmount.
   - This will enable automount of USB FAT32 formatted devices, when attached to Raspberry Pi and are accessible from e.g. `/media/usb0`, `/media/usb1`, and so on for each device and partition.

[<img src="screenshots/hstwb-installer_rpi_6_install_patch_usbmount.png" width="50%" alt="Install and patch usbmount" />](screenshots/hstwb-installer_rpi_6_install_patch_usbmount.png)

7. Select `Yes` to install Samba.
   - This will configure network shares for files transfer to and from Raspberry Pi users home directories using network connection.

[<img src="screenshots/hstwb-installer_rpi_7_install_samba.png" width="50%" alt="Install Samba" />](screenshots/hstwb-installer_rpi_7_install_samba.png)

   - Wait a few minutes depending on Raspberry Pi model for Samba to be installed.
   - See [Network file transfer](#Network-file-transfer) for login credentials and connections for Windows and macOS.

[<img src="screenshots/hstwb-installer_rpi_8_samba_installed.png" width="50%" alt="Samba installed" />](screenshots/hstwb-installer_rpi_8_samba_installed.png)

8. Select `Yes` to force 1080p HDMI resolution, if Raspberry Pi model is 4 / 400 and 4K displays are used.
   - This will improve performance of Amiga emulators as 4K HDMI resolutions causes slow downs in Amiga emulators.

[<img src="screenshots/hstwb-installer_rpi_9_force_1080p_hdmi.png" width="50%" alt="Force 1080p HDMI resolution" />](screenshots/hstwb-installer_rpi_9_force_1080p_hdmi.png)

9. Select `Yes` to install SDL2 from source code.
   - This will required for compiling Amiberry and will download, compile and install SDL2.

[<img src="screenshots/hstwb-installer_rpi_10_install_sdl2.png" width="50%" alt="Install SDL2" />](screenshots/hstwb-installer_rpi_10_install_sdl2.png)

   1. Select SDL2 configuration matching your Raspberry Pi: `Optimized for Raspberry Pi 4 / 400, 3 (B+)` or `Optimized for Raspberry Pi 2, 1 / Zero`.

[<img src="screenshots/hstwb-installer_rpi_11_sdl2_configuration.png" width="50%" alt="SDL2 configuration" />](screenshots/hstwb-installer_rpi_11_sdl2_configuration.png)

   - Wait 10-30 minutes depending on Raspberry Pi model for SDL2 and related libraries to be compiled and installed.

[<img src="screenshots/hstwb-installer_rpi_12_sdl2_installed.png" width="50%" alt="SDL2 installed" />](screenshots/hstwb-installer_rpi_12_sdl2_installed.png)

10. Select `Yes` to install Amiberry from source code.
   - This is required for running Amiberry Amiga emulator and will download, compile and install Amiberry.

[<img src="screenshots/hstwb-installer_rpi_13_install_amiberry.png" width="50%" alt="Install Amiberry" />](screenshots/hstwb-installer_rpi_13_install_amiberry.png)

   1. Select Raspberry Pi model matching your Raspberry Pi: `Raspberry Pi 4 / 400`, `Raspberry Pi 3 (B+)`, `Raspberry Pi 2` or `Raspberry Pi 1 / Zero`.

[<img src="screenshots/hstwb-installer_rpi_14_amiberry_model.png" width="50%" alt="Select Raspberry Pi model" />](screenshots/hstwb-installer_rpi_14_amiberry_model.png)

   2. Select `32-bit` operating system.

[<img src="screenshots/hstwb-installer_rpi_15_amiberry_os.png" width="50%" alt="Select operating system" />](screenshots/hstwb-installer_rpi_15_amiberry_os.png)

   3. Select `SDL2` SDL2 target.

[<img src="screenshots/hstwb-installer_rpi_16_amiberry_sdl2.png" width="50%" alt="Select SDL2 target" />](screenshots/hstwb-installer_rpi_16_amiberry_sdl2.png)

   - Wait a few seconds for git clone and update of Amiberry source code.
   4. Select `Stable (master)` Amiberry branch.

[<img src="screenshots/hstwb-installer_rpi_17_amiberry_branch.png" width="50%" alt="Select Amiberry branch" />](screenshots/hstwb-installer_rpi_17_amiberry_branch.png)

   5. Select `Latest version` of Amiberry.

[<img src="screenshots/hstwb-installer_rpi_18_amiberry_version.png" width="50%" alt="Select Amiberry version" />](screenshots/hstwb-installer_rpi_18_amiberry_version.png)

   - Wait 10-30 minutes depending on Raspberry Pi model for Amiberry to be compiled and installed.

[<img src="screenshots/hstwb-installer_rpi_19_amiberry_installed.png" width="50%" alt="Amiberry installed" />](screenshots/hstwb-installer_rpi_19_amiberry_installed.png)

11. Select `Yes` to reboot and go through first time use steps.

[<img src="screenshots/hstwb-installer_rpi_20_hstwb_installed.png" width="50%" alt="Amiberry installed" />](screenshots/hstwb-installer_rpi_20_hstwb_installed.png)

HstWB Installer is now installed, ready to use and will reboot to first time use steps.

If something went wrong during install, installation can always be started again.

Continue with [First time use for Raspberry Pi OS](First-time-use-for-Raspberry-Pi-OS) for steps to configure Kickstart roms for Amiga emulators and install HstWB Installer image.

## Network file transfer

With Samba installed, files can be transferred to and from Raspberry Pi users home directories using network connection.

By default Samba network shares are configured following login credentials:
- Username / Email address: `pi`
- Password: `raspberry`

Connections, if Raspberry Pi has ip-address `192.168.0.150`:
- Windows: `\\192.168.0.150\homes`
- macOS: `smb://192.168.0.150/homes`

On Windows, open File Manager and enter connection path in location.

On macOS, open Finder and from menu, click Go, Connect to Server and enter connection path.

Samba password can be changed by running `smbpasswd` command from shell.

## Updating

HstWB Installer can be updated to latest version with following steps:
1. Type `hstwb` and press enter to start HstWB Installer.
2. Select `Update` to update HstWB Installer to latest version.

HstWB Installer will restart itself after updating is complete.

## Uninstall

From shell HstWB Installer can be uninstalled with following steps:
1. Change directory to home directory with command:
```
cd ~
```
2. Uninstall HstWB Installer with command:
```
./hstwb-installer/launcher/raspberry-pi/uninstall.sh
```

When uninstalled it should show a dialog with successfully uninstall of HstWB Installer.

## Environment variables and paths

HstWB Installer for Raspberry Pi OS uses following environment variables and paths:
```
HSTWB_INSTALLER_ROOT = ~/hstwb-installer
HSTWB_INSTALLER_BOOT = hstwb
AMIGA_HDD_PATH = ~/amiga/hdfs
AMIGA_KICKSTARTS_PATH = ~/amiga/kickstarts
AMIBERRY_EMULATOR_PATH = ~/amiga/emulators/amiberry
AMIBERRY_CONF_PATH = ~/amiga/emulators/amiberry/conf
UAE4ARM_EMULATOR_PATH = ~/amiga/emulators/uae4arm
UAE4ARM_CONF_PATH = ~/amiga/emulators/uae4arm/conf
AMIGA_EMULATOR = amiberry
```

These are stored in HstWB Installer config file `~/.hstwb-installer/config.sh`.

## Verified and tested installation

Following installations have been verified and tested January 11th 2022:
- SDL2 v2.0.18 compiled with 'Optimized for Raspberry Pi 4 / 400, 3 (B+)' SDL2 configuration.
- Amiberry v4.2.0 (2022-01-06) from stable master branch compiled with Raspberry Pi model 'Raspberry Pi 4 / 400' and 'SDL2' target. SDL2 is compiled with 'Optimized for Raspberry Pi 4 / 400, 3 (B+)' configuration.
  - Performance measured with SysInfo v4.4 and no overclocking of Raspberry Pi (may vary depending on Raspberry Pi OS, hardware and configurations):
    - Raspberry Pi 400: ~360 MIPS with 030, 32MB Z3 and JIT.
    - Raspberry Pi 4: ~290 MIPS with 030, 32MB Z3 and JIT.

## Known bugs and issues

- Installing Amiberry from latest master or develop branch can potentially break. In such case install specific version from stable master branch and select last version that has been verified and tested.
- Installing UAE4ARM will only show a black screen when started with Raspberry Pi OS Lite release date October 30th 2021. Avoid using UAE4ARM for now with latest Raspberry Pi OS Lite.