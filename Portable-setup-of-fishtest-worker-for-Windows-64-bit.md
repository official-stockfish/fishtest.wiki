#What Is This?

This is a [portable setup](https://s3-us-west-2.amazonaws.com/stockfish-fishtest/w64-portable/StockfishTesting.7z) that will run the fishtest worker on a Windows 64-bit machine, out of the box, without install, and with a single click.

It makes it easy for a Windows user to begin contributing CPU time to testing and improving the popular open source chess engine [Stockfish](https://stockfishchess.org/).

#Instructions

0. Download the zipped (7-zip) file: [StockfishTesting.7z](https://s3-us-west-2.amazonaws.com/stockfish-fishtest/w64-portable/StockfishTesting.7z)
1. Unzip the contents of the `StockfishTesting.7z` file into any folder. You will see a StockfishTesting directory.
2. Run the file named `run_stockfish_worker.bat` from its location in the StockfishTesting directory.
3. That's it!

#Running With Your Own Username/Password

By default the worker runs using an already pre-registered username/password combination. The contribution of everyone running with this default username/password combination will be pooled under the username `stockfish_pool_worker`.

You can, and likely will want to, optionally register on the [http://tests.stockfishchess.org/signup](http://tests.stockfishchess.org/signup) page so you can track your own contributed CPU time.

If so, pick out and register your own unique username and password. Once you have them, open the file `run_stockfish_worker.bat` using a plain text editor, e.g., _Notepad_, and set your own username and password. You can then track your individual CPU contribution here: [http://tests.stockfishchess.org/tests](http://tests.stockfishchess.org/tests).

Optional: you might look into [RBTray](http://rbtray.sourceforge.net/), a small Windows program that runs in the background and lets you minimize the fishtest worker window to the system tray.

#Support and Questions

For any support/questions start a discussion in our discussion forum, [https://groups.google.com/forum/?fromgroups=#!forum/fishcooking](https://groups.google.com/forum/?fromgroups=#!forum/fishcooking). Put "Portable Windows Worker" or something similar in subject.

#Thank You

THANK YOU for contributing to the Stockfish testing framework!

#Package contents

This portable install is a full and unaltered bundle of the following:

+ [Python 2.7.12 64-bit](https://www.python.org/downloads/release/python-2712/)
+ Package `msys-base` from [MinGW (32-bit)](https://sourceforge.net/projects/mingw/files/latest/download)
+ [MinGW-w64 (64-bit) GCC 6.2.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/6.2.0/threads-posix/seh/x86_64-6.2.0-release-posix-seh-rt_v5-rev0.7z/download)
+ [Fishtest](https://github.com/glinscott/fishtest/archive/master.zip)
