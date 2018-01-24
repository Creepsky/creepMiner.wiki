# FAQ

* [Webserver](https://github.com/Creepsky/creepMiner/wiki/_new#webserver)
  * [What does 'You are running the webserver without protecting it with an username and/or password!' mean?](https://github.com/Creepsky/creepMiner/wiki/_new#what-does-you-are-running-the-webserver-without-protecting-it-with-an-username-andor-password-mean)
  * [My webinterface is showing a page, but no data](https://github.com/Creepsky/creepMiner/wiki/_new#my-webinterface-is-showing-a-page-but-no-data)

## Webserver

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