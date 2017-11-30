## Something doesn't work
First create a basic configuration following https://github.com/42wim/matterbridge/wiki/How-to-create-your-config

## Telegram 
### Matterbridge is not relaying messages from Telegram
See 
* https://core.telegram.org/bots#privacy-mode
* https://github.com/yagop/node-telegram-bot-api/issues/174#issuecomment-244632667
```
If your bot is not getting messages:

Disable privacy mode with @Botfather.
Kick bot from chat if it's already in it.
Invite bot to chat.
The order is important.
```

## Mattermost
### "version not supported error"
By default matterbridge tries https to connect to your mattermost setup.   
If you're using a test setup for mattermost, this will probably listen on http and on port 8065.

Add ```NoTLS=true``` and use ```Server="yourmattermostserver.domain:8065"``` to your mattermost config.   
Also see https://github.com/42wim/matterbridge/wiki/Section-Mattermost-(basic)

### mattermost doesn't show the IRC nicks
If you're running the webhooks version, this can be fixed by either:
* enabling "override usernames". See [mattermost documentation](http://docs.mattermost.com/developer/webhooks-incoming.html#enabling-incoming-webhooks)
* setting ```PrefixMessagesWithNick``` to ```true``` in ```mattermost``` section of your matterbridge.toml.

If you're running the login/password version you'll need to:
* setting ```PrefixMessagesWithNick``` to ```true``` in ```mattermost``` section of your matterbridge.toml.

Also look at the ```RemoteNickFormat``` setting.
