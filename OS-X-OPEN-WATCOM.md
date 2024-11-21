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
3. `cd open-watcom-v2-Last-CI-build`
4. open the file _setvars.sh_ and search for line with `export OWTOOLS` and change it to:
`export OWTOOLS=CLANG`
5. search for the line with `export OWDOSBOX`, uncomment and change it to:
`export OWDOSBOX=dosbox`
6. in setvars.sh modify `OWRELROOT` to set path to copy the final OW2 build to - by default it is the /rel subdirectory in OW2 root
7. build OW2 `./build.sh`
8. make a cup of tea, as it will take a long time...
9. copy the resulting compilers, supporting headers for all supported platforms, as well as the libraries `./build.sh watcom`
10. make a folder on your path for OW2 e.g. `sudo mkdir -p /opt/watcom`
11. copy everything over `cd watcom && copy -a . /opt/watcom`

### Configure OW2 Toolchain Environment Variables
```
export WATCOM=/opt/watcom
export PATH=$PATH:$WATCOM/armo64
export EDDAT=$WATCOM/eddat
```


