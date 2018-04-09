This tutorial describes step by step how to run self install in an emulator or on real Amiga.

Self install can be run in following ways:

1. HstWB Installer: Start HstWB Installer, load self install image, switch installer mode to test and run installer.
2. Emulator: Start WinUAE, FS-UAE or similar Amiga emulator using an A1200 configuration with self install image added.
3. Real Amiga: Write self install image to CF/SD card or harddrive and install in Amiga.

## Running self install image

**1. Welcome**.

Booting the self install image will show HstWB Installer welcome message.

![run_self_install_welcome.png](screenshots/run_self_install_welcome.png?raw=true)

**2. Workbench system files**

Workbench system files are required for installation process and they will automatically be loaded either from Amiga OS 3.9 cd-rom, Workbench 3.1 adf file or floppy disk.

For loading Workbench 3.1 system files from floppy disk, the installation process will automatically detect and use DF0:, DF1:, DF2: or DF3: containing required Workbench 3.1.

![run_self_install_system_files.png](screenshots/run_self_install_system_files.png?raw=true)

Example of Workbench system files automatically loaded from Amiga CD 3.9 inserted in cd-rom drive CD0:.

![run_self_install_system_files_cd.png](screenshots/run_self_install_system_files_cd.png?raw=true)

Example of Workbench system files automatically loaded from Workbench 3.1 adf file in added harddrive directory WORKBENCHDIR:.

![run_self_install_system_files_adf.png](screenshots/run_self_install_system_files_adf.png?raw=true)

Example of Workbench system files loaded from Workbench 3.1 floppy disk inserted in DF0:.

![run_self_install_system_files_disk1.png](screenshots/run_self_install_system_files_disk1.png?raw=true)

![run_self_install_system_files_disk2.png](screenshots/run_self_install_system_files_disk2.png?raw=true)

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