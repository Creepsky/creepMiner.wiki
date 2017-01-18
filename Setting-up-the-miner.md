# Setting up the miner

## The configuration file

Before starting the miner, you should look for a proper setup. A bad configured miner will stress your computer and the server.

When starting the miner, you can add an optional parameter with the relative or absolute path to the configuration file. The configuration file need to be valid JSON format. When in doubt, you can parse and validate your configuration [for example here](https://jsonformatter.curiousconcept.com).

If you leave the optional parameter blank, the miner will look for a file named '**mining.conf**' inside the execution dir.

## Possible settings

A valid configuration file could look like this

```
{
    "poolUrl" : "http://pool.burst-team.us:8124",
    "miningInfoUrl" : "http://pool.burst-team.us:8124",
    "walletUrl" : "https://wallet.burst-team.us:8128",
    "submissionMaxRetry" : 3,
    "timeout" : 30,
    "maxBufferSizeMB" : 128,
    "output" :
    [
        "+progress",
        "-debug"
    ],
    "plots" : 
    [
        "C:\\plots",
        "D:\\plots"
    ],
    "Start Server": true,
    "serverUrl" : "http://192.168.0.555:80",
    "targetDeadline": "1m 2d 12:34:56"
}
```

Most of the present settings should be self explanatory, but let's have a look at some of them.

## timeout

Every communication with the server has a maximum waiting time of **timeout** seconds. If you set this value too low, the server has no time to react to your request. When the session is closed after a timeout, the server can't send you the response, although it could. It is a lose-lose situation, because you don't get your needed informations, and the server is spending time with pointless requests.

You should set this setting to a value between 20 and 60 seconds. The more active miners the pool has, the higher this value should be.

## submissionMaxRetry

When the pool don't confirm a sent nonce in **timeout** seconds, the miner will retry to send it and wait for another confirmation maximum **submissionMaxRetry** times.
The problem with the confirmations is, that almost every nonce is confirmed, but sometimes the server don't send it due to high workload.
So the miner thinks, the server didn't get the nonce and retry the whole process. Every time the server has to verify your nonce, what causes a higher workload.

You should set this setting to a value between 2 and 10. The more miners are mining at a pool, the more unconfirmed nonces you could get. Have in mind that the miner is intelligent enough to see when a nonce don't have to be confirmed anymore. So it is better to use a high value instead of a low one.

## plots

This setting shows the miner every directory with plotfiles inside of it.
The miner will parse the paths and will create for every partitions (C:\, D:\, ...) a separate thread for reading. This is done for performance reasons.

## maxBufferSizeMB

Every created plotfile-dir-reader gets an own stack of a buffer with the size of **maxBufferSizeMB** MB.

