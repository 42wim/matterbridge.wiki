:warning:
**Create a dedicated user first. It will not relay messages from yourself if you use your account**

```toml
[xmpp.myxmpp]
Server="jabber.example.com:5222"
#Jid your userid
Jid="user@example.com"
Password="yourpass"
Muc="conference.jabber.example.com"
Nick="xmppbot"
RemoteNickFormat="[{PROTOCOL}] <{NICK}> "
```
