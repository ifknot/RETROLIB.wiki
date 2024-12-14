# WATCOM
## Build Open Watcom V2.0 from source 

### Install Homebrew
1. `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
2. follow the on-screen instructions

### Install DOSBOX using Homebrew (see also [DOSBox-X](https://dosbox-x.com/))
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

5. `sudo source ./setvars.sh` execute commands stored within _setvars.sh_ to set up the environment variables for building
6. `sudo ./build.sh` compile the OpenWatcom compiler using your clang compiler on your ARM64 platform. 
7. make a cup of tea, as it will take a long time...
8. `sudo ./build.sh rel` copy the resulting compilers, supporting headers for all supported platforms, as well as the libraries into _rel_ directory (or whatever you want to call your release directory - default is _rel_)

### Relocating OW2 to /opt 
N.B. _/opt_ is for the installation of add-on application software packages and if you have installed Homebrew as above you will already have an _/opt_ folder - but this step is _opt_ ional 
1. `sudo mkdir -p /opt/watcom` (`-p` prevents errors if the specified directories already exist)
2. `cd rel` into your release directory 
3. `sudo cp -a . /opt/watcom` to install your OW2 release

### Set Up Toolchain and Environment for 8086 Cross Compliation
N.B. The following will set up the environment variables and path until your next restart 
1. `export WATCOM=/opt/watcom` to make life easier...
2. `export PATH=$PATH:$WATCOM/armo64` add to your local path
3. `export EDDAT=$WATCOM/eddat` editor information path 
4. `export INCLUDE=$WATCOM/h` setup DOS 8088/8086 development
5. `export LIB=$WATCOM/lib286` where the 16-bit x86 compilers in OW2 find their OS-independent libraries

### Test Compile and Run a Minimal Program
N.B. **wcl** is the 16-bit "compile and link" utility for C/C++
1. `wcl -bt=dos $WATCOM/src/hello.c`
2. run it `dosbox hello.exe`

### Customise OS X terminal bash environment
NB Terminal.app on macOS, does _not_ follow *NIX convention. When Terminal.app opens a new window, it will run _.bash_profile_ - not, as users familiar with other Unix systems would expect, .bashrc
1. write a .bashrc file
```
export WATCOM=/opt/watcom
export PATH=$PATH:$WATCOM/armo64
export EDDAT=$WATCOM/eddat
export INCLUDE=$WATCOM/h
export LIB=$WATCOM/lib286
```
2. modify _.bash_profile_ to look for a _.bashrc_ file
```
if [ -r ~/.bashrc ]; then
   source ~/.bashrc
fi
```

