
## Download and start

- Download the [latest version of the creepMiner](https://github.com/creepsky/creepminer/releases/latest) for your OS
    - the pre-compiled version for Linux is only for Ubuntu/Debian-distributions
- Unpack the content to where you want it to be
- Start the miner

**note:** If you using a NAS or just want to use a docker container of creepMiner please download the [official container](https://hub.docker.com/r/whumphrey/creepminer)

## Configuration

Open `http://localhost:8124` and go to settings and configure the miner

### Pool url's

Go to settings and enter your mining URL information provided by your pool:
* `Mining Info`
* `Submission`
* `Wallet`

### Plot files

Go to plots and select + to add a new directory.

- Enter all plot directories you want to be read while mining
    - on Windows, it looks like this: `C:\\plots` (double \\\\)
    - on Unix, it looks like this: `/Users/abc/plots`


## Solo-Mining
 
**note:** Only if you have a looooot of mining power in form of hard disks

Edit `mining.conf` manually
1. Enter your passphrase into `passphrase->decrypted`
    - your passphrase is the password for your wallet-account
    - don't worry, it will be encrypted after the first run of the creepMiner
2. Enter your local ip and the port the local wallet is running at `(127.0.0.1:8125)` into
    1. `miningInfoUrl`
    2. `poolUrl`
    3. `walletUrl` (optional)
3. Set a low target deadline into `targetDeadline`
    - otherwise you will flood your local wallet with deadline requests
    - since you are solo-mining, it needs to be very low (recommendation: between `00:05:00` and `01:00:00`)
    - you will not see any deadlines higher then this value
4. Make sure the wallet is running and up-to-date