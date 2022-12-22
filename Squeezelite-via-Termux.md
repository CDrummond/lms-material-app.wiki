[Termux](https://termux.dev/en/) is an Android terminal emulator and Linux
environment app that works directly with no rooting or setup required. A
minimal base system is installed automatically - additional packages are
available using the APT package manager.

One such package is Squeezelite, and this can be used as a local LMS player on
your Android handset.


Squeezelite installation
------------------------

1. Install termux app - either via F-Droid or Google play
2. Within termux install squeezelite:
```
apt-get update
apt install squeezelite
```
3. Copy [tmux-sqzlite.sh](https://raw.githubusercontent.com/CDrummond/lms-material-app/master/files/tmux-sqzlite.sh)
into the `Download` folder of your handset
4. Within termux move this script into the `home` folder:
```
mv /sdcard/Download/tmux-sqzlite.sh .
```

The `tmux-sqzlite.sh` script is used by this APK to start Squeezelite. Before
starting a new instance in confirms that squeezelite is not already running.