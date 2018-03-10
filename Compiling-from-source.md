# Compilation

The supported way to compile creepMiner is to use [conan](https://conan.io/downloads) in combination with [CMake](https://cmake.org/download/).

## Installing dependencies and [conan](https://conan.io/downloads)
1. Install [python](https://www.python.org/downloads)
2. Install [pip](https://pip.pypa.io/en/stable/installing)
3. Install with `wget https://bootstrap.pypa.io/get-pip.py && pip install conan`

## Fetch creepMinder code
* `git clone https://github.com/Creepsky/creepMiner` (Stable brach)
* `git clone -b development https://github.com/Creepsky/creepMiner` (Dev brach)

## Compiling
* `cd creepMiner`
* `conan install . --build=missing -s compiler.libcxx=libstdc++11`
* `cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=RELEASE -DNO_GPU=ON`
* `make -j$(nproc)`
```
cmake CMakeLists.txt
    -DCMAKE_BUILD_TYPE={DEBUG|RELEASE|MINSIZEREL|RELWITHDEBINFO}
    [-b <your/binary/path>]
    [-DCMAKE_INSTALL_PREFIX:PATH=<your/install/path>]
    [-DNO_GPU={ON|OFF}]
    [-DMINIMAL_BUILD={ON|OFF}]
    [-DUSE_SSE4={ON|OFF}]
    [-DUSE_AVX={ON|OFF}]
    [-DUSE_AVX2={ON|OFF}]
    [-DUSE_CUDA={ON|OFF}]
    [-DUSE_OPENCL={ON|OFF}]
```

Have a look at what the different [CMake flags](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-with-CMake-1.7.*#cmake-flags) mean.

### CUDA on Windows

Like for Poco, CUDA needs an environment variable too.

The name for the variable must be **CUDA_ROOT** and have to target the root directory of CUDA.