Here the instructions to build stockfish.exe on Windows (32 bit and 64 bit) using MinGW-w64, a project created to support the GCC compiler on Windows systems, along or MSYS (default in Fishtest/Stockfish for historical reason) or the more actively developed MSYS2.

## MinGW-w64 & MSYS

MSYS is a collection of GNU utilities such as bash, make, gawk and grep to allow building of applications and programs which depend on traditionally UNIX tools to be present. It is intended to supplement MinGW-w64 and the deficiencies of the cmd windows shell.

1. download and install [MinGW (32-bit)](http://sourceforge.net/projects/mingw/files/latest/download), use the default settings. When the installation is completed select *Continue* to start the *MinGW Installation Manager*:
 1. in the packages section, right click on the package *msys-base* (the last package in the list) and select *Mark for Installation*. Do not install others packages because are all obsolete, you will install the up to date MingW64-w64 later
 2. in the menu *Installation* (upper left corner) select the voice *Apply changes*
 3. select *Apply* in the following window
 4. when the installation is fished, close the *MinGW Installation Manager*
 5. check to have the directory *C:\MinGW\msys\1.0\bin*

2. install MinGW-w64 according your OS:
  * 64 bit Windows:
    1. download [MinGW-w64 (64-bit) GCC 5.3.0](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/5.3.0/threads-posix/seh/x86_64-5.3.0-release-posix-seh-rt_v4-rev0.7z/download) and extract the mingw64 folder to *C:\MinGW*, check to have the directory *C:\MinGW\mingw64\bin*

    2. in *C:\MinGW* directory, create a text file named *makefish64.bat* and copy in it the text below (keep only the section that fits your CPU architecture, delete the others sections):
    ````
    @echo off
    set PATH=C:\MinGW\mingw64\bin;C:\MinGW\msys\1.0\bin;%PATH%
    cd "C:\MinGW\Stockfish-master\src"

    REM keep only the section that fits your CPU architecture, delete the others sections 
   
    REM use this section with CPU older than Sandy Bridge:
    make clean
    make profile-build ARCH=x86-64 COMP=mingw
    strip stockfish.exe
    move stockfish.exe stockfish_x64.exe

    REM use this section with Sandy Bridge and Ivy Bridge CPU:
    make clean
    make profile-build ARCH=x86-64-modern COMP=mingw
    strip stockfish.exe
    move stockfish.exe stockfish_x64_modern.exe

    REM use this section with Haswell and newer CPU:
    make clean
    make profile-build ARCH=x86-64-bmi2 COMP=mingw
    strip stockfish.exe
    move stockfish.exe stockfish_x64_bmi2.exe
    
    make clean

    ````
  * 32 bit Windows:
    1. download [MinGW-w64 (32-bit) GCC 5.3.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/5.3.0/threads-posix/dwarf/i686-5.3.0-release-posix-dwarf-rt_v4-rev0.7z/download) and extract the mingw32 folder to *C:\MinGW*, check to have the directory *C:\MinGW\mingw32\bin*

    2.  in *C:\MinGW* directory, write a file *makefish32.bat* with:
    ````
    @echo off
    set PATH=C:\MinGW\mingw32\bin;C:\MinGW\msys\1.0\bin;%PATH%
    cd "C:\MinGW\Stockfish-master\src"

    make clean
    make profile-build ARCH=x86-32 COMP=mingw
    strip stockfish.exe
    move stockfish.exe stockfish_32bit.exe
    make clean
    ````

3. download the latest [Stockfish source code](https://github.com/official-stockfish/Stockfish/archive/master.zip) from GitHub and extract the content in *C:\MinGW*, check to have the directory *C:\MinGW\Stockfish-master\src*

4. build stockfish compiling the source code:
  * 64 bit Windows: double click on *makefish64.bat*
  * 32 bit Windows: double click on *makefish32.bat*

* to build stockfish manually, write a file *mingw-530.bat* to start a cmd prompt with the PATH variable set in order:

  ````
  @echo off
  set PATH=C:\MinGW\mingw64\bin;C:\MinGW\msys\1.0\bin;%PATH%
  cd "C:\MinGW"
  "cmd.exe"
  ````

## MinGW-w64 & MSYS2

[MSYS2](http://sourceforge.net/p/msys2/wiki/Home/) is an independent rewrite of MSYS, based on modern Cygwin (POSIX compatibility layer) and MinGW-w64.
Warning: MSYS2 might not work with Windows XP and Windows Server 2003.

1. download and install [MSYS2](http://msys2.github.io/) using the default settings. Use the 64 bit or 32 bit installer according your operating system and follow the official instruction to update the MSYS2 packages.

2. install *make* and *MinGW* packages (64 bit or 32 bit according your operating system):
  * 64 bit Windows: at prompt run `pacman -S make mingw-w64-x86_64-gcc`
  * 32 bit Windows: at prompt run `pacman -S make mingw-w64-i686-gcc`

3. download the [Stockfish source code](https://github.com/official-stockfish/Stockfish/archive/master.zip) from GitHub and extract the content in:
  * 64 bit Windows: *C:\msys64\home\YOUR_USERNAME*, check to have the directory *C:\msys64\home\YOUR_USERNAME\Stockfish-master\src*
  * 32 bit Windows: *C:\msys32\home\YOUR_USERNAME*, check to have the directory *C:\msys32\home\YOUR_USERNAME\Stockfish-master\src*

4. start a *MingGW Shell* then change the working directory with the command `cd Stockfish-master/src`
  * 64 bit Windows: run *mingw64_shell.bat* (file *C:\msys64\mingw64_shell.bat*) 
  * 32 bit Windows: run *mingw32_shell.bat* (file *C:\msys32\mingw32_shell.bat*) 

5. compile the source code according the architecture of your CPU:
 * for 32 bit Windows (you must have installed *mingw-w64-i686-gcc*):

   ``
    make profile-build ARCH=x86-32 COMP=mingw
   ``

 * old CPU:

   ``
    make profile-build ARCH=x86-64 COMP=mingw
   ``

 * Sandy Bridge and Ivy Bridge CPU:

   ``
    make profile-build ARCH=x86-64-modern COMP=mingw
   ``

 * Haswell and later CPU:

   ``
    make profile-build ARCH=x86-64-bmi2 COMP=mingw
   ``

6. reduce the size of the binary file with the command `strip stockfish.exe`

7. rename *stockfish.exe* to a sensible name e.g. *stockfish_x64_modern_160501.exe* (the following command deletes the file *stockfish.exe*)

8. delete the temporary files used to build *stockfish.exe* with the command `make clean`

## Advanced topics
### How to measure the speedup of stockfish
To measure the speedup of several builds of stockfish use one of these applications:
* [FishBench](https://github.com/zardav/FishBench): download the latest release [Fishbench v6.0](https://github.com/zardav/FishBench/releases/download/v6.0/FishBench.zip)
* [Buildtester](http://software.farseer.org/): download the latest release [Buildtester 1.4.6.0](http://software.farseer.org/Software/BuildTester.7z)

NB:
* Don't run other applications when measuring the speedup of stockfish (i.e. stop fishtest)
* Run at least 50 benches for each build of stockfish to have accurate measures
* PGO builds (Profile Guided Optimization, i.e. ``make profile-build ...``) from the same source code can have different binaries and different speeds 
* A speedup of 0.3% could be meaningless (i.e. within the measurement noise, due to different PGO etc.)
 
### Building stockfish with Link Time Optimization (LTO)
It is possible to build stockfish with Link Time Optimization: on Haswell and newer cpu this gave a speedup of 2%, on Ivy Bridge and older cpu at the moment the speedup is very little (0.3% on Ivy Bridge). Without editing the Makefile, the simple way is to use the Linux compile directive *COMP=gcc*, e.g. for Haswell cpu and newer:

 ``
  make profile-build ARCH=x86-64-bmi2 COMP=gcc
 ``

Due to a bug in MinGW for Windows, it not possible to have at the moment a static LTO build, so it needs to copy, along stockfish.exe, these three dll:
  * *libgcc_s_seh-1.dll*
  * *libstdc++-6.dll*
  * *libwinpthread-1.dll*

You find them in:
  * for MSYS: *C:\MinGW\mingw64\x86_64-w64-mingw32\lib*
  * for MSYS2: *C:\msys64\mingw64\bin*

### Building stockfish optimized for your cpu with *-march=native*
It is possible to build stockfish with compiler flags optimized for your cpu in order to get a further speedup (1% on Ivy Bridge).
Open Makefile, in *Section 3. Low-level configuration*, search the first occurrence of the *CXXFLAGS +=* variable, and just after it just add this line:

``
CXXFLAGS += -march=native
``

To view the compiler flags added for your cpu, use this command: 

``
gcc -Q -march=native --help=target |egrep "(march|mtune|enabled)" 
``

*-march=native* implies *-mtune=native*, below a high level explanation of the compiler flags *-march* and *-mtune*, view the [gcc manual](https://gcc.gnu.org/onlinedocs/gcc-5.3.0/gcc/x86-Options.html#x86-Options) for more technically sound details:

  * *-march*: determines what instruction sets are used in the binary. An instruction set is the list of commands implemented by the cpu. The generate code may not run at all on processors other than the one indicated.

  * *-mtune*: determines the cost model that is used when generating code. The cost model describes how long it takes the cpu to do operations. This information is used by the scheduler to decide what operations to use and in what order.

### Lower the compile time with the flag *-j \<n_cores\>*
It is possible to lower the compile time on cpu multi core using the flag *-j \<n_cores\>*, where \<n_cores\> is the number of cores used to spreading the compile jobs. 

 * MinGW-w64/MSYS: *make* is the old application of MSYS and does not support the *-j* flag: use *mingw32-make*, the new application of MinGW-w64 (warning: *mingw32-make* might not work in Windows XP and Windows Server 2003). Here an example:

   ``
    mingw32-make profile-build ARCH=x86-64-modern COMP=mingw -j <n_cores>
   ``

 *  MinGW-w64/MSYS2: simply add the *-j* flag

   ``
    make profile-build ARCH=x86-64-modern COMP=mingw -j <n_cores>
   ``

