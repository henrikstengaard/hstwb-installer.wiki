macOS Monterey uses python v2.x as default and this is not compatible with build install entries written for python v3.x.
Running build install entries requires build install entries is run from a terminal.

Run build install entries script on macOS with following steps:

1. Navigate to `WHDLoad Packs` directory.

[<img src="screenshots/macos_build_install_entries_navigate.png" width="75%" alt="Navigate to WHDLoad Packs" />](screenshots/macos_build_install_entries_navigate.png)

2. Right click `WHDLoad Packs` directory and select `New Terminal at Folder`.

[<img src="screenshots/macos_build_install_entries_new_terminal.png" width="75%" alt="New terminal" />](screenshots/macos_build_install_entries_new_terminal.png)

3. Type `python3 build_install_entries.py .` and press enter to run build install entries script.
   - This is only needed first time running python3 command. Skip to step 9, if python3 is already installed.

[<img src="screenshots/macos_build_install_entries_python3_run.png" width="75%" alt="Run build install entries script" />](screenshots/macos_build_install_entries_python3_run.png)

4. Click `Install` to install command line developer tools.

[<img src="screenshots/macos_build_install_entries_python3_install.png" width="75%" alt="Install command line developer tools" />](screenshots/macos_build_install_entries_python3_install.png)

5. Click `Agree` to agree Command Line Tools License Agreement.

[<img src="screenshots/macos_build_install_entries_python3_license.png" width="75%" alt="Agree command line developer tools license agreement" />](screenshots/macos_build_install_entries_python3_license.png)

6. Wait for command line developer tools to install.

[<img src="screenshots/macos_build_install_entries_python3_installing.png" width="75%" alt="Installing command line developer tools" />](screenshots/macos_build_install_entries_python3_installing.png)

7. Click `Done` when command line developer tools is installed.

[<img src="screenshots/macos_build_install_entries_python3_installed.png" width="75%" alt="Command line developer tools is installed" />](screenshots/macos_build_install_entries_python3_installed.png)

8. Type `python3 build_install_entries.py .` again and press enter to run build install entries script.

[<img src="screenshots/macos_build_install_entries_python3_run.png" width="75%" alt="Run build install entries script" />](screenshots/macos_build_install_entries_python3_run.png)

9. Wait for build install entries script to complete.

[<img src="screenshots/macos_build_install_entries_python3_complete.png" width="75%" alt="Build install entries script complete" />](screenshots/macos_build_install_entries_python3_complete.png)

Build install entries script has completed running and WHDLoad Packs can now be used to install demos, games or magazines.