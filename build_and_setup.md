Build and Setup
===============

## Dependencies

The following packages are required to build a minimal AvA development and
test environment. To use full components and benchmarks, one should follow
the instructions per specification or benchmark to setup the machine.

```shell
wget -O - https://apt.kitware.com/keys/kitware-archive-latest.asc 2>/dev/null | gpg --dearmor - | sudo tee /etc/apt/trusted.gpg.d/kitware.gpg >/dev/null
sudo apt-add-repository 'deb https://apt.kitware.com/ubuntu/ bionic main'
sudo apt update
sudo apt purge --auto-remove cmake
sudo apt install cmake cmake-curses-gui
sudo apt install git build-essential python3 python3-pip libglib2.0-dev clang-7 libclang-7-dev indent
python3 -m pip install pip
python3 -m pip install toposort astor 'numpy==1.15.0'
```

The following instructions are tested on Ubuntu 18.04 (Linux 4.15) with
GCC 7.5.0, Python 3.6.9 and cmake 3.19.1.

## Configuration

```shell
git clone https://github.com/utcs-scea/ava.git
cd ava
git submodule update --init --recursive
cd ..
mkdir build
cd build
cmake ../ava
```

The above commands initialize a cmake build directory with all flags turned
`OFF`.

* Ubuntu (apt install): libssl-dev libpixman-1-dev  curl bc
  ctags 
* Python3 (pip3 install): blessings
