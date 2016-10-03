# Fishtest Worker Portable Install

### Features
* Runs on any Windows 64-bit PC
* The install script updates itself.
* Easy: enter fishtest username and password only one time.
* Fishtest worker can be scheduled to run automatically at logon.
* Coexists with any other Python and C++ installs you have. No need to remove them.
* No administrative privileges needed.

***

## Step-by-Step Instructions

### Running the Worker
Launch the `ONE_CLICK_RUN.bat` file. That's it.

**You don't have that file?  Download the portable worker setup and run the `PROFILER` file.  See instructions below.**

***

### Setting Up the Very First Time: Using the `PROFILER`
1. Download the [`Fishtest-Worker-Portable.exe`](https://s3-us-west-2.amazonaws.com/stockfish-fishtest/w64-portable/Fishtest-Worker-Portable.exe).
2. Extract the `Fishtest-Worker-Portable.exe` file to the folder where your fishtest worker will be.
3. Launch the `RUN_FIRST_PROFILER.bat` file.
   The `RUN_FIRST_PROFILER.bat` file examines your CPU and sets optimal settings for running the fishtest worker.  Then it asks for your fishtest `username` and `password`, while pointing your browser to [http://tests.stockfishchess.org/signup](http://tests.stockfishchess.org/signup) so you can get a fishtest `username` and `password` if you don’t have them already.
4. Enter your fishtest `username` and `password` in the profiler.  That's it!  

On this initial run, the `PROFILER` will launch the worker without any more input from you.  It also creates a file `ONE_CLICK_RUN.bat` that can be used to launch the worker with a single click.

   In case you need to edit any settings (e.g. you made a typo), after you enter username and password, press S before the 10 seconds are up and follow the prompts.

   In case you need to edit any settings at a later time, run the `PROFILER` again as needed.  It will generate a new `ONE_CLICK_RUN.bat` file.

***

### Optional: Setting the Worker to Run at Logon
1. Double-click `SCHEDULER.bat` and follow the prompts.  Pressing S (for schedule) places a shortcut to the `ONE_CLICK_RUN.bat` file in your startup folder.  Pressing D deletes that shortcut so the worker will no longer run automatically at logon.
2. If you have administrative privileges on your PC, you can set the `ONE_CLICK_RUN.bat` file to run at logon for any user, or when your PC starts. There are a couple of ways to do that.  See [here](http://www.howtogeek.com/138159/how-to-enable-programs-and-custom-scripts-to-run-at-boot/) for instructions.

***

### NOTES:
The `PROFILER` also launches the open source program RBTray.  Right-clicking on the minimize button of the fishtest worker window (or many other windows) will place the windows in the system tray.  If you like the program and want it to start every time you log on, put a shortcut to the `RBTray.exe` file in the Startup folder (C:\Users\\`username`\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup) where `username` is your username on the PC.

If you run the `PROFILER` and then try to move the portable install folder, make sure the worker is not running and that `RBTRay` is not running. You might need to use Task Manager to terminate the `RBTray.exe` process launched by `PROFILER` (or just restart your PC).

If the `PROFILER` says that the worker is already running, but you think it is not, use Task Manager to see if any of the following processes are running: `stockfish.exe`, `g++.exe`, `cc1plus.exe`, `python.exe`. The `PROFILER` will not proceed to launch the worker if any such processes are already running.

***

### Contents:
+ [Python 2.7.12 64-bit](https://www.python.org/downloads/release/python-2712/)
+ Package `msys-base` from [MinGW (32-bit)](https://sourceforge.net/projects/mingw/files/latest/download)
+ [MinGW-w64 (64-bit) GCC 6.2.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/6.2.0/threads-posix/seh/x86_64-6.2.0-release-posix-seh-rt_v5-rev0.7z/download)
+ [Fishtest](https://github.com/glinscott/fishtest/archive/master.zip)
+ [RBTray](http://rbtray.sourceforge.net/)
+ A recent popcnt and bmi2 Stockfish build from [abrok.eu](http://abrok.eu/stockfish/)
