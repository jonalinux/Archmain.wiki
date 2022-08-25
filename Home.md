
![repository-open-graph-template](https://user-images.githubusercontent.com/103053714/185956158-451c12a6-2fcd-4e18-aec5-3b6fc7be4c5b.png)



**Archmain** - **Archlinux Manager GUI** is an update notification script for the Arch Linux distribution, which allows you to install both Arch packages and AUR packages, and to manage important system settings.

The Gui written in python shows a convenient dashboard for the user, where to check the system status.


## How does it work.
Archmain is a python application for controlling all important functions of the Arch Linux system.

The main control script (data.sh) is written in bash, and at startup by default it checks for updates every hour, this setting is customizable from the python interface (Archmain.py). In addition to checking for possible AUR and pacman updates, the script checks for updates of the application itself, updates that from version 225 are installed without cloning everything again, but with a simple click from the notification. It also checks Which terminal you are using and if it has changed in the meantime.

From version 224 it is possible to implement ClamAV management via python interface, it is possible to configure this function, read the ClamAV chapter.

Through the application it is possible to install or remove Aur or Pacman packages with one click,
leaving the compilation and management to Pikaur.
it is possible to regenerate the mirrorlist, rank mirrors of the servers, and install all updates for Arch Linux which will be notified conveniently by libnotify.

It is also possible to check the list of the latest updates performed to make a possible rollback in all simplicity by inserting the package name in the form will open downgrade that will allow you to perform the rollback via the Arch Linux server or via the local cache, other simple functions for maintenance are the possibility to empty these package caches or the home cache or to remove possible orphaned elements.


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
* otf-font-awesome | 6.1.2-1 Free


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


### Reflector
Update the list of mirrors using the reflector option by entering the country in the appropriate field. Select the HTTP / HTTPS mirrors synchronized in the last 12 hours and located according to the chosen country and overwrite the /etc/pacman.d/mirrorlist file with the results.


### Check now
it is possible to manually check for new updates through the check now button.

### Rollback
It is possible to rollback every single package by typing the name in the rollback form, the list of possible choices between local and official ones will be loaded from the Arch Linux archive server.


### last update
each time an update is performed, a log is written with the latest updates performed.


### Clear Buttons
It is possible to manage the maintenance of the Arch Linux system by cleaning Cache and orphaned Packages.


### Package Installation
It is possible to install both AUR and Pacman packages by typing in the search form the exact name of the existing package for example "google-chrome"

### ClamAV
![Screenshot from 2022-08-24 21-03-39](https://user-images.githubusercontent.com/103053714/186514696-166d7cb8-4a9f-49ac-8ff7-a7278af6192f.png)

Added settings for the Archmain script with ClamAV, this novelty does not impose a dependency it will be possible to enable or disable this feature.

How does it work
If you have not installed ClamAV the script at every system start will notice this and will close itself until the next start where it will check again if clamav is installed in the system.

If ClamAV is already installed in the system, but you want to use your own configuration as a script created by you for example, just set 000 in the Av Set Check option to keep the configuration disabled in Archmain, this option is default to the first one installation.

If you have installed ClamAV and want to use the daily scan script with Archmain, just enter a time in AV Set Check for example 18 which corresponds to 18:00, in this way the script will be enabled immediately, note that if you have installed ClamAV after Archmain it will be necessary to reboot the machine to relaunch the script which, not having found ClamAV before, closed automatically.

Set the directory that ClamAV has to scan at the specified time, note that if you have set 18 or 18:00, it will be scanned between 18:00 and 18:59 this depends on what minute the script acquired the information .

It is possible to use the manual scan from the button placed in the ClamAV setting, and also to see the last log of the automatic scan that of the manual scan will be displayed immediately.

The manual and automatic scans have different priorities, the automatic one works in low mode to allow you not to load the system in use.

 The nice levels go from -20 to 19.

 -20 is the lowest nice level, which gives it the highest priority. 
 19 is the highest nice level, which gives it the lowest priority. Just think of the nice level as 
 "The ability of the program to play nice with other programs." The higher the nice level, the more the program will get out of the way of other programs. 
 The lower the nice level, the more it will stop other programs from using system resources.

 The scheduling class. 0 for none, 1 for real time, 2 for best-effort, 3 for idle.

 Idle
 A program running with idle io priority will only get disk time when no other 
 program has asked for disk io for a defined grace period. The impact of idle io 
 processes on normal system activity should be zero. This scheduling class does not take a priority argument. 

False Positives can happen if there has been an interruption or any error that leads to the script not being able to read the log with the scan result, we recommend that you retry the scan or check the log, if the log has virus value zero is a false positive.

Freshclam, ClamAV updates are automatic.


## Install

- git clone https://github.com/JonathanSanfilippo/Archmain.git
- cd Archmain-main
- chmod +x ./install.sh
- ./install.sh


## Uninstall
- chmod +x ./uninstall
- ./uninstall


