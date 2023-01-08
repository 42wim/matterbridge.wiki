(based upon https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token)

## New application

First, you need to go [here](https://discordapp.com/developers/applications/me) and click "New Application"

![Application Screen](https://i.imgur.com/6WrvbNe.png)
Now give your bot a name.

![Create an Application Screen](https://i.imgur.com/PQCa8Kl.png)

Click "Create". On the next screen, you can set an Avatar Icon for your app and description (not necessary). 
This is also where you will find your Client ID, more on that later.
![New App Screen](https://i.imgur.com/t3efwt3.png)

Next, click on Bot on the left-hand menu, then click "Add Bot"
![Add Bot](https://i.imgur.com/S00aLUf.png)

Click "Yes Do It"

![Yes Do It.](https://i.imgur.com/909uU4S.png)

On the Bot screen you will get to see your token, you can click "Copy" to put it in your clipboard or "Click to reveal your Token", put this in your config file. 
Here, you can toggle if the bot is public (which will allow others to invite to their servers, this is on by default). 
![Bot Screen 1](https://i.imgur.com/sibnz9u.png)

## Privileged Gateway Intents

Make sure to also toggle the "Server Members Intent" and "Message Content Intent" options further down under "Privileged Gateway Intents" to allow the bot to see the member list, otherwise you'll get an error message similar to `Error obtaining server members: HTTP 403 Forbidden, {"message": "Missing Access", "code": 50001}`.

Click "Save Changes"
![Server Members Intent](https://user-images.githubusercontent.com/923242/211218988-352aa03f-b2c5-4d23-a83a-dc47625e667f.png)

## Invite bot

Now it's time to invite your bot to your server. Don't worry about your bot being started for this next step. You can get this under OAuth2 → General
![Client ID](https://github.com/jtagcat/jtagcat/raw/main/pl/comment/discord_clientid.png)


Change the client_id to your Client ID under App Details, then go to this URL 

```https://discordapp.com/oauth2/authorize?&client_id=YOUR_CLIENT_ID_HERE&scope=bot&permissions=536870912```

The weird number (536870912 = 0x20000000) corresponds to the "Manage Webhooks" permission. If you don't want to use `AutoWebhooks=true`, then you can use `0` instead.

Now select your server, then click authorize.

![Authorize Bot](https://i.imgur.com/d2pcKIY.png)

Solve CAPTCHA if necessary

![2020-10-14-133937_317x178_scrot](https://user-images.githubusercontent.com/987487/96025132-b8616680-0e22-11eb-983b-a9e10426965f.png)

Then you should see

![Authorized](https://i.imgur.com/dae0LKN.png)

You can confirm the bot is added under Your Guild > Settings > Integrations > Bots and Apps, and in your #general channel you should see "A wild [bot name] appeared!".

## Take token

Take the bot's token (the _token_, not the client ID) and add it to your matterbridge config like so:

```
[discord.yourbridgename]
Token="NzY1OTgwMjA2Nzc4Mjg2MTIx.X4csqA.HO0F0tg7rvnVrv70kMhQcdXikjY"

# Server (REQUIRED) is the ID or name of the guild to connect to, selected from the guilds the bot has been invited to
Server="70489999999999999999"
``` 

That's it! Now you can start your bot and enjoy chatting!