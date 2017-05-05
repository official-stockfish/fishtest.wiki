### Requirements

To use fishtest on a minimal Debian/Ubuntu (Ubuntu 16.04 not suggested, the Stockfish tuning branch triggers a gcc bug) ensure that your system meets the requirements:
```
sudo apt update -y
sudo apt install -y python git unzip build-essential libqtcore4 libnuma-dev
```

### Setup fishtest

You can download fishtest directly from Github:

https://github.com/glinscott/fishtest/archive/master.zip

or, in case you have a git installation, you can clone it.

```
git clone https://github.com/glinscott/fishtest.git
```

It is recommended for security reasons to create a separate user for the fishtest worker since you're essentially running arbitrary code/instructions. This way testing stockfish can have no impact on your primary accounts and configuration.
```
sudo useradd -m fishtest
```
Download fishtest:
```
sudo -i -u fishtest wget https://github.com/glinscott/fishtest/archive/master.zip
sudo -i -u fishtest unzip master.zip
```

### Get username/password for fishnet

In case you have not done so already, get a new account/password on fishnet:

http://tests.stockfishchess.org/signup

Please mind that after the registration you will be automatically redirected to the [login page](http://tests.stockfishchess.org/login). The message "Permission Required. Creating or modifying tests requires you to be logged in. If you don't have an account, please Register." is an information, not an error message.

## Launching the worker

To launch the worker open a console window and run the following command (after changing *CONCURRENCY* to the correct value for your system, see below), providing username and password you've been given.

```
sudo -i -u fishtest python fishtest-master/worker/worker.py --concurrency CONCURRENCY USERNAME PASSWORD
```
or, after the first access, a simple
```
sudo -i -u fishtest python fishtest-master/worker/worker.py
```

Option *concurrency* refers to the number of available cores in your system (not
including Hyperthreaded cores!), leaving one core for the OS.  For example,
on my 4 core machine, I use `--concurrency 3`. If you do not know the number of physical cores on your system, execute
```
lscpu | awk '/^Core\(s\) per socket:/ {cores=$NF}; /^Socket\(s\):/ {sockets=$NF}; END{print cores*sockets}'
```
if lscpu is not installed a portable way to report the total (physical + hyperthreaded) core is
```
getconf _NPROCESSORS_ONLN
```


On Linux, you can use the `nohup` command to run the worker as a background task.
```
sudo -i -u fishtest nohup python fishtest-master/worker/worker.py &
```

You can also lower the priority of the process using the `nice` command, e.g.
```
sudo -i -u fishtest nohup nice -n5 python fishtest-master/worker/worker.py &
```

If you get an error message like this:
```
File "fishtest-master/worker/worker.py", line 60
    print 'Incorrect username/password'
                                      ^
SyntaxError: Missing parentheses in call to 'print'
```
You are probably running ```python3```. As a workaround, simply replace ```python``` by ```python2``` above.

### Running the worker on RHEL/CentOS
Since the default version of GCC doesn't support C++11, you can install the developer toolset, which adds a newer version of GCC.  It installs side-by-side seamlessly, simply follow the instruction for your OS:

https://www.softwarecollections.org/en/scls/rhscl/devtoolset-6/

Then, create a file called launch_worker.sh, with these commands:
```bash
#!/bin/bash
# usage: mvfishtest.sh  [<n_cores> <username> <password>]
# <n_cores>: number of cores to be used in fishtest. Suggested max value = n. physical cores-1
# <username>: username on fishtest (to be enclosed in quote if contains special character)
# <password>: password on fishtest (to be enclosed in quote if contains special character)
# The three parameters are mandatory only for the first execution

if [ $# -gt 0 ]; then
  sudo -i -u mvfishtest << EOF
source scl_source enable devtoolset-6
python fishtest-master/worker/worker.py --concurrency $1 "$2" "$3"
EOF
else
  sudo -i -u mvfishtest << EOF
source scl_source enable devtoolset-6
python fishtest-master/worker/worker.py
EOF
fi
```
And use that to launch the worker.

### Override default make command

Once launched, fishtest will automatically connect to host, download the book,
the cutechess-cli game manager and the engine sources that will be compiled
according to the type of worker platform. If default make command is not suitable
for you, for instance if you need to use some other compiler than gcc/mingw,
then you can create a `custom_make.txt` file in *fishtest-master/worker* directory,
containing a single line command that fishtest will run to compile the sources.