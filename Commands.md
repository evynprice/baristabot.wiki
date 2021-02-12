## Guide
( ) Refers an optional argument

[ ] Refers to a required argument

## Info commands

| Command | Description | Aliases | Usage | Example |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| Commands | Provides a list of bot commands | commands, cmds | b.commands | `b.commands` |
| Help  | Provides information about the bot | info, information | b.help | `b.help` |
| Invite | Provides the bot invite link | n/a | b.invite | `b.invite` |
| Ping | Provides the current bot ping | n/a | b.ping | `b.ping` |
| ServerInfo | Provides information about the current server | server, guild, guildinfo | b.serverinfo | `b.serverinfo` | 
| Stats | Provides technical information on the bot process | statistics, performance | b.stats | `b.stats` | 
| Support | Provides a link to the community Discord server | n/a | b.invite | `b.invite` | 
| Usage | Provides the proper usage of a specific command | n/a | b.usage [command] | `b.usage ping` |
| UserInfo | Provides information about you or a specific command | user | b.userinfo [userId/userMention] | `b.userinfo @TheTechnicalFox#0056` |

## Fun Commands
| Command | Description | Aliases | Usage | Example |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| Say | Says the provided content and deletes the original message | speak | b.say [content] | `b.say hello there` |

## Moderation Commands
| Command | Description | Aliases | Usage | Example |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| Ban | Bans the provided user and deletes messages sent by user based on days. Optionally add reason | n/a | b.ban [userMention/UserId] (delDays 0-7) (reason) | `b.ban @TheTechnicalFox#0056 5 spam` `b.ban @TheTechnicalFox#0056` |
| Kick | Kicks the provided user with an optional reason | n/a | b.kick [userMention/userId] (reason) | `b.kick @TheTechnicalFox#0056 advertising` |