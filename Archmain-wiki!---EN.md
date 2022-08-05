# Archmain wiki! ![](https://github.com/SlavkoPekaric/Country-Flags-Responsive-CSS-Sprite/blob/master/img/separate/uk.png?raw=true)

**Archmain** is an update notification script for the **Arch Linux** distro, which allows you to install both Arch packages and **AUR** packages.

The script written in the shell starts up when the system is switched on using the autostart function, with a consumption of less than 600kb of ram memory, it remains in a loop, checking for updates every 60 seconds and sends any notifications via libnotify to report various updates. . The script refresh.sh writes all the necessary information needed by the GUI. 

![Screenshot from 2022-08-05 16-29-07](https://user-images.githubusercontent.com/103053714/183110874-b477ad5e-bc9a-4087-904f-4a3b0846cd02.png)

![Screenshot from 2022-08-05 22-07-56](https://user-images.githubusercontent.com/103053714/183184901-b073fb0e-4dc8-47df-a460-67355cfebd93.png)




## Compatible terminals
Archmain is compatible with the following terminals:

* T1 = "gnome-terminal"
* T2 = "konsole"
* T3 = "xfce4-terminal"
* T4 = "kgx"
* T5 = "lxterminal"
* T6 = "alacritty"
* T7 = "mate-terminal"
* T8 = "deepin-terminal"
* T9 = "qterminal"
* T10 = "terminator"
* T11 = "tilix"
* T12 = "xterm"

## Dependences

* base-devel
* git
* wget
* tk
* pikaur
* libnotify
* pacman-contrib

## GUI

![Screenshot from 2022-08-05 21-56-27](https://user-images.githubusercontent.com/103053714/183174783-4de8451c-eb13-49ef-a78c-5a97136e73a1.png)




### Update list
The area of the list where information regarding the available updates is loaded.
### System Info
information on some system data such as the current kernel version, the number of packages installed, the RAM memory in use, the disk space in use, the amount of cache, the presence of orphaned packages, etc.
### Settings
Some settings such as the Delay option: it is possible to set a delay in minutes for checking for updates and notifying them, the standard value is 60 minutes.
### Buttons Install
It is possible to install All updates via the _Install_ button, or only packages via Pacman without AUR via the _Pacman only_ button.
### Next Check
Show if the Delay function is on or not and how the script will refresh the gui, then check for updates again.
### Clear Buttons
It is possible to manage the maintenance of the Arch Linux system by cleaning Cache and orphaned Packages.

![Screenshot from 2022-08-05 16-25-48](https://user-images.githubusercontent.com/103053714/183109859-ec5e3560-947b-479d-b5ec-95e09d5d1cb5.png)


### Package Installation
It is possible to install both AUR and Pacman packages by typing in the search form the exact name of the existing package for example "google-chrome"

![Screenshot from 2022-08-05 16-18-53](https://user-images.githubusercontent.com/103053714/183108522-1334d9e3-da29-4444-96ff-c425f77e5605.png)


## Install

- git clone https://github.com/JonathanSanfilippo/Archmain.git
- cd Archmain-main
- chmod +x ./install.sh
- ./install.sh


