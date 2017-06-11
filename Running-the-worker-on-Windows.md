The following instructions are for fishtest installation on a Windows machine that will run test matches (a worker). Other sources of information on the same subject include [windows-step-by-step-installation.txt](https://github.com/glinscott/fishtest/blob/master/windows-step-by-step-installation.txt) and the video https://www.youtube.com/watch?v=jePuj9-T4oU .

### Windows Subsystem for Linux
If you are an experienced Linux user and you have a supported Windows platform, you can run the worker:
* enabling [Windows Subsystem for Linux](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide), and
* simply following the [[Running the worker on Linux]]
* in case of a GCC 5 linker bug (with Creator Update), simply install a newer GCC using [this instructions](running-the-worker-on-linux#install-several-gcc-versions-on-ubuntu)

Astonishingly Stockfish got a little speedup (3-4%) when running as Linux application in WSL respect to when running as Windows application.

If you are not a Linux user, better to use [[A portable fishtest worker for Windows 64 bit]] or the following instructions to do a manual installation.

### Setup Python on Windows

On Windows you will need to install Python 2.7.x (not 3.x series), choose 32 or 64 bit according your Windows version:
* [Python 2.7.13 32-bit](https://www.python.org/ftp/python/2.7.13/python-2.7.13.msi)
* [Python 2.7.13 64-bit](https://www.python.org/ftp/python/2.7.13/python-2.7.13.amd64.msi)

### Setup fishtest

You can download fishtest directly from Github:

https://github.com/glinscott/fishtest/archive/master.zip

or, in case you have a git installation, you can clone it.

```
git clone https://github.com/glinscott/fishtest.git
```

### Get username/password for fishtest

In case you have not done so already, get a new account/password:

http://tests.stockfishchess.org/signup

Please mind that after the registration you will be automatically redirected to the [login page](http://tests.stockfishchess.org/login). The message "Permission Required. Creating or modifying tests requires you to be logged in. If you don't have an account, please Register." is an information, not an error message.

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

Once launched, fishtest will automatically connect to host, download the book, the cutechess-cli game manager and the test applications base.exe and stockfish.exe compiled by the official Windows builder. If the official Windows builder is down, fishtest download the engine sources that will be compiled according to the type of worker platform. If default make command is not suitable for you, for instance if you need to use some other compiler than gcc/mingw, then you can create a `custom_make.txt` file in *fishtest-master/worker* directory, containing a single line command that fishtest will run to compile the sources.

## (Optional) Installing MinGW-w64

You can install MinGW-w64 (GCC compiler for Windows 64 & 32 bit) to have the worker building the stockfish executables during occasional outages of the official Windows builder machine.

Below the instructions to install MinGW-w64 or with MSYS (default in Fishtest for historical reason) or with the more actively developed MSYS2.

### MinGW-w64 & MSYS

MSYS is a collection of GNU utilities such as bash, make, gawk and grep to allow building of applications and programs which depend on traditionally UNIX tools to be present. It is intended to supplement MinGW and the deficiencies of the cmd Windows shell.

1. download and install [MinGW (32-bit)](http://sourceforge.net/projects/mingw/files/latest/download), use the default settings. When the installation is completed select *Continue* to start the *MinGW Installation Manager*:
 1. in the packages section, right click on the package *msys-base* (the last package) and select *Mark for Installation*
 2. in the menu *Installation* (upper left corner) select the voice *Apply changes*
 3. select *Apply* in the following window
 4. when the installation is finished, close the *MinGW Installation Manager*
 5. check to have the directory *C:\MinGW\msys\1.0\bin*

2. install MinGW-w64 (64 bit or 32 bit according your operating system):
  * 64 bit Windows: download [MinGW-w64 (64-bit) GCC 7.1.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/7.1.0/threads-posix/seh/x86_64-7.1.0-release-posix-seh-rt_v5-rev0.7z) and extract the *mingw64* folder to *C:\MinGW*, check to have the directory *C:\MinGW\mingw64\bin*
  * 32 bit Windows: download [MinGW-w64 (32-bit) GCC 7.1.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/7.1.0/threads-posix/dwarf/i686-7.1.0-release-posix-dwarf-rt_v5-rev0.7z) and extract the mingw32 folder to *C:\MinGW*, check to have the directory *C:\MinGW\mingw32\bin*

3. in *fishtest-master\worker* directory, create a text file named *fishtest.bat* and copy in it the text below (write the \<n_cores\> that you want dedicate to fishtest, and your fishtest's \<username\> and \<password\>)
 * 64 bit Windows:
  ````
  @echo off
  SET PATH=C:\MinGW\mingw64\bin;C:\MinGW\msys\1.0\bin;%PATH%
  cmd /k C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
  ````
 * 32 bit Windows:
  ````
  @echo off
  SET PATH=C:\MinGW\mingw32\bin;C:\MinGW\msys\1.0\bin;%PATH%
  cmd /k C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
  ````

4. start the worker executing *fishtest.bat* (e.g. double click on *fishtest.bat*)

* the worker's script uses the compiling directive `mingw32-make ARCH=x86-64-modern ...`. This can be a problem because:
  * `mingw32-make`does not work with Windows XP and Windows Server 2003, you need to use `make`
  * `ARCH=x86-64-modern` does not work with CPU older than Sandy Bridge or with 32 bit Windows

  In these cases you MUST override the default settings writing a `custom_make.txt` file in *fishtest-master\worker* directory, according the architecture of your CPU and/or your OS (you can also add the flag `-j <n_jobs>` to lower the compile time):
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

### MinGW-w64 & MSYS2

MSYS2 is an independent rewrite of MSYS, based on modern Cygwin (POSIX compatibility layer) and MinGW-w64.
Warning: MSYS2 might not work with Windows XP and Windows Server 2003.

1. download and install [MSYS2](http://msys2.github.io/) using the default settings. Use the 64 bit or 32 bit installer according your operating system and follow the official instruction to update the MSYS2 packages.

2. install *make* and *MinGW* packages (64 bit or 32 bit according your operating system):
  * 64 bit: at prompt run `pacman -S make mingw-w64-x86_64-gcc`
  * 32 bit: at prompt run `pacman -S make mingw-w64-i686-gcc`

3. in *fishtest-master/worker* directory, create a text file named *fishtest.bat* and copy in it the text below (write the \<n_cores\> that you want dedicate to fishtest, and your fishtest's \<username\> and \<password\>)
  * 64 bit Windows:
  ````
  @echo off
  SET PATH=C:\msys64\mingw64\bin;C:\msys64\usr\bin;%PATH%
  cmd /k C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
  ````
  * 32 bit Windows:
  ````
  @echo off
  SET PATH=C:\msys32\mingw32\bin;C:\msys32\usr\bin;%PATH%
  cmd /k C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
  ````

4. you MUST override the default `mingw32-make` command (the non standard MSYS's make command used by the worker) writing a `custom_make.txt` file in *fishtest-master\worker* directory, according the architecture of your CPU (you can also add the flag `-j <n_jobs>` to lower the compile time):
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
5. start the worker executing *fishtest.bat* (e.g double click on *fishtest.bat*)