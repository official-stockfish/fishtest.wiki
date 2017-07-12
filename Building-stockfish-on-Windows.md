Here the instructions to build stockfish.exe on Windows (32 bit and 64 bit) using MinGW-w64, a project created to support the GCC compiler on Windows systems, along or MSYS (default in Fishtest/Stockfish for historical reason) or the more actively developed MSYS2.

To build a faster stockfish.exe (3-6% speedup) you need to modify the Makefile reverting the patch "[Remove questionable gcc flags from profile-build](https://github.com/official-stockfish/Stockfish/commit/0371a8f8c4a043cb3e7d08b5b8e7d08d49f28324)". It is very easy: open stockfish's [Makefile](https://github.com/official-stockfish/Stockfish/blob/master/src/Makefile), near the end of the file find the `gcc-profile-use:` section, and modify the `EXTRACXXFLAGS` variable in this way:

```
	gcc-profile-use:
	$(MAKE) ARCH=$(ARCH) COMP=$(COMP) \
	EXTRACXXFLAGS='-fprofile-use -fno-peel-loops -fno-tracer' \
	EXTRALDFLAGS='-lgcov' \
	all
```


## MinGW-w64 & MSYS

MSYS is a collection of GNU utilities such as `bash`, `make`, `gawk` and `grep` to allow building of applications and programs which depend on traditionally UNIX tools to be present. It is intended to supplement MinGW-w64 and the deficiencies of the cmd windows shell.

1. download and install [MinGW (32-bit)](http://sourceforge.net/projects/mingw/files/latest/download), use the default settings. When the installation is completed select *Continue* to start the *MinGW Installation Manager*:
   1. in the *packages* section, right click on the package *msys-base* (the last package in the list) and select *Mark for Installation*. Do not install others packages because are all obsoletes, you will install the up to date MinGW-w64 later
   2. in the menu *Installation* (upper left corner) select the voice *Apply changes*
   3. select *Apply* in the following window
   4. when the installation is finished, close the *MinGW Installation Manager*
   5. check to have the directory *C:\MinGW\msys\1.0\bin*

2. install MinGW-w64 according your OS:
  * 64 bit Windows:
    1. download [MinGW-w64 (64-bit) GCC 7.1.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/7.1.0/threads-posix/seh/x86_64-7.1.0-release-posix-seh-rt_v5-rev0.7z) and extract the mingw64 folder to *C:\MinGW*, check to have the directory *C:\MinGW\mingw64\bin*

    2. in *C:\MinGW* directory, create a text file named `makefish64.bat` and copy in it the text below (keep only the section that fits your CPU architecture, delete the other sections):
    ```bat
    @echo off
    REM makefish64.bat
    set PATH=C:\MinGW\mingw64\bin;C:\MinGW\msys\1.0\bin;%PATH%
    cd "C:\MinGW\Stockfish-master\src"

    REM keep only the section that fits your CPU architecture, delete the other sections 
   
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

    ```
  * 32 bit Windows:
    1. download [MinGW-w64 (32-bit) GCC 7.1.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/7.1.0/threads-posix/dwarf/i686-7.1.0-release-posix-dwarf-rt_v5-rev0.7z) and extract the mingw32 folder to *C:\MinGW*, check to have the directory *C:\MinGW\mingw32\bin*

    2.  in *C:\MinGW* directory, write a file `makefish32.bat` with:
    ```bat
    REM makefish32.bat
    @echo off
    set PATH=C:\MinGW\mingw32\bin;C:\MinGW\msys\1.0\bin;%PATH%
    cd "C:\MinGW\Stockfish-master\src"

    make clean
    make profile-build ARCH=x86-32 COMP=mingw
    strip stockfish.exe
    move stockfish.exe stockfish_32bit.exe
    make clean
    ```

3. download the latest [Stockfish source code](https://github.com/official-stockfish/Stockfish/archive/master.zip) from GitHub and extract the content in *C:\MinGW*, check to have the directory *C:\MinGW\Stockfish-master\src*

4. build stockfish compiling the source code:
  * 64 bit Windows: double click on `makefish64.bat`
  * 32 bit Windows: double click on `makefish32.bat`

* to build stockfish manually, write a file `mingw-shell.bat` to start a cmd prompt with the PATH variable set in order, then execute the commands from the previous bat files:

  ```bat
  @echo off
  REM mingw-shell.bat
  set PATH=C:\MinGW\mingw64\bin;C:\MinGW\msys\1.0\bin;%PATH%
  cd "C:\MinGW"
  "cmd.exe"
  ```

## MinGW-w64 & MSYS2

MSYS2 is a collection of GNU utilities, based on modern Cygwin (POSIX compatibility layer) that uses `pacman` (from [Arch Linux](https://wiki.archlinux.org/index.php/pacman)) as packages manager to install and to update packages. MinGW-w64 is a project created to support the GCC compiler on Windows systems.

MSYS2 provides 3 different shells:
* *MSYS2 MinGW 64-bit*, used to build 64 bit applications. Use this if you have a 64 bit Windows
* *MSYS2 MinGW 32-bit*, used to build 32 bit applications. Use this if you have a 32 bit Windows
* *MSYS2 MSYS*, used to build MSYS2 core packages. Don't use this shell

The default setting installs MSYS2 in to *C:\msys64* folder, the user home is the folder *C:\msys64\home\<your_username>* 
 (*C:\msys32* for 32 bit Windows)

1. download and install [MSYS2](http://msys2.github.io/), use the 64 bit or 32 bit installer according your operating system and follow the official instruction to update the MSYS2 packages (simply: a. update the core packages executing `pacman -Syuu`, when requested close the windows pushing the top right X button b. open a *MSYS2 MinGW 64-bit* shell and update the others packages executing `pacman -Syuu`)

2. build stockfish writing and executing this bash script

  * 64 bit Windows: use a *MSYS2 MinGW 64-bit* shell
    ```bash
    #!/bin/bash
    # makefish.sh
 
    # update and install packages: after the first run you can comment this instruction
    pacman -S --noconfirm unzip make mingw-w64-x86_64-gcc
   
    # download the Stockfish source code
    wget https://github.com/official-stockfish/Stockfish/archive/master.zip
    unzip master.zip
    cd Stockfish-master/src
    
    # build the executable
    # keep only the section that fits your CPU architecture, delete the other sections 
   
    # use this section with CPU older than Sandy Bridge:
    make profile-build ARCH=x86-64 COMP=mingw
    strip stockfish.exe
    mv stockfish.exe ../../stockfish_x64.exe

    # use this section with Sandy Bridge and Ivy Bridge CPU:
    make profile-build ARCH=x86-64-modern COMP=mingw
    strip stockfish.exe
    mv stockfish.exe ../../stockfish_x64_modern.exe

    # use this section with Haswell and newer CPU:
    make profile-build ARCH=x86-64-bmi2 COMP=mingw
    strip stockfish.exe
    mv stockfish.exe ../../stockfish_x64_bmi2.exe


    make clean
    cd
    ```

  * 32 bit Windows: use a *MSYS2 MinGW 32-bit* shell
    ```bash
    #!/bin/bash
    # makefish.sh

    # update and install packages: after the first run you can comment this instruction
    pacman -S --noconfirm unzip make mingw-w64-i686-gcc

    # download the Stockfish source code
    wget https://github.com/official-stockfish/Stockfish/archive/master.zip
    unzip master.zip
    cd Stockfish-master/src

    # build the executable   
    make profile-build ARCH=x86-32 COMP=mingw
    strip stockfish.exe
    mv stockfish.exe ../../stockfish_x86.exe

    make clean
    cd
    ```

## Advanced topics
### How to measure the speedup of stockfish
To measure the speedup of several builds of stockfish use one of these applications:
* [FishBench](https://github.com/zardav/FishBench): download the latest release [Fishbench v6.0](https://github.com/zardav/FishBench/releases/download/v6.0/FishBench.zip)
* [Buildtester](http://software.farseer.org/): download the latest release [Buildtester 1.4.7.0](http://software.farseer.org/Software/BuildTester.7z)
* [pyshbench](https://github.com/hazzl/pyshbench): download the latest release [pyshbench](https://github.com/hazzl/pyshbench/archive/master.zip)

Note:
* Don't run other applications when measuring the speedup of stockfish (i.e. stop fishtest)
* Run at least 20 benches for each build of stockfish to have accurate measures
* A speedup of 0.3% could be meaningless (i.e. within the measurement noise)
 
### Building stockfish with Link Time Optimization (LTO)
It is possible to build stockfish with Link Time Optimization: on Haswell and newer CPU this gave a speedup of 2%, on Ivy Bridge and older CPU at the moment the speedup is very little (0.3% on Ivy Bridge). Without editing the Makefile, the simple way is to use the Linux compile directive *COMP=gcc*, e.g. for Haswell CPU and newer:

 ```
  make profile-build ARCH=x86-64-bmi2 COMP=gcc
 ```

Due to a bug in MinGW for Windows, it not possible to have at the moment a static LTO build, so copy, along stockfish.exe, these three dll:
  * *libgcc_s_seh-1.dll*
  * *libstdc++-6.dll*
  * *libwinpthread-1.dll*

You find them in:
  * for MSYS: *C:\MinGW\mingw64\x86_64-w64-mingw32\lib*
  * for MSYS2: *C:\msys64\mingw64\bin*


### Building stockfish optimized for your cpu with *-march=native*
It is possible to build stockfish with compiler flags optimized for your cpu in order to get a further speedup (1% on Ivy Bridge).
Open stockfish [Makefile](https://github.com/official-stockfish/Stockfish/blob/master/src/Makefile), in *Section 3. Low-level configuration*, search the first occurrence of the *CXXFLAGS +=* variable, and just after it just add this line:

```
CXXFLAGS += -march=native
```

To view the compiler flags added for your cpu, use this command: 

```
gcc -Q -march=native --help=target |egrep "(march|mtune|enabled)" 
```

*-march=native* implies *-mtune=native*, below a high level explanation of the compiler flags *-march* and *-mtune*, view the [gcc manual](https://gcc.gnu.org/onlinedocs/gcc-5.3.0/gcc/x86-Options.html#x86-Options) for more technically sound details:

  * *-march*: determines what instruction sets are used in the binary. An instruction set is the list of commands implemented by the cpu. The generate code may not run at all on processors other than the one indicated.

  * *-mtune*: determines the cost model that is used when generating code. The cost model describes how long it takes the cpu to do operations. This information is used by the scheduler to decide what operations to use and in what order.

### Lower the compile time using make with the flag *-j \<n_jobs\>*
It is possible to lower the compile time on cpu multi core using make with the flag *-j \<n_jobs\>*, where \<n_jobs\> is the number of jobs (commands) to run simultaneously.

   ```
    make profile-build ARCH=x86-64-modern COMP=mingw -j <n_jobs>
   ```

### Cross compilation from Ubuntu
It is possible to build windows stockfish from Ubuntu 14.04 and 15.04 (at the moment Ubuntu 16.04 has problems with PGO build). Simply copy this text in a crossfish.sh file (change the make directive according your CPU architecture) and run `bash crossfish.sh`

  ```bash
  #!/bin/bash
  sudo dpkg --add-architecture i386 && sudo apt update -y && sudo apt install -y \
    make \
    mingw-w64 \
    unzip \
    wine
  
  wget https://github.com/official-stockfish/Stockfish/archive/master.zip
  unzip master.zip
  cd Stockfish-master/src
  make clean
  make profile-build ARCH=x86-64-modern COMP=mingw -j 3
  strip stockfish
  wine ./stockfish bench
  mv stockfish ../../stockfish-cross.exe
  make clean
 ```

### Building a static version of cutechess-cli.exe and cutechess.exe

Download and install [MSYS2](http://msys2.github.io/) using the default settings. Use the 64 bit or 32 bit installer according your operating system and follow the official instructions to update the MSYS2 packages.

32 bit version

1. start a *MSYS2 MinGW 32-bit* console
2. write and start this script:

  ```bash
  #!/bin/bash
  # http://stackoverflow.com/a/34001073/1583123

  # update and install packages
  pacman -S --noconfirm git make mingw-w64-i686-gcc mingw-w64-i686-jasper mingw-w64-i686-qt5-static

  # build cutechess-cli and cutechess
  git clone https://github.com/cutechess/cutechess.git
  cd cutechess
  C:/msys32/mingw32/qt5-static/bin/qmake.exe -config release
  make -j 4
  strip projects/cli/cutechess-cli.exe
  strip projects/gui/cutechess.exe
  ```

64 bit version

1. start a *MSYS2 MinGW 64-bit* console
2. write and start this script:

  ```bash
  #!/bin/bash
  # http://stackoverflow.com/a/34001073/1583123

  # update and install packages
  pacman -S --noconfirm git make mingw-w64-x86_64-gcc mingw-w64-x86_64-jasper mingw-w64-x86_64-qt5-static

  #  build cutechess-cli and cutechess
  git clone https://github.com/cutechess/cutechess.git
  cd cutechess
  C:/msys64/mingw64/qt5-static/bin/qmake.exe -config release
  make -j 4
  strip projects/cli/cutechess-cli.exe
  strip projects/gui/cutechess.exe
  ```
