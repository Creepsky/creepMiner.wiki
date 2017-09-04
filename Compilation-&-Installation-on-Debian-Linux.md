### Prerequisities:
Development version of miner have dependencies to [project Poco](https://pocoproject.org/). Poco is available from repositories, but only in old version (v 1.3.6), which isnt usable for miner compilation process.

For successfully compilation & installation new Poco (v 1.7.6 and higher), you must install package `build-essential`. This packages is also needed for compilation of miner. In Debian Jessie (v 8) you must install package `libssl-dev` (for Poco compilation).

### Compilation of miner
After installation of neccessary package you can install Poco by script `install-poco.sh`.

After installation of Poco, you can proceed to compile miner by command `make`. Installation isnt neccesary, miner should ready in subdirectory `/bin`.

Miner (v1.6.0) was tested on pool "[pool.burstcoin.sk](http://www.burstcoin.sk/)" as working solution.

### Step by step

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
sh ./install_poco.sh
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