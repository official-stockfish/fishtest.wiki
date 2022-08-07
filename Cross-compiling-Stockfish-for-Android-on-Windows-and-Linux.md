You can easily build Stockfish for your ARM CPU based mobile Android device,
using the Stockfish supplied Makefile.

Supported architectures are:
- **armv7**: 32 bit ARM CPUs without Neon extension
- **armv7-neon**: 32 bit ARM CPUs with Neon SIMD Instruction Set Extension
- **armv8**: 64 bit ARM CPUs, with Neon extension

As most modern Android smartphones and tablets nowadays use armv8 64 bit CPUs,
we will cover these in this example. Before you try to build Stockfish, make sure
that you know what kind of CPU architecture your device uses. You will have to specify
one of the three mentioned architectures later on in the MAKE command by giving the
`"ARCH=..."` variable on the command line.

Furthermore you should be aware of the fact that Stockfish is just the chess engine.
You cannot use it stand-alone, rather you need a host program, i.e. a Chess GUI that
displays the chess board, takes your moves etc. on the one hand, and on the other hand
"talks" to the Stockfish chess engine so that it analyses the chess position in a game
and calculates its moves or variations, and gives that back to the GUI for display.

The Chess GUI which is probably used most often on Android is Droidfish, so we will
cover this here. You can get it from the [F-Droid](https://f-droid.org/repository/browse/?fdid=org.petero.droidfish) alternative app store.


To build Stockfish, you need:

1. The Android Native Development Kit (NDK), which contains a C/C++ compiler toolchain
   and all required headers and libraries to build native software for Android.

2. POSIX compatible build enviroment with GNU `coreutils`, `fileutils`and the `make`, `git`,
   `expect` (if you want to run the testsuite) and either `wget` or `curl` utilities.

   On Linux, install those tools using the package manager of your Linux distribution.

   On Windows, you can use MSYS2. We will assume further down in this example that
   you installed it to "C:\msys64". Adapt the instructions accordingly, if you installed
   it elsewhere.

   Please see https://github.com/glinscott/fishtest/wiki/Building-Stockfish-on-Windows
   for more details about MSYS2, but _**please note**_ that you ONLY need to install the basic
   MSYS environment and the package groups `base-devel`, `expect` and `git` with this command:
   ```bash
   pacman -S --noconfirm --needed base-devel expect git wget curl
   ```
   You do NOT need any of the MINGW64, MINGW32 nor the CLANG64 compiler toolchain for an Android build.
   We will use the Android NDK compiler toolchain instead.


To get the Android NDK, you have two options:

a) If you already have Android Studio installed, use its built-in SDK manager to download
   and install the NDK, as follows:

   - On the "Welcome to Android Studio" start page of the IDE, click "Customize" on the left pane,
     then click "All Settings..." on the bottom. This should open the "Android SDK" maintenance dialog.
   - Click on the "SDK Tools" tab on top of the list window.
   - Click and select the "NDK (Side by Side)" option and then click on "OK"
     This will download and install the latest NDK version under the directory
     of the "Android SDK Location" directory.
     
     In this example, for the Windows environment we will assume that Android Studio is installed
     in "C:\Android\Android Studio", and that the Android SDK is installed in "C:\Android\Sdk".
     The NDK will then have been installed in "C:\Android\Sdk\ndk" by the above installation process.

b) If you do NOT have Android Studio installed, don't worry! You don't need it.
   To download just the Android NDK, go to https://developer.android.com/ndk/downloads
   and pick the latest version for your platform. In this example we will stick to either Windows
   or Linux, but the Mac version should be not much different to use.

_**Note:**_ The latest LTS version is r23b (23.1.7779620). This will work fine.
      The minimum version you need is r21e (21.4.7075529), so if you already have that, you are all set.

If you downloaded it directly, unzip it to "C:\Android\Sdk\ndk\", or if you are on Linux, inside your home
directory to /home/(your user name)/Android/Sdk/ndk

When the installation is finished, locate the NDK compiler toolchain directory.

On Windows, this should be something like:
"C:\Android\Sdk\ndk\23.1.7779620\toolchains\llvm\prebuilt\windows-x86_64"

On Linux, the path might look like:
/home/johndoe/Android/Sdk/ndk/23.1.7779620/toolchains/llvm/prebuilt/linux-x86_64

On Linux, we are now almost ready to go. On Windows however, to simplify its use with MSYS2, we will
now create a symbolic link to that directory inside the MSYS2 installation directory.
To do that, open a CMD.EXE command prompt with Administrator privileges, and use the Windows command MKLINK as follows:
```cmd
mklink /D "C:\msys64\Android" "C:\Android\Sdk\ndk\23.1.7779620\toolchains\llvm\prebuilt\windows-x86_64"
```
Now the Android NDK compiler toolchain is available from inside an MSYS environment terminal session
in the same way as the MINGW64 toolchain would be, and we don't have to type such long path names anymore.

On Windows, you should now start the MSYS environment launcher. This will give you a terminal session
with the Bash (1) shell. The PATH environment variable DOES NOT include a compiler toolchain yet. Verify this by entering:

```bash
$ echo $PATH
/usr/local/bin:/usr/bin:/bin:/opt/bin:/c/Windows/System32:/c/Windows:/c/Windows/System32/Wbem:/c/Windows/System32/WindowsPowerShell/v1.0/:/usr/bin/site_perl:/usr/bin/vendor_perl:/usr/bin/core_perl
```

On Linux, you can just open a plain terminal session.

Now we prepend the NDK compiler toolchain bin/ subdirectory to our PATH:

On Windows:
```bash
$ export PATH=/Android/bin:$PATH
```

On Linux:
```bash
$ export PATH=/home/johndoe/Android/Sdk/ndk/23.1.7779620/toolchains/llvm/prebuilt/linux-x86_64/bin:$PATH
```

_**Please note:**_ these PATH settings are in effect only for your current session.

Now you should be able to call the compiler we will use from the command line.
Let's check which version we have, this example output is from Windows, the Linux output should be quite similar.

```bash
$ aarch64-linux-android21-clang++ --version
Android (7019983 based on r365631c3) clang version 9.0.9 (https://android.googlesource.com/toolchain/llvm-project a2a1e703c0edb03ba29944e529ccbf457742737b) (based on LLVM 9.0.9svn)
Target: aarch64-unknown-linux-android21
Thread model: posix
InstalledDir: C:\msys64\Android\bin
$
```

If you get an error message that the command "aarch64-linux-android21-clang++" could not be found, please go back
and check that you have got all the path names correct in the above steps.

Now we will checkout the Stockfish source code with git, and start the build. The steps for Windows in the MSYS environment
session and for Linux are now basically the same. In your home directory, make subdirectories for the git checkout:

```bash
$ mkdir -p ~/repos/official-stockfish
$ cd ~/repos/official-stockfish
$ git clone https://github.com/official-stockfish/Stockfish.git
.
.
.
$ cd Stockfish/src
```

Now lets start the build. First we can display a help page with all the supported make targets (and ignore them :-)

```bash
$ make help
```

Next we download the NNUE neural network that powers Stockfish's evaluation. By default, it will be embedded into the
compiled `stockfish` executable.

```bash
$ make net
```

This should download `<some hex hash code...>.nnue` file. If you get an error message that neither `curl`
nor `wget` are installed, then please install one of these tools and repeat.

Now we are ready to build. You now need to know your architecture (see the start of this documentation).
We will use armv8 as an example here. Issue the command:

```bash
$ make -j build ARCH=armv8 COMP=ndk
```

After a short amount of time (or a minute, or two, depending on the speed of your machine) the compilation and
linking should complete with messages like this:

```bash
.
.
aarch64-linux-android21-clang++ -o stockfish benchmark.o bitbase.o bitboard.o endgame.o evaluate.o main.o material.o misc.o movegen.o movepick.o pawns.o position.o psqt.o search.o thread.o timeman.o tt.o uci.o ucioption.o tune.o tbprobe.o evaluate_nnue.o half_ka_v2_hm.o  -static-libstdc++ -pie -lm -latomic -Wall -Wcast-qual -fno-exceptions -std=c++17  -stdlib=libc++ -fPIE -DUSE_PTHREADS -DNDEBUG -O3 -fexperimental-new-pass-manager -DIS_64BIT -DUSE_POPCNT -DUSE_NEON=8 -flto
make[1]: Leaving directory '/home/johndoe/repos/official-stockfish/Stockfish/src'
```

You will now have a binary file called `stockfish` in your current directory. Check with the file command that
it is indeed an ARM binary for Android:

```bash
$ file stockfish
stockfish: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /system/bin/linker64, with debug_info, not stripped
```

To make it smaller and run faster, we should strip the symbol table from the executable; this is not needed for running it, only for debugging.
Issue the command:

```bash
$ make strip ARCH=armv8 COMP=ndk
aarch64-linux-android-strip stockfish
```

Issuing the file command again shows that it has been stripped:

```bash
$ file stockfish
stockfish: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /system/bin/linker64, stripped
```

It is a good idea to rename the binary:

```bash
$ mv stockfish stockfish_DEV_armv8
```

So in Droidfish you will be able to see that you are running your self compiled DEVelopment version of Stockfish, and not the built-in
version, which is substantially older.

Voilà: you have your Android build of Stockfish. What is now left to do is to copy it over to your smartphone or tablet,
to the "uci" subdirectory of your Droidfish installation. You can find the Droidfish documentation here:
https://github.com/peterosterlund2/droidfish/tree/master/doc

To do this, the easiest possibility is to have your build machine and your Android device on the same network,
create a Windows network share, copy the Stockfish binary into that share directory, and then on your Android
device use the File Manager app to connect to that network share and copy the Stockfish binary over to the
Droidfish uci (engines) directory.

In Droidfish, open the left menu, find the Engines management submenu, pick the `stockfish_DEV_armv8` binary,
and in the configuration menu adjust its UCI parameter settings. Depending on the CPU power of your device
and the available memory, you should probably give it more than the default one Thread, and more than the default
16 MB of Hash memory. A good start would be to try 2 Threads, and 512 MB for the Hash tables, and see if you can beat it ;-)

_**Note:**_ As Stockfish is a very computation-intense program, you should probably not give it as many threads as
your device CPU has processor cores. Especially in Analysis mode, when Stockfish is thinking permanently, and for
extended amounts of time, this might suck your device battery empty quite quickly.

And now: Enjoy!

**(And don't use it to CHEAT!!!!)**
