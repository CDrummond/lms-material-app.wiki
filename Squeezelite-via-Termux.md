[Termux](https://termux.dev/en/) is an Android terminal emulator and Linux
environment app that works directly with no rooting or setup required. A
minimal base system is installed automatically - additional packages are
available using the APT package manager.

One such package is Squeezelite, and this can be used as a local LMS player on
your Android handset.


Squeezelite installation
------------------------

1. Install termux app - either via F-Droid or Google Play
2. Within termux, install squeezelite:
```
pkg update
pkg install squeezelite
```
3. Within termux, allow other applications to run commands:
```
echo "allow-external-apps=true" >> ~/.termux/termux.properties
```
4. Copy [tmux-sqzlite.sh](https://raw.githubusercontent.com/CDrummond/lms-material-app/master/files/tmux-sqzlite.sh)
into the `Download` folder of your handset
5. Grant termux permission to access Files/Storage
6. Within termux move this script into the `home` folder:
```
mv /sdcard/Download/tmux-sqzlite.sh .
```

The `tmux-sqzlite.sh` script is used by this APK to start Squeezelite. Before
starting a new instance it confirms that squeezelite is not already running.