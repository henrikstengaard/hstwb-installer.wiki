When HstWB Installer image is installed the Amiga emulator can be started to build the image.

## Start building HstWB Installer image

Start building HstWB Installer image with following steps:
1. Type `hstwb` and press enter to start HstWB Installer.

   [<img src="screenshots/hstwb_rpi_1_run_hstwb.png" width="50%" alt="Run HstWB" />](screenshots/hstwb_rpi_1_run_hstwb.png)

2. Select `Setup` and press enter.

   [<img src="screenshots/hstwb_rpi_2_hstwb_main_menu.png" width="50%" alt="HstWB main menu" />](screenshots/hstwb_rpi_2_hstwb_main_menu.png)

3. Select `HstWB Installer` and press enter.

   [<img src="screenshots/hstwb_rpi_3_hstwb_setup_menu.png" width="50%" alt="HstWB setup menu" />](screenshots/hstwb_rpi_3_hstwb_setup_menu.png)

4. Select `Run Amiga emulator for HstWB Installer image`.

   [<img src="screenshots/hstwb_rpi_4_hstwb_installer_menu.png" width="50%" alt="HstWB Installer menu" />](screenshots/hstwb_rpi_4_hstwb_installer_menu.png)

5. Select configurations in Amiga emulator.
   - Amiberry

   [<img src="screenshots/hstwb_rpi_amiberry_configurations.jpg" width="50%" alt="Amiberry configurations" />](screenshots/hstwb_rpi_amiberry_configurations.jpg)

   - UAE4ARM

   [<img src="screenshots/hstwb_rpi_uae4arm_configurations.jpg" width="50%" alt="UAE4ARM configurations" />](screenshots/hstwb_rpi_uae4arm_configurations.jpg)

6. Double-click `hstwb-build-030-jit.uae` to start building HstWB Installer image.
   - Amiberry

   [<img src="screenshots/hstwb_rpi_amiberry_configurations.jpg" width="50%" alt="Amiberry configurations" />](screenshots/hstwb_rpi_amiberry_configurations.jpg)

   - UAE4ARM

   [<img src="screenshots/hstwb_rpi_uae4arm_configurations.jpg" width="50%" alt="UAE4ARM configurations" />](screenshots/hstwb_rpi_uae4arm_configurations.jpg)

The Amiga emulator will with now build of HstWB Installer image detecting Amiga OS, Kickstart roms, packages and user packages and start installation.

This can take some time depending on speed of Raspberry Pi model, Amiga emulator and how many packages and user packages to install.

## Configure autostart of Amiga emulator configuration

After build of HstWB Installer image is complete, configure autostart of HstWB Installer image with following steps:

1. Type `hstwb` and press enter to start HstWB Installer.

   [<img src="screenshots/hstwb_rpi_1_run_hstwb.png" width="50%" alt="Run HstWB" />](screenshots/hstwb_rpi_1_run_hstwb.png)

2. Select `Run Amiga emulator` to run default Amiga emulator.

   [<img src="screenshots/hstwb_rpi_2_hstwb_main_menu.png" width="50%" alt="HstWB main menu" />](screenshots/hstwb_rpi_2_hstwb_main_menu.png)

3. Select configurations in Amiga emulator.
   - Amiberry

   [<img src="screenshots/hstwb_rpi_amiberry_configurations.jpg" width="50%" alt="Amiberry configurations" />](screenshots/hstwb_rpi_amiberry_configurations.jpg)

   - UAE4ARM

   [<img src="screenshots/hstwb_rpi_uae4arm_configurations.jpg" width="50%" alt="UAE4ARM configurations" />](screenshots/hstwb_rpi_uae4arm_configurations.jpg)

4. Click `hstwb-run-030-jit.uae` and click `Load`.
   - Amiberry
   
   [<img src="screenshots/hstwb_rpi_amiberry_configurations.jpg" width="50%" alt="Amiberry configurations" />](screenshots/hstwb_rpi_amiberry_configurations.jpg)
   
   - UAE4ARM
   
   [<img src="screenshots/hstwb_rpi_uae4arm_configurations.jpg" width="50%" alt="UAE4ARM configurations" />](screenshots/hstwb_rpi_uae4arm_configurations.jpg)

5. Enter `autostart` in name and click `Save`.
   - Amiberry

   [<img src="screenshots/hstwb_rpi_amiberry_configurations.jpg" width="50%" alt="Amiberry configurations" />](screenshots/hstwb_rpi_amiberry_configurations.jpg)

   - UAE4ARM
   
   [<img src="screenshots/hstwb_rpi_uae4arm_configurations.jpg" width="50%" alt="UAE4ARM configurations" />](screenshots/hstwb_rpi_uae4arm_configurations.jpg)

6. Click `Quit` to exit Amiga emulator.

Run Amiga emulator will now automatically start `autostart.uae` configuration.

## Configure run Amiga emulator at boot

Configure Amiga emulator to run at boot with following steps:

1. Type `hstwb` and press enter to start HstWB Installer.

   [<img src="screenshots/hstwb_rpi_1_run_hstwb.png" width="50%" alt="Run HstWB" />](screenshots/hstwb_rpi_1_run_hstwb.png)

2. Select `Setup` and press enter.

   [<img src="screenshots/hstwb_rpi_2_hstwb_main_menu.png" width="50%" alt="HstWB main menu" />](screenshots/hstwb_rpi_2_hstwb_main_menu.png)

3. Select `Raspberry Pi OS` and press enter.

   [<img src="screenshots/hstwb-installer_rpi_setup.png" width="50%" alt="HstWB setup menu" />](screenshots/hstwb-installer_rpi_setup.png)

4. Select `Change boot` and press enter.

   [<img src="screenshots/hstwb-installer_rpi_setup_raspberry_pi_os.png" width="50%" alt="HstWB setup Raspberry Pi OS" />](screenshots/hstwb-installer_rpi_setup_raspberry_pi_os.png)

5. Select `Emulator` and press enter.

   [<img src="screenshots/hstwb-installer_rpi_change_boot.png" width="50%" alt="HstWB setup Raspberry Pi OS" />](screenshots/hstwb-installer_rpi_change_boot.png)

Raspberry Pi will now start Amiga emulator at boot.

This is very useful together with autologin and autostart of Amiga emulator configuration making the Raspberry Pi start Amiga emulator and configuration when powered on.