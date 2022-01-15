Installation of HstWB Installer has been tested with following Raspberry OS Lite releases and Raspberry Pi models:
- Raspberry Pi OS Lite release date October 30th 2021:
  - Raspberry Pi 400 tested on January 11th 2022.
  - Raspberry Pi 4 tested on January 11th 2022.
  - Raspberry Pi 3 B tested on January 13th 2022.

## Prerequisites

HstWB Installer for Raspberry Pi OS Lite has following prerequisites:

- Raspberry Pi 400, 4 or 3 (B+) running with Raspberry Pi OS Lite.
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
   - This will improve performance of Amiga emulators as 4K HDMI resolutions causes slow downs in Amiga emulators for Raspberry Pi model is 4 / 400 and 4K displays. It's also useful to force 1080p HDMI resolution for Raspberry Pi 3 B as Raspberry Pi OS Lite is configured with a VGA like resolution by default.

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

   6. Select `Yes` to select Amiberry as default Amiga emulator.

[<img src="screenshots/hstwb-installer_rpi_20_amiberry_default.png" width="50%" alt="Amiberry as default" />](screenshots/hstwb-installer_rpi_20_amiberry_default.png)

11. Select `Yes` to install UAE4ARM from source code.
   - This is required for running UAE4ARM Amiga emulator and will download, compile and install UAE4ARM.

[<img src="screenshots/hstwb-installer_rpi_21_install_uae4arm.png" width="50%" alt="Install UAE4ARM" />](screenshots/hstwb-installer_rpi_21_install_uae4arm.png)

   1. Select Raspberry Pi model matching your Raspberry Pi: `Raspberry Pi 4 / 400`, `Raspberry Pi 3 (B+)`, `Raspberry Pi 2` or `Raspberry Pi 1 / Zero`.

[<img src="screenshots/hstwb-installer_rpi_22_uae4arm_model.png" width="50%" alt="Select Raspberry Pi model" />](screenshots/hstwb-installer_rpi_22_uae4arm_model.png)

   - Wait 10-30 minutes depending on Raspberry Pi model for UAE4ARM to be compiled and installed.

[<img src="screenshots/hstwb-installer_rpi_23_uae4arm_installed.png" width="50%" alt="UAE4ARM installed" />](screenshots/hstwb-installer_rpi_24_uae4arm_installed.png)

   2. Select `Yes` to select UAE4ARM as default Amiga emulator.

[<img src="screenshots/hstwb-installer_rpi_24_uae4arm_default.png" width="50%" alt="UAE4ARM as default" />](screenshots/hstwb-installer_rpi_24_uae4arm_default.png)

12. Select `Yes` to enable fake KMS video driver.
   - This is required for running UAE4ARM Amiga emulator as it uses DispmanX. Without fake KMS video driver, UAE4ARM will show a black screen.
   - Both Amiberry and UAE4ARM Amiga emulators work with fake KMS video driver enabled.

[<img src="screenshots/hstwb-installer_rpi_25_fake_kms.png" width="50%" alt="Fake KMS video driver" />](screenshots/hstwb-installer_rpi_25_fake_kms.png)

13. Select `Yes` to reboot and go through first time use steps.

[<img src="screenshots/hstwb-installer_rpi_26_hstwb_installed.png" width="50%" alt="HstWB Installer installed" />](screenshots/hstwb-installer_rpi_26_hstwb_installed.png)

HstWB Installer is now installed, ready to use and will reboot to first time use steps.

If something went wrong during install, installation can always be started again.

Continue with [First time use for Raspberry Pi OS](First-time-use-for-Raspberry-Pi-OS) for steps to configure Kickstart roms for Amiga emulators and install HstWB Installer image.

## Change asound card

Configured asound card defines where audio is played: HDMI or headphones.

Change asound card with following steps:

1. Type `hstwb` and press enter to start HstWB Installer.

   [<img src="screenshots/hstwb_rpi_1_run_hstwb.png" width="50%" alt="Run HstWB" />](screenshots/hstwb_rpi_1_run_hstwb.png)

2. Select `Raspberry Pi OS` and press enter.

   [<img src="screenshots/hstwb-installer_rpi_setup.png" width="50%" alt="HstWB setup menu" />](screenshots/hstwb-installer_rpi_setup.png)

3. Select `Change asound card` and press enter.

   [<img src="screenshots/hstwb-installer_rpi_setup_raspberry_pi_os.png" width="50%" alt="HstWB setup Raspberry Pi OS" />](screenshots/hstwb-installer_rpi_setup_raspberry_pi_os.png)

4. Select `Yes` to change asound card.

   [<img src="screenshots/hstwb-installer-rpi_change_asound_card.png" width="50%" alt="Change asound card" />](screenshots/hstwb-installer-rpi_change_asound_card.png)

5. Select sound card from list to use for playing audio.
   - List of asound cards with KMS video driver:
```
0 [vc4hdmi0       ]: vc4-hdmi - vc4-hdmi-0
1 [vc4hdmi1       ]: vc4-hdmi - vc4-hdmi-1
```
   - Select `vc4-hdmi-0` to play sound through HDMI port 0.
   - Select `vc4-hdmi-1` to play sound through HDMI port 1.

   [<img src="screenshots/hstwb-installer_rpi_kms_sound_cards.png" width="50%" alt="KMS sound cards" />](screenshots/hstwb-installer_rpi_kms_sound_cards.png)

   - List of asound cards with Fake KMS video driver:
```
0 [b1             ]: bcm2835_hdmi - bcm2835 HDMI 1
1 [Headphones     ]: bcm2835_headpho - bcm2835 headphones
```
   - Select `bcm2835 HDMI 1` to play sound through HDMI port 1.
   - Select `Headphones` to play sound through headphones.

   [<img src="screenshots/hstwb-installer_rpi_fkms_sound_cards.png" width="50%" alt="Fake KMS sound cards" />](screenshots/hstwb-installer_rpi_fkms_sound_cards.png)

## Network file transfer

With Samba installed, files can be transferred to and from Raspberry Pi users home directories using network connection.

By default Samba network shares are configured following login credentials:
- Username / Email address: `pi`
- Password: `raspberry`

Connections, if Raspberry Pi has ip-address `192.168.0.150`:
- Windows: `\\192.168.0.150\homes`
- macOS: `smb://192.168.0.150/homes`

On Windows, open File Manager and enter connection path in location.

[<img src="screenshots/hstwb-installer-rpi_windows_network_shares.png" width="50%" alt="Windows network shares" />](screenshots/hstwb-installer-rpi_windows_network_shares.png)

On macOS, open Finder and from menu, click Go, Connect to Server and enter connection path.

Samba password can be changed by running `smbpasswd` command from shell.

## Updating

HstWB Installer can be updated to latest version with following steps:
1. Type `hstwb` and press enter to start HstWB Installer.

   [<img src="screenshots/hstwb_rpi_1_run_hstwb.png" width="50%" alt="Run HstWB" />](screenshots/hstwb_rpi_1_run_hstwb.png)

2. Select `Update` to update HstWB Installer to latest version.

   [<img src="screenshots/hstwb_rpi_2_hstwb_main_menu.png" width="50%" alt="HstWB main menu" />](screenshots/hstwb_rpi_2_hstwb_main_menu.png)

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

## Known bugs and issues

- Installing Amiberry or UAE4ARM from latest master or develop branch can potentially break due to changes in source code and dependencies. In such case install specific version from stable master branch and select last version that has been verified and tested, see [Amiga emulators for Raspberry Pi](Amiga-emulators-for-Raspberry-Pi).
- Switching between KMS or Fake KMS video driver can result in no sound due to different asound cards. If no sound is played with Amiberry or UAE4ARM, see [Change asound card](#Change-asound-card) to change asound card playing audio.
- Music doesn't work for AGS2 menu packages due to emulator compatibility issue and can in some cases cause a lock up, but Amiga emulator can still be quit wiht F12. Current fix is to turn AGS2 music off by deleting the file `SYS:Prefs/AGS2/ags2music`.