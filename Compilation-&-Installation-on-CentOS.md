Author: [mpenagar](https://github.com/mpenagar)

```
# update the system & reboot
sudo yum -y update && sudo reboot

#Install Extra Packages for Enterprise Linux
sudo yum -y install epel-release

# install git
sudo yum -y install git

# download creepminer
git clone https://github.com/Creepsky/creepMiner

# install poco libraries
sudo yum -y install poco-*

# install openssl headers
sudo yum -y install openssl-devel

# Here is the trick to get gcc 5.3.1 working

# Install Software Collections (www.softwarecollections.org). It gives you
# the power to build, install, and use multiple versions of software
# on the same system, without affecting system-wide installed packages.
sudo yum -y install centos-release-scl

# Add the Devtoolset-4 collection, which includes gcc 5.3.1
sudo yum -y install devtoolset-4

# to start using software collections, just run
#
# $ scl enable devtoolset-4 bash
#
# and you get a "virtual" environment which includes gcc 5.3.1:
# 
# $ gcc --version
#
# That's all. Type "exit" to exit the environment...

# Compile CreepMiner:
cd creepMiner
echo make | scl enable devtoolset-4 - 
```