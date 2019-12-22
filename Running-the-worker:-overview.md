## Get username/password for fishtest

In case you have not done so already, get a new account/password registering on fishtest:

https://tests.stockfishchess.org/signup

Please mind that after the registration you will be automatically redirected to the [login page](https://tests.stockfishchess.org/login). The message "Permission Required. Creating or modifying tests requires you to be logged in. If you don't have an account, please Register." is an information, not an error message.

## Install the worker

In case you have not installed the worker on your computer yet, follow the installation instructions on these pages :

* [[A portable fishtest worker for Windows 64 bit]]
* [[Running the worker on Windows]]
* [[Running the worker on Linux]]
* [[Running the worker on Macintosh]]
* [[Running the worker in the Amazon AWS EC2 cloud]]

## Launch the worker

To launch the worker open a console window in *worker* directory and run the following command (after changing *concurrency* to the correct value for your system, see below), providing your username and password:

```
python3 worker.py --concurrency 3 username password
```
After any execution the workers writes the parameters into the configuration file *fishtest.cfg*, so nest time you can start the worker with the simple:
```
python3 worker.py
```

Option *concurrency* refers to the number of cores dedicated to the worker, the safest max setting suggested is to use the number of physical cores leaving one core for the OS. On a PC It's possible to set *concurrency* 

On Linux and Macintosh, you can use the `nohup` command to run the worker as a background task:

```
nohup python3 worker.py &
```

### Worker parameters
```
python3 worker.py <username> <password> [-P <URL protocol>] [-n <URL domain>] [-p <URL port>] [-c <number of cores>] [-m <memory>] [-t <test min thread number>]

argument_1: your username on fishtest
argument_2: your password on fishtest
-P / --protocol : protocol of the fishtest server URL (default: https)
-n / --host : address of fishtest server URL (default: tests.stockfishchess.org)
-p / --port : port of fishtest server URL (default: 443)
-c / --concurrency : the number of core allocated to the worker (default: 3)
-m / --max_memory : memory used by the worker (default: system memory/2 expressed in MB)
-t / --min_threads : minimum number of thread that a test must have to be assigned to the worker (default: 1) 
```

### Override default make command

Once launched, fishtest will automatically connect to host, download the book, the cutechess-cli game manager and the engine sources that will be compiled according to the type of worker platform. If default make command is not suitable
for you, for instance if you need to use some other compiler than gcc/mingw, then you can create a `custom_make.txt` file in *worker* directory, containing a single line command that fishtest will run to compile the sources.

```
[CXXFLAGS=compiler_flags] make [-j [<n_cores>]] target ARCH=arch COMP=compiler

target:
build            > normal build
profile-build    > build with Profile Guided Optimization (PGO)

arch:
x86-64-bmi2      > x86 64-bit with pext support (also enables SSE4)
x86-64-modern    > x86 64-bit with popcnt support (also enables SSE3)
x86-64           > x86 64-bit generic
x86-32           > x86 32-bit (also enables SSE)

compiler:         
gcc              > Gnu compiler (default)
mingw            > Gnu compiler with MinGW under Windows
clang            > LLVM Clang compiler
icc              > Intel compiler

[-j [<n_cores>]] : speedup compiling using all the CPU cores or the number of CPU cores if indicated

[CXXFLAGS=compiler_flags] : on linux passes optional compiler flags to the make command, e.g. CXXFLAGS='-march=native'
```

## Stop the worker

You can stop as soon as possible the worker simply killing the process, e.g. CRTL+C in the command windows, using the `kill` command on linux etc.

Write a *fish.exit* file near the *worker.py* script to gracefully stop the worker after finishing the batch of games. On linux simply do `touch fish.exit`