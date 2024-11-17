# WATCOM
## Build Open Watcom V2.0 from source 

### Install Homebrew
1. `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
2. follow the on-screen instructions

### Install DOSBOX using Homebrew
1. `brew install dosbox --cask`
2. make a DOS folder in your home folder `mkdir ~/DOS`
3. edit DOSBOX's config file `open -e ~/Library/Preferences/DOSBox\ 0.74-3-3\ Preferences`
4. scroll to the end of the config file and add:
```
@ECHO OFF
MOUNT C ~/DOS/
C:
```
5. test `dosbox`

### Build OpenWatcom v2 (aka OW2)
1. go to the release page, click _Assets_ and dowload the latest continuous integration build [Source code
(tar.gz)](https://github.com/open-watcom/open-watcom-v2/releases)
2. extract it `tar xvzf open-watcom-v2-Last-CI-build.tar.gz` 



