HstWB-Installer-for-Raspberry-Pi-FAQ.md


## FAQ

**I selected 'No' to go through first time use steps. How can I go through those steps again?**

See [First time use for Raspberry Pi OS](First-time-use-for-Raspberry-Pi-OS) for first time use steps and manual start.

---

**How to I install HstWB Installer image?**

Installing HstWB Installer doesn't HstWB Installer image is not installed by default unless it's installed through first time use. HstWB Installer image can be installed with following steps:

1. Start HstWB Installer.
2. Select 'Setup', 'HstWB Installer' and 'Install HstWB Installer image'.

Start building HstWB Installer image with following steps:
1. Type `hstwb` and press enter to start HstWB Installer.
2. Select `Setup` and press enter.
3. Select `HstWB Installer` and press enter.
4. Select `Install HstWB Installer image`.

This will download and unzip latest HstWB Installer image and install configuration files prepared for Amiberry and UAE4ARM to start building HstWB Installer image. **WARNING: Any existing HstWB Installer image will be overwritten!**

---

**When running Amiga emulator HstWB Installer image doesn't detect any Amiga OS iso or adf files?**

Amiga OS iso and adf files are installed from attached FAT32 formatted USB stick with HstWB self install files and HstWB self install mountpoint needs to be updated prior to manually starting HstWB Installer image in Amiga emulator. 

Verify USB stick is properly FAT32 formatted and HstWB self install files are installed including Amiga OS and Kickstarts files as a minimum. Then retry starting HstWB Installer image.

---

**Kickstart 3.2 or 3.1.4 A1200 rom is installed instead of Kickstart 3.1 A1200 for Amiga emulators. How can HstWB Installer only install Kickstart 3.1 A1200?**

If multiple Kickstart 3.2, 3.1.4 or 3.1 A1200 files are present in HstWB self install USB stick 'Kickstart' directory, then HstWB Installer will install latest Kickstart A1200 available. To install only Kickstart 3.1 A1200, delete Kickstart 3.2, 3.1.4 A1200 rom file from HstWB self install USB stick 'Kickstart' directory.

---

**I finished running HstWB Installer image in Amiga emulator and installed Amiga OS or packages that didn't work as I expected. How to I redo running HstWB Installer image again?**

See FAQ question 'How to I install HstWB Installer image?'. This can be used to make a new installation of HstWB Installer image and run HstWB Installer image again.

---

**HstWB Installer didn't install or is not starting correctly. What can I do to fix it?**

Try uninstall and install HstWB Installer again.

**Question: ClassicWB shows vertical lines in every icon. How can this be fixed?**

Answer: Amiberry running with JIT enabled can cause side-effects with components enabled in ClassicWB. From Workbench try opening Run, Settings, Components, FBlit FText and select Disable. Wait 10 seconds and reboot (Run, System, Reboot). The vertical lines in icons should disappear.