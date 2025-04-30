# WATCOM
## Build Open Watcom V2.0 from source 
Open Watcom has detailed build instructions here: [Building Open Watcom v2](https://github.com/open-watcom/open-watcom-v2/wiki/Build)

However, here is a simple list of actions for setting up DOSBOX and building OpenWatcom v2 GCC or CLang on Linux Debian/Ubuntu/et al 

### Install DOSBOX (see also [DOSBox-X](https://dosbox-x.com/))
1. `sudo apt update`
2. `sudo apt install dosbox`
3. `mkdir ~/dosbox/`
4. to run type `dosbox`
5. to (gracefully) exit from within DOSBOX type `exit`
6. edit DOSBOX configuration as needed `nano ~/.dosbox/dosbox-0.74-3.conf`

### Build OpenWatcom v2 (aka OW2)
1. `git clone git@github.com:open-watcom/open-watcom-v2.git` 
2. `cd open-watcom-v2`
3. in _setvars.sh_ uncomment `export OWDOSBOX=dosbox` 
4. in _setvars.sh_ modify `OWRELROOT` to set path to copy the final OW2 build to - by default it is the _/rel_ subdirectory in OW2 root
5. `source ./setvars.sh` execute commands stored within _setvars.sh_ to set up the environment variables for building
6. `./build.sh` compile the OpenWatcom compiler using GCC compiler on your machine 
7. make a cup of tea, as it will take a long time...
8. `./build.sh watcom` copy the resulting compilers, supporting headers for all supported platforms, as well as the libraries into _watcom_ directory.

### Set Up Toolchain and Environment for 8086 Cross Compliation
N.B. The following will set up the environment variables and path until your next restart - edit your _~/.bashrc_ file to set permanent changes

`export WATCOM=/opt/watcom` to make life easier...

`export PATH=$PATH:$WATCOM/armo64` add to your local path

`export EDDAT=$WATCOM/eddat` editor information path

`export INCLUDE=$WATCOM/h` setup DOS 8088/8086 development

`export LIB=$WATCOM/lib286` where the 16-bit x86 compilers in OW2 find their OS-independent libraries

`echo $LIB` to check

### Test Compile and Run a Minimal Program
N.B. wcl is the 16-bit "compile and link" utility for C/C++
1. `wcl -bt=dos $WATCOM/src/hello.c`
2. run it `dosbox hello.exe`
