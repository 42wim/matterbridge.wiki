A sample systemd to run matterbridge in the background, restarting if necessary.

```
[Unit]
Description=Matterbridge Server
After=network.target

[Service]
Type=notify
ExecStart=/opt/mattermost/matterbridge-1.21.0/matterbridge -debug -conf matterbridge.toml
TimeoutStartSec=3600
Restart=always
RestartSec=10
WorkingDirectory=/opt/mattermost/matterbridge-1.21.0
User=mattermost
Group=mattermost
LimitNOFILE=49152

[Install]
WantedBy=multi-user.target
```
Created by Minecraftchest1