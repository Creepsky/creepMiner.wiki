# Compilation
The supported way to compile creepMiner is to use [conan](https://conan.io/downloads.html) in combination with [CMake](https://cmake.org/download/).

## Installing dependencies and [conan](https://conan.io/downloads.html)
1. Install essential compiler collection [gnu](https://gcc.gnu.org/) `sudo apt-get install build-essential`
2. Install [python](https://www.python.org/downloads)
3. Install [pip](https://pip.pypa.io/en/stable/installing) `wget https://bootstrap.pypa.io/get-pip.py && sudo python -m get-pip.py`
4. Install conan `sudo pip install conan`

** Bypass erroneous SSL failure on some OS distributions during conan package download with `conan config install http://url/to/some/config.zip --verify-ssl=False`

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

## OS specific instructions
Please see bellow for OS specific instructions, they might differ from the above

### macOS
* `brew install cmake`
* `conan install . --build=missing`
* `cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=RELEASE -DNO_GPU=ON`

### Debian
If you want to use your GPU, install the [CUDA SDK](https://developer.nvidia.com/cuda-downloads)(or OpenCL; remember: CUDA has OpenCL already included).
```
apt install nvidia-cuda-toolkit
```

### Windows 

#### What you need before you start

- [git](https://git-scm.com/download/win)
- a C++ compiler that is aware of C++14 (like [Visual Studio](https://www.visualstudio.com))
- [CMake](https://cmake.org/download)
- [VCRedist2013](https://www.microsoft.com/en-us/download/details.aspx?id=40784)
- [VCRedist2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
- [VCRedist2017](https://go.microsoft.com/fwlink/?LinkId=746572)

#### OpenSSL

The compilation of OpenSSL on Windows is not an easy task.

But there is a workaround for this problem: you can simply use a precompiled version of it.
There are plenty of sites that offers such precompiled versions, for example [https://www.npcglib.org](https://www.npcglib.org/~stathis/blog/precompiled-openssl) or [http://p-nand-q.com](http://p-nand-q.com/programming/windows/building_openssl_with_visual_studio_2010.html). Only download it from sites that you trust!

#### Compile POCO

1. download the [POCO source code](https://pocoproject.org/download/index.html) (**Complete Edition**)
2. edit the file `components`, empty it and enter:

```
Foundation
XML
JSON
Util
Net
Crypto
NetSSL_OpenSSL
``` 
3. open your console and execute `buildwin 140 build static_md release x64 nosamples notests msbuild env minimal`

#### Compile the miner
1. clone the git repository (`git clone https://github.com/Creepsky/creepMiner`)
2. go to the cloned directory (`cd creepMiner`)
3. create a project [with CMake](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-with-CMake-1.7.*) (`cmake -DCMAKE_BUILD_TYPE=RELEASE ... -G "Visual Studio 15 2017 Win64"`)
4. open the project
5. compile it

#### CUDA
Like for Poco, CUDA needs an environment variable too.

The name for the variable must be **CUDA_ROOT** and have to target the root directory of CUDA.
Type `$CUDA_ROOT`<br>
if empty then<br>
`echo "CUDA_ROOT=/usr/local/cuda/bin" >> ~/bash.rc && export CUDA_ROOT=/usr/local/cuda/bin`
# Compilation
The supported way to compile creepMiner is to use [conan](https://conan.io/downloads) in combination with [CMake](https://cmake.org/download/).

## Installing dependencies and [conan](https://conan.io/downloads)
1. Install essential compiler collection [gnu](https://gcc.gnu.org/) `sudo apt-get install build-essential`
2. Install [python](https://www.python.org/downloads)
3. Install [pip](https://pip.pypa.io/en/stable/installing) `wget https://bootstrap.pypa.io/get-pip.py && sudo python -m get-pip.py`
4. Install conan `sudo pip install conan`

** Bypass erroneous SSL failure on some OS distributions during conan package download with `conan config install http://url/to/some/config.zip --verify-ssl=False`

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

## OS specific instructions
Please see bellow for OS specific instructions, they might differ from the above

### macOS
* `brew install cmake`
* `conan install . --build=missing`
* `cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=RELEASE -DNO_GPU=ON`

### Debian
If you want to use your GPU, install the [CUDA SDK](https://developer.nvidia.com/cuda-downloads)(or OpenCL; remember: CUDA has OpenCL already included).
```
apt install nvidia-cuda-toolkit
```

### Windows 

#### What you need before you start

- [git](https://git-scm.com/download/win)
- a C++ compiler that is aware of C++14 (like [Visual Studio](https://www.visualstudio.com))
- [CMake](https://cmake.org/download)
- [VCRedist2013](https://www.microsoft.com/en-us/download/details.aspx?id=40784)
- [VCRedist2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
- [VCRedist2017](https://go.microsoft.com/fwlink/?LinkId=746572)

#### OpenSSL

The compilation of OpenSSL on Windows is not an easy task.

But there is a workaround for this problem: you can simply use a precompiled version of it.
There are plenty of sites that offers such precompiled versions, for example [https://www.npcglib.org](https://www.npcglib.org/~stathis/blog/precompiled-openssl) or [http://p-nand-q.com](http://p-nand-q.com/programming/windows/building_openssl_with_visual_studio_2010.html). Only download it from sites that you trust!

#### Compile POCO

1. download the [POCO source code](https://pocoproject.org/download/index.html) (**Complete Edition**)
2. edit the file `components`, empty it and enter:

```
Foundation
XML
JSON
Util
Net
Crypto
NetSSL_OpenSSL
``` 
3. open your console and execute `buildwin 140 build static_md release x64 nosamples notests msbuild env minimal`

#### Compile the miner
1. clone the git repository (`git clone https://github.com/Creepsky/creepMiner`)
2. go to the cloned directory (`cd creepMiner`)
3. create a project [with CMake](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-with-CMake-1.7.*) (`cmake -DCMAKE_BUILD_TYPE=RELEASE ... -G "Visual Studio 15 2017 Win64"`)
4. open the project
5. compile it

#### CUDA
Like for Poco, CUDA needs an environment variable too.

The name for the variable must be **CUDA_ROOT** and have to target the root directory of CUDA.<br>
Type `$CUDA_ROOT`<br>
if empty then<br>
`echo "CUDA_ROOT=/usr/local/cuda/bin" >> ~/bash.rc && export CUDA_ROOT=/usr/local/cuda/bin`
