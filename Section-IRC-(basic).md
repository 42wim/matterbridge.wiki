# Plain IRC
```
[irc.myirc]
Server="irc.freenode.net:6667"
Nick="yourbotname"
RemoteNickFormat="[{PROTOCOL}] <{NICK}> "
```

# SASL support on freenode when you're registered with nickserv

```
[irc.myirc]
Nick="yournick" # <== change this
NickServNick="NickServ" # <== change this if necessary
NickServPassword="yourpass" # <== change this
Server="irc.freenode.net:6697"
UseTLS=true
UseSASL=true
SkipTLSVerify=false
RemoteNickFormat="[{PROTOCOL}] <{NICK}> "
```
