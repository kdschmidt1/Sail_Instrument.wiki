## Installation

## You can install the plugin either by using the Debian-Package:

Download the package provided in the releases section [Sail_Instrument](https://github.com/kdschmidt1/Sail_Instrument/releases) or build your own package using `buildPackage.sh` (requires a linux machine with docker installed). Install the package using the command

 ```
sudo apt install /path/to/avnav-sail_instrument-plugin_xxxx.deb
 ```
this will include the `numpy` and `scipy` package

OR manually

by downloading the Sail_Instrument code as a zip and unzip the `Sail_Instrument`-Folder into the directory `/home/pi/avnav/data/plugins/Sail_Instrument`.
If the directory does not exist just create it. On a standard Linux system (not raspberry pi) the directory will be `/home/(user)/avnav/plugins/Sail_Instrument`.

If not already present, you have additionally to install the `numpy` and `scipy` packages with:

 ```
  sudo apt-get install python3-scipy python3-numpy
 ```

Finally you have to move (or copy) the files `polar.json` and `heel.json` to the viewer-section of your data-directory (normally `/home/pi/avnav/user/viewer/`). 
With this procedure the internal name of the plugin will be `user-Sail_Instrument`.

Add the LayLines_Overlay to your map in the [WidgetDialog](https://www.wellenvogel.net/software/avnav/docs/hints/layouts.html#h2:WidgetDialog) using the Map Widgets Button ![Map Widgets Button](Images/map-widgets.png)
