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
