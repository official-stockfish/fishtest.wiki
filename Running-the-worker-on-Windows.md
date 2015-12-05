The following instructions are for fishtest installation on a Windows machine that will run test matches (a worker). Other sources of information on the same subject include [windows-step-by-step-installation.txt](https://github.com/glinscott/fishtest/blob/master/windows-step-by-step-installation.txt) and the video https://www.youtube.com/watch?v=jePuj9-T4oU .

### Setup Python on Windows

On Windows you will need to install Python 2.7.x (not 3.x series)

32 bit (works also for 64 bit windows)
https://www.python.org/ftp/python/2.7.10/python-2.7.10.msi

64 bit
https://www.python.org/ftp/python/2.7.10/python-2.7.10.amd64.msi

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
python worker.py --concurrency 3 username password
```
or, after the first access, a simple
```
python worker.py
```

Option *concurrency* refers to the number of available cores in your system (not
including Hyperthreaded cores!), leaving one core for the OS.  For example,
on my 4 core machine, I use `--concurrency 3`.

### Override default make command

Once launched, fishtest will automatically connect to host, download the book,
the cutechess-cli game manager and the engine sources that will be compiled
according to the type of worker platform. If default make command is not suitable
for you, for instance if you need to use some other compiler than gcc/mingw,
then you can create a `custom_make.txt` file in *fishtest-master/worker* directory,
containing a single line command that fishtest will run to compile the sources.