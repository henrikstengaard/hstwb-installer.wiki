This tutorial describes step by step how to run self install in an emulator or on real Amiga.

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

### Amiga OS 3.9

TODO

### User packages

TODO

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

## Running self install

**1. Start self install**.

Start self install image either an emulator or on real Amiga.

![run_self_install_1.png](screenshots/run_self_install_1.png?raw=true)

**2. Insert Workbench 3.1 disk**

Installation process will automatically detect and use DF0:, DF1:, DF2: or DF3: containing required Workbench 3.1 disk.

Insert required Workbench 3.1 disk in any floppy device and press enter to continue installation process.

![run_self_install_2.png](screenshots/run_self_install_2.png?raw=true)

![run_self_install_3.png](screenshots/run_self_install_3.png?raw=true)

**3. Patch installation**

Patch installation will check if device name PATCHDIR: is present and use it to patch the installation.

If device name PATCHDIR: is present, it will copy Workbench.library from PATCHDIR: to SYS:Libs to add support for A4000T systems.

For this example device name PATCHDIR: is not present and patch installation is skipped.

Press enter to continue installation process.

![run_self_install_4.png](screenshots/run_self_install_4.png?raw=true)

**4. Automate installation**

Automate installation shows automation status.

For this example both device name WORKBENCHDIR: and KICKSTARTDIR: are present and will be used to detect and install Workbench and Kickstart roms.

Press enter to continue installation process.

![run_self_install_5.png](screenshots/run_self_install_5.png?raw=true)

**5. Workbench installation**

For this example device name WORKBENCHDIR: is present and is used to detect and install Workbench from adf files.

Press enter to continue installation process.

![run_self_install_6.png](screenshots/run_self_install_6.png?raw=true)

**6. Kickstart installation**

For this example device name KICKSTARTDIR: is present and is used to detect and install Kickstart roms files.

Press enter to continue installation process.

![run_self_install_7.png](screenshots/run_self_install_7.png?raw=true)

**7. Eject disk**

Eject Workbench 3.1 disk and press enter to continue installation process.

![run_self_install_8.png](screenshots/run_self_install_8.png?raw=true)

**8. Workbench installation complete and reboot**

Workbench and Kickstart installation is complete. 

Press enter to continue reboot and start package installation.

![run_self_install_9.png](screenshots/run_self_install_9.png?raw=true)

**9. Select packages to install**

Select packages to install shows a list of packages that are included in the package installation.

Click on a package to select if it will be installed or not, which is indicated with YES or NO next to the package.

![run_self_install_10.png](screenshots/run_self_install_10.png?raw=true)

For this example click on packages BetterWB, HstWB, EAB WHDLoad Games AGA Menu and EAB WHDLoad Demos AGA Menu to switch them to YES, so they will be installed.

**Note: Only one Workbench system package should be installed, so choose to install either BetterWB, BetterWB + HstWB or a ClassicWB package.**

![run_self_install_11.png](screenshots/run_self_install_11.png?raw=true)

**10. View readme**

Click "View Readme" to view readme for packages that are included in the package installation.

This is optional and can be skipped.

![run_self_install_11.png](screenshots/run_self_install_11.png?raw=true)

Click on a package to view it's readme.

For example EAB WHDLoad Games AGA Menu is clicked showing it's Amiga guide readme description and screenshots.

![run_self_install_12.png](screenshots/run_self_install_12.png?raw=true)

![run_self_install_13.png](screenshots/run_self_install_13.png?raw=true)

![run_self_install_14.png](screenshots/run_self_install_14.png?raw=true)

![run_self_install_15.png](screenshots/run_self_install_15.png?raw=true)

**11. Edit assigns**

Click "Edit assigns" to change assigns each package uses during package installation.

This is optional and can be skipped.

![run_self_install_11.png](screenshots/run_self_install_11.png?raw=true)

Edit assigns shows packages and the assigns each package uses during package installation.

Click on any assigns (ending with :) to edit them and change drawer the package will install it's content to.

![run_self_install_16.png](screenshots/run_self_install_16.png?raw=true)

![run_self_install_17.png](screenshots/run_self_install_17.png?raw=true)

**12. Ready to install packages**

Click "Install packages", when packages to install are selected and assigns have been edited (if needed).

![run_self_install_11.png](screenshots/run_self_install_11.png?raw=true)

**13. Confirm package installation**

Click "Yes" to confirm selected packages will be installed.

![run_self_install_18.png](screenshots/run_self_install_18.png?raw=true)

**14. Package installation running**

Package installation running showing progress if each package being installed.

![run_self_install_19.png](screenshots/run_self_install_19.png?raw=true)

**15. Package installation done**

Selected package are installed and package installation is done.

Press enter to continue, which will continue package installation.

![run_self_install_20.png](screenshots/run_self_install_20.png?raw=true)

**16. Installation cleanup**

Packages and temp files used for installation process are deleted.

![run_self_install_21.png](screenshots/run_self_install_21.png?raw=true)

**17. Package installation complete and reboot**

Package installation is complete and the system is ready to use. It will wait 10 seconds to allow the system to write changes to the disk.

Press enter to continue system reboot in 10 seconds.

![run_self_install_22.png](screenshots/run_self_install_22.png?raw=true)