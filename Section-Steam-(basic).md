:warning: Apparently the account you use needs to do a purchase on steam first.   
See https://github.com/42wim/matterbridge/issues/351 and https://support.steampowered.com/kb_article.php?ref=3330-IAGK-7663

```
[steam.mysteam]
#login/pass of your bot.
#Use a dedicated user for this and not your own account!
Login="yourlogin"
Password="yourpass"

#steamguard mail authcode (not the 2FA code)
#OPTIONAL
Authcode="ABCE12"

RemoteNickFormat="[{PROTOCOL}] <{NICK}> "
```