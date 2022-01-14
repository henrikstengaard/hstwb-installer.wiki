To automate installation of Amiga OS and Kickstart roms HstWB Installer requires files are copied to `amigaos` and `kickstart` directory.

## Copy Amiga OS files

Copy Amiga OS files with following steps:
1. Automatically using Cloanto Amiga Forever:
   - **Cloanto Amiga Forever contains Amiga OS 3.1 adf files and Kickstart 3.1 rom for A1200 and kickstart roms for running WHDLoad!**
   1. Insert Cloanto Amiga Forever cd/dvd-rom or mount iso.
   2. Windows: Double-click "hstwb_image_setup.cmd" in Windows Explorer.
   3. macOS: Double-click "hstwb_image_setup.command" in macOS Finder.
   4. Ubuntu: Double-click "HstWB Image Setup" in Ubuntu Files.
   5. Linux: Type "./hstwb_image_setup.sh" and press enter in terminal. 
2. Manually:
   - **For optimal Amiga OS installation, don't copy files for all Amiga OS'es. Only copy files for one Amiga OS to install!**
   - Amiga OS 3.9:
     - See [Amiga OS 3.9 files](#Amiga-OS-3.9-files) for Amiga OS 3.9 files to copy.
     - Copy Amiga OS 3.9 iso and Boing Bag update lha files to `amigaos`, `amiga-os-3.9` directory for Amiga OS 3.9 installation. **Amiga OS 3.9 iso file must have filename `AmigaOS3.9.iso`.**
     - Optionally copy Amiga OS 3.9 Boing Bag 1 update lha file to `amigaos`, `amiga-os-3.9` directory for Amiga OS 3.9 Boing Bag 1 update installation together with Amiga OS 3.9 installation. **Amiga OS 3.9 Boing Bag 1 update lha file must have filename `BoingBag39-1.lha`.**
     - Optionally copy Amiga OS 3.9 Boing Bag 2 update lha file to `amigaos`, `amiga-os-3.9` directory for Amiga OS 3.9 Boing Bag 2 update installation together with Amiga OS 3.9 installation. **Amiga OS 3.9 Boing Bag 2 update lha file must have filename `BoingBag39-2.lha`.**
     - **Don't copy Kickstart 3.2.1, 3.2, 3.1.4 roms for Amiga OS 3.1 installation.**
        
     [<img src="screenshots/hstwb_self_install_amigaos_3.9.png" width="50%" alt="HstWB Self Install Amiga OS 3.9" />](screenshots/hstwb_self_install_amigaos_3.9.png)

   - Amiga OS 3.2:
     - See [Amiga OS 3.2 files](#amiga-os-32-files) for Amiga OS 3.2 files to copy.
     - Copy Amiga OS 3.2 adf files to `amigaos`, `amiga-os-3.2` directory for Amiga OS 3.2 installation.

     [<img src="screenshots/hstwb_self_install_amigaos_3.2.png" width="50%" alt="HstWB Self Install Amiga OS 3.2" />](screenshots/hstwb_self_install_amigaos_3.2.png)

   - Amiga OS 3.2.1:
     - See [Amiga OS 3.2.1 files](#amiga-os-321-files) for Amiga OS 3.2.1 files to copy.
     - Optionally copy Amiga OS 3.2.1 adf files to `amigaos`, `amiga-os-3.2.1` directory for Amiga OS 3.2.1 installation together with Amiga OS 3.2 installation. Amiga OS 3.2.1 requires Amiga OS 3.2 files are copied.

     [<img src="screenshots/hstwb_self_install_amigaos_3.2.1.png" width="50%" alt="HstWB Self Install Amiga OS 3.2" />](screenshots/hstwb_self_install_amigaos_3.2.1.png)

   - Amiga OS 3.1.4:
     - See [Amiga OS 3.1.4 files](#amiga-os-314-files) for Amiga OS 3.1.4 files to copy.
     - Copy Amiga OS 3.1.4 adf files to `amigaos`, `amiga-os-3.1.4` directory for Amiga OS 3.1.4 installation.
     - Optionally copy Amiga OS 3.1.4.1 adf file to `amigaos`, `amiga-os-3.1.4` directory for Amiga OS 3.1.4.1 installation together with Amiga OS 3.1.4 installation.
     - Optionally copy Amiga OS 3.1.4 icon pack lha file to `amigaos`, `amiga-os-3.1.4` directory for Amiga OS 3.1.4 icon pack installation together with Amiga OS 3.1.4 installation.
     - **Don't copy Kickstart 3.2.1, 3.2 roms for Amiga OS 3.1.4 installation.**

     [<img src="screenshots/hstwb_self_install_amigaos_3.1.4.png" width="50%" alt="HstWB Self Install Amiga OS 3.1.4" />](screenshots/hstwb_self_install_amigaos_3.1.4.png)

   - Amiga OS 3.1:
     - See [Amiga OS 3.1 files](#amiga-os-31-files) for Amiga OS 3.1 files to copy.
     - Copy Amiga OS 3.1 adf files to `amigaos`, `amiga-os-3.1` directory for Amiga OS 3.1 installation.
     - **Don't copy Kickstart 3.2.1, 3.2, 3.1.4 roms for Amiga OS 3.1 installation.**

     [<img src="screenshots/hstwb_self_install_amigaos_3.1.png" width="50%" alt="HstWB Self Install Amiga OS 3.1" />](screenshots/hstwb_self_install_amigaos_3.1.png)

## Copy Kickstart files

Copy Kickstart files with following steps:
- See [Kickstart files](#Kickstart-files) for Kickstart rom files to copy.
- Amiga OS 3.2:
  - Copy Kickstart 3.2.1 or 3.2 A1200 rom to `kickstart` directory located in `ROM` directory with Amiga OS 3.2 cd-rom and Amiga OS 3.2.1 update.
- Amiga OS 3.1.4:
  - Copy Kickstart 3.1.4 rom to `kickstart` directory located in `ROMs` and `unsplit_unswapped` directory with Amiga OS 3.1.4 files.
- Amiga OS 3.1:
  - Copy Kickstart 3.1 A1200 rom to `kickstart` directory.
- WHDLoad Kickstart roms either Coanto Amiga Forever or own dumps of kickstart roms.

[<img src="screenshots/hstwb_self_install_kickstart.png" width="50%" alt="HstWB Self Install Amiga OS 3.1" />](screenshots/hstwb_self_install_kickstart.png)

## Amiga OS 3.9 files

List of Amiga OS 3.9 files to copy:
- AmigaOS3.9.iso
- BoingBag39-1.lha (*)
- BoingBag39-2.lha (*)

Files with (*) are optional and not required to install Amiga OS 3.9, but recommended for a full installation of Amiga OS 3.9.

## Amiga OS 3.2 files

List of Hyperion Entertainment Amiga OS 3.2 files to copy:
- Backdrops3.2.adf (*)
- Classes3.2.adf
- DiskDoctor.adf (*)
- Extras3.2.adf
- Fonts.adf
- GlowIcons3.2.adf (*)
- HDSetup3.2.adf (*)
- Install3.2.adf
- Locale.adf
- Locale-DE.adf (*)
- Locale-DK.adf (*)
- Locale-EN.adf (*)
- Locale-ES.adf (*)
- Locale-FR.adf (*)
- Locale-GR.adf (*)
- Locale-IT.adf (*)
- Locale-NL.adf (*)
- Locale-NO.adf (*)
- Locale-PL.adf (*)
- Locale-PT.adf (*)
- Locale-RU.adf (*)
- Locale-SE.adf (*)
- Locale-TR.adf (*)
- Locale-UK.adf (*)
- MMULibs.adf (*)
- ModulesA1200_3.2.adf (*)
- ModulesA2000_3.2.adf (*)
- ModulesA3000_3.2.adf (*)
- ModulesA4000D_3.2.adf (*)
- ModulesA4000T_3.2.adf (*)
- ModulesA500_3.2.adf (*)
- ModulesA600_3.2.adf (*)
- ModulesCD32_3.2.adf (*)
- Storage3.2.adf
- Workbench3.2.adf

Files with (*) are optional and not required to install Amiga OS 3.2, but recommended for a full installation of Amiga OS 3.2.

## Amiga OS 3.2.1 files

List of Hyperion Entertainment Amiga OS 3.2.1 files to copy:
- Classes3.2.1.adf
- DiskDoctor.adf (*)
- Locale3.2.1-DE.adf (*)
- Locale3.2.1-DK.adf (*)
- Locale3.2.1-EN.adf (*)
- Locale3.2.1-ES.adf (*)
- Locale3.2.1-FR.adf (*)
- Locale3.2.1-GR.adf (*)
- Locale3.2.1-IT.adf (*)
- Locale3.2.1-NL.adf (*)
- Locale3.2.1-NO.adf (*)
- Locale3.2.1-PL.adf (*)
- Locale3.2.1-PT.adf (*)
- Locale3.2.1-RU.adf (*)
- Locale3.2.1-SE.adf (*)
- Locale3.2.1-TR.adf (*)
- Locale3.2.1-UK.adf (*)
- ModulesA1200_3.2.1.adf (*)
- ModulesA2000_3.2.1.adf (*)
- ModulesA3000_3.2.1.adf (*)
- ModulesA4000D_3.2.1.adf (*)
- ModulesA4000T_3.2.1.adf (*)
- ModulesA500_3.2.1.adf (*)
- ModulesA600_3.2.1.adf (*)
- ModulesCD32_3.2.1.adf (*)
- Update3.2.1.adf

Files with (*) are optional and not required to install Amiga OS 3.2.1, but recommended for a full installation of Amiga OS 3.2.1.

Note Amiga OS 3.2.1 requires Amiga OS 3.2 files are copied.

## Amiga OS 3.1.4 files

List of Hyperion Entertainment Amiga OS 3.1.4 files to copy:
- AmigaOS-3.1.4-IconPack.lha (*)
- Extras3_1_4.adf
- Fonts.adf
- Install3_1_4.adf
- Locale.adf
- ModulesA1200_3.1.4.adf (*)
- ModulesA2000_3.1.4.adf (*)
- ModulesA3000_3.1.4.adf (*)
- ModulesA4000D_3.1.4.adf (*)
- ModulesA4000T_3.1.4.adf (*)
- ModulesA500_3.1.4.adf (*)
- ModulesA600_3.1.4.adf (*)
- Storage3_1_4.adf
- Update3.1.4.1.adf (*)
- Workbench3_1_4.adf

Files with (*) are optional and not required to install Amiga OS 3.1.4, but recommended for a full installation of Amiga OS 3.1.4.

Only single module adf file is included with Amiga OS 3.1.4 version bought.

## Amiga OS 3.1 files

List of Cloanto Amiga Forever Amiga OS 3.1 files to copy:
- amiga-os-310-extras.adf
- amiga-os-310-fonts.adf
- amiga-os-310-install.adf
- amiga-os-310-locale.adf
- amiga-os-310-storage.adf
- amiga-os-310-workbench.adf

## Kickstart files

Hyperion Entertainment Kickstart 3.2.1 rom files:
- A1200.47.102.rom
- CDTVA500A600A2000.47.102.rom

Hyperion Entertainment Kickstart 3.2 rom files:
- kicka1200.rom
- kickCDTVa1000a500a2000a600.rom

Hyperion Entertainment Kickstart 3.1.4 rom files (only emulation_or_maprom and unsplit_unswapped roms can be used):
- kick.a1200.46.143
- kick.a500.46.143

Cloanto Amiga Forever Kickstart rom files:
- amiga-os-120.rom
- amiga-os-130.rom
- amiga-os-310-a600.rom
- amiga-os-310-a1200.rom
- amiga-os-310-a4000.rom
- rom.key