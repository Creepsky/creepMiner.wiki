<img align="right" src="https://i.imgur.com/UT5hAwG.png">

* [General](https://github.com/Creepsky/creepMiner/wiki/FAQ#general)
  * [Why are there different executables?](https://github.com/Creepsky/creepMiner/wiki/FAQ#why-are-there-different-executables)
* [Mining](https://github.com/Creepsky/creepMiner/wiki/FAQ#mining)
  * [I keep getting pool / wallet timeouts](https://github.com/Creepsky/creepMiner/wiki/FAQ#Pool-or-Wallet-timeouts)
  * [I have multiple miners pointing to the same pool. It shows the wrong capacity, what can I do?](https://github.com/Creepsky/creepMiner/wiki/FAQ#i-have-multiple-miners-pointing-to-the-same-pool-it-shows-the-wrong-capacity-what-can-i-do)
  * [A plotreader just crashed while reading!](https://github.com/Creepsky/creepMiner/wiki/FAQ#a-plotreader-just-crashed-while-reading)
    * [bad allocation](https://github.com/Creepsky/creepMiner/wiki/FAQ#bad-allocation)
* [Webserver](https://github.com/Creepsky/creepMiner/wiki/FAQ#webserver)
  * [What does 'You are running the webserver without protecting it with an username and/or password!' mean?](https://github.com/Creepsky/creepMiner/wiki/FAQ#what-does-you-are-running-the-webserver-without-protecting-it-with-an-username-andor-password-mean)
  * [My webinterface is showing a page, but no data](https://github.com/Creepsky/creepMiner/wiki/FAQ#my-webinterface-is-showing-a-page-but-no-data)
* [Other](https://github.com/Creepsky/creepMiner/wiki/FAQ#other)
  * [Can you help...?](https://github.com/Creepsky/creepMiner/wiki/FAQ#can-you-help-me-with)
  * [Can you add...?](https://github.com/Creepsky/creepMiner/wiki/FAQ#can-you-add)
## General

### <img align="left" src="https://i.imgur.com/qfsMbwY.png">Why are there different executables?
Have a look at this line that shows up when you start the miner:

![compilation_units](https://user-images.githubusercontent.com/8005422/35326383-d4c6653c-00f6-11e8-8ea3-e219c71f96e3.PNG)

It shows, what processor types can be used in your config file.
```
-<option>: feature is not present
+<option>: feature is present
```
| executable           | description                                       |
| -------------------- | ------------------------------------------------- |
| creepMiner(.exe)     | compiled with `+CUDA +OPENCL +SSE4 +AVX +AVX2`    |
| creepMiner-cpu(.exe) | compiled with `-CUDA -OPENCL +SSE4 +AVX +AVX2`    |

So basically the non-cpu version is also compiled with support for GPUs.

## <img align="left" src="https://i.imgur.com/VsOfsv7.png">Mining

### Pool or Wallet timeouts

If you using IPv6 disabling it systemwide helps. This is not a miner issue.

### I have multiple miners pointing to the same pool. It shows the wrong capacity, what can I do?

Use a [multi miner setup](https://github.com/Creepsky/creepMiner/wiki/Multi-miner-setup) by simply pointing all miners **miner nodes** to one forwarding miner **master miner** 

### A plotreader just crashed while reading!

When something bad happens during the reading process, the plotreader are able to fetch the error and recover.
However, they will stop to read the current drive and continue with the next one.

#### bad allocation
The OS could not allocate enough memory for the process.
Change this section in the configuration file to limit the maximum amount of memory:
```
"mining" : {
    "maxBufferSizeMB" : 0
}
```

## <img align="left" src="https://i.imgur.com/Ai5Qmna.png">Webserver

### What does 'You are running the webserver without protecting it with an username and/or password!' mean?

creepMiner has an integrated webserver that you can use to manage your miner.
To setup the webserver, see the section `webserver` in the config file.
The warning you get is because you have not entered an username and/or a password, which can be a security risk:

```
"webserver" : {
    "credentials" : {
        "pass" : "",
        "user" : ""
    }
}
```

### My webinterface is showing a page, but no data

In the config file, look for the following option:
```
"webserver" : {
    "url" : "http://127.0.0.1:8080"
}
```
Change `8080` to a port that is free on your computer (you can leave it unchanged if you are not sure).

If you want to use the webinterface only on the same computer that is running the creepMiner instance, you can simply use `127.0.0.1`.

If you want to use the webinterface also from other computers, use the public IP of the computer.
For example: if you want to use it from the same network, enter the local IP.

## General

### Why are there different executables?
Have a look at this line that shows up when you start the miner:

![compilation_units](https://user-images.githubusercontent.com/8005422/35326383-d4c6653c-00f6-11e8-8ea3-e219c71f96e3.PNG)

It shows, what processor types can be used in your config file.
```
-<option>: feature is not present
+<option>: feature is present
```
| executable           | description                                       |
| -------------------- | ------------------------------------------------- |
| creepMiner(.exe)     | compiled with `+CUDA +OPENCL +SSE4 +AVX +AVX2`    |
| creepMiner-cpu(.exe) | compiled with `-CUDA -OPENCL +SSE4 +AVX +AVX2`    |

So basically the non-cpu version is also compiled with support for GPUs.

### Can you help me with...?
Sure. 
- BTC: `129naZu8JLJaeEtzxYVuduSptJ3Wh23vEJ`
- BCH: `129naZu8JLJaeEtzxYVuduSptJ3Wh23vEJ`
- LTC: `LVxgQpHxkYc2pQorHV7L43WHoJBr1Fc75c`
- BURST: `BURST-JBKL-ZUAV-UXMB-2G795`

*remember* Creepsky works on this all free of charge, so even if you don't need help with the most wicked miner you could still donate to show your appreciation.

[![Join the chat at https://discord.gg/qnjyVQt](https://img.shields.io/badge/join-discord-blue.svg)](https://discord.gg/qnjyVQt)

### Can you add...?
See [Can you help me with...?](https://github.com/Creepsky/creepMiner/wiki/FAQ#can-you-help-me-with) ;)