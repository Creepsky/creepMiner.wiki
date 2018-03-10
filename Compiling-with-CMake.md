# CMake 1.6.*

1. **Download and install [CMake](https://cmake.org/download/).**

For Windows, use the msi-installer or zip. The preferred way for Unix like systems is the local  appmanager. Only if you are familiar with building, download the source and build it yourself.

Now you have 2 choices: the gui, or the terminal.

If you are more Windows user, go with the GUI, otherwise, the terminal is the way to go.

## Terminal

1. **Open your terminal and navigate to the root folder of creepMiner**

2. **Execute the following command**

```
cmake CMakeLists.txt
    -DCMAKE_BUILD_TYPE={DEBUG|RELEASE|MINSIZEREL|RELWITHDEBINFO}
    [-b <your/binary/path>]
    [-DCMAKE_INSTALL_PREFIX:PATH=<your/install/path>]
    [-DCPU_INSTRUCTION_SET={SSE2|SSE4|AVX|AVX2}]
    [-DGPU_ACCELERATION={None|CUDA}]
    [-DOVERWRITE_MINING_CONF={ON|OFF}]
    [-DRUN_BENCHMARK={ON|OFF}]
```

Paramters that are inside `[...]` are optional.

**PLEASE USE CMAKE_BUILD_TYPE=RELEASE!** The other options are for developers.

3. **After cmake is done, change the directory to your output path (paramter `-b`).**

If you did not enter a output path, you dont need to do this step.**

4. **enter `make` and wait till creepMiner is compiled**

5. **If you want, enter `make install`**

This will install all necessary files into your binary path (`-DCMAKE_INSTALL_PREFIX:PATH`)

## GUI

Startup CMake GUI.

![cmake](https://user-images.githubusercontent.com/8005422/28567503-bc4846fa-7132-11e7-8c33-5a7765643ddc.png)

1. **Navigate to the root folder of your creepMiner**

2. **Navigate to the output folder, where the project files will be deployed**

3. **Click on configure**

4. **Configure your creepMiner project by changing the options**

You need OpenSSL and POCO! Look at this [wiki page](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation) for further instructions.

5. **Configure it again**

6. **Generate the project**

Now you can switch to the output folder and build the project.

## CMake Flags

### CMAKE_INSTALL_PREFIX
After you successfully built your project, you can install it. The installation will copy necessary files and the executable into this folder.

### CPU_INSTRUCTION_SET
You can activate your CPU instruction set by setting this option to your choice.
Be sure, that your CPU actually has the instruction set, otherwise it wont work.

Possible options: `NONE, SSE2, SSE4, AVX, AVX2`.

### GPU_ACCELERATION
If you have a GPU, you can let it do the hard work.
By choosing the different options, you will see additional CMake flags.

Possible options: `NONE, CUDA`

### OVERWRITE_MINING_CONF
This flag determines, if the configuration file will be also copied (and overwritten) on install (not build).

### RUN_BENCHMARK
If set to true, the creepMiner will run in benchmark mode. This is useful to find bottlenecks and measure timings.

# CMake 1.7.*
1. **Download and install [CMake](https://cmake.org/download/).**

For Windows, use the msi-installer or zip. The preferred way for Unix like systems is the local  appmanager. Only if you are familiar with building, download the source and build it yourself.

Now you have 2 choices: the gui, or the terminal.

If you are more Windows user, go with the GUI, otherwise, the terminal is the way to go.

## Terminal

1. **Open your terminal and navigate to the root folder of creepMiner**

2. **Execute the following command**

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

Paramters that are inside `[...]` are optional.

**PLEASE USE CMAKE_BUILD_TYPE=RELEASE!** The other options are for developers.

3. **After cmake is done, change the directory to your output path (paramter `-b`).**

If you did not enter a output path, you dont need to do this step.**

4. **enter `make` and wait till creepMiner is compiled**

5. **If you want, enter `make install`**

This will install all necessary files into your binary path (`-DCMAKE_INSTALL_PREFIX:PATH`)

## GUI

Startup CMake GUI.

![cmake](https://user-images.githubusercontent.com/8005422/31083219-600fd368-a791-11e7-8d88-1b1d65e4ab88.png)

1. **Navigate to the root folder of your creepMiner**

2. **Navigate to the output folder, where the project files will be deployed**

3. **Click on configure**

4. **Configure your creepMiner project by changing the options**

You need OpenSSL and POCO! Look at this [wiki page](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation) for further instructions.

5. **Configure it again**

6. **Generate the project**

Now you can switch to the output folder and build the project.

## CMake Flags

### CMAKE_INSTALL_PREFIX
After you successfully built your project, you can install it. The installation will copy necessary files and the executable into this folder.

### OVERWRITE_MINING_CONF
This flag determines, if the configuration file will be also copied (and overwritten) on install (not build).

### USE_***
The `USE_***` flags indicate the usage of the specific feature.
**The default value for all flags is ON**, so every feature is enabled when not declared explicitly.

### NO_GPU
This flag disables the compilation and usage of a GPU.
When `ON`, `USE_CUDA` and `USE_OPENCL` will be set to `OFF`.

### MINIMAL_BUILD
This flag disables all features.
When `MINIMAL_BUILD` is set to `ON`, all `USE_***` flags will be set to `OFF`.