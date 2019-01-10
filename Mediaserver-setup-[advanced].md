Matterbridge is not going to implement it's own "mediaserver" instead we make use of other tools that are good at this sort of stuff. 
This mediaserver will be used to upload media to services that don't have support for uploading images/video/files.   
At this moment this is xmpp, gitter and irc

There are 2 options to set this up:
* You already have a webserver running
   * Matterbridge runs on the same server see [local download](#use-local-download)
   * Matterbridge runs on another server. If the webserver is using caddy, see [caddy](#use-remote-upload)
* You don't have a webserver running
   * See [caddy](#use-remote-upload)

# Use remote upload
## Caddy
In this case we're using caddy for upload/downloading media. 
Caddy has automatic https support, so I'm going to describe this for https only.


### caddy install / configuration
Go to https://caddyserver.com/download   
Enable `http.upload` as plugin

Make sure the process you're running caddy with has read/write access to `/var/www/upload/`

Sample Caddyfile
```
yourserver.com:443 {
   log stdout
   root /var/www/upload/
   browse
   basicauth /web/upload a_user a_password
   upload /upload {
      to "/var/www/upload/"
   }
}
```
### matterbridge configuration
configuration needs to happen in `[general]`
```
[general]
MediaServerUpload="https://a_user:a_password@yourserver.com/upload"
MediaServerDownload="https://yourserver.com/"
```

# Use local download
In this case we're using matterbridge to download to a local path your webserver has read access to and matterbridge has write access to.
Matterbridge is running on this same server.

## matterbridge configuration

In this example the local path matterbridge has write access to is `/var/www/matterbridge`

Your server (apache, nginx, ...) exposes this on `http://yourserver.com/matterbridge` (nginx, apache configuration is out of scope)

configuration needs to happen in `[general]`
```
[general]
MediaDownloadPath="/var/www/matterbridge"
MediaServerDownload="https://yourserver.com/matterbridge"
```

When using the local download configuration, matterbridge does not clean up any of the content it downloads to the Mediaserver path. 
## Sidenote
If you run into issues with the amount of storage availble, then it is advised to do an automated cleanup which is to be done externally (i.e. via cron). An example cronjob and script are below:

Adding the cronjob:
Use crontab /etc/crontab to be able to add the following line.
crontab:
```
@daily /path/to/matterbridge/cleanup.sh
```

The cronjob will now run cleanup.sh on a daily interval. The cleanup.sh with the following contents does a very basic clean up.
cleanup.sh:
```
#!/bin/bash
find /path/to/matterbridge -type d -mtime +30 | xargs rm -rf
```

This will delete all downloaded content that is more than 30 days old. You should adjust the path and the max age to suit your own needs.