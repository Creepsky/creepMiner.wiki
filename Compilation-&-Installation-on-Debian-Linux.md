Change to root-mode:
```
su
<type in password...>
```

Update packages:
```
apt-get update
apt-get upgrade
```

Install basic build tools:
```
apt-get install build-essential
```

Install git:
```
apt-get install git
```

Install OpenSSL and SSL library development headers:
```
apt-get install openssl
apt-get install libssl-dev
```

Install sudo (this step is optional, you can also remove all `sudo` commands from install_poco.sh and just execute it with `su` instead):
```
apt-get install sudo
```

Install cmake:
```
apt-get install cmake
```

Clone the repository:
```
git clone https://github.com/Creepsky/creepMiner
```

Change the directory:
```
cd creepMiner
```

Run the POCO install script (it will download and install POCO for you):
```
sh ./install-poco.sh
```

Create your makefile using cmake (use this [build with cmake documentation](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-with-CMake)):
```
cmake -DCMAKE_BUILD_TYPE=RELEASE -DCPU_INSTRUCTION_SET=AVX2
or
cmake -DCMAKE_BUILD_TYPE=RELEASE -DCPU_INSTRUCTION_SET=AVX
or
cmake -DCMAKE_BUILD_TYPE=RELEASE -DCPU_INSTRUCTION_SET=SSE4
or
cmake -DCMAKE_BUILD_TYPE=RELEASE -DCPU_INSTRUCTION_SET=SSE2
or
cmake -DCMAKE_BUILD_TYPE=RELEASE
```

Make the miner:
```
make
```

The binary file will be in `./bin`