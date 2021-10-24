You need the  `TenantID`,  `ClientID` and  `TeamID`.

See [here](MS-Teams-setup#get-necessary-ids-for-matterbridge) for more information about how to get those.

For how to configure Microsoft Teams for the matterbridge integration, look [here](MS-Teams-setup)

```toml
[msteams.teams]
TenantID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
ClientID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
TeamID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
RemoteNickFormat="[{PROTOCOL}] <{NICK}> "
```

## caveats

Doesn't work and not possible because Microsoft API limitation:
- Messages edited in other bridges also edited in MS teams
- Sending HTML/codeblock/emoji messages to Microsoft Teams (they will not be rendered as such)
- Sending messages with attachments and images is not supported.

See https://github.com/42wim/matterbridge/pull/967
