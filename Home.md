
![repository-open-graph-template](https://user-images.githubusercontent.com/103053714/185956158-451c12a6-2fcd-4e18-aec5-3b6fc7be4c5b.png)



**Archmain** - **Archlinux Manager GUI** is an update notification script for the Arch Linux distribution, which allows you to install both Arch packages and AUR packages, and to manage important system settings.

The Gui written in python shows a convenient dashboard for the user, where to check the system status.


## How does it work.
Archmain is a python application for controlling all important functions of the Arch Linux system.

The main control script (data.sh) is written in bash, and at startup by default it checks for updates every hour, this setting is customizable from the python interface (Archmain.py). In addition to checking for possible AUR and pacman updates, the script checks for updates of the application itself, updates that from version 225 are installed without cloning everything again, but with a simple click from the notification. It also checks Which terminal you are using and if it has changed in the meantime.

### Video example update version
https://user-images.githubusercontent.com/103053714/186715571-be994ee1-8171-466f-9883-b83b07bdb8de.mp4



From version 224 it is possible to implement ClamAV management via python interface, it is possible to configure this function, read the ClamAV chapter.

Through the application it is possible to install or remove Aur or Pacman packages with one click,
leaving the compilation and management to Pikaur.
it is possible to regenerate the mirrorlist, rank mirrors of the servers, and install all updates for Arch Linux which will be notified conveniently by libnotify.

It is also possible to check the list of the latest updates performed to make a possible rollback in all simplicity by inserting the package name in the form will open downgrade that will allow you to perform the rollback via the Arch Linux server or via the local cache, other simple functions for maintenance are the possibility to empty these package caches or the home cache or to remove possible orphaned elements.


## Compatible terminals

Archmain is compatible with the following terminals:

* gnome-terminal
* konsole
* xfce4-terminal
* kgx
* lxterminal
* alacritty
* mate-terminal
* deepin-terminal
* qterminal
* terminator
* tilix
* xterm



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
* otf-font-awesome Free


## GUI

![Screenshot from 2022-08-26 23-13-39](https://user-images.githubusercontent.com/103053714/186997459-e524ddcb-fb69-476b-ad92-905c97959bc8.png)





### Console
The area of the list where information about available updates is loaded, other miscellaneous status information is also provided. The console area is only for reading output, so it is not possible to interact in writing.

### Status
Manually checking for updates and system status information.

### Various services
Various services such as cleaning home caches, installed packages, and removing orphaned packages.

### Rank server mirrors
load the list of servers in order of network speed.

### Set Check Updates
set a time in minutes to tell the script how often it should check for updates, this standard setting is set to 60 minutes.

### Set Check Delay
set a time in minutes to tell the script how long it should delay checks and then defer updates since the last notification, the default is 60 minutes.


### Reflector
Update the list of mirrors using the reflector option by entering the country in the appropriate field. Select the HTTP / HTTPS mirrors synchronized in the last 12 hours and located according to the chosen country and overwrite the /etc/pacman.d/mirrorlist file with the results.

### Rollback 
It is based on the Downgrade script enter the package name in the field and roll back through the local cache or Arch linux Archive.

downgrade — A Bash script to downgrade one (or multiple) packages, by using the pacman cache or the [Arch Rollback Machine](https://wiki.archlinux.org/title/Arch_Rollback_Machine)
.
Arch Linux Archive
The [Arch Linux Archive](https://wiki.archlinux.org/title/Arch_Linux_Archive) is a daily snapshot of the [official repositories](https://wiki.archlinux.org/title/Official_repositories). It can be used to [install a previous package version](https://wiki.archlinux.org/title/Arch_Linux_Archive#How_to_downgrade_one_package), or [restore the system to an earlier date](https://wiki.archlinux.org/title/Arch_Linux_Archive#How_to_restore_all_packages_to_a_specific_date).

### Last Installed Updates
use this to see the latest Aur or pacman updates in the console to fix any rollbacks

### Exclude AUR Updates
use this option to upgrade by installing pacman updates only and excluding AUR, when the user wants to manually build their AUR packages.

### Exclude packages from updates
It is possible through this package from the AUR and pacman form updates.
**video example** https://user-images.githubusercontent.com/103053714/186936326-e1d95be8-64e9-42a4-9aa6-bc5265ad70a8.mp4



### Install or Remove AUR & Pacman packages 
It is possible to install both AUR and Pacman packages by typing in the search form the exact name of the existing package for example "google-chrome", or remove any package, the prefix option has been implemented to have the possibility to manage any way of installing and removing packages.

The following pacman operations are extended with AUR capabilities:

* -S (build AUR packages, --needed, --ignore and --noconfirm are supported as in pacman, other args are just bypassed to it)
*-Sw (build AUR packages but don't install)
* -Ss (search or list all AUR packages, -q also supported)
* -Si (package info)
* -Su / -Syu (sysupgrade)
* -Sc / -Scc (build dir/built packages cache clean)
* -Qu (query upgradeable, -q supported)

Also see pikaur -Sh, -Qh, -Ph and -Gh for pikaur-specific flags.

Pikaur wraps all the pacman options accurately except for -Syu which is being split into -Sy (to refresh package list first) and -Su (to install upgrades after user confirmed the package list or altered it via [M]anual package selection).



### ClamAV
![Screenshot from 2022-08-24 21-03-39](https://user-images.githubusercontent.com/103053714/186514696-166d7cb8-4a9f-49ac-8ff7-a7278af6192f.png)

Added settings for the Archmain script with ClamAV, this novelty does not impose a dependency it will be possible to enable or disable this feature.

#### How does it work
If you have not installed ClamAV the script at every system start will notice this and will close itself until the next start where it will check again if clamav is installed in the system.


If ClamAV is already installed in the system, but you want to use your own configuration as a script created by you for example, just set 000 in the Av Set Check option to keep the configuration disabled in Archmain, this option is default to the first one installation.

If you have installed ClamAV and want to use the daily scan script with Archmain, just enter a time in AV Set Check for example 18 which corresponds to 18:00, in this way the script will be enabled immediately, note that if you have installed ClamAV after Archmain it will be necessary to reboot the machine to relaunch the script which, not having found ClamAV before, closed automatically.

Set the directory that ClamAV has to scan at the specified time, note that if you have set 18 or 18:00, it will be scanned between 18:00 and 18:59 this depends on what minute the script acquired the information .

It is possible to use the manual scan from the button placed in the ClamAV setting, and also to see the last log of the automatic scan that of the manual scan will be displayed immediately.

The manual and automatic scans have different priorities, the automatic one works in low mode to allow you not to load the system in use.

 #### The nice levels go from -20 to 19.

 -20 is the lowest nice level, which gives it the highest priority. 
 19 is the highest nice level, which gives it the lowest priority. Just think of the nice level as 
 "The ability of the program to play nice with other programs." The higher the nice level, the more the program will get out of the way of other programs. 
 The lower the nice level, the more it will stop other programs from using system resources.

 The scheduling class. 0 for none, 1 for real time, 2 for best-effort, 3 for idle.

 #### Idle
 A program running with idle io priority will only get disk time when no other 
 program has asked for disk io for a defined grace period. The impact of idle io 
 processes on normal system activity should be zero. This scheduling class does not take a priority argument. 

#### False Positives
Can happen if there has been an interruption or any error that leads to the script not being able to read the log with the scan result, we recommend that you retry the scan or check the log, if the log has virus value zero is a false positive.

#### I have 0 files checked in the log how do I solve?
If you install ClamAV before setting the daily scan schedule it is necessary to manually freshclam at least once from the terminal otherwise ClamAV will not perform the scan and the log result will be 0 checked file.


## Install

- git clone https://github.com/JonathanSanfilippo/Archmain.git
- cd Archmain-main
- chmod +x ./install.sh
- ./install.sh


## Update Version
Added a script for Archmain updates, it will no longer be necessary to clone each version, just click on the notification of the new version to update in a few seconds.
![Screenshot from 2022-08-26 12-08-23](https://user-images.githubusercontent.com/103053714/186936966-9c448781-f044-40cb-9b5c-85f735556021.png)




## Uninstall
- chmod +x ./uninstall
- ./uninstall


