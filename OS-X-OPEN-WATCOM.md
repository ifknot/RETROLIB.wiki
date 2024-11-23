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
(tar.gz)](https://github.com/open-watcom/open-watcom-v2/releases) into your home folder
2. extract it `tar xvzf open-watcom-v2-Last-CI-build.tar.gz` 
3. `cd open-watcom-v2-Last-CI-build`
4. set up the environment to match yours - open the file _setvars.sh_ and search for and modify the following lines:
 
`export OWROOT="/Users/{your_home}/open-watcom-v2-Last-CI-build"` 
 
`export OWTOOLS=CLANG` 
 
`export OWDOCBUILD=0` 
 
`export OWGUINOBUILD=0` 
 
`export OWDISTRBUILD=0` 
 
`export OWDOSBOX="/Applications/DOSBox.app/Contents/MacOS/DOSBox"` 
 
`export OWOBJDIR=binbuild` 

5. `source ./setvars.sh` execute commands stored within _setvars.sh_ to set up the environment variables for building
6. `./build.sh` compile the OpenWatcom compiler using your clang compiler on your ARM64 platform. 
7. make a cup of tea, as it will take a long time...
8. `./build.sh watcom` copy the resulting compilers, supporting headers for all supported platforms, as well as the libraries into _watcom_ directory (or whatever you want to call your release directory - default is _rel_)

### Relocating OW2 to /opt 
1. _/opt_ is for the installation of add-on application software packages and if you have installed Homebrew as above you will already have an _/opt_ folder - but this step is _opt_ ional 
2. `sudo mkdir -p /opt/watcom` (`-p` prevents errors if the specified directories already exist)

### Using OW2


