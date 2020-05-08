Download the installer for your platform of choice here: https://github.com/statisticalbiotechnology/quandenser/releases

Also, Quandenser needs Java >= 1.6 to be installed to run Dinosaur: [Java installation instructions](https://java.com/en/download/help/download_options.xml)

## Windows

1. Extract the `win64.zip` file (or `win32.zip` if you happen to still have a 32-bit Windows installation)
2. Run the `.exe` installer
3. You might get a warning from Windows Defender. To continue, click on `More info` followed by `Run anyway`:
<br /><img src="images/installation/windows_defender.jpg" /><br />
4. On the welcome screen, click `Next`:
<br /><img src="images/installation/installer_welcome.jpg" /><br />
5. Accept the license by clicking on `I Agree`:
<br /><img src="images/installation/installer_license.jpg" /><br />
6. Choose if you want to add `quandenser` to your PATH, this allows you to run the `quandenser` binary from any directory (this can also be done manually at a later stage). Click `Next`:
<br /><img src="images/installation/installer_add_to_path.jpg" /><br />
7. Choose the installation folder and click `Next`
<br /><img src="images/installation/installer_install_folder.jpg" /><br />
8. You will likely not need the start menu item for `quandenser`, so select `Do not create shortcut` and press `Next`:
<br /><img src="images/installation/installer_start_menu_folder.jpg" /><br />
9. Select `System` for components to install and click `Next`
<br /><img src="images/installation/installer_components.jpg" /><br />
10. If the installation completed successfully, you should see the following screen. Click `Finish` to exit.
<br /><img src="images/installation/installer_finished.jpg" />
11. To check if you can run `quandenser` now, open a command prompt, e.g. by searching for `cmd.exe` in the Windows search bar and opening the program `Command Prompt`. If you have not added `quandenser` to your path, navigate to the installation folder (e.g. `cd C:\Program Files\quandenser-v0-02\bin`) and run the command `quandenser -h`. This should open the help message of Quandenser.
<br /><img src="images/installation/cmd.png" />

## Ubuntu

1. Extract the `.tar.gz` file, e.g. `tar -xzf ubuntu.tar.gz`
2. Install the `.deb` package, e.g. `sudo dpkg -i quandenser-v0-02-linux-amd64.deb` (replacing `v0-02` with the current version).
3. Verify that the installation succeeded by displaying the help message: `quandenser -h`

## Fedora / RedHat

1. Extract the `.tar.gz` file, e.g. `tar -xzf fedora.tar.gz`
2. Install the `.rpm` package, e.g. `sudo rpm -i quandenser-v0-02-linux-amd64.rpm` (replacing `v0-02` with the current version).
3. Verify that the installation succeeded by displaying the help message: `quandenser -h`

## CentOS

1. Extract the `.tar.gz` file, e.g. `tar -xzf centos.tar.gz`
2. Install the `.rpm` package, e.g. `sudo yum install quandenser-v0-02-linux-amd64.rpm` (replacing `v0-02` with the current version).
3. Verify that the installation succeeded by displaying the help message: `quandenser -h`

## MacOS

1. Extract the `.zip` file
2. Run the `.dmg` installer