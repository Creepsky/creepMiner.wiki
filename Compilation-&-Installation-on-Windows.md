## What you need before you start

- [git](https://git-scm.com/download/win)
- a C++ compiler that is aware of C++14 (like [Visual Studio](https://www.visualstudio.com))
- [CMake](https://cmake.org/download)
- [VCRedist2013](https://www.microsoft.com/en-us/download/details.aspx?id=40784)
- [VCRedist2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
- [VCRedist2017](https://go.microsoft.com/fwlink/?LinkId=746572)

### OpenSSL

The compilation of OpenSSL on Windows is not an easy task.

But there is a workaround for this problem: you can simply use a precompiled version of it.
There are plenty of sites that offers such precompiled versions, for example [https://www.npcglib.org](https://www.npcglib.org/~stathis/blog/precompiled-openssl) or [http://p-nand-q.com](http://p-nand-q.com/programming/windows/building_openssl_with_visual_studio_2010.html). Only download it from sites that you trust!

## The general steps

### Compile POCO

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

### Compile the miner

1. clone the git repository (`git clone https://github.com/Creepsky/creepMiner`)
2. go to the cloned directory (`cd creepMiner`)
3. create a project [with CMake](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-with-CMake-1.7.*) (`cmake -DCMAKE_BUILD_TYPE=RELEASE ... -G "Visual Studio 15 2017 Win64"`)
4. open the project
5. compile it
