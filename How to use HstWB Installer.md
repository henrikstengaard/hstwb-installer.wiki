HstWB Installer offers a lot of options.

First step is to figure out what you want to do:

- [Install new image](#Install-new-image): Automated installation of Amiga OS 3.1 or 3.9, Kickstart roms, packages and user packages on a new Amiga harddrive image.
- [Install packages or user packages](#Install-packages-or-user-packages): Build package or user package installation to install one or more packages or user packages on an existing Amiga harddrive image or on a real Amiga.
- [Build self install images](#Build-self-install-images): Build self install images with customized selection of one or more packages.
- [Write image file to disk](#Write-image-file-to-disk): Write Amiga harddrive image to CF/SD-card, SSD or harddisk.

## Install new image

HstWB Installer can automate installation of Amiga OS 3.1 or 3.9, Kickstart roms, packages and user packages on a new Amiga harddrive image with following methods:

1. Use prebuild self install image:
   - Download a prebuild self install image from https://hstwb.firstrealize.com and use Amiga emulators or real Amiga to run self install.
   - **Recommended for most users and requires only an Amiga emulator or real Amiga**.
   - See [Use prebuild self install image](Use-prebuild-self-install-image) for details about using a prebuild self install image.
2. Setup and run install mode:
   - Configure new image using HstWB Installer setup application and run in install mode.
   - **Recommended for advanced users and requires Windows 7+ as HstWB Installer is written in Powershell scripts**.

## Install packages or user packages

HstWB Installer can build package and user package installations to install one or more packages and user packages on an existing Amiga harddrive image or on a real Amiga with following methods:

1. Use prebuild package or user package installation:
2. Setup and run build package or user package installation mode:

## Build self install images

HstWB Installer can build self install images with customized selection of one or more packages.

This is how the prebuild self install images are build and can be useful for users wanting to build own self install images with different or own image templates and packages from the ones offered with HstWB INstaller.

**Recommended for advanced users and requires Windows 7+ as HstWB Installer is written in Powershell scripts**

See [Create image with build self install mode](Create-image-with-build-self-install-mode) for details about building a self install image.

## Write image file to disk

Writing an image file to disk is commonly needed to use Amiga harddrive images on a real Amiga with following methods:

1. Windows: Use Win32DiskImager to write image file to disk.
2. macOS: Use ApplePi Baker to write image file to disk.
3. Linux: Use dd to write image file to disk.