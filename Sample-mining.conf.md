
{
    "logging" : {
        "config" : "information",
        "general" : "information",
        "logfile" : false,
        "miner" : "information",
        "nonceSubmitter" : "information",
        "output" : {
            "dirDone" : true,
            "lastWinner" : false,
            "nonceConfirmed" : true,
            "nonceFound" : true,
            "nonceFoundTooHigh" : false,
            "nonceSent" : true,
            "plotDone" : false
        },
        "outputType" : "terminal",
        "path" : "",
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
        "wallet" : "information"
    },
    "mining" : {
        "benchmark" : {
            "active" : false,
            "interval" : 60
        },
        "bufferChunkCount" : 32,
        "cpuInstructionSet" : "AUTO",
        "databasePath" : "data.db",
        "getMiningInfoInterval" : 3,
        "gpuDevice" : 0,
        "gpuPlatform" : 0,
        "intensity" : 8,
        "maxBufferSizeMB" : 512,
        "maxHistoricalBlocks" : 360,
        "maxPlotReaders" : 10,
        "passphrase" : {
            "algorithm" : "aes-256-cbc",
            "decrypted" : "",
            "deleteKey" : false,
            "encrypted" : "",
            "iterations" : 0,
            "key" : "",
            "salt" : ""
        },
        "plots" : [
            "//media//sergey/01D4818406AB9000//Burst//Burst plots",
            "//media//sergey//My Passport//Burst plots",
            "//home//sergey//Burst//Burst plots"
        ],
        "poc2StartBlock" : 502000,
        "processorType" : "CPU",
        "rescanEveryBlock" : true,
        "submissionMaxRetry" : 65,
        "submitProbability" : 0.999,
        "targetDeadline" : "31536000",
        "timeout" : 90,
        "urls" : {
            "miningInfo" : "http://0-100-pool.burst.cryptoguru.org:8124",
            "submission" : "http://0-100-pool.burst.cryptoguru.org:8124",
            "wallet" : "https://wallet1.burst-team.us:2083"
        },
        "useInsecurePlotfiles" : false,
        "wakeUpTime" : 0,
        "walletRequestRetryWaitTime" : 3,
        "walletRequestTries" : 10
    },
    "webserver" : {
        "activeConnections" : 8,
        "calculateEveryDeadline" : false,
        "certificate" : {
            "pass" : "",
            "path" : ""
        },
        "connectionQueue" : 36,
        "credentials" : {
            "pass" : "",
            "user" : ""
        },
        "cumulatePlotsizes" : true,
        "forwardMinerNames" : true,
        "forwardUrls" : [

        ],
        "start" : true,
        "url" : "http://127.0.0.1:8080"
    }
}