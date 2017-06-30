1. **Download and install [CMake](https://cmake.org/download/).**

For Windows, use the msi-installer or zip. The preferred way for Unix like systems is the local  appmanager. Only if you are familiar with building, download the source and build it yourself.

Now you have 2 choices: the gui, or the terminal.

If you are more Windows user, go with the GUI, otherwise, the terminal is the way to go.

1. **Open your terminal and navigate to the root folder of creepMiner**

2. **Execute the following command**

```
cmake CMakeLists.txt
    -DCMAKE_BUILD_TYPE={DEBUG|RELEASE}
    [-b <your/output/path>]
    [-DCMAKE_INSTALL_PREFIX:PATH=<your/binary/path>]
    [-DCPU_INSTRUCTION_SET={SSE2|SSE4|AVX|AVX2}]
    [-DGPU_ACCELERATION={None|CUDA}]
    [-DLOG_OUTPUT={Terminal|Service}]
    [-DOVERWRITE_MINING_CONF={ON|OFF}]
```

Paramters that are inside `[...]` are optional.

3. **After cmake is done, change the directory to your output path (paramter `-b`).**

If you did not enter a output path, you dont need to do this step.**

4. **enter `make` and wait till creepMiner is compiled**

5. **If you want, enter `make install`**

This will install all necessary files into your binary path (`-DCMAKE_INSTALL_PREFIX:PATH`)

TODO: GUI