The following instructions are for fishtest installation on a Windows machine that will run test matches (a worker). Other sources of information on the same subject include [windows-step-by-step-installation.txt](https://github.com/glinscott/fishtest/blob/master/windows-step-by-step-installation.txt) and the video https://www.youtube.com/watch?v=jePuj9-T4oU .

### Setup Python on Windows

On Windows you will need to install Python 2.7.x (not 3.x series):
* [Python 2.7.11 32-bit](https://www.python.org/ftp/python/2.7.11/python-2.7.11.msi)
* [Python 2.7.11 64-bit](https://www.python.org/ftp/python/2.7.11/python-2.7.11.amd64.msi)

### Setup fishtest

You can download fishtest directly from Github:

https://github.com/glinscott/fishtest/archive/master.zip

or, in case you have a git installation, you can clone it.

```
git clone https://github.com/glinscott/fishtest.git
```

### Get username/password for fishnet

In case you have not done so already, get a new account/password on fishnet:

http://tests.stockfishchess.org/signup

## Launching the worker

To launch the worker open a console window in *fishtest-master/worker* directory and run
the following command (after changing *concurrency* to the correct value for
your system, see below), providing username and password you've been given.

```
python worker.py --concurrency <n_cores> <username> <password>
```
or, after the first access, a simple
```
python worker.py
```

Option *concurrency* refers to the number of available cores in your system (not
including Hyperthreaded cores!), leaving one core for the OS.  For example,
on my 4 core machine, I use `--concurrency 3`.

### Override default make command

Once launched, fishtest will automatically connect to host, download the book, the cutechess-cli game manager and the engine sources that will be compiled according to the type of worker platform. If default make command is not suitable for you, for instance if you need to use some other compiler than gcc/mingw, then you can create a `custom_make.txt` file in *fishtest-master/worker* directory, containing a single line command that fishtest will run to compile the sources.

## (Optional) Installing MinGW-w64

You can install MinGW-w64 (GCC compiler for Windows 64 & 32 bit) to have the worker building the stockfish executables during occasional outages of the official windows builder machine.

Below the instructions to install or MinGW-w64 & MSYS (default in Fishtest for historical reason) or the more actively developed MinGW-w64 & MSYS2.

### MinGW-w64 & MSYS

MSYS is a collection of GNU utilities such as bash, make, gawk and grep to allow building of applications and programs which depend on traditionally UNIX tools to be present. It is intended to supplement MinGW and the deficiencies of the cmd Windows shell.

1. download and install [MinGW (32-bit)](http://sourceforge.net/projects/mingw/files/latest/download), use the default settings. When the installation is completed select *Continue* to start the *MinGW Installation Manager*:
 1. in the packages section, right click on the package *msys-base* (the last package) and select *Mark for Installation*
 2. in the menu *Installation* (upper left corner) select the voice *Apply changes*
 3. select *Apply* in the following window
 4. when the installation is fished, close the *MinGW Installation Manager*
 5. check to have the directory *C:\MinGW\msys\1.0\bin*

2. install MinGW-w64 (64 bit or 32 bit according your operating system):
  * 64 bit: download [MinGW-w64 (64-bit) GCC 5.3.0](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/5.3.0/threads-posix/seh/x86_64-5.3.0-release-posix-seh-rt_v4-rev0.7z/download) and extract the *mingw64* folder to *C:\MinGW*, check to have the directory *C:\MinGW\mingw64\bin*
  * 32 bit: download [MinGW-w64 (32-bit) GCC 5.3.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/5.3.0/threads-posix/dwarf/i686-5.3.0-release-posix-dwarf-rt_v4-rev0.7z/download) and extract the mingw32 folder to *C:\MinGW*, check to have the directory *C:\MinGW\mingw32\bin*

3. in *fishtest-master\worker* directory, write a *fishtest.bat* (with your n_cores, username and password)
 * 64 bit:
 ````
 @echo off
 SET PATH=C:\MinGW\mingw64\bin;C:\MinGW\msys\1.0\bin;%PATH%
 C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
 ````
 * 32 bit:
 ````
 @echo off
 SET PATH=C:\MinGW\mingw32\bin;C:\MinGW\msys\1.0\bin;%PATH%
 C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
 ````


4. execute *fishtest.bat* to launch the worker

* the worker uses `mingw32-make`, this might not work with Windows XP and Windows Server 2003. Wiht these OS you MUST override the default `mingw32-make` writing a `custom_make.txt` file in *fishtest-master\worker* directory, according the architecture of your CPU:
 * Windows 32 bit:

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

### MinGW-w64 & MSYS2

[MSYS2](http://sourceforge.net/p/msys2/wiki/Home/) is an independent rewrite of MSYS, based on modern Cygwin (POSIX compatibility layer) and MinGW-w64. Warning: MSYS2 might not work with Windows XP and Windows Server 2003.

1. download and install MSYS2 (64 bit or 32 bit according your operating system):
  * [MSYS2 64 bit](http://sourceforge.net/projects/msys2/files/latest/download?source=files)
  * [MSYS2 32 bit](http://sourceforge.net/projects/msys2/files/Base/i686/msys2-i686-20150916.exe/download)

2. first time update of the system packages (only once): 
  1. start *MSYS2 Shell* by executing *msys2_shell.bat* (file *C:\msys64\msys2_shell.bat*)
  2. at prompt run `update-core`
  3. when required you MUST close the window pressing the X red button (top right) and restart the *MSYS2 Shell*

3. furthers updates of the system packages and other packages: 
  1. start *MSYS2 Shell* by executing *msys2_shell.bat*
  2. at prompt run `pacman -Syuu` (repeat until all packages are updated)
  3. if required you MUST close the window pressing the X red button (top right) and restart the *MSYS2 Shell*: this is required only when msys2 has updated some core files

4. install *make* and *MinGW* packages (64 bit or 32 bit):
  * 64 bit: at prompt run `pacman -S make mingw-w64-x86_64-gcc`
  * 32 bit: at prompt run `pacman -S make mingw-w64-i686-gcc`

5. in *fishtest-master/worker* directory, write a *fishtest.bat* (with your n_cores, username and password)
 ````
 @echo off
 PATH=C:\msys64\mingw64\bin;C:\msys64\usr\bin;%PATH%
 C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
 ````

6. you MUST override the default `mingw32-make` command (the non standard MSYS's make command used by the worker) writing a `custom_make.txt` file in *fishtest-master\worker* directory, according the architecture of your CPU:
 * old CPU:

   ``
    make profile-build ARCH=x86-64 COMP=mingw -j <n_cores>
   ``

 * Sandy Bridge and Ivy Bridge CPU:

   ``
     make profile-build ARCH=x86-64-modern COMP=mingw -j <n_cores>
   ``

 * Haswell and later CPU:

   ``
    make profile-build ARCH=x86-64-bmi2 COMP=mingw -j <n_cores>
   ``
7. execute *fishtest.bat* to launch the worker