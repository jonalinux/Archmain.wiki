# Welcome to the Archmain wiki! ![](https://github.com/SlavkoPekaric/Country-Flags-Responsive-CSS-Sprite/blob/master/img/separate/uk.png?raw=true)

![cover_fb](https://user-images.githubusercontent.com/103053714/183268081-fe3e009c-6df2-4f32-b665-8eb74692730e.png)

**Archmain** is a maintenance script for the **Arch Linux** system. Which allows you to install both official packages and **AUR** packages, update all packages, also update the mirrorlist and rollback corrupted packages.

The Gui written in python shows a convenient dashboard for the user, where to check the system status.
The automatic check at system start is every 15 min.

![Screenshot from 2022-08-21 12-45-07](https://user-images.githubusercontent.com/103053714/185791886-816153b1-2e24-464f-b534-282ca76e2e51.png)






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
* downgrade
* reflector

## GUI


### Graphics console
The area of the list where information about available updates is loaded, other miscellaneous status information is also provided. The console area is only for reading output, therefore it is not possible to interact in writing.

### System Info
information on some system data such as the current kernel version, the number of packages installed, the RAM memory in use, the disk space in use, the amount of cache, the presence of orphaned packages, etc.

### Settings
Some settings such as the Delay option: it is possible to set a delay in minutes for checking for updates and notifying them, the standard value is 60 minutes.

### Buttons Install
It is possible to install All updates via the Install button, or only packages via Pacman without AUR via the Exclude AUR button.

### Mirrorlist
it is possible to update the list of mirrors through the mirrorlist button.

![Screenshot from 2022-08-06 23-19-57](https://user-images.githubusercontent.com/103053714/183267704-c9004b26-8ee0-4acb-a76a-a45c62cbe360.png)

### Reflector
Update the list of mirrors using the reflector option by entering the country in the appropriate field. Select the HTTP / HTTPS mirrors synchronized in the last 12 hours and located according to the chosen country and overwrite the /etc/pacman.d/mirrorlist file with the results.


### Check now
it is possible to manually check for new updates through the check now button.

### Rollback
It is possible to rollback every single package by typing the name in the rollback form, the list of possible choices between local and official ones will be loaded from the Arch Linux archive server.

![Screenshot from 2022-08-06 23-18-44](https://user-images.githubusercontent.com/103053714/183267685-393d9f2d-a5b1-41bb-b36a-15f80c256af3.png)

### last update
each time an update is performed, a log is written with the latest updates performed.


### Clear Buttons
It is possible to manage the maintenance of the Arch Linux system by cleaning Cache and orphaned Packages.


### Package Installation
It is possible to install both AUR and Pacman packages by typing in the search form the exact name of the existing package for example "google-chrome"

![Screenshot from 2022-08-06 23-30-09](https://user-images.githubusercontent.com/103053714/183267894-a50fc630-0440-4e12-8198-5e93b4985629.png)



## Install

- git clone https://github.com/JonathanSanfilippo/Archmain.git
- cd Archmain-main
- chmod +x ./install.sh
- ./install.sh


## Uninstall
- chmod +x ./uninstall
- ./uninstall


