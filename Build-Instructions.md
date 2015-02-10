# Building Thorin

*These instructions are outdated.
We will update soon!*

## Download and build LLVM 3.4:

```bash
wget http://llvm.org/releases/3.4/llvm-3.4.src.tar.gz
tar xfv llvm-3.4.src.tar.gz
```

* Create build and install dir and configure with CMake:

```bash
mkdir llvm_build
mkdir llvm_install
cd llvm_build
cmake-gui ../llvm-3.4/
```

* Add/set required options and press `Configure` and `Generate` afterwards:

```
CMAKE_BUILD_TYPE=Debug
CMAKE_INSTALL_PREFIX=/my/path/to/llvm_install
BUILD_SHARED_LIBS=true
LLVM_REQUIRES_RTTI=true
```
* Build and install LLVM (adjust 4 to your number of cores):

```bash
make install -j4
```

## Checkout and build Thorin

```bash
git clone git@public.cdl.uni-saarland.de:anydsl/thorin.git
cd thorin
mkdir build
cd build
cmake-gui ../
```

* Setup LLVM_DIR to point to:

```
LLVM_DIR=/my/path/to/llvm_install/share/llvm/cmake
```
