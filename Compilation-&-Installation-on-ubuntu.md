## What you need before you start

- [python](https://www.python.org/downloads)
- [pip](https://pip.pypa.io/en/stable/installing)
- [conan](http://docs.conan.io/en/latest/installation.html)

## Install Pre-requisites:
```
wget -q https://bootstrap.pypa.io/get-pip.py && python get-pip.py
pip install conan
```

## Fetch & compile the miner
* `git clone https://github.com/Creepsky/creepMiner` (Stable brach)
* `git clone -b development https://github.com/Creepsky/creepMiner` (Dev brach)
* `cd creepMiner`
* `conan install . --build=missing -s compiler.libcxx=libstdc++11`
* `cmake CMakeLists.txt -DCMAKE_BUILD_TYPE=RELEASE`
* `make -j$(nproc)`