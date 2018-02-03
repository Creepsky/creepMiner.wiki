*This applies to Ubuntu, Mint and possibly Debian, using systemd.*

- As root create the file
`/etc/systemd/system/creepminer.service`

```
---------------- Contents: -------------------
[Unit]
Description=CreepMiner
After=network.target

[Service]
Type=simple
User=
ExecStart=
WorkingDirectory=
Restart=on-abort

[Install]
WantedBy=multi-user.target
---------------------- EoF -----------------------
```

- after creating that file enter on the command line:
```
systemctl enable creepminer
systemctl start creepminer
```