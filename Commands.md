# Preamble
This page contains information about every command available, its description, permissions, etc. Here are some syntax rules:
- when a command's argument is enclosed in `<>`, it must be specified to make the command work
- when a command's argument is enclosed in `[]`, it is optional and can be omitted
- when a command's argument contains `|` (example: `<player|IP address>`), it means that you have to specify one of the options available
- for commands that require you to specify a period of time, refer to the [Syntax/Timestamps](/ChatPlugin/ChatPlugin/wiki/Syntax#timestamps) page to find out the timestamps specifiable

Make sure to read any <sup><abbr title="Important note">[?]</abbr></sup> notes which may be found throughout the tables.

# Server commands
The following commands are executable on the server implementations (Bukkit, Sponge) of ChatPlugin.

## Main
<details><summary>Table</summary>

Command|Aliases|Description|Arguments|Permission(s)|Free version
-|-|-|-|:-:|:-:
`/chatplugin`|`chatpl`, `cp`|Main command.||`chatplugin.commands.chatplugin`|✔
`/chatplugin help [category]`|`?`|Display the help menu.|<ol start="2"><li>`[category]`: category of commands<sup><abbr title="Available categories: user, punishments, guis, admin, vanish, misc.">[?]</abbr></sup></li></ol>|`chatplugin.commands.help`<br>`chatplugin.commands.help.user`<br>`chatplugin.commands.help.admin`|✔
`/chatplugin info`|`information`, `contact`, `contacts`, `support`|Display info about the plugin.||`chatplugin.commands.info`|✔
`/chatplugin version`|`ver`, `build`|Display info about ChatPlugin's version.||`chatplugin.commands.version`|✔
`/chatplugin language <language>`|`languages`, `lang`, `langs`, `locale`|Change your currently displayed language.|<ol start="2"><li>`<language>`: new language's ID</li></ol>|`chatplugin.commands.language`<br>`chatplugin.commands.language`<br>`.cooldown-bypass`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|✔
`/chatplugin reload`|`rl`, `restart`, `reboot`|Reload ChatPlugin.||`chatplugin.commands.reload`|✔
`/chatplugin status [-chat]`|`overview`, `server`|Display the server's current status.|<ol start="2"><li>`[-c]`: print the status instead of opening its GUI<sup><abbr title="Alias(es): -chat">[?]</abbr></sup></li></ol>|`chatplugin.commands.status`|✔
`/chatplugin debug [manager\|-file]`|`verbose`|Toggle debug mode or print info about a manager.|<ol start="2"><li>`[manager\|-f]`: manager's name or `-f` to debug to file.<sup><abbr title="Alias(es): -file">[?]</abbr></sup></li></ol>|`chatplugin.commands.debug`|✔
</details>

## User
<details><summary>Table</summary>

Command|Aliases|Description|Arguments|Permission(s)|Free version
-|-|-|-|:-:|:-:
`/language <language>`|`languages`, `lang`, `langs`, `locale`|Change your currently displayed language.|<ol><li>`<language>`: new language's ID</li></ol>|`chatplugin.commands.language`|✔<sup><abbr title="This command is only available in the free version.">[?]</abbr></sup>
`/language`|`languages`, `lang`, `langs`, `locale`|Open the Languages GUI.||`chatplugin.commands.language`|❌<sup><abbr title="This command is only available in the premium version.">[?]</abbr></sup>
`/whisper <player> <message>`|`message`, `msg`, `tell`, `w`, `dm`|Send a private message to another player.|<ol><li>`<player>`: message's recipient</li><li>`<message>`: message to send</li></ol>|`chatplugin.commands.whisper`<br>`chatplugin.commands.whisper`<br>`.console`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup> to whisper to the console<br>`chatplugin.commands.vanish` to whisper to vanished players|✔
`/reply <message>`|`r`|Reply to a private message.|<ol><li>`<message>`: message to send</li></ol>|`chatplugin.commands.reply`<br>`chatplugin.commands.vanish` to reply to vanished players|✔
`/ignore`|`avoid`|Manage ignored players.||`chatplugin.commands.ignore`|✔
`/ignore add <player>`|`a`|Ignore a player.|<ol start="2"><li>`<player>`: player to ignore</li></ol>|`chatplugin.commands.ignore.add`<br>`chatplugin.commands.ignore.add`<br>`.bypass`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup> to prevent others from ignoring you|✔
`/ignore remove <player>`|`r`|Unignore a player.|<ol start="2"><li>`<player>`: player to unignore</li></ol>|`chatplugin.commands.ignore.remove`|✔
`/ignore clear`|`c`|Clear your ignored players.||`chatplugin.commands.ignore.clear`|✔
`/ignore list [player]`|`ls`, `l`|List yours or another player's ignored players.|<ol start="2"><li>`[player]`: player to check</li></ol>|`chatplugin.commands.ignore.list`<br>`chatplugin.commands.ignore.list`<br>`.others`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|✔
`/ping [player]`|`pong`, `latency`|Show yours or another player's latency in ms.|<ol><li>`[player]`: player to check</li></ol>|`chatplugin.commands.ping`<br>`chatplugin.commands.ping.others`|✔
`/rankinfo <player>`|`rinfo`, `rank`|Display info about a player's rank.|<ol><li>`<player>`: player to check</li></ol>|`chatplugin.commands.rankinfo`|✔
`/playerlist [rank]`|`plist`, `list`, `online`|Display the online players' list.|<ol><li>`[rank]`: rank to check</li></ol>|`chatplugin.commands.playerlist`<br>`chatplugin.commands.vanish` to show vanished players</li></ul>|✔
`/bossbar [player]`|`bbar`, `bb`|Toggle the bossbar's visibility.|<ol><li>`[player]`: target player</li></ol>|`chatplugin.commands.bossbar`<br>`chatplugin.commands.bossbar`<br>`.others`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|❌
`/scoreboard [player]`|`sboard`, `sb`|Toggle the scoreboard's visibility.|<ol><li>`[player]`: target player</li></ol>|`chatplugin.commands.scoreboard`<br>`chatplugin.commands.scoreboard`<br>`.others`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|❌
</details>

## Admin
<details><summary>Table</summary>

Command|Aliases|Description|Arguments|Permission(s)|Free version
-|-|-|-|:-:|:-:
`/staffchat [message]`|`schat`, `sc`|Very handy cross-server Staff chat.|<ol><li>`[message]`: message to send (may contain spaces)</li></ul>|`chatplugin.commands.staffchat`|✔
`/socialspy`|`chatspy`, `ss`|Spy other players' private messages||`chatplugin.commands.socialspy`|✔
`/iplookup <player`<br>`\|IP address>`|`lookup`, `geolocate`, `ipl`|Perform a lookup of an IP address|<ol><li>`<player\|IP address>`: player or IP address to check</li></ol>|`chatplugin.commands.iplookup`|✔
`/lastseen <player>`|`seen`, `lastlogout`, `ls`|Check when a player was last seen.|<ol><li>`<player>`: player to check|`chatplugin.commands.lastseen`|✔
`/clearchat`|`clc`|Clear chat to hide last messages.||`chatplugin.commands.clearchat`<br>`chatplugin.commands.clearchat`<br>`.bypass`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|✔
`/muteall`|`togglechat`, `ma`|Toggle chat for non Staff members.||`chatplugin.commands.muteall`|✔
`/chatlog <player> <time> [page] [text] [-private`<br>`messages]`|`chlog`, `clog`, `cl`|Look up messages containing certain text.|<ol><li>`<player>`: player to check</li><li>`<time>`: messages' maximum age</li><li>`[page]`: page displayed in chat</li><li>`[text]`: text to search (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-pm]`: print only private messages<sup><abbr title="Alias(es): -privatemessages">[?]</abbr></sup></li></ul>|`chatplugin.commands.chatlog`|❌
`/accountcheck <player> [max time played] [-iplookup]`|`alts`, `mac`|Check a player's alt accounts.|<ol><li>`<player>`: player to check</li><li>`[max time played]`: max time allowed to be considered reliable for a comparison</li></ol> Additional flag(s): <ul><li>`[-il]`: compare every IP address' lookup<sup><abbr title="Alias(es): -iplookup">[?]</abbr></sup></li></ul>|`chatplugin.commands`<br>`.accountcheck`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|❌
</details>

## Punishments
None of the following commands are available in the free version.

<details><summary>Table</summary>

Command|Aliases|Description|Arguments|Permission(s)
-|-|-|-|:-:
`/ban <player> [reason] [-silent] [-type]`|`permban`, `pban`|Permanently ban a player.|<ol><li>`<player>`: player to ban</li><li>`[reason]`: ban's reason (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-t]`: alternate ban scope<sup><abbr title="Alias(es): -type">[?]</abbr></sup></li></ul>|`chatplugin.commands.ban`<br>`chatplugin.commands.ban.not-stored-players`<br>`chatplugin.commands.ban.offline`<br>`chatplugin.notify.ban`<br>`chatplugin.notify.ban.silent`
`/tempban <player> <duration> [reason] [-silent] [-type]`|`tban`|Temporarily ban a player.|<ol><li>`<player>`: player to ban</li><li>`<duration>`: ban's [duration](https://github.com/ChatPlugin/ChatPlugin/wiki/Syntax#timestamps)</li><li>`[reason]`: ban's reason (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-t]`: alternate ban scope<sup><abbr title="Alias(es): -type">[?]</abbr></sup></li></ul>|`chatplugin.commands.tempban`<br>`chatplugin.commands.tempban.not-stored-players`<br>`chatplugin.commands.tempban.offline`<br>`chatplugin.notify.ban`<br>`chatplugin.notify.ban.silent`<br>+ Staff members' ranks may have max `/tempban` durations
`/banip <player\|IP address> [reason] [-silent] [-type]`|`permbanip`, `pbanip`|Permanently ban a player or a IP address.|<ol><li>`<player\|IP address>`: player or IP address to ban</li><li>`[reason]`: ban's reason (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-t]`: alternate ban scope<sup><abbr title="Alias(es): -type">[?]</abbr></sup></li></ul>|`chatplugin.commands.banip`<br>`chatplugin.commands.banip.not-stored-ips`<br>`chatplugin.commands.banip.offline`<br>`chatplugin.notify.banip`<br>`chatplugin.notify.banip.silent`
`/tempbanip <player\|IP address> <duration> [reason] [-silent] [-type]`|`tbanip`|Temporarily ban a player or an IP address.|<ol><li>`<player\|IP address>`: player or IP address to ban</li><li>`<duration>`: ban's [duration](https://github.com/ChatPlugin/ChatPlugin/wiki/Syntax#timestamps)</li><li>`[reason]`: ban's reason (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-t]`: alternate ban scope<sup><abbr title="Alias(es): -type">[?]</abbr></sup></li></ul>|`chatplugin.commands.tempbanip`<br>`chatplugin.commands.tempbanip.not-stored-ips`<br>`chatplugin.commands.tempbanip.offline`<br>`chatplugin.notify.banip`<br>`chatplugin.notify.banip.silent`<br>+ Staff members' ranks may have max `/tempbanip` durations
`/unban <ID\|player> [server]`|`pardon`, `rmban`|Unban a previously banned player.|<ol><li>`<ID\|player>`: ban's ID or player to unban</li><li>`[server]`: ban's origin server, blank if global</li></ol>|`chatplugin.commands.unban`<br>`chatplugin.notify.ban`<br>`chatplugin.notify.ban.silent`<br>`chatplugin.notify.banip`<br>`chatplugin.notify.banip.silent`
`/unbanip <player\|IP address> [server]`|`pardonip`, `rmbanip`|Unban a previously banned player or IP address.|<ol><li>`<player\|IP address>`: player or IP address to unban</li><li>`[server]`: ban's origin server, blank if global</li></ol>|`chatplugin.commands.unbanip`<br>`chatplugin.notify.banip`<br>`chatplugin.notify.banip.silent`
`/baninfo <ID>`|`checkban`, `banipinfo`, `checkbanip`|Check a ban by its ID.|<ol><li>`<ID>`: ban's ID</li></ol>|`chatplugin.commands.baninfo`
`/addbanwaveentry <player> <duration> [reason] [-silent] [-type]`|`addbwentry`|Add an entry to the next banwave.|<ol><li>`<player>`: player to ban</li><li>`<duration>`: ban's [duration](https://github.com/ChatPlugin/ChatPlugin/wiki/Syntax#timestamps)</li><li>`[reason]`: ban's reason (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-t]`: alternate ban scope<sup><abbr title="Alias(es): -type">[?]</abbr></sup></li></ul>|`chatplugin.commands.addbanwaveentry`<br>`chatplugin.commands.tempban.not-stored-players`<br>`chatplugin.commands.tempban.offline`<br>`chatplugin.notify.ban`<br>`chatplugin.notify.ban.silent`<br>`chatplugin.commands.tempban` to prevent others from banning you
`/addbanwaveipentry <player\|IP address> <duration> [reason] [-silent] [-type]`|`addbwipentry`|Add an IP entry to the next banwave.|<ol><li>`<player\|IP address>`: player or IP address to ban</li><li>`<duration>`: ban's [duration](https://github.com/ChatPlugin/ChatPlugin/wiki/Syntax#timestamps)</li><li>`[reason]`: ban's reason (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-t]`: alternate ban scope<sup><abbr title="Alias(es): -type">[?]</abbr></sup></li></ul>|`chatplugin.commands.addbanwaveipentry`<br>`chatplugin.commands.tempbanip.not-stored-players` `chatplugin.commands.tempbanip.offline`<br>`chatplugin.notify.banip`<br>`chatplugin.notify.banip.silent`<br>`chatplugin.commands.tempbanip` to prevent others from banning you
`/removebanwaveentry <player> [server]`|`rmbwentry`|Remove an entry not yet executed.|<ol><li>`<player>`: player to remove</li><li>`[server]`: entry's origin server, blank if global</li></ol>|`chatplugin.commands.removebanwaveentry`<br>`chatplugin.notify.ban`<br>`chatplugin.notify.ban.silent`
`/removebanwaveipentry <player\|IP address> [server]`|`rmbwipentry`|Remove an entry not yet executed.|<ol><li>`<player\|IP address>`: player or IP address to remove</li><li>`[server]`: entry's origin server, blank if global</li></ol>|`chatplugin.commands.removebanwaveipentry`<br>`chatplugin.notify.banip`<br>`chatplugin.notify.banip.silent`
`/warning <player> [reason] [-silent] [-type]`|`warn`|Warn a player.|<ol><li>`<player>`: player to warn</li><li>`[reason]`: warning's reason (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-t]`: alternate warning scope<sup><abbr title="Alias(es): -type">[?]</abbr></sup></li></ul>|`chatplugin.commands.warning`<br>`chatplugin.commands.warning.not-stored-players`<br>`chatplugin.commands.warning.offline`<br>`chatplugin.notify.warning`<br>`chatplugin.notify.warning.silent`
`/unwarn <ID>`|`rmwarning`, `rmw`|Unwarn a previously warned player.|<ol><li>`<ID>`: warning's ID</li></ol>|`chatplugin.commands.unwarn`<br>`chatplugin.notify.warning`<br>`chatplugin.notify.warning.silent`
`/removelastwarning <player> [server]`|`rmlw`|Remove a player's last warning.|<ol><li>`<player>`: player to unwarn</li><li>`[server]`: warning's origin server, blank if global</li></ol>|`chatplugin.commands.removelastwarning`<br>`chatplugin.notify.warning`<br>`chatplugin.notify.warning.silent`
`/clearwarnings <player>`|`clw`|Clear a player's warnings.|<ol><li>`<player>`: player to unwarn</li></ol>|`chatplugin.commands.clearwarnings`<br>`chatplugin.notify.warning`<br>`chatplugin.notify.warning.silent`
`/warninginfo <ID>`|`checkwarning`|Check a warning by its ID.|<ol><li>`<ID>`: warning's ID</li></ol>|`chatplugin.commands.warninginfo`
`/kick <player> [reason] [-silent] [-type]`|`disconnect`|Disconnect a player from the server.|<ol><li>`<player>`: player to kick</li><li>`[reason]`: kick's reason (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-t]`: alternate kick type<sup><abbr title="Alias(es): -type">[?]</abbr></sup></li></ul>|`chatplugin.commands.kick`<br>`chatplugin.notify.kick`
`/kickinfo <ID>`|`checkkick`|Check a kick by its ID.|<ol><li>`<ID>`: kick's ID</li></ol>|`chatplugin.commands.kickinfo`
`/fakekick <player> [-chat]`|`fkick`, `fk`|Kick using a random error as reason. ¯\\\_(ツ)_/¯|<ol><li>`<player>`: player to kick</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-c]`: connect to lobby and send kick reason in chat<sup><abbr title="Alias(es): -chat">[?]</abbr></sup></li></ul>|`chatplugin.commands.fakekick`<br>`chatplugin.commands.kick` to prevent others from kicking you
`/mute <player> <duration> [reason] [-silent] [-type]`|`tempmute`, `tmute`|Make a player unable to use the chat.|<ol><li>`<player>`: player to mute</li><li>`<duration>`: mute's [duration](https://github.com/ChatPlugin/ChatPlugin/wiki/Syntax#timestamps)</li><li>`[reason]`: mute's reason (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-t]`: alternate mute scope<sup><abbr title="Alias(es): -type">[?]</abbr></sup></li></ul>|`chatplugin.commands.mute`<br>`chatplugin.commands.mute.not-stored-players`<br>`chatplugin.commands.mute.offline`<br>`chatplugin.notify.mute`<br>`chatplugin.notify.mute.silent`<br>+ Staff members' ranks may have max `/mute` durations
`/permmute <player> [reason] [-silent] [-type]`|`pmute`|Permanently mute a player.|<ol><li>`<player>`: player to mute</li><li>`[reason]`: mute's reason (may contain spaces)</li></ol> Additional flag(s): <ul><li>`[-s]`: only the Staff will be notified<sup><abbr title="Alias(es): -silent">[?]</abbr></sup></li><li>`[-t]`: alternate mute scope<sup><abbr title="Alias(es): -type">[?]</abbr></sup></li></ul>|`chatplugin.commands.permmute`<br>`chatplugin.commands.permmute.not-stored-players`<br>`chatplugin.commands.permmute.offline`<br>`chatplugin.notify.mute`<br>`chatplugin.notify.mute.silent`
`/unmute <ID\|player> [server]`|`rmmute`|Unmute a previously muted player.|<ol><li>`<ID\|player>`: mute's ID or player to unmute</li><li>`[server]`: mute's origin server, blank if global</li></ol>|`chatplugin.commands.unmute`<br>`chatplugin.notify.mute`<br>`chatplugin.notify.mute.silent`
`/muteinfo <ID>`|`checkmute`|Check a mute by its ID.|<ol><li>`<ID>`: mute's ID</li></ol>|`chatplugin.commands.muteinfo`
</details>

## GUIs
None of the following commands are available in the free version.

<details><summary>Table</summary>

Command|Aliases|Description|Arguments|Permission
-|-|-|-|:-:
`/gui <open\|refresh>`|`customgui`|Command to interact with GUIs.||`chatplugin.commands.gui`
`/gui open <ID> [player] [page] [-openactions]`|`show`, `o`|Open GUI command.|<ol start="2"><li>`<ID>`: GUI's ID</li><li>`[player]`: target player</li><li>`[page]`: GUI's page</li></ol> Additional flag(s): <ul><li>`[-oa]`: whether to perform open actions<sup><abbr title="Alias(es): -openactions; open actions consist of playing a sound and sending a message.">[?]</abbr></sup></li></ul>|`chatplugin.commands.gui.open`
`/gui refresh <ID>`|`reload`, `r`|Refresh a player's open GUI.|<ol start="2"><li>`<ID>`: GUI's ID</li></ol>|`chatplugin.commands.gui.refresh`
`/banlist [-ids]`|`blist`, `bl`, `bans`|Open the Banlist GUI or show bans' IDs.|<ol><li>`[-i]`: print the bans instead of opening their GUI<sup><abbr title="Alias(es): -ids">[?]</abbr></sup></li></ol>|`chatplugin.commands.banlist`
`/warnlist [-ids]`|`wlist`, `wl`, `warnings`|Open the Warnlist GUI or show warnings' IDs.|<ol><li>`[-i]`: print the warnings instead of opening their GUI<sup><abbr title="Alias(es): -ids">[?]</abbr></sup></li></ol>|`chatplugin.commands.warnlist`
`/mutelist [-ids]`|`mlist`, `ml`, `mutes`|Open the Mutelist GUI or show mutes' IDs.|<ol><li>`[-i]`: print the mutes instead of opening their GUI<sup><abbr title="Alias(es): -ids">[?]</abbr></sup></li></ol>|`chatplugin.commands.mutelist`
`/violations`|`viols`, `vls`|Display last players' violations.||`chatplugin.commands.violations`
`/playerinfo <player> [-chat]`|`pinfo`, `whois`, `pi`|Show detailed info about a player.|<ol><li>`<player>`: player to check</li></ol> Additional flag(s): <ul><li>`[-c]`: print the info instead of opening its GUI<sup><abbr title="Alias(es): -chat">[?]</abbr></sup></li></ol>|`chatplugin.commands.playerinfo`
`/playerpunishments <player> [-ids]`|`ppunishments`, `pps`|Show a player's punishments list.|<ol><li>`<player>`: player to check</li></ol> Additional flag(s): <ul><li>`[-c]`: print the punishments instead of opening their GUI<sup><abbr title="Alias(es): -chat">[?]</abbr></sup></li></ol>|`chatplugin.commands`<br>`.playerpunishments`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>
`/playerviolations <player>`|`pviolations`, `pvls`|Show a player's last violations.|<ol><li>`<player>`: player to check</li></ol>|`chatplugin.commands`<br>`.playerviolations`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>
</details>

## Vanish
<details><summary>Table</summary>

Command|Aliases|Description|Arguments|Permission(s)|Free version
-|-|-|-|:-:|:-:
`/vanish [player]`|`hide`, `fade`|Become invisible to non Staff members.|<ol><li>`[player]`: target player</li></ol>|`chatplugin.commands.vanish`<br>`chatplugin.commands.vanish.others`|✔
`/fakejoin`|`fjoin`, `fj`|Send fake join message and disable vanish.||`chatplugin.commands.fakejoin`|❌
`/fakequit`|`fquit`, `fq`|Send fake quit message and enable vanish.||`chatplugin.commands.fakequit`|❌
`/silentteleport`|`stp`|Silently teleport somewhere else.||`chatplugin.commands.silentteleport`|❌
`/silentteleport player <target>`|`p`|Silently teleport to another player.|<ol start="2"><li>`<target>`: target player</li></ol>|`chatplugin.commands.silentteleport`<br>`.player`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|❌
`/silentteleport server <target>`|`p`|Silently teleport to another server.|<ol start="2"><li>`<target>`: target server</li></ol>|`chatplugin.commands.silentteleport`<br>`.server`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|❌
</details>

## Misc
<details><summary>Table</summary>

Command|Aliases|Description|Arguments|Permission|Free version
-|-|-|-|:-:|:-:
`/tps`|`tickspersecond`, `ticks`, `lag`|Display the server's current ticks per second.||`chatplugin.commands.tps`|✔
`/ad`|`ads`, `sendad`|Command to interact with ads.||`chatplugin.commands.ad`|✔
`/ad send <player> <ID>`|`s`|Send a loaded ad to a player.|<ol start="2"><li>`<player>`: target player</li><li>`<ID>`: ad's ID</li></ol>|`chatplugin.commands`<br>`.ad.send`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|✔
`/ad list`|`ls`, `l`|Display the loaded ads' IDs.||`chatplugin.commands`<br>`.ad.list`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|✔
`/broadcast <message>`|`bcast`, `shout`, `local`, `bc`|Send a message to every online player.|<ol><li>`<message>`: message to send (may contain spaces)</li></ol>|`chatplugin.commands`<br>`.broadcast`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|✔
`/broadcastraw <message>`|`bcastraw`, `shoutraw`, `localraw`, `bcr`|Like /broadcast, but without the prefix.|<ol><li>`<message>`: message to send (may contain spaces)</li></ol>|`chatplugin.commands`<br>`.broadcastraw`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|✔
`/globalbroadcast <message>`|`bcastglobal`, `shoutglobal`, `global`, `gbc`|Like /broadcast, but cross-server.|<ol><li>`<message>`: message to send (may contain spaces)</li></ol>|`chatplugin.commands`<br>`.globalbroadcast`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|❌
`/discordmessage`|`discordmsg`, `dsmsg`|Send a message through the bot.||`chatplugin.commands`<br>`.discordmessage`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|❌
`/discordmessage plain <channel ID> <message>`|`p`|Send a plain message.|<ol start="2"><li>`<channel ID>`: channel's ID</li><li>`<message>`: message to send</li></ol>|`chatplugin.commands`<br>`.discordmessage.plain`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|❌
`/discordmessage embed <channel ID> <JSON>`|`json`, `e`|Send an embed message.|<ol start="2"><li>`<channel ID>`: channel's ID</li><li>`<JSON>`: embed message's JSON representation</li></ol>|`chatplugin.commands`<br>`.discordmessage.embed`<sup><abbr title="Warning: this permission spans across two lines to properly fit inside the table and contains a space in the middle. Careful when you paste it.">[?]</abbr></sup>|❌
</details>

# Proxy commands
The following commands are executable on the proxy implementations (BungeeCord, Velocity) of ChatPlugin. None of them are available in the free version.

<details><summary>Table</summary>

Command|Aliases|Description|Permission
-|-|-|:-:
`/chatpluginproxy`|`chatplproxy`, `cpp`|Main command.|`chatplugin.commands.chatpluginproxy`
`/chatpluginproxy help`|`?`|Display the help menu.|`chatplugin.commands.help`
`/chatpluginproxy info`|`information`, `contact`, `contacts`, `support`|Display info about the plugin on the proxy.|`chatplugin.commands.info`
`/chatpluginproxy version`|`ver`, `build`|Display info about ChatPlugin's version on the proxy.|`chatplugin.commands.version`
`/chatpluginproxy reload`|`rl`, `restart`, `reboot`|Reload ChatPlugin on the proxy.|`chatplugin.commands.reload`
`/chatpluginproxy status`|`overview`, `server`|Display the proxy's current status.|`chatplugin.commands.status`
`/chatpluginproxy debug`|`verbose`|Toggle debug mode on the proxy.|`chatplugin.commands.debug`
</details>