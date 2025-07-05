# CMAKE
## Use CMAKE with OpenWatcom 2 (OW2) to build DOS programs

### Install CMAKE
1. `sudo apt update`
2. `sudo apt install cmake`
3. test with `cmake --help`

### Simple Example 
1. change to the directory where _CMakeLists.txt_ is located
2. Prepare the _Makefile_: `cmake -G "Watcom WMake" -D CMAKE_SYSTEM_NAME=DOS -D CMAKE_SYSTEM_PROCESSOR=I86 -S. -B BUILD`
3. Invoke the build tool on the developers behalf: `cmake --build BUILD`
4. Test in DOSBOX


### OW2 cross-compilation commands for CMake 3.18 and above.
+ 16-bit DOS Target cmake command

`cmake -G "Watcom WMake" -D CMAKE_SYSTEM_NAME=DOS -D CMAKE_SYSTEM_PROCESSOR=I86 ...`

+ 32-bit DOS Target cmake command

`cmake -G "Watcom WMake" -D CMAKE_SYSTEM_NAME=DOS ...`

+ 16-bit OS2 Target cmake command

`cmake -G "Watcom WMake" -D CMAKE_SYSTEM_NAME=OS2 -D CMAKE_SYSTEM_PROCESSOR=I86 ...`

+ 32-bit OS2 Target cmake command

`cmake -G "Watcom WMake" -D CMAKE_SYSTEM_NAME=OS2 ...`

+ 32-bit Windows Target cmake command

`cmake -G "Watcom WMake" -D CMAKE_SYSTEM_NAME=Windows ...`

+ 32-bit Linux Target cmake command

`cmake -G "Watcom WMake" -D CMAKE_SYSTEM_NAME=Linux ...`

### It _may_ be necessary to force CMake to use the Watcom Toolchain:
``` bash
# Toolchain-watcom.cmake
set(CMAKE_SYSTEM_NAME DOS)  # Target DOS
set(CMAKE_C_COMPILER wcl)
set(CMAKE_CXX_COMPILER wcl)
set(CMAKE_LINKER wlink)  # Use Watcom's linker

# Watcom-specific flags
set(CMAKE_C_FLAGS "-bt=dos -l=dos")
set(CMAKE_EXE_LINKER_FLAGS "system dos")
```