HstWB Installer supports Raspberry Pi OS Lite and comes with a launcher menu to simplify Amiga emulation and installation of HstWB Installer images.

Raspberry Pi OS Lite

## Login

1. Login username `pi` and password `raspberry`.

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

WiFi connection should be ready to use right after configuring it.

## Update Raspberry Pi OS

Update Raspberry Pi OS to latest version with following steps:
1. Run `sudo raspi-config`.
2. Select `8 Update`.
