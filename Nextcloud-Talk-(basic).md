:warning:
**Create a dedicated user (a new account specifically for the bot) first.  
It will not relay messages from yourself if you use your account**

```toml
[nctalk.cloud]
# The location of your Nextcloud instance with Talk installed
Server="https://example.com"
Login="YourBotUsernameHere"
Password="YourBotPasswordHere"
RemoteNickFormat="[{PROTOCOL}] <{NICK}> "

```