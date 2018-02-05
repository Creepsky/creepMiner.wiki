Require g++ >= 4.9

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

Either install POCO with your package manager:
```
apt-get install libpoco-dev
```

Or if you want the latest release of POCO, run the POCO install script (it will download and install POCO for you):
```
sh ./install-poco.sh
```

If you want to use your GPU, install the [CUDA SDK](https://developer.nvidia.com/cuda-downloads)(or OpenCL; remember: CUDA has OpenCL already included).
```
apt install nvidia-cuda-toolkit
```

Create your makefile using cmake (use this [build with cmake documentation](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-with-CMake)):
```
for CPU + GPU:
cmake CMakeLists.txt

for CPU only:
cmake CMakeLists.txt -DNO_GPU=ON

for SSE2 only:
cmake CMakeLists.txt -DMINIMAL_BUILD=ON
```

Make the miner:
```
make
```

The binary file will be in `./bin`