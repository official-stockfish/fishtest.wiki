# Fishtest Worker Portable Install

### Features
* Runs on any Windows 64-bit computer.
* Automatically detects CPU number and type, number of cores, hyperthreading.
* Install script updates itself so you never have to re-download the portable worker.
* You enter fishtest username and password only one time and never again.
* Fishtest worker can be scheduled to run automatically at logon.
* Coexists with any other Python and C++ installs you have. No need to remove them.
* No administrative privileges needed.

***

## Step-by-Step Instructions

### Running the Worker
Launch the `ONE_CLICK_RUN.bat` file. That's it.

**You don't have that file?  Download the portable worker setup and run the `PROFILER` file.  See [a video](https://www.youtube.com/watch?v=5acVpXBNOR4&t=2s&ab_channel=Ricoh06) or the instructions below.**

***

### Setting Up the Very First Time: Using the `PROFILER`
1. Download the [`Fishtest-Worker-Portable.exe`](https://s3-us-west-2.amazonaws.com/stockfish-fishtest/w64-portable/Fishtest-Worker-Portable.exe).
2. Extract the `Fishtest-Worker-Portable.exe` file to the folder where your fishtest worker will be.
Delete Fishtest-Worker-Portable\fishtest\worker\testing\ to force update of updated cutechess-cli.exe . More info at  https://groups.google.com/forum/#!msg/fishcooking/lgWFM7YWC5Y/y2LQlH7TCAAJ
3. **ATTENTION**: delete by hand the folder `testing`, e.g. `D:\Fishtest-Worker-Portable\fishtest\worker\testing`
4. Launch the `RUN_FIRST_PROFILER.bat` file.
   The `RUN_FIRST_PROFILER.bat` file examines your CPU and sets optimal settings for running the fishtest worker.  Then it asks for your fishtest `username` and `password`, while pointing your browser to [http://tests.stockfishchess.org/signup](http://tests.stockfishchess.org/signup) so you can get a fishtest `username` and `password` if you don’t have them already.
5. Enter your fishtest `username` and `password` in the profiler.  That's it!  

   On this initial run, the `PROFILER` will launch the worker without any more input from you.  It also creates a file `ONE_CLICK_RUN.bat` that can be used to launch the worker with a single click.

   In case you need to edit any settings (e.g. you made a typo), after you enter username and password, press S before the 10 seconds are up and follow the prompts.

***

### Q&A: Should I Rerun the `PROFILER` again?

   In general, you should not have to re-run the `PROFILER` again.  However, running the `PROFILER` again will make sure the most updated `PROFILER` script is downloaded and used to generate a new `ONE_CLICK_RUN.bat` file.

You should run the `PROFILER` again in the following cases:

1. You want to edit any settings at a later time, but don't want to edit the `ONE_CLICK_RUN.bat` file directly.
2. You have made changes to the CPU (e.g., installed a new CPU).
3. You have toggled hyperthreading from `on` to `off` (or the other way around) in the BIOS.
4. You have observed an issue with the `ONE_CLICK_RUN.bat` file, reported it, and a fix has been pushed through.

### Q&A: How Can I Change the Concurrency While Worker Is Running?

Often people are interested in running the worker with low concurrency when the computer is under use, and with max possible concurrency when their computer is idle.  Here is how to accomplish this for a sample scenario of a 4-core CPU.

There is a convenient way to change the number of concurrences of the worker while it is running so no data is lost.  You need to do two things:

1. Interrupt the current run by pressing `Ctrl+C` and
2. Re-launch the worker via a different `ONE_CLICK_RUN.bat` file that sets the desired concurrency.

Here is how: suppose you have run the profile and already a `ONE_CLICK_RUN.bat` file that launches the worker with concurrency of 2 (on a 4-core CPU that would be the default`ONE_CLICK_RUN.bat` file produced by the `PROFILER`).  

Rename the `ONE_CLICK_RUN.bat` file to `ONE_CLICK_RUN-C2.bat`.  From then on, you can always use it to launch the worker with a concurrency of 2.

Suppose also that sometimes your PC is idle and you want to run the worker with concurrency of 3 during these times.  Make a copy of the `ONE_CLICK_RUN-C2.bat` file and call it `ONE_CLICK_RUN-C3.bat`.  Then open that file in a plain text editor, e.g., Start->All Programs->Accessories->Notepad, and on the next to last line change the `2` in `--concurrency 2`, to a `3` so it reads `--concurrency 3`, and save that file with a new name, e.g., `ONE_CLICK_RUN-C3.bat`.

From that point on, you can launch the worker with a concurrency of 2 or 3 as you wish using the appropriate `.bat` file.  Remember to first interrupt the running worker by pressing Ctrl+C in the worker window.

***

### Optional: Setting the Worker to Run at Logon
1. Double-click `SCHEDULER.bat` and follow the prompts.  Pressing S (for schedule) places a shortcut to the `ONE_CLICK_RUN.bat` file in your startup folder.  Pressing D deletes that shortcut so the worker will no longer run automatically at logon.
2. If you have administrative privileges on your PC, you can set the `ONE_CLICK_RUN.bat` file to run at logon for any user, or when your PC starts. There are a couple of ways to do that.  See [here](http://www.howtogeek.com/138159/how-to-enable-programs-and-custom-scripts-to-run-at-boot/) for instructions.

***

### NOTES:
The `PROFILER` also launches the open source program RBTray.  Right-clicking on the minimize button of the fishtest worker window (or many other windows) will place the windows in the system tray.  If you like the program and want it to start every time you log on, put a shortcut to the `RBTray.exe` file in the Startup folder (C:\Users\\`username`\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup) where `username` is your username on the PC.

If you run the `PROFILER` and then try to move the portable install folder, make sure the worker is not running and that `RBTRay` is not running. You might need to use Task Manager to terminate the `RBTray.exe` process launched by `PROFILER` (or just restart your PC).

If the `PROFILER` says that the worker is already running, but you think it is not, use Task Manager to see if any of the following processes are running: `stockfish.exe`, `g++.exe`, `cc1plus.exe`, `python.exe`. The `PROFILER` will not proceed to launch the worker if any such processes are already running.  It will kill these processes first.

If you do not want the profiler to run the `RBTray.exe` program, just make an empty file called `norbtray.txt` in the root folder of the portable worker.  If a file with this name exists, `RBTray.exe` will not be launched by the `PROFILER`.

***

### Contents:
+ [Python 2.7.12 64-bit](https://www.python.org/downloads/release/python-2712/)
+ Package `msys-base` from [MinGW (32-bit)](https://sourceforge.net/projects/mingw/files/latest/download)
+ [MinGW-w64 (64-bit) GCC 6.2.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/6.2.0/threads-posix/seh/x86_64-6.2.0-release-posix-seh-rt_v5-rev0.7z/download)
+ [Fishtest](https://github.com/glinscott/fishtest/archive/master.zip)
+ [RBTray](http://rbtray.sourceforge.net/)
