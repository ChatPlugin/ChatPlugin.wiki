> **Warning:** this page is outdated; it will be updated as soon as possible.

## Bans
One of the top features of ChatPlugin is its ban system. It supports synchronization between Spigot instances under the same proxy and can be customized to suit everyone's needs. By default this module is enabled and its settings can be set through the config.yml file by editing the `ban` section:
```yaml
ban:
  enabled: true
  default-global: false # global bans by default
  reason-required: true
  allow-ban-not-stored-players: false # (in database)
  allow-ban-offline: true
  allow-banip-offline: false
  lobby-server-name: lobby # read below
  banwave: # see docs below for info
    enabled: false
    announce: true
    timeout: 6h
    delay-ms: 100
    if-reason-starts-with:
    - '[Matrix]'
    - '[Vulcan]'
    commands:
      start: []
      end: []
```
There are some settings that can be customized and they are server-indipendent (except the `banwave` section; read below), so if you are running a multi instance setup you can choose different settings for every Spigot server under the proxy.
\
The majority of them are pretty simple, the only one which requires a bit of explanation is the `ban.lobby-server-name` parameter, which should be set to your lobby/hub's server ID set in your proxy's config at the `servers` section.

## Banwaves
ChatPlugin supports automatic banwaves natively. A banwave is an event that bans all the players flagged in a certain amount of time by the anticheat. A banwave should occur multiple times per day, depending on the server's size and its number of players. This feature will not ban a cheater instantly, thus the player will be able to cheat longer, but when the ban will occur (s)he will not know what cheat made the anticheat flag him/her and will not be able to set the cheats' settings in order to be not banned the next time; keep reading for a practical example.

Analyze the following situation on a server with banwave mode disabled.
\
BruhPuntoExe joins the server and starts using killaura set to 10 CPS. The anticheat does not flag him so he increases the value to 15 CPS. He gets instantly banned for 7 days by the AC. After 7 days he comes back and starts using killaura again, but this time he sets it to 13 CPS, so that the anticheat will not flag him, because he knows that if he doesn't exceed 15 CPS nothing will happen.

Now analyze the same situation on a server with banwave mode enabled.
\
BruhPuntoExe joins the server and starts using killaura set to 10 CPS. The anticheat does not flag him so he increases the value to 15 CPS. Nothing happens and he continues cheating for some minutes, and also enables some movement/speed hacks. He thinks that he will not get banned, because nothing happened yet, but soon the following message appears in the chat:


![](https://i.imgur.com/7xQOvzp.png)
\
His ban has been processed when he increased its CPS to 15, but nothing seemed to be happened, so he continued cheating and trying other cheats. Now not only he is confused about why he got banned late, but he isn't even able to tell which cheat made the AC flag him, so the next time he will not know what and how his cheats' values need to be set in order to bypass the anticheat.

### Setup
This feature is disabled by default: to enable it, edit `ban.banwave.enabled` in your config.yml. Note that if you are running a multiple instance setup you have to enable it only in the proxy, which handles the punishments. The config should look like this:
```yaml
ban:
  banwave:
    enabled: true
    announce: true
    timeout: 6h # time between banwaves
    delay-ms: 100 # time between each ban
    reasons-start-with: # read below
    - '[Matrix]'
    - '[Vulcan]'
    commands:
      start: [] # executed on banwave start
      end: [] # executed on banwave end
```
As you can see there are some options that can be configured, like the time between different banwaves and the delay (in milliseconds) to wait after every ban. You can configure this one as you want, but do not set it to too low values if using a multi instance setup because the server could kick some players for too many packets (online players are used to send packets from the Spigot instance to the proxy) and avoid too high values too, as the banwave could take too long and never complete.

At `ban.banwave.if-reason-starts-with` you can set what characters a ban's reason has to start with to be queued for the next banwave instead of being executed immediately. For example, every automatic Matrix's ban's reason starts with [Matrix] and will be put in queue. This list of strings ignores case and colored/formatted text: for example "&8[&f&lAnti&b&lCheat&8]" is considered equal to "[anticheat]".

At `ban.banwave.commands` you can specify what commands should be executed when a banwave is executed. In the `end` commands list you can use the placeholder `{banned}`, which indicates the amount of banned players during this banwave.
\
Note that these commands will be executed by the current server's console, so if you are using a multi instance setup they will be executed by the proxy's console.

## Placeholders
There are some special placeholders that can be used in ban messages:
- `id`: actual ban's ID
- `player`: punished player's name
- `player_uuid`: punished player's UUID
- `ip_address`: punished player's last IP address
- `staffer`: who banned the player
- `who_unbanned`: who unbanned the player, may be "N/A"
- `reason`: ban's reason
- `server`: ban's origin server
- `date`: ban's date \*
- `unban_date` unban's date, may be "N/A" \*
- `expiration`: ban's expiration (ex. "2 hours, 26 minutes")
- `remaining_time`: ban's remaining time
- `type`: ban's type \*
- `active`: whether the ban is active \*
- `global`: whether the ban is global \*
- `silent`: whether the ban is silent \*

You can use all of them in banwave messages too, except the `id` and the `remaining_time` ones, because entries obtain these two attributes when they get processed and become "real" bans. Also, needless to say, you cannot use `who_unbanned` and `unban_date`.

\* These messages' format can be customized via the player's language's messages file at the `ban` section.