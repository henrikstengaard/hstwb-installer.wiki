# Writing a HDF image to CF/SD card using Win32DiskImager

This tutorial describes step by step how to write an HDF image to a CF/SD card using Win32DiskImager, which can be connected to eg. A1200 or A600 internal IDE port using a CF/SD to IDE adapter.

Only RDB images will work, when written to a CF/SD card. If unsure about RDB, use WinUAE to check if HDF is in RDB mode with following steps:

1. Start WinUAE.
2. Click "CD & Hard drives".
3. Click "Add hardfile...".
4. Click "..." next to path and select HDF file.
5. If "RDB mode" button is grayed out and it says "RDSK...@+......." in the textbox grayed out in the middle, then the HDF is in RDB mode.

![winuae_hdf_rdb_mode.png](screenshots/winuae_hdf_rdb_mode.png?raw=true)

If HDF is in RDB mode, then proceed.

**1. Start Win32DiskImager.**

Click folder icon to select HDF file.

![win32diskimager_start.png](screenshots/win32diskimager_start.png?raw=true)

**2. Select HDF file to write.**

Change file type to "\*.\*" from the dropdown menu above "Open" button.

Select HDF file to write eg. "C:\Temp\4GB\4gb.hdf".

![win32diskimager_select.png](screenshots/win32diskimager_select.png?raw=true)

**3. Select device and write**

Select device to write HDF file to from device dropdown menu matching the CF/SD card to write to.

Click "Write" button to start writing image to device.

![win32diskimager_ready.png](screenshots/win32diskimager_ready.png?raw=true)

**4. Confirm overwriting selected device**

Double check you have selected the correct device to write to as it will overwrite and destroy it's current content.

Click "Yes" to confirm writing to device, if correct device is selected.

![win32diskimager_confirm.png](screenshots/win32diskimager_confirm.png?raw=true)

**5. Wait for write to finish**

HDF file is being written to device, which can take 10-30 minutes depending on USB and CF/SD card performance.

![win32diskimager_writing.png](screenshots/win32diskimager_writing.png?raw=true)

**6. Write completed**

Writing HDF file to device completed succesfully and Win32DiskImager can be closed.

![win32diskimager_done.png](screenshots/win32diskimager_done.png?raw=true)

Remember to properly remove the device from Windows to avoid corrupting the device, before unplugging it from the computer.

CF/SD card can now be used either in emulator or on real Amiga.
