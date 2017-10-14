> Hey! This page is **far** from complete so if you need help, [join the discord](https://rixa.io/invite) or use the `help` command.

&nbsp;

**Table of Contents**
- [Notes](https://github.com/Rixa/Bot/wiki/Commands-&-Config#notes)
- [General Commands](https://github.com/Rixa/Bot/wiki/Commands-&-Config#general)
- [Moderation Commands](https://github.com/Rixa/Bot/wiki/Commands-&-Config#moderation)
- [Configuration Commands](https://github.com/Rixa/Bot/wiki/Commands-&-Config#configuration)
- [Role Permissions](https://github.com/Rixa/Bot/wiki/Commands-&-Config#permissions)

&nbsp;

### [Notes](#notes)
Here's a few things to keep in mind when entering commands:
- Commands listed here are listed as `<required input>` `[optional input]`.
- You must precede your command with the server-specific prefix, i.e. `/` `?` `.`. Use the `@Rixa prefix` command to find your server's prefix.
- Commands that include a role or member can be entered with or without mentioning them, i.e. `@DiscoveryOV` or `DiscoveryOV`.

&nbsp;


### [General](#general)
| Command  | Description | Usage |
| ------------- | ------------- | ------------- |
| youtube | Search Youtube for a music video  | `youtube` |
| serverinfo | Display info about the server | `serverinfo` |
| ud, urbandictionary | Search UD for a definition | `ud <search term>` |
| ping | Check your response time to the server | `ping` |
| help | Have Rixa DM you a list of commands | `help` |
| leaderboard | If levels are enabled, show the server leaderboard | `leaderboard` |
| rank | If levels are enabled, display your rank and level on the server | `rank` |
| info | View info about Rixa | `info` |
| color | View a HEX/RGB color | `color <hex\|RGB>` |

&nbsp;

### [Moderation](#Moderation)
| Command  | Description | Usage |
| ------------- | ------------- | ------------- |
| toggleraidmode | Server getting spammed? Turn on RaidMode to disable the chat | `toggleraidmode` |
| kick | Kick a member from the server | `kick <member>` |
| ban | Ban a member from the server | `ban <member>` |
| addrole, ars | Add a role to a member or list of members | `addrole <member1> [member2] <role>` |
| removerole, rr | Remove a role from a member or list of members | `removerole <member1> [member2] <role>` |
| purge | Purge a members messages | `purge <member> [# of messages]` |
| mute | Mute a member | `mute <member>` |
| pm | [CURRENTLY DISABLED] ~PM a message to all members of the server~ | `pm <message>` |

> See [permissions](https://github.com/Rixa/Bot/wiki/Commands-&-Config#permissions) to restrict or allow access to certain commands

&nbsp;

### [Configuration](#Configuration)
| Command  | Description | Usage |
| ------------- | ------------- | ------------- |
| greetings | Set the welcome channel | `config set greetings <channel ID>` |
| farewell | Set the farewell channel | `config set farewell <channel ID>` |
| joinMessage | Set the message sent to the welcome channel when a member joins the server (view below for variables) | `config joinMessage <message>` |
| quitMessage | Set the message sent to the welcome channel when a member leaves the server (view below for variables) | `config quitMessage <message>` |
| description | Set server description shown in `serverinfo` and on the website | `config description <description>` |

&nbsp;

### [Permissions](#permissions)
To add or remove a permission to a role or member, use one of the respective permissions: `config [addPerm|removePerm] <role|member> <permission-to-edit>`

| Permission | Description |
| ------------- | ------------- |
| `MUTE` | Controls use of the `mute` command |
| `ADD_ROLE` | Controls use of `addrole` |
| `REMOVE_ROLE` | Controls use of `removerole` |
| `CLEAR_CHAT` | Controls use of `clear` |
| `ACCESS_CONFIG` | Dangerous permission to grant, allow full Rixa config access |
| `PM_MESSAGE` | Controls access to `pm` |
| `KICK_MEMBER` | Controls access to `kick` |
| `BAN_MEMBER` | Controls access to `ban` |
| `BATCH_MOVE` | Controls access to `batchmove` |
| `TOGGLE_RAIDMODE` | Controls access to `toggleraidmode` |