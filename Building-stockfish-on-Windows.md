## MSYS2 & MinGW-w64

MSYS2 is software distribution and a building platform for Windows. It provides an Unix-like environment, a command-line interface and a software repository making it easy to install software on Windows, or build software on Windows using MinGW-w64, the GCC compiler for Windows.

MSYS2 provides 3 different shells:
* *MSYS2 MinGW 64-bit*, used to build 64 bit applications.
* *MSYS2 MinGW 32-bit*, used to build 32 bit applications.
* *MSYS2 MSYS*, used to build MSYS2 core packages.

The default setting installs MSYS2 in to *C:\msys64* folder, the user home is the folder *C:\msys64\home\<your_username>* 
 (*C:\msys32* for 32 bit Windows)

1. download and install [MSYS2](http://msys2.github.io/), use the 64 bit or 32 bit installer according your operating system and follow the official instruction to update the MSYS2 packages (simply: a. update the core packages executing `pacman -Syuu`, when requested close the windows pushing the top right X button b. open a *MSYS2 MinGW 64-bit* shell and update the others packages executing `pacman -Syuu`)

2. build stockfish writing and executing this bash script

  * 64 bit Windows: use a *MSYS2 MinGW 64-bit* shell

    ```bash
    #!/bin/bash
    # makefish.sh
    
    # install packages if not already installed
    unzip -v &> /dev/null || pacman -S --noconfirm unzip
    make -v &> /dev/null || pacman -S --noconfirm make
    g++ -v &> /dev/null || pacman -S --noconfirm mingw-w64-x86_64-gcc
    
    # download the Stockfish source code
    wget https://github.com/official-stockfish/Stockfish/archive/master.zip
    unzip master.zip
    cd Stockfish-master/src
    
    # build the stockfish executable
    # to speedup the building process you can keep only the section that fits your CPU architecture
    
    # build the binary for CPUs without popcnt and bmi2 instructions (e.g. older than Intel Sandy Bridge)
    make profile-build ARCH=x86-64 COMP=mingw
    strip stockfish.exe
    mv stockfish.exe ../../stockfish_x64.exe
    make clean
    
    # build the binary for CPU with popcnt instruction (e.g. Intel Sandy Bridge)
    if [ "$(g++ -Q -march=native --help=target | grep mpopcnt | grep enabled)" ] ; then
      make profile-build ARCH=x86-64-modern COMP=mingw
      strip stockfish.exe
      mv stockfish.exe ../../stockfish_x64_modern.exe
      make clean
    fi
    
    # build the binary for CPU with bmi2 instruction (e.g. Intel Haswell or newer)
    if [ "$(g++ -Q -march=native --help=target | grep mbmi2 | grep enabled)" ] ; then
      make profile-build ARCH=x86-64-bmi2 COMP=mingw
      strip stockfish.exe
      mv stockfish.exe ../../stockfish_x64_bmi2.exe
      make clean
    fi
    
    cd
    ```

  * 32 bit Windows: use a *MSYS2 MinGW 32-bit* shell
    ```bash
    #!/bin/bash
    # makefish.sh

    # install packages if not already installed
    unzip -v &> /dev/null || pacman -S --noconfirm unzip
    make -v &> /dev/null || pacman -S --noconfirm make
    g++ -v &> /dev/null || pacman -S --noconfirm mingw-w64-i686-gcc

    # download the Stockfish source code
    wget https://github.com/official-stockfish/Stockfish/archive/master.zip
    unzip master.zip
    cd Stockfish-master/src

    # build the executable   
    make profile-build ARCH=x86-32 COMP=mingw
    strip stockfish.exe
    mv stockfish.exe ../../stockfish_x86.exe

    make clean
    cd
    ```
### Using other MinGW-w64 with MSYS2
To use with MSYS2 a MinGW-w64 built by other projects, simply follow these instruction (Windows 64 bit):
1. download another version of MinGW-w64, e.g. [MinGW-w64 (64-bit) GCC 8.1.0](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/8.1.0/threads-posix/seh/x86_64-8.1.0-release-posix-seh-rt_v6-rev0.7z), extract the *mingw64* folder renaming it to *mingw64-810*, copy the folder into *C:\msys64*, check to have the directory *C:\msys64\mingw64-810\bin*
2. write the script `use_gcc810.sh` in the user home folder
   ```bash
   # set PATH to use GCC 8.1.0
   # use this command: source use_gcc810.sh
   if [ -d "/mingw64-810/bin" ] ; then
     PATH="/mingw64-810/bin:${PATH}"
   else
     echo "folder error"
   fi
   ```
3. open a *MSYS2 MSYS* shell and execute the command `source use_gcc810.sh`
4. verify with the command `gcc -v` that you are using the intended MinGW-w64
5. build stockfish writing and executing this bash script

    ```bash
    #!/bin/bash
    # makefish.sh
   
    # download the Stockfish source code
    wget https://github.com/official-stockfish/Stockfish/archive/master.zip
    unzip master.zip
    cd Stockfish-master/src
    
    # build the executable
    # keep only the section that fits your CPU architecture, delete the other sections 
   
    # use this section with CPU older than Sandy Bridge:
    make profile-build ARCH=x86-64 COMP=mingw
    strip stockfish.exe
    mv stockfish.exe ../../stockfish_x64.exe

    # use this section with Sandy Bridge and Ivy Bridge CPU:
    make profile-build ARCH=x86-64-modern COMP=mingw
    strip stockfish.exe
    mv stockfish.exe ../../stockfish_x64_modern.exe

    # use this section with Haswell and newer CPU:
    make profile-build ARCH=x86-64-bmi2 COMP=mingw
    strip stockfish.exe
    mv stockfish.exe ../../stockfish_x64_bmi2.exe

    make clean
    cd
    ```

## Advanced topics
### How to measure the speedup of stockfish
To measure the speedup of several builds of stockfish use one of these applications:
* [FishBench](https://github.com/zardav/FishBench): download the latest release [Fishbench v6.0](https://github.com/zardav/FishBench/releases/download/v6.0/FishBench.zip)
* [Buildtester](http://software.farseer.org/): download the latest release [Buildtester 1.4.7.0](http://software.farseer.org/Software/BuildTester.7z)
* [pyshbench](https://github.com/hazzl/pyshbench): download the latest release [pyshbench](https://github.com/hazzl/pyshbench/archive/master.zip)

Note:
* Don't run other applications when measuring the speedup of stockfish (i.e. stop fishtest)
* Run at least 20 benches for each build of stockfish to have accurate measures
* A speedup of 0.3% could be meaningless (i.e. within the measurement noise)

You can use also this bash script `bench-parallel.sh`

```bash
#!/bin/bash
# bench-parallel.sh

if [[ $# -ne 3 ]]; then
  echo "usage:" $0 "base test n_runs"
  echo "example:" $0 "./stockfish_base ./stockfish_test 10"
  exit 1
fi

base=$1
test=$2
n_runs=$3

# temporary files initialization
cat /dev/null > base000.txt
cat /dev/null > test000.txt
cat /dev/null > tmp000.txt

# preload of CPU/cache/memory
($base bench >/dev/null 2>&1)&
($test bench >/dev/null 2>&1)&
wait

# bench loop: SMP bench with background subshells
for k in `seq 1 $n_runs`;
  do
    printf "run %3d /%3d\n" $k $n_runs

    # swap the execution order to avoid bias
    if [ $((k%2)) -eq 0 ];
      then
        ($base bench >/dev/null 2>> base000.txt)&
        ($test bench >/dev/null 2>> test000.txt)&
        wait
      else
        ($test bench >/dev/null 2>> test000.txt)&
        ($base bench >/dev/null 2>> base000.txt)&
        wait
    fi
  done

# text processing to extract nps values
cat base000.txt | grep second | grep -Eo '[0-9]{1,}' > base001.txt
cat test000.txt | grep second | grep -Eo '[0-9]{1,}' > test001.txt

for k in `seq 1 $n_runs`;
  do
    echo $k >> tmp000.txt
  done

printf "\nrun\tbase\ttest\tdiff\n"
paste tmp000.txt base001.txt test001.txt | awk '{printf "%3d  %d  %d  %+d\n", $1, $2, $3, $3-$2}'
paste base001.txt test001.txt | awk '{printf "%d\t%d\t%d\n", $1, $2, $2-$1}' > tmp000.txt

# compute: sample mean, 1.96 * std of sample mean (95% of samples), speedup
# std of sample mean = sqrt(NR/(NR-1)) * (std population) / sqrt(NR)
cat tmp000.txt | awk '{sum1 += $1 ; sumq1 += $1**2 ;sum2 += $2 ; sumq2 += $2**2 ;sum3 += $3 ; sumq3 += $3**2 } END {printf "\nbase = %10d +/- %d\ntest = %10d +/- %d\ndiff = %10d +/- %d\nspeedup = %.6f\n\n", sum1/NR , 1.96 * sqrt(sumq1/NR - (sum1/NR)**2)/sqrt(NR-1) , sum2/NR , 1.96 * sqrt(sumq2/NR - (sum2/NR)**2)/sqrt(NR-1) , sum3/NR  , 1.96 * sqrt(sumq3/NR - (sum3/NR)**2)/sqrt(NR-1) , (sum2 - sum1)/sum1 }'

# remove temporary files
rm -f base000.txt test000.txt tmp000.txt base001.txt test001.txt
```
 
### Building stockfish with Link Time Optimization (LTO)
It is possible to build stockfish with Link Time Optimization: on Haswell and newer CPU this gave a speedup of 2%, on Ivy Bridge and older CPU at the moment the speedup is very little (0.3% on Ivy Bridge). Without editing the Makefile, the simple way is to use the Linux compile directive *COMP=gcc*, e.g. for Haswell CPU and newer:

 ```
  make profile-build ARCH=x86-64-bmi2 COMP=gcc
 ```

Due to a bug in MinGW for Windows, it not possible to have at the moment a static LTO build, so copy, along stockfish.exe, these three dll:
  * *libgcc_s_seh-1.dll*
  * *libstdc++-6.dll*
  * *libwinpthread-1.dll*

You find them in:
  * for MSYS: *C:\MinGW\mingw64\x86_64-w64-mingw32\lib*
  * for MSYS2: *C:\msys64\mingw64\bin*


### Building stockfish optimized for your cpu with *-march=native*
It is possible to build stockfish with compiler flags optimized for your cpu in order to get a further speedup (1% on Ivy Bridge).
Open stockfish [Makefile](https://github.com/official-stockfish/Stockfish/blob/master/src/Makefile), in *Section 3. Low-level configuration*, search the first occurrence of the *CXXFLAGS +=* variable, and just after it just add this line:

```
CXXFLAGS += -march=native
```

To view the compiler flags added for your cpu, use this command: 

```
gcc -Q -march=native --help=target |egrep "(march|mtune|enabled)" 
```

*-march=native* implies *-mtune=native*, below a high level explanation of the compiler flags *-march* and *-mtune*, view the [gcc manual](https://gcc.gnu.org/onlinedocs/gcc-5.3.0/gcc/x86-Options.html#x86-Options) for more technically sound details:

  * *-march*: determines what instruction sets are used in the binary. An instruction set is the list of commands implemented by the cpu. The generate code may not run at all on processors other than the one indicated.

  * *-mtune*: determines the cost model that is used when generating code. The cost model describes how long it takes the cpu to do operations. This information is used by the scheduler to decide what operations to use and in what order.

### Lower the compile time using make with the flag *-j \<n_jobs\>*
It is possible to lower the compile time on cpu multi core using make with the flag *-j \<n_jobs\>*, where \<n_jobs\> is the number of jobs (commands) to run simultaneously.

   ```
    make profile-build ARCH=x86-64-modern COMP=mingw -j <n_jobs>
   ```

### Cross compilation with Ubuntu 18.04
Write and run this script.

  ```bash
  #!/bin/bash
  # functions to build stockfish
  _build_sf () {
  make build ARCH=x86-64$1 COMP=mingw -j                                      
  strip stockfish.exe                                                                                                     
  mv stockfish.exe ../../stockfish-x64$1.exe                                                                                
  make clean                                                                                                              
  }

  _build_sf_pgo () {
  make profile-build ARCH=x86-64$1 COMP=mingw PGOBENCH="wine ./stockfish.exe bench" -j                                      
  strip stockfish.exe                                                                                                     
  mv stockfish.exe ../../stockfish-x64$1-pgo.exe                                                                                
  make clean                                                                                                              
  }

  # full-upgrade and install required packages
  sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove -y && sudo apt clean
  sudo apt install -y \
    make \
    mingw-w64 \
    git \
    wine64 \
    binutils

  # clone stockfish source code
  git clone --single-branch --branch master https://github.com/official-stockfish/Stockfish.git
  cd Stockfish/src

  # build stockfish executables
  # to speedup the building process you can keep only the section fitting your CPU architecture

  # build the binary for CPUs without popcnt and bmi2 instructions (e.g. older than Intel Sandy Bridge)
  _build_sf_pgo
    
  # build the binary for CPU with popcnt instruction (e.g. Intel Sandy Bridge)
  if [ "$(x86_64-w64-mingw32-c++-posix -Q -march=native --help=target | grep mpopcnt | grep enabled)" ] ; then
      _build_sf_pgo -modern
  else
      _build_sf -modern
  fi
    
  # build the binary for CPU with bmi2 instruction (e.g. Intel Haswell or newer)
  if [ "$(x86_64-w64-mingw32-c++-posix -Q -march=native --help=target | grep mbmi2 | grep enabled)" ] ; then
      _build_sf_pgo -bmi2
  else
      _build_sf -bmi2
  fi

 ```