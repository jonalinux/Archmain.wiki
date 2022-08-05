# Archmain wiki! ![](https://github.com/SlavkoPekaric/Country-Flags-Responsive-CSS-Sprite/blob/master/img/separate/uk.png?raw=true)

**Archmain** is an update notification script for the **Arch Linux** distro, which allows you to install both Arch packages and **AUR** packages.

The script written in the shell starts up when the system is switched on using the autostart function, with a consumption of less than 600kb of ram memory, it remains in a loop, checking for updates every 60 seconds. The script writes all the necessary information needed by the GUI, and sends any notifications via libnotify to report various updates. 

## Dependences

* base-devel
* git
* wget
* tk
* pikaur
* libnotify
* pacman-contrib

## GUI

![Screenshot from 2022-08-05 13-08-10](https://user-images.githubusercontent.com/103053714/183074342-c30bd890-ddc1-4aa5-b87d-f4e21d9873f8.png)


### Update list
The area of the list where information regarding the available updates is loaded.
### System Info
information on some system data such as the current kernel version, the number of packages installed, the RAM memory in use, the disk space in use, the amount of cache, the presence of orphaned packages, etc.
### Settings
Some settings such as the Delay option: it is possible to set a delay in minutes for checking for updates and notifying them, the standard value is 60 minutes.
### Buttons Install
It is possible to install All updates via the _Install_ button, or only packages via Pacman without AUR via the _Pacman only_ button.
### Refresh Data
Show if the Delay function is on or not and how the script will refresh the gui, then check for updates again.

## Install

- git clone https://github.com/JonathanSanfilippo/Archmain.git
- cd Archmain-main
- chmod +x ./install.sh
- ./install.sh


