### Prerequisities:
Development version of miner have dependencies to [project Poco](https://pocoproject.org/). Poco is available from repositories, but only in old version (v 1.3.6), which isnt usable for miner compilation process.

For successfully compilation & installation new Poco (v 1.7.6 and higher), you must install package `build-essential`. This packages is also needed for compilation of miner. In Debian Jessie (v 8) you must install package `libssl-dev` (for Poco compilation).

### Compilation of miner
After installation of neccessary package you can install Poco by script `install-poco.sh`.

After installation of Poco, you can proceed to compile miner by command `make`. Installation isnt neccesary, miner should ready in subdirectory `/bin`.

Miner (v1.6.0) was tested on pool "[pool.burstcoin.sk](http://www.burstcoin.sk/)" as working solution.

### Tested Ubuntu 16.04 installation

```
sudo apt-get update

sudo apt-get install git

sudo apt-get install build-essential

sudo apt-get install libssl-dev

sudo git clone https://github.com/Creepsky/creepMiner.git

cd creepMiner/

sudo ./install-poco.sh

sudo make
```