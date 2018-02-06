# Setting up the miner

## The configuration file

Before starting the miner, you should look for a proper setup. A bad configured miner will stress your computer and the server.

When starting the miner, you can add an optional parameter with the relative or absolute path to the configuration file. The configuration file need to be valid JSON format. When in doubt, you can parse and validate your configuration [for example here](https://jsonformatter.curiousconcept.com).

If you leave the optional parameter blank, the miner will look for a file named '**mining.conf**' inside the execution dir or (if not found) inside the home dir (Linux: `~/.creepMiner/{version}`, Windows: `C:\Users\You\.creepMiner\{version}`).

If nothing is found, a new default configuration will be created in the home dir.

## Possible settings

A valid configuration file could look like this

```
{
    "logging" : {
        "config" : "information",
        "general" : "information",
        "logfile" : false,
        "miner" : "information",
        "nonceSubmitter" : "information",
        "output" : {
            "dirDone" : true,
            "lastWinner" : true,
            "nonceConfirmed" : true,
            "nonceFound" : true,
            "nonceFoundTooHigh" : false,
            "nonceSent" : true,
            "plotDone" : false
        },
        "outputType" : "terminal",
        "path" : "",
        "logfile" : false,
        "plotReader" : "information",
        "plotVerifier" : "information",
        "progressBar" : {
            "fancy" : true,
            "steady" : true
        },
        "server" : "fatal",
        "session" : "error",
        "socket" : "off",
        "useColors" : true,
        "wallet" : "fatal"
    },
    "mining" : {
        "benchmark" : {
            "active" : false,
            "interval" : 60
        },
        "bufferChunkCount" : 8,
        "cpuInstructionSet" : "SSE2",
        "getMiningInfoInterval" : 3,
        "gpuDevice" : 0,
        "gpuPlatform" : 0,
        "intensity" : 1,
        "maxBufferSizeMB" : 0,
        "maxPlotReaders" : 0,
        "passphrase" : {
            "algorithm" : "aes-256-cbc",
            "decrypted" : "",
            "deleteKey" : false,
            "encrypted" : "",
            "iterations" : 1000,
            "key" : "",
            "salt" : ""
        },
        "plots" : [
        ],
        "processorType" : "CPU",
        "rescanEveryBlock" : false,
        "submissionMaxRetry" : 5,
        "targetDeadline" : "0y 1m 0d 00:00:00",
        "timeout" : 45,
        "urls" : {
            "miningInfo" : "http://pool.burstcoin.ro:8080",
            "submission" : "http://pool.burstcoin.ro:8080",
            "wallet" : "https://wallet.burstcoin.ro:443"
        },
        "useInsecurePlotfiles" : false,
        "wakeUpTime" : 0,
        "walletRequestRetryWaitTime" : 3,
        "walletRequestTries" : 5
    },
    "webserver" : {
        "activeConnections" : 4,
        "calculateEveryDeadline" : false,
        "connectionQueue" : 30,
        "credentials" : {
            "pass" : "",
            "user" : ""
        },
        "cumulatePlotsizes" : true,
        "forwardMinerNames" : true,
        "forwardUrls" : [
        ],
        "start" : true,
        "url" : "http://192.168.0.101:8080"
    }
}
```

Most of the present settings should be self explanatory, but let's have a look at each one of them.

## url

Urls look always like this: `<scheme>://<host>:<port>`.
- Scheme is the protocol, that is used (http, https, ftp, ftps, ...).
- Host is the destination ip or canonical name for the ip (192.168.0.255, localhost, google, ...).
- Port is the destination port, where the protocol is usually listening for incoming requests (80, 21, ...).

## logging

The creepMiner logs a lot of his work. Logging is done through different channels. Every channel has a level, that says what is logged. Additionally the creepMiner logs everything into a log file.

### path

string, optional, default = ""

The path, where the miner will create the log file. This is only the path (without the filename)! The filename of the logfile will be determined by the miner.

### logfile

boolean, optional, default = false

If true, a logfile will be created. Otherwise the logging into a file will be disabled.

### Level

For every channel you can set the level in the configuration file.
Choose between the following level

| level | description |
| ----- | ----------- |
| off | Disable logging. |
| fatal | A fatal error. The application will most likely terminate. This is the highest priority. |
| critical | A critical error. The application might not be able to continue running successfully. |
| error | An error. An operation did not complete successfully, but the application as a whole is not affected. |
| warning | A warning. An operation completed with an unexpected result. |
| notice | A notice, which is an information with just a higher priority. |
| information | An informational message, usually denoting the successful completion of an operation. |
| debug | A debugging message. |
| trace | A tracing message. This is the lowest priority. |
| all | Like trace. |

For example, if you set the level to **information**, you get every message with a level of **information** of higher (notice, warning, error, critical, fatal).

### Destinations

There are a number of logger in the creepMiner, that describes from where the message is coming.
You can set for every logger an own log level.

| logger | description |
| ------ | ----------- |
| config | The configuration process. |
| general | Generic messages, that don't fit anywhere else. |
| miner | The mining process as a whole. (plot read and verify exclusive). |
| nonceSubmitter | The nonce submission process. |
| plotReader | The plot read process. |
| plotVerifier | The plot verification process (read -> verifiy). |
| server | Everything that belongs to the local webserver. |
| session | Low level session messages (HTTP sessions for example). |
| socket | Low level socket messages (read/send for example). |
| wallet | Messages from the wallet. |

### output

boolean, optional, default = false

There is some output in the miner, that you maybe don't want to see. This can be set in the "output" section.
Every output is a boolean that indicates, if the output will be seen.

| output | description |
| ------ | ----------- |
| dirDone | Shows every plot directory that has been successfully read |
| lastWinner | Shows the winner of the last block |
| nonceConfirmed | Shows confirmed deadlines |
| nonceFound | Shows found deadlines |
| nonceFoundTooHigh | Shows found deadlines that are over the target deadline |
| nonceSent | Shows deadlines that were send to the server |
| plotDone | Shows every plot file that has been successfully read |

### progressBar
#### fancy

boolean, default = true

When true, the progress bar will be a visual instead of only characters.

#### steady

boolean, default = true

When true, the progress bar is always at the bottom of the terminal, when visible.
Also it only takes max. one line.

### useColors

boolean, default = true

When true, colors are used in the terminal for output.

## mining

### benchmark
#### active

boolean, default = false

When true, a benchmark is run during mining and written every <interval> seconds to a file called `benchmark.cvs`.

#### interval

int, >= 0, default = 60

The interval, in which the benchmark is written into the file `benchmark.cvs` in seconds.

### bufferChunkCount

int, >= 2, default = 8

This is the amount of chunks, in which the buffer is split.
Every chunk is only used by one memory unit (plot data), even if its smaller than the chunk count.

Preferable a number `2^n`.

### cpuInstructionSet

string, default = SSE2

This is the CPU instruction set, that is used while CPU mining.
It can be one of the following values:
`SSE2, SSE4, AVX, AVX2`

For using a CPU instruction set, the miner needs to be built with this feature (see [CMake flags](https://github.com/Creepsky/creepMiner/wiki/Compilation-&-Installation-with-CMake-1.7.*)).

### getMiningInfoInterval

integer >= 1, default = 3

The get mining info interval determines, how often the miner will ask for the mining info on server.
The value is in seconds.

### gpuDevice

int >= 0, default = 0

This is the GPU device index inside the gpuPlatform, that is used during GPU mining.

### gpuPlatform

int >= 0, default = 0

This is the GPU platform index, that is used during GPU mining.

### miningIntensity

integer >= 0, optional, default = 3

The mining intensity sets the amount of verifier threads, that verify plot files asynchronously read by the plotfile-reader.

Every verifier reads a part of a plotfile with the size of maximal **[maxBufferSizeMB](https://github.com/Creepsky/creepMiner/wiki/Setting-up-the-miner#maxBufferSizeMB )** MB.

In sum, never more then **maxBufferSizeMB** MB of RAM are used.

### maxBufferSizeMB

integer >= 0, optional, default = 0

This is the maximal global amount of RAM used during the mining process.
All plot readers share the same cummulative amount, so try find a high enough value to supply all readers with memory. Otherwise the RAM can be the bottleneck.

If the value is 0, the miner will use as many memory, as it needs.
However, this can cause problems on very large files.

### maxPlotReaders

number >= 0, optional, default = 0

This value sets the amount of asynchronous plot readers. Every plot reader reads a list of plot files inside a plot directory (or device).

If this value is 0 (default), as many plot readers will be created as plot devices exist.

### passphrase

If you want to mine solo you need to enter your passphrase. Because it would against your privacy to leave it for everybody readable in the configuration file, the creepMiner is equiped with an en/decryption.

#### algorithm

string, optional, default = "aes-256-cbc"

This is the algorithm that is used for en/decryption. If you want to know all algorithms that you can use, use the command

```
openssl --help
```

#### decrypted

string, optional

If you enter your passphrase into this field, the creepMiner will encrypt it and write the encrypted version of it in the field **Encrypted**.
After encryption the miner will clear this field!

#### DeleteKey

boolean, optional, default = true

If this field is true, the key is erased after every start of the miner.

#### encrypted

string, optional

Here is the encrypted version of your passphrase located. It is automatically set when you first enter the passphrase into **decrypted**.

#### iterations

Integer, optional, default = 0

This field basically says how strong your passphrase gets encrypted (how often).

#### key

string, optional

This is the passphrase for your encrypted passphrase. Without it, it is not possible to decrypt it again!
In combination with **DeleteKey = true**, this field gets deleted after every start of the creepMiner.
This is done for security reasons.
The key is like the password for your passphrase. It is your choice to let it stand in the config or to type it in every time after restart of the creepMiner.

Remember: if you set **DeleteKey = false**, an attacker can get your key and decrypt your passphrase, because the whole algorithm is open source!

#### salt

string, optional

The salt is an additional security for your encrypted passphrase.

### plots

array[string], required

This setting shows the miner every directory with plotfiles inside of it.
The miner will parse the paths and will create for every partitions (C:\, D:\, ...) a separate thread for reading. This is done for performance reasons.

On Linux, this can get a problem, because the file tree looks different, here the partitions become the top directory of the path (/media, ~/, ...).

Example:
```
        "plots" : [
            "/media/drive-a", <---- traditional way
            {
                "path" : "/media/drive-b", <---- same as above but
                "type" : "sequential"      <---- more verbose
            },
            {
                "path" : [
                    "x:\\plots", <---- all of these 
                    "y:\\plots", <---- drives will be
                    "z:\\plots"  <---- read sequentially
                ],
                "type" : "sequential"
            },
            {
                "path" : "z:/plots", <---- this is also valid on Windows
                "type" : "parallel"  <---- all files in z:/plots are read in parallel 
            }
        ],
```

### processorType

string, default = CPU

This is the processing unit, that is used during mining.
It can be one of the following values:

`CPU, CUDA, OPENCL`

When using CPU, **cpuInstructionSet** is used as the CPU instruction set for the CPU.

### rescanEveryBlock

boolean, default = false

Indicates, if the plot files inside the **plots** are scanned before the start of every block.
This can be useful to add new plot files without shutting down the miner.

### submissionMaxRetry

number >= 0, required, default = 5

When the pool don't confirm a sent nonce in **timeout** seconds, the miner will retry to send it and wait for another confirmation maximum **submissionMaxRetry** times.
The problem with the confirmations is, that almost every nonce is confirmed, but sometimes the server don't send it due to high workload.
So the miner thinks, the server didn't get the nonce and retry the whole process. Every time the server has to verify your nonce, what causes a higher workload.

You should set this setting to a value between 2 and 10. The more miners are mining at a pool, the more unconfirmed nonces you could get. Have in mind that the miner is intelligent enough to see when a nonce don't have to be confirmed anymore. So it is better to use a high value instead of a low one.

### targetDeadline

string or integer >= 0, optional, default = 0

Found nonces need to have a lower deadline then this value to be submitted. If targetDeadline is 0 (default), this feature is ignored.

The target deadline can be given as a number (for example "targetDeadline" : 12345), which represents the total seconds of the deadline, or as a formatted string (for example "targetDeadline" : "1y 2d 12:34:56").

The formatted string look like this:

`[<n>y] [<n>m] [<n>d] <nn>:<nn>:<nn>`

where ***n*** is a number >= 0 and values inside `[...]` are optional.

You dont have to put in the whole string when you dont need portions of it.

Here are some examples

| formatted string | seconds |
| ---------------- | ------- |
| 1d 00:00:00      | 86400   |
| 1m 00:00:00      | 2629800 |
| 15d 12:34:56     | 1341296 |

### timeout

real number >= 0, optional, default = 45.0

Every communication with the server has a maximum waiting time of **timeout** seconds. If you set this value too low, the server has no time to react to your request. When the session is closed after a timeout, the server can't send you the response, although it could. It is a lose-lose situation, because you don't get your needed informations, and the server is spending time with pointless requests.

You should set this setting to a value between 20 and 60 seconds. The more active miners the pool has, the higher this value should be.

### urls

#### miningInfo

[url](https://github.com/Creepsky/creepMiner/wiki/Setting-up-the-miner#url), optional

From here the miner will get mining instructions for new blocks.
You can leave this setting empty. Then it will be set to **poolUrl**.

#### submission

[url](https://github.com/Creepsky/creepMiner/wiki/Setting-up-the-miner#url), **required**

This is the uri, where the miner will send found nonces and wait for confirmation.
Can be a pool or a wallet (when solo mining).

#### wallet

[url](https://github.com/Creepsky/creepMiner/wiki/Setting-up-the-miner#url), optional

From here the miner will fetch all wallet data, for example the name of the accounts or the last winner.
It can be an online wallet or a local wallet, run by you.

If you leave the value empty (`"wallet" : ""`), all wallet features are disabled.

### walletRequestRetryWaitTime

integer, optional, default = 3

This value sets the wait time between every non successful wallet request.

### walletRequestTries

integer, optional, default = 5

This value sets the maximal tries for a wallet request.

### useInsecurePlotfiles

boolean, default = false

If you set this option to true, the miner will use also plotfiles, that can cause undefined behaviour while doing so.
These are for example plotfiles, that are read while plotted, or have a malformed staggersize.

### wakeUpTime

int >= 0, default = 0

When set to a value > 0, the wake up function is used every **wakeUpTime** seconds.
The miner will send simple read instruction to all HDDs, to prevent them from sleeping.

## webserver

### activeConnections

int >= 1, default = 4

The amount of open connection handlers, that are processing incoming requests to the webserver.

### calculateEveryDeadline

boolean, default = false

If true, the miner will calculate every incoming deadline, that needs to be forwarded.
Otherwise the miner will try to parse the deadlines from predefined fields inside the request.

### connectionQueue

int >= 1, default = 30

The amount of places in the list of connections, that are handled, whenever an active connection handler has time for it.
When the queue is full, no more connections can be accepted, until the queue has 1 place left again.

### credentials

#### pass

string, optional, default = ""

This value is the value of the password for the webserver.
It will be hashed by the miner, when a plain-password is set.

#### user

string, optional, default = ""

This value is the value of the username for the webserver.
It will be hashed by the miner, when a plain-user is set.

### cumulatePlotsizes

boolean, default = true

If true, the miner adds the total plot size amount of all miners, that submit deadlines to the webserver.

### forwardMinerNames

boolean, default = true

If true, the real name of the deadline submitting miner is forwarded to the destination, instead of the name of the forwarding creepMiner.

### forwardUrls

array[strings], default = empty

This is the whitelist for all URLs, that are allowed to be forwarded by the miner.
The strings are read as a regex value.

example:
```
"forwardUrls" : [
   "^/burst&requestType=getMiningInfo$", <-- this will allow getMiningInfo requests
   "^/burst&requestType=getAccount&accountId=\\d+$" <-- this will allow getAccount requests with dynamic account ids
]
```

### start

boolean, optional, default = false

If you want, you can activate a local http server, run by the miner. There you can see informations of the mining process and simple controls.

### url

[url](https://github.com/Creepsky/creepMiner/wiki/Setting-up-the-miner#url), optional

On this url the miner will deploy the http server. Keep in mind, that your port has to be unused.

If you want to make the http server accessible from outside of the local computer, keep in mind to set the server url to the url, that the other computer see when they speak with yours.
