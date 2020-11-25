Build and Setup
===============

## Dependencies

The following packages are required to build and run all AvA components
and benchmarks:

* Ubuntu (apt install): git libssl-dev libglib2.0-dev
  libpixman-1-dev opencl-headers curl bc build-essential 
  libclang-7-dev clang-7 ctags caffe-cpu pssh python3
  python3-pip virtualenv indent
* Python3 (pip3 install): blessings toposort astor numpy(==1.15.0)

AvA was fully tested on Ubuntu 18.04 with GCC 5.5+, Python 3.6+,
Bazel 0.26.1, and customized LLVM 7.0, Linux kernel 4.14, and QEMU 3.1.
The system also works in Ubuntu 16.04 with additional care of Python 3.6
installation for CAvA scripts.
