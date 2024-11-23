## Open Watcom 2 Compiler
Open watcom only uses a single compiler (one for each target CPU architecture) and the target OS is determined by a compilation flag - a terse summary is displayed on the screen by simply entering the compiler command name (wcc, wpp, wcc386, or wpp386) with no arguments.

### 16-bit x86 compilers
The 16-bit x86 compilers finds its OS-independent libraries in the $WATCOM/lib286 directory and its OS-dependent libraries in $WATCOM/lib286/${target_os} sub-directory. Some OSes might need extra library paths, which can be added by the LIBPATH environment variable.

 - **wcc:** the 16-bit "compile only" C compiler
 - **wpp:** the 16-bit "compile only" C++ compiler
 - **wcl:** the 16-bit "compile and link" utility for C/C++
 - **wfc:** the 16-bit "compile only" Fortran compiler
 - **wfl:** the 16-bit "compile and link" utility for Fortran
 - **owcc:** the POSIX compatible "compile and link" utility. Set CC=owcc in a project depending on GNU makefiles

### 32-bit x86 compilers
The 32-bit x86 compilers finds its OS-independent libraries in the $WATCOM/lib386 directory and its OS-dependent libraries in $WATCOM/lib386/${target_os} sub-directory. Some OSes might need extra library paths, which can be added by the LIBPATH environment variable

 - **wcc386:** the 32-bit "compile only" C compiler
 - **wpp386:** the 32-bit "compile only" C++ compiler
 - **wcl386:** the 32-bit "compile and link" utility for C/C++
 - **wfc386:** the 32-bit "compile only" Fortran compiler
 - **wfl386:** the 32-bit "compile and link" utility for Fortran
 - **owcc:** the POSIX compatible "compile and link" utility. Set CC=owcc in a project depending on GNU makefiles

## OW2 Cross Compilation
 - `export INCLUDE=$WATCOM/lh`
 - For C, use compilers: **wcc386**, **wcl386** or **owcc** 
 - Add **-bt=linux** for **wcc386** or **-bcl=linux** for **wcl386** or **-blinux** for **owcc** 

N.B. Flags not absolutely needed since the compiler assumes a native build if nothing else is added.

### DOS (16-bit)
 - `export INCLUDE=$WATCOM/h`
 - `wcc -bt=dos`
 - `wcl -bcl=dos`
 - `owcc -bdos`

### DOS (32-bit DOS4GW Extender)
 - `export INCLUDE=$WATCOM/h`
 - `wcc386 -bt=dos`
 - `wcl386 -bt=dos -l=dos4g`
 - `owcc -bdos4g`

### WIN16
 - `export INCLUDE=$WATCOM/h:$WATCOM/h/win`
 - `wcc -bt=windows`
 - `wcl -bcl=windows`
 - `owcc -bwindows`


### WIN32
 - `export INCLUDE=$WATCOM/h:$WATCOM/h/nt`
 - `wcc386 -bt=nt`
 - `wcl386 -bcl=nt`
 - `owcc -bnt`


OS/2 (16-bit)
 - `export INCLUDE=$WATCOM/h:$WATCOM/h/os21x`
 - `export LIBPATH=$WATCOM/binp/dll:$LIBPATH`
 - `wcc -bt=os2`
 - `wcl -bcl=os2`
 - `owcc -bos2`

### OS/2 (32-bit)
 - `export INCLUDE=$WATCOM/h:$WATCOM/h/os2`
 - `export LIBPATH=$WATCOM/binp/dll:$LIBPATH`
 - `wcc386 -bt=os2`
 - `wcl386 -bt=os2 -l=os2v2`
 - `owcc -bos2v2`
