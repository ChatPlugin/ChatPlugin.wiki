> **Warning:** this page is outdated; it will be updated as soon as possible.

When multi instance mode is enabled, ChatPlugin uses the integrated BungeeCord plugin messaging system to comunicate with the proxy and other servers under the network. This feature also works on Velocity, which supports the system natively. If you don't know what plugin messages are, read [this article](https://www.spigotmc.org/wiki/bukkit-bungee-plugin-messaging-channel) on SpigotMC.

The plugin makes use of five channels:
- `chatplugin:sync` - used to synchronize data between servers (punishments, GUIs, IP lookups...)
- `chatplugin:conn` - handles players' connections (kicks, bans, server switches...)
- `chatplugin:chat` - used to send chat messages through the proxy (broadcast, staff chat...)
- `chatplugin:misc` - contains other stuff like vanish plugin messages
- `minecraft:brand` - used to send F3 server names messages, nothing more

Here you can find some tables that show all available ChatPlugin packets for each channel and an example of how to send one to the proxy.

## `chatplugin:sync` channel

### `PlayerBan`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|UUID|punished player's UUID
String|name|punished player's name
String|IP address|punished player's last IP address
String|staffer|who punished the player
String|reason|ban's reason; empty for default reason
String|type|ban's type (`ACCOUNT` or `IP`)
long|duration|ban's duration, in milliseconds
boolean|global|whether the ban is global
boolean|silent|whether the ban is silent

### `PlayerUnban`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|UUID|punished player's UUID
String|name|punished player's name
String|who unbanned|who unbanned the player

### `PlayerUnbanIP`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|IP address|punished player's IP address
String|who unbanned|who unbanned the player

### `AddBanwaveEntry`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|player's UUID|punished player's UUID
String|player's name|punished player's name
String|IP address|punished player's IP address
String|staffer|who unbanned the player
String|reason|ban's reason; empty for default reason
String|ban type|ban's type (`ACCOUNT` or `IP`)
long|duration|ban's duration, in milliseconds
boolean|global|whether the ban is global
boolean|silent|whether the ban is silent
boolean|insert into database|Whether this ban should be registered

### `RemoveBanwaveEntry`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|player's UUID|punished player's UUID
String|player's name|punished player's name
String|IP address|punished player's IP address
String|removed|

### `PlayerWarning`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|player's UUID|punished player's UUID
String|player's name|punished player's name
String|staffer|who punished the player
String|reason|warning's reason; empty for default reason
long|duration|warning's duration, in milliseconds
boolean|global|whether the warning is global
boolean|silent|whether the warning is silent

### `PlayerRemoveWarning`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|player's UUID|punished player's UUID
String|player's name|punished player's name
String|who unwarned|who unwarned the player

### `PlayerClearWarnings`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|player's UUID|punished player's UUID
String|player's name|punished player's name
String|who unwarned|who unwarned the player

### `PlayerWarningPunish`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
int|warning ID|warning's ID

### `PlayerKick`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|player's UUID|punished player's UUID
String|player's name|punished player's name
String|IP address|punished player's IP address
String|staffer|who punished the player
String|reason|kick's reason; empty for default reason
String|lobby server name|lobby server's name
String|kick type (`KICK` or `CHAT`)|kick's type
boolean|silent|whether the kick is silent

### `PlayerMute`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|player's UUID|punished player's UUID
String|player's name|punished player's name
String|staffer|who punished the player
String|reason|mute's reason; empty for default reason
long|duration|mute's duration, in milliseconds
boolean|global|whether the mute is global
boolean|silent|whether the mute is silent

### `PlayerUnmute`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|player's UUID|punished player's UUID
String|player's name|punished player's name
String|who unmuted|who unmuted the player

### `PlayerViolation`
Type|Argument|Description
-|-|-
String|operation type|
String|server ID|current server's ID
String|anticheat used|
String|player's UUID|punished player's UUID
String|player's name|punished player's name
String|player's version|
int|player's version's protocol|
int|player's ping|
double|server's TPS|
String|anticheat's component|
int|violations amount|

### `IPLookupRequest`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|IP address|player's IP address

### `IPLookupResponse`
Type|Argument|Description
-|-|-
String|server ID|current server's ID
String|IP address|player's IP address
String|lookup's ISP|
String|JSON representation|

### `GUIRefresh` TODO: improve packet structure and create GUIs page
Type|Argument|Description
-|-|-
String|GUI type|
String|(optional) player|

### `ServersInfo`
Type|Argument|Description
-|-|-
int|servers under the proxy|
String|1st server's ID|
int|1st server's online players|
String|2nd server's ID|
int|2nd server's online players|

## `chatplugin:conn` channel

### `PlayerJoinServer`
Type|Argument|Description
-|-|-


### `PlayerQuitServer`
Type|Argument|Description
-|-|-


### `PlayerSwitchServer`
Type|Argument|Description
-|-|-


### `PlayerJoinAllowed`
Type|Argument|Description
-|-|-

### `PlayerDisconnect`
Type|Argument|Description
-|-|-

### `PlayerPreDisconnect`
Type|Argument|Description
-|-|-

### `SilentJoinServer`
Type|Argument|Description
-|-|-

