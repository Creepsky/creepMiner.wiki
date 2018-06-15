<img align="right" src="https://i.imgur.com/pEM3fHc.png">
You can run creepMiner as as service in linux and Windows.

## <img align="left" src="https://i.imgur.com/Sbpe76K.png">Microsoft Windows
Its recommended to use [NSSM - the Non-Sucking Service Manager](https://nssm.cc/) 

1. Download [NSSM](https://nssm.cc/release/nssm-2.24.zip)
2. Extract and run `nssm.exe install`
3. A small window will appear, now select the path of creepMiner.exe then enter `creepMiner` as the service name.
4. Select install service

*Note*: You can check if creepMiner service is running on the Task Manager>Services and find the name creepMiner and check its status if it is Running or Stopped.

## <img align="left" src="https://i.imgur.com/MWkSqj9.png">Linux distributions 
This applies to Ubuntu, Mint and possibly Debian, using systemd.

1. Copy bin & webUI to system `sudo cp -r creepMiner public /usr/local/bin/`
2. Add a service `sudo vi /etc/systemd/system/creepMiner.service`

```
[Unit]
Description=creepMiner
After=network.target

[Service]
Type=simple
User=USERNAME
ExecStart=/usr/local/bin/creepMiner/run.sh
WorkingDirectory=/usr/local/bin/creepMiner
Restart=on-abort

[Install]
WantedBy=multi-user.target
```

4. Manage the service
```
sudo systemctl daemon-reload
sudo systemctl enable creepMiner
sudo systemctl start creepMiner
```