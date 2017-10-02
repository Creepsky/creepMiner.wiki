## What you need before you start

- git
- a C++ compiler that is aware of C++14 (like gcc)
- OpenSSL and libssl development headers
- sudo
- cmake

## The general steps

1. clone the git repository (`git clone https://github.com/Creepsky/creepMiner`)
2. go to the cloned directory (`cd creepMiner`)
3. install POCO (`sh ./install_poco.sh`)
4. create a makefile [with CMake](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-with-CMake-1.7.*) (`cmake -DCMAKE_BUILD_TYPE=RELEASE ...`)
5. make the project (`make`)
6. *optional*: install the project (`make install`)

## More specific tutorials
- [CentOS](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-on-CentOS)
- [Debian](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-on-Debian-Linux)
- [Raspbian](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-on-the-Raspberry-Pi-3)