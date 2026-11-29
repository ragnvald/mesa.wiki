How to install, upgrade and remove MESA on Windows and macOS. For the first project, continue with [[Quickstart]].

> **The Windows installer comes with MESA 5.8.0, which is not published yet.** The newest published build is 5.7.1. On Windows it is a zip archive: see [MESA 5.7.1 on Windows](#mesa-571-on-windows).

## Before you start

| | Windows | macOS |
| --- | --- | --- |
| System | Windows 11, 64-bit | Apple Silicon. MESA 5.8.0 needs macOS 15 or newer (macOS 27 recommended); the 5.7.1 build needs macOS 26 |
| Download | `MESA-<version>-setup.exe` (from 5.8.0) | `MESA_<version>_macos_<date>.dmg` |
| Administrator rights | Not needed | macOS asks for an administrator password if your account is not an administrator |

Both need at least 16 GB of memory and 8 processor cores, and several gigabytes of free disk space for a project.

Download MESA from Zenodo. [All versions](https://doi.org/10.5281/zenodo.10775727) are listed under one DOI, and [[Home]] names the newest build for each platform.

## Program and data are two separate places

- **The program** is what you install. An upgrade replaces it and removing MESA deletes it. Do not keep your own files there.
- **The data folder** holds your input data, results, reports, settings and log. You choose where it is the first time MESA starts. Installing, upgrading and removing MESA leave it alone.

## Windows

### Install

1. Close MESA if it is running.
2. Start `MESA-<version>-setup.exe`. The file is digitally signed by **Ragnvald Larsens Tjenester**. If Windows shows a warning, check that this is the publisher before you continue.
3. **License.** MESA is free software under GPL-3.0-or-later. There is nothing to accept; choose **Next**.
4. **Program and data.** The page explains the two folders described above.
5. **Destination folder.** The program normally goes to `%LocalAppData%\Programs\MESA`, for your user account only. This page is not shown when MESA is already installed.
6. **Additional tasks.** Tick the box if you want a shortcut on the desktop.
7. Choose **Install**, and then **Finish** to start MESA.

MESA is now in the Start menu.

### First start

MESA asks where to keep your data. It proposes the folder `MESA` in your Documents. If your Documents are synchronised by OneDrive or a similar service, it proposes a folder outside the synchronised area, because a project is often several gigabytes of files that change while MESA runs. Choose **Use this folder**, or pick another one first.

### Upgrade

Run the installer of the new version. It replaces the program. When MESA starts, it asks what to do if the data folder was last used with another version:

- **Continue with this data** keeps the project as it is.
- **Start with an empty project** renames the old folder, so nothing is deleted, and makes a new one.

**Coming from a version you unzipped yourself:** install as above. MESA 5.6 and later kept the data in a data folder, which the installed MESA continues to use. You can delete the old program folder when you have checked that your project opens. Versions before 5.6 kept the data in the program folder itself: do not delete that folder until you have moved `input`, `output` and `config.ini` into your data folder.

### Remove

Open **Windows Settings → Apps → Installed apps**, find **MESA** and choose **Uninstall**. The data folder stays. Delete it yourself if you no longer want the project.

### MESA 5.7.1 on Windows

There is no installer for 5.7.1. Unzip the archive into a folder of its own and start `mesa.exe`. The file `READ ME FIRST.txt` in the same folder explains where your data is kept. To remove it, delete that folder; the data folder stays.

## macOS

### Install

1. Open the downloaded `.dmg` file.
2. Drag **MESA** to the **Applications** folder.

> **Screenshot to come (macOS):** the opened disk image with MESA and the Applications folder.

<!-- MACOS SCREENSHOT PLACEHOLDER
file: images/install_macos_disk_image.png
show: the opened disk image window, with the MESA icon and the Applications folder
replace the "Screenshot to come" line above with: <img src="images/install_macos_disk_image.png">
-->

3. Eject the disk image.
4. Start MESA from Applications. The application is signed and notarised by Apple. macOS asks you to confirm that you want to open an application downloaded from the internet; choose **Open**.

> **Screenshot to come (macOS):** the question macOS asks the first time MESA is opened.

<!-- MACOS SCREENSHOT PLACEHOLDER
file: images/install_macos_first_open.png
show: the macOS dialog on the first opening of the downloaded application
replace the "Screenshot to come" line above with: <img src="images/install_macos_first_open.png">
-->

### First start

MESA asks where to keep your data and proposes the folder `MESA` in your Documents. If your Documents are synchronised to iCloud, choose a folder outside them. macOS may also ask whether MESA may use your Documents folder; allow it if that is where your data is.

> **Screenshot to come (macOS):** the window where MESA asks for the data folder.

<!-- MACOS SCREENSHOT PLACEHOLDER
file: images/install_macos_data_folder.png
show: the "Welcome to MESA" window with the proposed data folder
replace the "Screenshot to come" line above with: <img src="images/install_macos_data_folder.png">
-->

### Upgrade

Quit MESA, open the new disk image, drag **MESA** to **Applications** and choose to replace the old one. The data folder is used as it is. If it was last used with another version, MESA asks the same question as on Windows.

### Remove

Drag **MESA** from Applications to the Trash. The data folder stays.

## Running from source

Developers can run MESA from the [source code](https://github.com/ragnvald/mesa) with `python mesa.py`. See [[Technical]].

## If something goes wrong

- Maps do not show on Windows: see the notes on Microsoft Edge WebView2 in [[Troubleshooting]].
- Antivirus software slows down or blocks the first start: see [[Troubleshooting]].
