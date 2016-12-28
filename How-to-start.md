# How to start

First: thank you for trying burst-miner. Hopefully, it will convince you with the offered features. If you want something to get implemented or changed, dont hesitate to create an issue!

On this site, you get tips and tricks for successful Burstcoin mining.
Follow the steps below and start mining your first Burstcoins.

## Create a Burstcoin-Wallet

The Burstcoin-Wallet you will create is your personal wallet from where you can spend the coins, buy Assets and many more. Also your mined coins will be stored here.

You have two possibilities to create such a wallet:
- 1. download the [wallet application](https://sourceforge.net/projects/burstwindowswallet/)
- 2. use the [online version](https://wallet.burst-team.us:8125/index.html)

If you download the **wallet application**, you run your own wallet server locally, that will connect to the global Burstcoin network. Doing this, you stabilize and secure the network a little bit more (look up decentralized currencies for more informations), but you have download the whole block-chain, what can take a lot of time.

If you dont want to wait this long, you can use the **online version**, that is simply the wallet application running on a server somewhere on this planet.
Create a new account and either use the auto generated passphrase or use you own. If you use you own, please use a very secure passphrase (not less then 80 characters)! If your passphrase is too weak, you will be hacked easily.

## Get some Burstcoins

Before you start, you should get at least some Burstcoin. This can be done for example on faucets, like [this one](https://faucet.burst-team.us/). Put in your Burst address and request your first Burstcoins. After a few blocks, your coins should be confirmed and you can use them.

## Plotting your drives

Now that you have your own Burst wallet, you can take the next step to mining: the plotting.

To understand why we need to plot drives, we first need to understand the mining process a bit better. If you are familiar with mining cryptocurrencies, you already know, that most cryptocoins are mined with CPU or GPU. Your computer calculates nonces and tries to find the right one. The "best" or first nonce wins the block, easy as that.

Mining Burstcoins uses the same concept, but instead finding nonces with the CPU or GPU we use our harddrives. The nonces are calculated by the plotter and written to so called plot files. One could say, a plot file consists of a lot of precalculated nonces. Now every new block the miner reads the plot files and checks it for good nonces. Every nonce gives us a deadline, that is the time that we need to "mine" the block. The best deadline wins the block reward.

Here you can find a [GPU plotter](https://github.com/bhamon/gpuPlotGenerator/releases) or here a [CPU plotter](https://github.com/BurstTools/BurstSoftware/releases).

Plotting can take a lot of time, especially if you use the CPU plotter. An approximate value for the nonces per second is 1000 - 3000 for the CPU plotter and 15000 - 35000 for the GPU plotter.

## Pool vs solo mining

Now you need to decide, wether you will mine in a pool or solo.
Bare in mind, that for solo mining you need a lot of plot size and luck. The good side of mining solo is the full block reward that you get.

If you mine in a pool with other miners, you share your deadlines to a certain extent, even if you win a block, you often dont get the full reward. See the pool specifications, it say something like 60/40, which means, if you win a block, you get 60% of the current share reward and 40% from historical shares. But all of this is just an example of how it could work, choose the right pool for you by looking on the specifications.
The good thing about pools is the steady reward you get, even if its not as big.

[A good list of pools can be found here](https://docs.google.com/spreadsheets/d/1KHu9BWwy_QXIYAx2m_Tzs9BqPoTYUDhEDbHihZEXGsE/edit#gid=81124645).

## Reward assignment

If you want to pool mine and have a good pool, you need to assign the reward before you start mining.
Every time you change your reward recipient, you pay 0 Burst + 1 Burst fee (so 1 Burst in sum).

This can be done on the wallet (online or local) by going to this destination: (wallet uri)/rewardassignment.html.
Here you can set the reward recipient to the pool where you want to mine.
In the **passphrase** field insert your private passphrase and in the field for the **recipient** insert the full Burst address of the pool (numeric or public).
If you get a long response from the server after submitting, you a ready to mine.

## Configure the miner

The last step is to configure the miner. Please see [the instructions](https://github.com/Creepsky/burst-miner/#config) on the github page.