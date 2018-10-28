# Installing an image on a RaspBerry Pie with Retro Pie

This tutorial describes step by step how to install an image on a RaspBerry Pie with Retro Pie.

When connecting Retro Pie use default credentials for Shell and Samba/Windows share access:
###
	Username: pi
	Password: raspberry

**1. Install Kickstart rom**

UAE4ARM needs a Kickstart rom in order to run. 
Since Amiga Kickstart roms are still under license and sold commercially, they can either be bought from Amiga Forever or dumped from own real Amiga using a tool like GrabKick [http://aminet.net/package/util/misc/GrabKick](http://aminet.net/package/util/misc/GrabKick).

Image HDF files and directories created by HstWB Installer are mainly target Kickstart 3.1 rom.

Install A1200 Kickstart 3.1 rom on Retro Pie with following steps:

1. Find own A1200 Kickstart 3.1 rom and rename it to "kick31.rom".
2. Select "kick31.rom" and press CTRL+C to copy it.
3. Enter "\\RETROPIE\bios" in Windows Explorer path field.
4. Type default Retro Pie credentials, if required.
5. Press CTRL+V to paste files.
6. Close Windows Explorer window.

**2. Copy UAE4ARM image HDF files and directories**

Copy UAE4ARM image HDF files and directories to Retro Pie with following steps:

1. Start Windows Explorer.
2. Open image directory by enter eg. "C:\Temp\4GB" in Windows Explorer path field.
3. Press CTRL+A to select all files and press CTRL+C to copy them.
4. Enter "\\RETROPIE\roms\amiga" in Windows Explorer path field.
5. Click-right and select "New folder"
6. Enter "hstwb" for new folder name.
7. Press CTRL+V to paste files.
8. Close Windows Explorer window.

**3. Copy UAE4ARM uae configuration files**

1. Start HstWB Installer Support from start menu.
2. Enter "Retro Pie" and "roms" folder.
3. Select all "HstWB 68020*.uae" files and press CTRL+C to copy them.
4. Enter "\\RETROPIE\configs\amiga" in Windows Explorer path field.
5. Type default Retro Pie credentials, if required.
6. Press CTRL+V to paste files.
7. Close Windows Explorer window.

### Tutorial 8: Modify Retro Pie EmulationStation to show .uae files as roms

This tutorial describes step by step how to modify Retro Pie EmulationStation to show .uae files as roms.

The purpose of making this change is to launch different uae configurations directly from EmulationStation.
Each uae configuration can be configured to run either a set of .adf or .hdf files.

HstWB Installer Support contains uae configuration files, that are configured to use kick31.rom kickstart rom, UAE4ARM hdf and directory harddrives. 
These are also configured to not show gui and will immediately boot.

When connecting Retro Pie use default credentials for Shell and Samba/Windows share access:
###
	Username: pi
	Password: raspberry

#### Copy roms and configs files to Retro Pie using Windows Explorer:

Copy roms files with following steps:

1. Start HstWB Installer Support from start menu.
2. Enter "Retro Pie" and "roms" folder.
3. Press CTRL+A to select all files and press CTRL+C to copy them.
4. Enter "\\RETROPIE\roms\amiga" in Windows Explorer path field.
5. Type default Retro Pie credentials, if required.
6. Press CTRL+V to paste files.
7. Close Windows Explorer window.

Copy configs files with following steps:

1. Start HstWB Installer Support from start menu.
2. Enter "Retro Pie" and "configs" folder.
3. Press CTRL+A to select all files and press CTRL+C to copy them.
4. Enter "\\RETROPIE\configs\amiga" in Windows Explorer path field.
5. Type default Retro Pie credentials, if required.
6. Press CTRL+V to paste files.
7. Close Windows Explorer window.

#### Method 1: Add UAE extensions using Retro Pie File Manager

**1. Start File Manager**

Enter Retro Pie menu in EmulationStation.

Start File Manager.

![retropie_uae_extensions_filemanager1.jpg](screenshots/retropie_uae_extensions_filemanager1.jpg?raw=true)

**2. Hide panels**

Press CTRL+O to hide panels for shell use.

![retropie_uae_extensions_filemanager2.jpg](screenshots/retropie_uae_extensions_filemanager2.jpg?raw=true)

**3. Run add uae extensions bash script**

Type following command to run add uae extensions bash script:
###
    sudo bash /home/pi/RetroPie/roms/amiga/add_uae_extensions.sh

Bash script Successfully added uae extensions, if it returns following output:
###
    UAE extensions successfully added to EmulationStation configuration.

![retropie_uae_extensions_filemanager3.jpg](screenshots/retropie_uae_extensions_filemanager3.jpg?raw=true)

**4. Delete add uae extensions bash script**

Type following command to delete add uae extensions bash script:
###
    sudo rm -f /home/pi/RetroPie/roms/amiga/add_uae_extensions.sh

Press F10 and enter to exit File Manager.

![retropie_uae_extensions_filemanager4.jpg](screenshots/retropie_uae_extensions_filemanager4.jpg?raw=true)

#### Method 2: Add UAE extensions using Putty

**1. Start Putty**

Start Putty.

Enter "retropie" in host name and click "Open".

![retropie_uae_extensions_putty1.png](screenshots/retropie_uae_extensions_putty1.png?raw=true)

**2. Login**

Type default Retro Pie credentials to login.

![retropie_uae_extensions_putty2.png](screenshots/retropie_uae_extensions_putty2.png?raw=true)

**3. Run add uae extensions bash script**

Type following command to run add uae extensions bash script:
###
    sudo bash /home/pi/RetroPie/roms/amiga/add_uae_extensions.sh

Bash script Successfully added uae extensions, if it returns following output:
###
    UAE extensions successfully added to EmulationStation configuration.

![retropie_uae_extensions_putty3.png](screenshots/retropie_uae_extensions_putty3.png?raw=true)

**4. Delete add uae extensions bash script**

Type following command to delete add uae extensions bash script:
###
    sudo rm -f /home/pi/RetroPie/roms/amiga/add_uae_extensions.sh

Press CTRL+D to quit Putty.

![retropie_uae_extensions_putty4.png](screenshots/retropie_uae_extensions_putty4.png?raw=true)