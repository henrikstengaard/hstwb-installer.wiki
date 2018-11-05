Prebuild self install images build with HstWB Installer are ready to install and can run using an Amiga emulator or on a real Amiga.

There's following differences between how self install can be run:

- Using an Amiga emulator:
   - Fast using JIT emulation and supports automated installation of Amiga OS 3.1 from adf files and floppy disks, Amiga OS 3.9 from cd-rom or iso file, Kickstart rom files, packages and user packages.
   - **Recommended for most users.**
- Using a real Amiga:
   - Requires image file is first written to disk to be installed in a real Amiga.
   - Slow and supports only automated installation of Amiga OS 3.1 from floppy disks and packages.
   - **Recommended for advanced users only.**

## Prerequisites

Running self install using an Amiga emulator has following prerequisites:

1. Cloanto Amiga Forever is installed or cd/dvd-rom iso is mounted for automatically detect and install Amiga OS 3.1 adf and Kickstart rom files.
2. WinUAE and FS-UAE installed and started once to create default configuration directories for installation of UAE and FS-UAE config files.

Running self install using a real Amiga has following prerequisites:

1. Amiga with Kickstart 3.1 roms installed.
2. Amiga OS 3.1 floppy disks.
3. CF/SD-card, SSD or harddisk to write self install image to.

## Download

Prebuild Self install images can be downloaded from https://hstwb.firstrealize.com and are available in different Amiga harddrive image sizes to support as many Amiga models and hardware configurations as possible.

Following prebuild self install images can be downloaded:

1. 4GB HstWB self install image.
   - **Recommended for users limited to 4GB by real Amiga hardware configurations.**
2. 8GB HstWB self install image.
3. 16GB HstWB self install image:
   - **Recommended for most users as most demos and games can be installed.**
4. 32GB HstWB self install image.
5. 64GB HstWB self install image.

The choice of prebuild self install image depends what's going to be installed and how the image it used. To install most demos and games minimum 16GB is recommended.

The prebuild self install images are sized, so they can be written to various brands of CF/SD cards, SSD and harddisks.

## Prepare self install

To run self install images using an Amiga emulator, they must first be prepared. Required Amiga OS and Kickstart rom files must be copied to self install directories, optional user packages can be prepared and Amiga emulator configuration files must be updated with paths to harddrive images.

A self install image uses following directories for required and optional files:

- "workbench": Directory with Amiga OS 3.1 adf files.
- "kickstart": Directory with Kickstart rom files.
- "os39": Directory with Amiga OS 3.9 iso and Boing Bag 1 & 2 files.
- "userpackages": Directory with user packages.

Prebuild self install images has scripts from HstWB Installer to automatically detect and install Amiga OS adf and Kickstart rom files from Cloanto Amiga Forever for running self install images.

Prepare a self install image with following steps:

- Automatically:
  - Windows: Double-click "hstwb_image_setup.cmd" in Windows Explorer.
  - macOS: Double-click "hstwb_image_setup.command" in macOS Finder.
  - Ubuntu: Double-click "HstWB Image Setup" in Ubuntu Files.
  - Linux: Type <code>./hstwb_image_setup.sh</code> and press enter in terminal.
  - **Recommended for most users.**
- Manually:
  - Copy Amiga OS 3.1 adf files to "workbench" directory.
  - Copy Kickstart rom files to "kickstart" directory.
  - See [Prepare self install](Prepare-self-install-tutorial) for details about manually preparing self install.
  - **Recommended for advanced users only.**

TODO USERPACKAGES

## Run self install

TODO