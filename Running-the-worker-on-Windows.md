### Windows Subsystem for Linux
If you are a Linux user and you have a supported Windows platform, you can run the worker:
* enabling [Windows Subsystem for Linux](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide) (suggested Ubuntu 18.04), and
* simply following the [[Running the worker on Linux]]
* in case of a GCC 5 linker bug (with Creator Update), simply install a newer GCC using [this instructions](running-the-worker-on-linux#install-several-gcc-versions-on-ubuntu)

Stockfish got a little speedup (2%) when running as Linux application in WSL with respect to when running as Windows application.

If you are not a Linux user, better to use [[A portable fishtest worker for Windows 64 bit]] or the following instructions to do a manual installation.

### Get username/password for fishtest

In case you have not done so already, get a new account/password:

http://tests.stockfishchess.org/signup

Please mind that after the registration you will be automatically redirected to the [login page](http://tests.stockfishchess.org/login). The message "Permission Required. Creating or modifying tests requires you to be logged in. If you don't have an account, please Register." is an information, not an error message.

### Setup Python on Windows

Download Python 3.8.x, choose 32 or 64 bit according your Windows version:
* [Python 3.8.0 64-bit](https://www.python.org/ftp/python/3.8.0/python-3.8.0-amd64.exe)
* [Python 3.8.0 32-bit](https://www.python.org/ftp/python/3.8.0/python-3.8.0.exe)

Python suggested installation:
1. at first screen (*Install Python 3.8.0*) chose *Customize installation* and push *Next*
2. at second screen (*Optional Features*) keep the defaults and push *Next*
3. at third screen (*Advanced Options*):
  * select *Install for all users*
  * write *C:\Python38* in *Customize install location*
  * and push *Install*

Be sure to have the file `C:\Python38\python.exe`

### Setup fishtest

Download fishtest directly from Github and unzip the archive in C: drive:

https://github.com/glinscott/fishtest/archive/master.zip

Be sure to have the file `C:\fishtest-master\worker\worker.py`

### MinGW-w64 & MSYS2

MSYS2 is a collection of GNU utilities, based on modern Cygwin (POSIX compatibility layer) that uses *pacman* (from [Arch Linux](https://wiki.archlinux.org/index.php/pacman)) as packages manager to install and to update packages. MinGW-w64 is a project created to support the GCC compiler on Windows systems.

MSYS2 provides 3 different shells:
* *MSYS2 MinGW 64-bit*, used to build 64 bit applications. Use this if you have a 64 bit Windows
* *MSYS2 MinGW 32-bit*, used to build 32 bit applications. Use this if you have a 32 bit Windows
* *MSYS2 MSYS*, used to build MSYS2 core packages

The default setting installs MSYS2 in to *C:\msys64* folder, the user home is the folder *C:\msys64\home\\<your_username>* 
 (*C:\msys32* for 32 bit Windows)

Warning: MSYS2 might not work with Windows XP and Windows Server 2003.

1. download and install [MSYS2](http://msys2.github.io/) using the default setting, use the 64 bit or 32 bit installer according your operating system and follow the official instruction to update the MSYS2 packages (simply: a. update the core packages executing `pacman -Syuu`, when requested close the windows pushing the top right X button b. open a *MSYS2 MinGW 64-bit* shell and update the others packages executing `pacman -Syuu`)

2. install *make* and *MinGW* packages (64 bit or 32 bit according your operating system):
  * 64 bit: at prompt run `pacman -S make mingw-w64-x86_64-gcc`
  * 32 bit: at prompt run `pacman -S make mingw-w64-i686-gcc`

3. in *C:\fishtest-master\worker* directory, create a text file named *fishtest.bat* and copy in it the text below (replace \<n_cores\> with the number of cores that you want dedicate to fishtest, \<username\> and \<password\> with your fishtest's username and password. Write the username/password within a couple of double quotes if it contains some special characters)
  * 64 bit Windows:
  ```bat
  @echo off
  SET PATH=C:\msys64\mingw64\bin;C:\msys64\usr\bin;%PATH%
  set CXXFLAGS=-march=native
  cmd /k C:\Python38\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
  ```
  * 32 bit Windows:
  ```bat
  @echo off
  SET PATH=C:\msys32\mingw32\bin;C:\msys32\usr\bin;%PATH%
  set CXXFLAGS=-march=native
  cmd /k C:\Python38\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
  ```

4. write a `custom_make.txt` file in *C:\fishtest-master\worker* directory, according the architecture of your CPU (you can also add the flag `-j <n_jobs>` to lower the compile time, replace <n_jobs> with the number of cores to be used during the compile to speedup the building process):
 * 32 bit Windows:

   ``
    make profile-build ARCH=x86-32 COMP=mingw -j <n_jobs>
   ``

 * old CPU:

   ``
    make profile-build ARCH=x86-64 COMP=mingw -j <n_jobs>
   ``

 * Sandy Bridge and Ivy Bridge CPU:

   ``
     make profile-build ARCH=x86-64-modern COMP=mingw -j <n_jobs>
   ``

 * Haswell and later CPU:

   ``
    make profile-build ARCH=x86-64-bmi2 COMP=mingw -j <n_jobs>
   ``
5. start the worker executing *fishtest.bat* (e.g double click on *fishtest.bat*)

### MinGW-w64 & MSYS (deprecated, use only with Windows XP and Windows Server 2003)
In alternative to MSYS2 it's possible to use the older MSYS, the first used in fishtest but not developed anymore.

MSYS is a collection of GNU utilities such as bash, make, gawk and grep to allow building of applications and programs which depend on traditionally UNIX tools to be present. It is intended to supplement MinGW and the deficiencies of the cmd Windows shell.

1. download and install [MinGW (32-bit)](http://sourceforge.net/projects/mingw/files/latest/download), use the default settings. When the installation is completed select *Continue* to start the *MinGW Installation Manager*:
 1. in the packages section, right click on the package *msys-base* (the last package) and select *Mark for Installation*
 2. in the menu *Installation* (upper left corner) select the voice *Apply changes*
 3. select *Apply* in the following window
 4. when the installation is finished, close the *MinGW Installation Manager*
 5. check to have the directory *C:\MinGW\msys\1.0\bin*

2. install MinGW-w64 (64 bit or 32 bit according your operating system):
  * 64 bit Windows: download [MinGW-w64 (64-bit) GCC 7.1.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/7.1.0/threads-posix/seh/x86_64-7.1.0-release-posix-seh-rt_v5-rev1.7z) and extract the *mingw64* folder to *C:\MinGW*, check to have the directory *C:\MinGW\mingw64\bin*
  * 32 bit Windows: download [MinGW-w64 (32-bit) GCC 7.1.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/7.1.0/threads-posix/dwarf/i686-7.1.0-release-posix-dwarf-rt_v5-rev2.7z) and extract the mingw32 folder to *C:\MinGW*, check to have the directory *C:\MinGW\mingw32\bin*

3. in *C:\fishtest-master\worker* directory, create a text file named *fishtest.bat* and copy in it the text below (write the \<n_cores\> that you want dedicate to fishtest, and your fishtest's \<username\> and \<password\>)
 * 64 bit Windows:
  ```bat
  @echo off
  SET PATH=C:\MinGW\mingw64\bin;C:\MinGW\msys\1.0\bin;%PATH%
  cmd /k C:\Python38\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
  ```
 * 32 bit Windows:
  ```bat
  @echo off
  SET PATH=C:\MinGW\mingw32\bin;C:\MinGW\msys\1.0\bin;%PATH%
  cmd /k C:\Python38\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
  ```

4. start the worker executing *fishtest.bat* (e.g. double click on *fishtest.bat*)

* the worker's script uses the compiling directive `mingw32-make ARCH=x86-64-modern ...`. This can be a problem because:
  * `mingw32-make`does not work with Windows XP and Windows Server 2003, you need to use `make`
  * `ARCH=x86-64-modern` does not work with CPU older than Sandy Bridge or with 32 bit Windows

  In these cases you MUST override the default settings writing a `custom_make.txt` file in *C:\fishtest-master\worker* directory, according the architecture of your CPU and/or your OS (you can also add the flag `-j <n_jobs>` to lower the compile time):
 * 32 bit Windows:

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
