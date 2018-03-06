## What you need before you start

- brew
- poco
- cmake

You can simply use [Homebrew](https://brew.sh) to install all packages. 
For the lazy:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
```

Install Pre-requisites:
```
brew install poco
brew install cmake
```

## Fetch & compile the miner
* `git clone https://github.com/Creepsky/creepMiner` (Stable brach)
* `git clone -b development https://github.com/Creepsky/creepMiner` (Dev brach)
* `cd creepMiner`
* `conan install . --build=missing`
* `cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=RELEASE -DNO_GPU=ON`
* `make -j$(nproc)`