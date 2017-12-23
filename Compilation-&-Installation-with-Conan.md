## Install Conan
1. install [python](https://www.python.org/downloads)
2. open your console and install conan with `pip install conan`

## Download the dependencies with conan

1. go to the creepMiner root dir and enter `conan install --build=missing` (if you have difficulties with building, try this command instead: `conan install --build=missing -s compiler.libcxx=libstdc++11`)
2. now you can build the miner with cmake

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

3. The last step is to make the project with `make` (use `make -j <number of cores>` for a faster compilation time)