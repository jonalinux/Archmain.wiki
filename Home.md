


# Description
![image](https://user-images.githubusercontent.com/103053714/218285431-22d91ef8-e6bc-4b0b-b192-5e771dd693c1.png)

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


## Configuration

The installation script will automatically set up the configuration and create two files:
- `checkupdates.desktop` in `~/.config/autostart/` to start the checkupdates script at login.
- `archmain.desktop` in `~/.local/share/applications/` to start the `archmain` application.

The configuration directory is located at `~/.config/archmain/`.

The following steps are performed in the code to set up the configuration:

The script checks if base-devel is installed and installs it if it is not.
The script checks if pikaur is installed and installs it if it is not.
The script checks if all required packages are installed and installs any missing packages.
The script installs the required Python packages.
The script sets up the configuration by creating a .config/archmain directory in the user's home directory and copying all necessary files to it.
The script creates two desktop files for checkupdates and archmain in the appropriate directories.
The script makes all necessary files executable.
The script enables and starts the syslog-ng service.