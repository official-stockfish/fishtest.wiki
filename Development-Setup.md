### Python
[Python Official Style Guide](https://peps.python.org/pep-0008/)

Tools list:
 - project management: [uv](https://docs.astral.sh/uv)
 - code format, sort imports, lint: [ruff](https://docs.astral.sh/ruff)
 - git hooks: [pre-commit](https://pre-commit.com/)

To setup/use on Ubuntu the toolchain configured in `pyproject.toml`
1. install `uv`
```bash
mkdir -p $HOME/.local/bin
curl -LsSf https://astral.sh/uv/install.sh | sh
. $HOME/.profile
```
2. sync the project:
```bash
cd $HOME/fishtest
uv sync
```
3. install/uninstall the git hook to automate the code format, sort, lint:
```bash
cd $HOME/fishtest
uv run pre-commit install

# uninstall the git hook
uv run pre-commit uninstall
# skip temporarily the hook during a commit
git commit --no-verify -a -m "bad syntax commit"
```
4. (optional) if you want to format, sort imports, lint, by hand:
```bash
uv run ruff format
uv run ruff check --select I --fix
uv run ruff check
```
5. (optional) if `ruff` starts formatting in a wrong way, clean the cache:
```bash
uv run ruff clean
```
---
### Python version
 - [pyenv](https://github.com/pyenv/pyenv) simple Python version management for Linux/WSL
 - fishtest server: Python 3.14
 - fishtest worker: Python 3.8
---
### CSS, HTML, Javascript
[Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html)
[Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)

Tools list:
 - [Node Version Manager](https://github.com/nvm-sh/nvm)
 - auto-formatter: [Prettier](https://prettier.io/)
 - [W3C markup validator](https://validator.w3.org/)

Command line:
```bash
npx prettier --write 'server/fishtest/static/{css/*.css,html/*.html,js/*.js}'
```
---

### Shell
[Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)

---
## Generate a `sri.txt` to open a PR for the fishtest worker code

The fishtest worker writes in the `sri.txt` file the hash of the worker files, the GitHub fishtest Continuous Integration stops if the hash is invalid. To generate a new `sri.txt` before opening a PR for the fishtest worker code, simply run:
```bash
python3 worker.py a a --only_config --no_validation
```
---

## Install several GCC versions on Ubuntu

Launch the following script to have several versions of GCC on Ubuntu alongside the default one, manage the different GCC versions using [`update-alternatives`](http://manpages.ubuntu.com/manpages/trusty/en/man8/update-alternatives.8.html).
This works also for Windows Subsystem for Linux.
<details><summary>Click to view</summary>

```bash
#!/bin/bash
# add gcc 13 and gcc 14 to Ubuntu 24.04
# launch this script using "sudo"
# check for non official gcc versions on:
# https://launchpad.net/~ubuntu-toolchain-r/+archive/ubuntu/test?field.series_filter=

# install the default building tools
apt update
apt install -y build-essential software-properties-common

# install other GCC versions
apt install -y gcc-14 g++-14

# configure the alternatives for gcc and g++, setting a higher priority to a newer version (ymmv)
update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 50 --slave /usr/bin/g++ g++ /usr/bin/g++-13
update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-14 60 --slave /usr/bin/g++ g++ /usr/bin/g++-14

# check or change the alternatives configuration
update-alternatives --config gcc
```
</details>

---
## Install several Clang versions on Ubuntu

You can install and manage several versions of Clang on Ubuntu (or Windows Subsystem for Linux) alongside the default compiler. The recommended approach is to use the [LLVM Ubuntu/Debian packages](https://apt.llvm.org/) and configure version switching with [`update-alternatives`](https://manpages.ubuntu.com/manpages/trusty/en/man8/update-alternatives.8.html).

Note: For complex C++ projects, you should register all relevant LLVM/Clang tools as slaves in `update-alternatives`. The required list of tools varies with each LLVM release. The example below sets only the minimum required for `Stockfish/fishtest`

<details><summary>Click to view</summary>

```bash
#!/bin/bash
# add Clang 19 and Clang 21 to a clean Ubuntu
wget https://apt.llvm.org/llvm.sh
sudo apt update
sudo bash llvm.sh 19
sudo bash llvm.sh 21

# configure the alternatives for clang and llvm-profdata, setting a higher priority to a newer version (ymmv)
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-19 19 --slave /usr/bin/clang++ clang++ /usr/bin/clang++-19 --slave /usr/bin/llvm-profdata llvm-profdata /usr/bin/llvm-profdata-19
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-21 21 --slave /usr/bin/clang++ clang++ /usr/bin/clang++-21 --slave /usr/bin/llvm-profdata llvm-profdata /usr/bin/llvm-profdata-21

# check or change the alternatives configuration
sudo update-alternatives --config clang

# to uninstall a Clang version
# LLVM_VERSION=19
# sudo apt purge -y clang-$LLVM_VERSION lldb-$LLVM_VERSION lld-$LLVM_VERSION clangd-$LLVM_VERSION && sudo apt autoremove -y
# sudo update-alternatives --config clang
```
</details>

---
## Install a pull request
The script below fetches and checks out a pull request. Assuming the script is named `pull.sh` and is in the current directory, it is used as
```sh
./pull.sh PULL_ID
```
<details><summary>Click to view</summary>

```sh
#!/bin/sh
BRANCH_NAME=PR$1
git switch master
git branch -D $BRANCH_NAME
git fetch -p origin pull/$1/head:$BRANCH_NAME
git switch $BRANCH_NAME
```
</details>
