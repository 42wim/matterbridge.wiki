:warning:
**Create a dedicated user (a new account specifically for the bot) first.   
It will not relay messages from yourself if you use your account**

Go to ```https://<yourteam>.hipchat.com/account/xmpp``` and use it to fill in the settings below
```toml
[xmpp.myhipchat]
Server="chat.hipchat.com:5222"
Jid="12345_12345@chat.hipchat.com"
#Password (your hipchat password)
Password="yourpass"
Muc="conf.hipchat.com"
Nick="yourlogin"
RemoteNickFormat="[{PROTOCOL}/{BRIDGE}] <{NICK}> "
```

