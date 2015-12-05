The following instructions are for fishtest installation on a Windows machine that will run test matches (a worker). Other sources of information on the same subject include [windows-step-by-step-installation.txt](https://github.com/glinscott/fishtest/blob/master/windows-step-by-step-installation.txt) and the video https://www.youtube.com/watch?v=jePuj9-T4oU .

### Setup Python on Windows

On Windows you will need to install Python 2.7.x (not 3.x series):
* [Python 2.7.10 32-bit](https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi)
* [Python 2.7.10 64-bit](https://www.python.org/ftp/python/2.7.10/python-2.7.10.amd64.msi)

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

## (Optional) Installing MinGW

You can install MinGW: in this way fishtest will be able to run also during the outage of the official windows builder machine.
There are several distributions of MinGW suitable for fishtest, here below the instructions about the MSYS and MSYS2 releases for 64-bit machines.

### MSYS

1. install [MinGW (32-bit)](http://sourceforge.net/projects/mingw/files/latest/download), select only the package *msys-base*

2. download [MinGW (64-bit) GCC 4.9.2](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/4.9.2/threads-posix/seh/x86_64-4.9.2-release-posix-seh-rt_v4-rev4.7z/download) and extract the mingw64 folder to C:\MinGW, so the directory C:\MinGW\mingw64 should exist

3. in *fishtest-master/worker* directory, write a *fishtest.bat* (with your n_cores, username and password)
 ````
 @echo off
 SET PATH=C:\MinGW\mingw64\bin;C:\MinGW\msys\1.0\bin;%PATH%
 C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
 ````
4. execute *fishtest.bat* to launch the worker

### MSYS2
https://msys2.github.io/

1. Install [MSYS2](http://repo.msys2.org/distrib/x86_64/msys2-x86_64-20150916.exe)

2. Open a MSYS2 shell and update the core packages:
 ````
 $ update-core
 ````
3. Close the MSYS2 shell (pushing the X button, not with the exit command)

4. Open a MSYS2 shell and update the others packages:
 ````
 $ pacman -Su
 ````

5. Install MinGW and Make packages:
 ````
 $ pacman -S mingw-w64-x86_64-gcc make
 ````

6. in *fishtest-master/worker* directory, write a *fishtest.bat* (with your n_cores username and password)
 ````
 @echo off
 SET PATH=C:\msys64\usr\bin;C:\msys64\mingw64\bin;%PATH%
 C:\Python27\python.exe -i C:\fishtest-master\worker\worker.py --concurrency <n_cores> <username> <password>
 ````
7. execute *fishtest.bat* to launch the worker


### Override default make command

Once launched, fishtest will automatically connect to host, download the book,
the cutechess-cli game manager and the engine sources that will be compiled
according to the type of worker platform. If default make command is not suitable
for you, for instance if you need to use some other compiler than gcc/mingw,
then you can create a `custom_make.txt` file in *fishtest-master/worker* directory,
containing a single line command that fishtest will run to compile the sources.