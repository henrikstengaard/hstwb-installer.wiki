This tutorial describes step by step how to prepare self install to run in an emulator or on real Amiga.

Self install can be run in following ways:

1. HstWB Installer Setup: Switch to test mode and run installer.
2. Emulator: Start WinUAE, FS-UAE or similar Amiga emulator using an A1200 configuration with HDF files and/or directories added.
3. Real Amiga: Use Write image to CF/SD card tutorial and skip to running self install.

## Prerequisites

Running self install has following prerequisites:

- Kickstart rom 3.1 or newer.
- Workbench 3.1 adf files or floppy disks.

## Ready-made configuration of emulator for installation

HstWB Installer builds ready-made configurations for WinUAE and FS-UAE emulators when running install or self install mode. These are written in the configured image directory and are configured to use image harddrives, Workbench 3.1 adf and Kickstart rom directories as configured in HstWB Installer.

If the image is moved to a different directory or another computer, then Install UAE Config scripts can be used to update and install WinUAE and FS-UAE emulators configuration files. Configuration files can also be updated manually by updating Kickstart rom file and harddrive directories.

HstWB Installer writes following Install UAE Config scripts to image directory:

- install_uae_config.cmd.
- install_uae_config.command.
- install_uae_config.desktop.
- install_uae_config.ps1.
- install_uae_config.py.
- install_uae_config.sh.
- install_uae_config_patch_only.cmd.
- install_uae_config_patch_only.command.
- install_uae_config_patch_only.desktop.
- install_uae_config_patch_only.ps1.
- install_uae_config_patch_only.py.
- install_uae_config_patch_only.sh.

Windows users can use following Install UAE Config scripts:

- install_uae_config.cmd: Double-click from Windows Explorer or run from Command Prompt to patch and install WinUAE and FS-UAE configuration files.
- install_uae_config_patch_only.cmd: Double-click from Windows Explorer or run from Command Prompt to patch WinUAE and FS-UAE configuration files.

macOS users can use following Install UAE Config scripts:

- install_uae_config.command: Double-click from macOS Finder to patch and install FS-UAE configuration files.
- install_uae_config_patch_only.command: Double-click from macOS Finder to patch FS-UAE configuration files.

Ubuntu users can use following Install UAE Config scripts:

- install_uae_config.desktop: Double-click from Ubuntu Files to patch and install FS-UAE configuration files.
- install_uae_config_patch_only.desktop: Double-click from Ubuntu Files to patch FS-UAE configuration files.

Linux users can use following Install UAE Config scripts:

- install_uae_config.sh: Run from terminal to patch and install FS-UAE configuration files.
- install_uae_config_patch_only.sh: Run from terminal to patch FS-UAE configuration files.

WinUAE users can double click `hstwb-installer.uae` configuration file in image directory and click Start to start the image without having to install it in WinUAE configuration directory.

## Configuration of emulator for installation

Installation of Workbench 3.1, Kickstart roms and Amiga OS 3.9 can be automated, when running self install in an emulator. This is required, if ready-made configuration files are not used.

Following harddrive directories can be configured for installation:

- WORKBENCHDIR: Harddrive directory with device name and volume label set to `WORKBENCHDIR` to automate installation of Workbench 3.1 from adf files.
- KICKSTARTDIR: Harddrive directory with device name and volume label set to `KICKSTARTDIR` to automate installation of Kickstart roms for WHDLoad.
- OS39DIR: Harddrive directory with device name and volume label set to `OS39DIR` to automate installation of Amiga OS 3.9 from iso and Boing Bag 1 & 2 from lha files.
- USERPACKAGESDIR: Harddrive directory with device name and volume label set to `USERPACKAGESDIR` for installation of user packages.

### Workbench 3.1

Installation of Workbench 3.1 can be automated by add a harddrive as directory in the emulator containing Workbench 3.1 adf files. The harddrive directory must have device name and volume label set to `WORKBENCHDIR` for self installation to detect and use it for installation.

HstWB Installer supports following Workbench 3.1 adf files:

- Cloanto Amiga Forever 2016 & 7 Plus Edition or better.
- Dumps of original floppy disks.

Users with Cloanto Amiga Forever installed can use the directory `c:\Users\Public\Documents\Amiga Files\Shared\adf`, which contains following Workbench 3.1 adf files:

- amiga-os-310-extras.adf: Workbench 3.1 Extras Disk.
- amiga-os-310-fonts.adf: Workbench 3.1 Fonts Disk.
- amiga-os-310-install.adf: Workbench 3.1 Install Disk.
- amiga-os-310-locale.adf: Workbench 3.1 Locale Disk.
- amiga-os-310-storage.adf: Workbench 3.1 Storage Disk.
- amiga-os-310-workbench.adf: Workbench 3.1 Workbench Disk.

Example of Cloanto Amiga Forever shared adf added as a directory with device name and volume label set to `WORKBENCHDIR` to automate installation of Workbench 3.1:

![self_install_winuae_workbenchdir.png](screenshots/self_install_winuae_workbenchdir.png?raw=true)

### Kickstart roms

Installation of Kickstart roms for WHDLoad can be automated by add a harddrive as directory in the emulator containing Kickstart rom files. The harddrive directory must have device name and volume label set to `KICKSTARTDIR` for self installation to detect and use it for installation.

HstWB Installer supports following Kickstart rom files:

- Cloanto Amiga Forever 2016 & 7 Plus Edition or better.
- Dumps of original Kickstart roms.

Users with Cloanto Amiga Forever installed can use the directory `c:\Users\Public\Documents\Amiga Files\Shared\rom`, which contains following Kickstart rom files:

- amiga-os-120.rom: Kickstart 1.2 (33.180) (A500) Rom.
- amiga-os-130.rom: Kickstart 1.3 (34.5) (A500) Rom.
- amiga-os-310-a600.rom: Kickstart 3.1 (40.063) (A600) Rom.
- amiga-os-310-a1200.rom: Kickstart 3.1 (40.068) (A1200) Rom.
- amiga-os-310-a4000.rom: Kickstart 3.1 (40.068) (A4000) Rom.

Example of Cloanto Amiga Forever shared rom added as a directory with device name and volume label set to `KICKSTARTDIR` to automate installation of Kickstart roms for WHDLoad:

![self_install_winuae_kickstartdir.png](screenshots/self_install_winuae_kickstartdir.png?raw=true)

### Amiga OS 3.9

Example of `C:\Temp\OS39` added as a directory with device name and volume label set to `OS39DIR` to automate installation of Amiga OS 3.9:

![self_install_winuae_os39dir.png](screenshots/self_install_winuae_os39dir.png?raw=true)

### User packages

Example of `C:\Temp\UserPackages` added as a directory with device name and volume label set to `USERPACKAGESDIR` for installation of user packages:

![self_install_winuae_userpackagesdir.png](screenshots/self_install_winuae_userpackagesdir.png?raw=true)

**1. Start WinUAE**

Configure harddrive directories for WinUAE in following ways:

1. Using HstWB Installer test mode press F12 after WinUAE is launched to configure harddrive directories.
2. Manually start WinUAE and use own configuration with image HDF files and/or harddrive directories added.

**2. Configure harddrive directories**

Click "CD & Hard drives".

![self_install_winuae_harddrives_start.png](screenshots/self_install_winuae_harddrives_start.png?raw=true)

**3. Add WORKBENCHDIR harddrive directory**

Click "Add Directory or Archive".

Enter "WORKBENCHDIR" in device name and volume label textboxes.

Uncheck "Read/Write" and "Bootable" checkboxes.

Click "Select Directory" and select directory "c:\Users\Public\Documents\Amiga Files\Shared\adf".

Click "OK" to add the directory as a harddrive.

![self_install_winuae_workbenchdir.png](screenshots/self_install_winuae_workbenchdir.png?raw=true)

**4. Add KICKSTARTDIR harddrive directory**

Click "Add Directory or Archive".

Enter "KICKSTARTDIR" in device name and volume label textboxes.

Uncheck "Read/Write" and "Bootable" checkboxes.

Click "Select Directory" and select directory "c:\Users\Public\Documents\Amiga Files\Shared\rom".

Click "OK" to add the directory as a harddrive.

![self_install_winuae_kickstartdir.png](screenshots/self_install_winuae_kickstartdir.png?raw=true)

**5. Verify configured harddrives**

Verify WinUAE has image HDF files and/or directories added together with "WORKBENCHDIR" and "KICKSTARTDIR" directory harddrives.

![self_install_winuae_harddrives_done.png](screenshots/self_install_winuae_harddrives_done.png?raw=true)

**6. Reset WinUAE**

Click "Reset" to reset emulator, which will make self install detect added harddrive directories for automated installation.