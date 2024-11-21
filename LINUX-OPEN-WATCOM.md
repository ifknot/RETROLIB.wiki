# WATCOM
## Build Open Watcom V2.0 from source 
Open Watcom has detailed build instructions here: [Building Open Watcom v2](https://github.com/open-watcom/open-watcom-v2/wiki/Build)

However, here is a simple list of actions for setting up DOSBOX and building OpenWatcom v2 GCC or CLang on Linux Debian/Ubuntu/et al 

### Install DOSBOX 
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
5. `source ./setvars.sh` execute commands stored within setvars.sh to set up the environment variables for building
6. `./build.sh` compile the OpenWatcom compiler using your clang compiler on your ARM64 platform. 
7. make a cup of tea, as it will take a long time...
8. `./build.sh watcom` copy the resulting compilers, supporting headers for all supported platforms, as well as the libraries into _watcom_ directory.

### Configure Shell Environment variables
1. Open the . bashrc file using a text editor. ...
Go to the end of the file.
Paste the export syntax at the end of the file. export PATH="/Directory1:$PATH"
Save and exit.
Execute the script or reboot the system to make the changes live. To verify the changes, run echo

### Test Compile and Run a Minimal Program
1. `wcl -bt=dos $WATCOM/src/hello.c`
2. run it `dosbox hello.exe`
