


# Description

The GUI is built using Python and the Tkinter library, and is designed to be simple and intuitive to use. The interface includes buttons for installing, removing, updating, and clearing the cache of packages. Additionally, the interface includes a label that displays the current size of the cache of packages.

![Screenshot from 2023-02-12 04-19-38](https://user-images.githubusercontent.com/103053714/218292833-48d81e56-2cf0-4130-8da8-15200f9e5811.png)


The GUI uses the pikaur package manager, which is a popular AUR helper for Arch Linux. The pikaur command-line utility is used to perform the various package management tasks, and the output of these commands is displayed in a terminal window within the GUI.

The source code is available on GitHub and can be easily modified to suit the needs of individual users. The code is well-commented and easy to understand, making it a great starting point for anyone interested in creating a similar project.

## Getting Started
Getting Started with the Arch Linux Package Manager GUI, you will need to have a working installation of Arch Linux with the Tkinter library installed. Additionally, you will need to have the pikaur package manager installed.

Once these requirements are met, simply clone the repository and run the script using Python. The GUI will launch and you can start using it to manage your packages.

### Using the GUI 
The GUI is simple to use and provides an easy way to perform common package management tasks. To install a package, just enter the name of the package in the text box and press the button for the option you want to use, the options are: search, install, remove, ignore during an upgrade, downgrade from the remote server archlinux or from caches if available.

it is possible to consult the console for updates, the processes for system consumption, the logs of the management of the updated and installed packages, and the system logs.

Maintenance cleaning is available via the bottom of the window, it is possible to delete the home cache, empty the trash, clean the cache of unused packages, the AURhelper packages and remove any orphaned packages, update the mirrorlists and view the list of servers.

### Contributing
If you would like to contribute to this project, please fork the repository and submit a pull request with your changes. Your contributions are greatly appreciated! 

# Tools
## List of tools used by the software.

- [Pikaur](https://github.com/actionless/pikaur)
- [Downgrade](https://github.com/archlinux-downgrade/downgrade)
- [Reflector](https://xyne.dev/projects/reflector/)
- [Pacman Contrib](https://gitlab.archlinux.org/pacman/pacman-contrib)
- [Syslog-ng](https://github.com/syslog-ng/syslog-ng)

## Flags
- Instead of trying to be smarter than pacman (by using `--nodeps` `--force` `--ask` `--noconfirm` and so) it just interactively tells pacman what to do. If pacman asks some unexpected question, the user will be just able to answer it manually.

- ![image](https://user-images.githubusercontent.com/103053714/218345098-8e6f7d5b-e837-472e-a623-eaaae4ffb577.png)



# Installation

## Dependencies

All dependencies are verified and installed by the installation script install.sh.

* git
* pacman-contrib
* downgrade
* tk
* reflector
* python-pip
* libnotify
* jq
* wget
* syslog-ng
* base-devel
* pikaur
* psutil (Python package)
* customtkinter (Python package)
* pillow (Python package)

there are three ways to approach the installation: one from the terminal by cloning from the repository, and two others by downloading the archives from the github page, in this case from the master or from the release.

![sss](https://user-images.githubusercontent.com/103053714/218286333-cd8b6fce-6cf1-4318-a2e4-c7f0a12e1bb6.png)

### from the terminal

- `git clone https://github.com/jonathansanfilippo/archmain.git`
- `cd archmain`
- `chmod +x *`
- `./install.sh`
- `reboot` --- important!


### from the Master

- Download archive from the master
- `cd Archmain-main`
- `chmod +x *`
- `./install.sh`
- `reboot` --- important!


### from the Release

- Download archive from the release
- `cd Archmain-XXX` (put number of release)
- `chmod +x *`
- `./install.sh`
- `reboot` --- important!





## Configuration

The installation script will automatically set up the configuration and create two files:
- `checkupdates.desktop` in `~/.config/autostart/` to start the checkupdates script at login.
- `archmain.desktop` in `~/.local/share/applications/` to start the `archmain` application.

The configuration directory is located at `~/.config/archmain/`.

## Compatible terminals
    "gnome-terminal",
    "konsole",
    "xfce4-terminal",
    "kgx",
    "lxterminal",
    "mate-terminal",
    "deepin-terminal",
    "qterminal",
    "terminator",
    "tilix",
    "terminology",
    "xterm",
    "sakura"

The following steps are performed in the code to set up the configuration:

The script checks if base-devel is installed and installs it if it is not.
The script checks if pikaur is installed and installs it if it is not.
The script checks if all required packages are installed and installs any missing packages.
The script installs the required Python packages.
The script sets up the configuration by creating a .config/archmain directory in the user's home directory and copying all necessary files to it.
The script creates two desktop files for checkupdates and archmain in the appropriate directories.
The script makes all necessary files executable.
The script enables and starts the syslog-ng service.

## syslog TAB 
- [May use more system resources]

![image](https://user-images.githubusercontent.com/103053714/218288924-52b6924f-bd47-4637-b2a5-9f11e2b92dc7.png)

- To activate the syslog tab, you need to press the syslog button at the bottom to change the permissions and allow reading. Be aware that this will only activate reading for one session at a time for your security. The window will close after you confirm by entering the password, simply re-open the application again.

![Screenshot from 2023-02-12 03-30-06](https://user-images.githubusercontent.com/103053714/218291721-6fdc2bcf-d3a1-47a9-9bb6-e2cf2c80f268.png)
