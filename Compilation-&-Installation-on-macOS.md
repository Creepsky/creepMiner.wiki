## What you need before you start

- git
- a C++ compiler that is aware of C++14 (like gcc)
- OpenSSL and libssl development headers
- cmake

You can simply use [Homebrew](https://brew.sh) to install all packages.

Install Poco:
```
brew install poco
```

Install OpenSSL (developer headers):
```
brew install openssl
ln -s /usr/local/opt/openssl/include/openssl /usr/local/include/openssl
```

Install CMake:
```
brew install cmake
```

## Compile the miner

1. clone the git repository (`git clone https://github.com/Creepsky/creepMiner`)
2. go to the cloned directory (`cd creepMiner`)
3. create a makefile [with CMake](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-with-CMake-1.7.*) (`cmake -DCMAKE_BUILD_TYPE=RELEASE ...`)
4. make the project (`make`)
5. *optional*: install the project (`make install`)