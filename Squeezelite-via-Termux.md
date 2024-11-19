[Termux](https://termux.dev/en/) is an Android terminal emulator and Linux
environment app that works directly with no rooting or setup required. A
minimal base system is installed automatically - additional packages are
available using the APT package manager.

One such package is Squeezelite, and this can be used as a local LMS player on
your Android handset.


Squeezelite installation
------------------------

1. Install Termux app - either via F-Droid or Google Play
2. Within Termux, install Squeezelite:
```
pkg update
pkg install squeezelite
```
3. Within Termux, allow other applications to run commands:
```
echo "allow-external-apps=true" >> ~/.config/termux/termux.properties
```
...note, on previous termux versions this config file was in `~/.termux/` hence the old command was:
```
echo "allow-external-apps=true" >> ~/.termux/termux.properties
```