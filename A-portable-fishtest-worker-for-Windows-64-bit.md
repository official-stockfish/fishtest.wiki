#What Is This?

This is a portable setup that will run the fishtest worker on a Windows 64-bit machine.

The portable fishtest worker is available in three alternative download formats (listed from smallest to largest file):

+ [Fishtest-Worker-Portable-20160909.7z](https://s3-us-west-2.amazonaws.com/stockfish-fishtest/w64-portable/Fishtest-Worker-Portable-20160909.7z) (7-zip format, 64MB) 
+ [Fishtest-Worker-Portable-20160909.exe](https://s3-us-west-2.amazonaws.com/stockfish-fishtest/w64-portable/Fishtest-Worker-Portable-20160909.exe) (self-extracting executable, 64MB)
+ [Fishtest-Worker-Portable-20160909.zip](https://s3-us-west-2.amazonaws.com/stockfish-fishtest/w64-portable/Fishtest-Worker-Portable-20160909.zip) (regular zip file, 143MB)

Fishtest workers are run by users contributing CPU time to testing and improving the popular open source chess engine [Stockfish](https://stockfishchess.org/).

#Instructions

1. Download the `Fishtest-Worker-Portable` file using any of the links above and unzip contents into a folder.
2. Double-click the `run_stockfish_worker.bat` file and (only the first time) enter your fishtest username/password.
3. That's it!

#Setting Up: Username/Password and Other Information

If you haven't already, go to [http://tests.stockfishchess.org/signup](http://tests.stockfishchess.org/signup) and pick out a username and a password. The script will ask you for these the very first time it runs. You also need them to track your contributed CPU time.

The very first time you run the `run_stockfish_worker.bat` file it will ask you for this username/password combination. Enter them with no spaces or extra symbols. From then on, the script will do the rest!

You can track your individual CPU contribution here: [http://tests.stockfishchess.org/tests](http://tests.stockfishchess.org/tests). On that page, search (ctrl+f) for your username to see your worker.

You can download this set up on more than one machine and launch workers with same username from multiple machines. 

However, **NEVER** launch this script multiple times concurrently on the same machine.  Be patient as the worker first downloads a task, compiles binaries, and only then starts crunching chess games.  It may take a minute or two for you to see your worker among the other machines in the stockfish testing framework.  

Be patient and do not re-launch the script multiple times.  Give it time to work.

**Always have one and only one worker running on each machine.**

#Updating

To update the portable worker, delete the folder with your previous portable worker before you unzip the new one. Or just unzip in the same folder, overwriting everything.

#Keeping It Out Of The Way In the System Tray

Look into [RBTray](http://rbtray.sourceforge.net/), a small and free Windows program that runs in the background and lets you minimize the fishtest worker window to the system tray.

#Support and Questions

For any support/questions start a discussion in our discussion forum, [https://groups.google.com/forum/?fromgroups=#!forum/fishcooking](https://groups.google.com/forum/?fromgroups=#!forum/fishcooking). Put "Portable Windows Worker" or something similar in subject.

#Thank You

THANK YOU for contributing to the Stockfish testing framework!

#Package contents

This portable install is a full and unaltered bundle of the following:

+ [Python 2.7.12 64-bit](https://www.python.org/downloads/release/python-2712/)
+ Package `msys-base` from [MinGW (32-bit)](https://sourceforge.net/projects/mingw/files/latest/download)
+ [MinGW-w64 (64-bit) GCC 6.2.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/6.2.0/threads-posix/seh/x86_64-6.2.0-release-posix-seh-rt_v5-rev0.7z/download)
+ [Fishtest](https://github.com/glinscott/fishtest/archive/master.zip) uses PGO builds
