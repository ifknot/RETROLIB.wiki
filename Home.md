# LINUX 
## Build Open Watcom V2.0 from source 
Open Watcom has detailed build instructions here: [Building Open Watcom v2](https://github.com/open-watcom/open-watcom-v2/wiki/Build)

However, here is a simple list of actions for setting up DOSBOX and building OpenWatcom v2 GCC or CLang on Linux Debian/Ubuntu/et al 

### Install DOSBOX 
1. `sudo apt update`
2. `sudo apt install dosbox`
3. `mkdir ~/dosbox/`
4. to run type `dosbox`
5. to (gracefully) exit from within DOSBOX type `exit`
6. edit DOSBOX configuration as needed `nano ~/dosbox/dosbox-0.74-3.conf`

### 
1. `git clone git@github.com:open-watcom/open-watcom-v2.git` 
2. `cd open-watcom-v2`
3. 
