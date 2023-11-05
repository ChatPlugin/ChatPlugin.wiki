<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>chat.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">1.8+</td>
  </tr>
  <tr>
    <td>Free version</td>
    <td align="center">✔</td>
  </tr>
  <tr>
    <td>Proxy-configurable</td>
    <td align="center">❌</td>
  </tr>
</table>

This module is obviously one of the most important and it offers a complete solution to customize the server's chat. It is composed of several sub-modules.

<table>
  <tr>
    <td>
      <strong>Sub-modules</strong>
      <br>&emsp;<a href="#formatted-chat">Formatted chat</a>
      <br>&emsp;<a href="#antispam">Antispam</a>
      <br>&emsp;<a href="#player-ping">Player ping</a>
      <br>&emsp;<a href="#player-ping">Private messages</a>
      <br>&emsp;<a href="#player-ping">Player ignore</a>
      <br>&emsp;<a href="#hover-info">Hover info</a>
      <br>&emsp;<a href="#instant-emojis">Instant emojis</a>
      <br>&emsp;<a href="#staff-chat">Staff chat</a>
      <br>&emsp;<a href="#chat-log">Chat log</a>
    </td>
  </tr>
</table>

<details>
  <summary>Default configuration (<code>chat.yml</code> in Bukkit 1.9+)</summary>
  
  ```yaml
  chat:
    enabled: true
    format: '&7«&f{prefix}{tag_name_color}{player}{suffix}&7» &f{chat_color}'
    console-format: '&8{world} &7<{prefix}{tag_name_color}{player}{suffix}&7> &f{chat_color}'
    recognized-tlds:
    - com
    - net
    - org
    - io
    - me
    - edu
    - gov
    - int
    - info
    - pro
    - xyz
    - gg
    - us
    - eu
    - uk
    - de
    - fr
    - es
    - it
    - co.uk
    - jp
    - ru
    placeholder-types:
    - PLAYER
    formatted-chat:
      enabled: true
      send-anyway: true
    antispam:
      enabled: true
      prevention:
        urls:
          enabled: true
          allowed-domains:
          - megaproserver.com
          whitelist:
          - spigotmc.org/forums
        ips:
          enabled: true
          whitelist:
          - 127.0.0.1
      max-caps-length: 4
      max-caps-percent: 50
      seconds-between-msg: 2
      seconds-between-same-msg: 10
      words-blacklist:
      - fuck
      - dick
      - shit
      messages-whitelist:
      - hello
      - hey
      - ok
    player-ping:
      enabled: true
      color: '&b'
      sound:
        enabled: true
        id: ENTITY_EXPERIENCE_ORB_PICKUP
        volume: 1.0
        pitch: 1.0
    private-messages:
      enabled: true
      format:
        sent:
          chat: '&7«&8[&b✎&8] &fYou &e-> &f{recipient}&7» &f'
          terminal: '&7<&8[&b&lPM&8] &fYou &e-> &f{recipient}&7> &f'
        received:
          chat: '&7«&8[&b✎&8] &f{sender} &e-> &fYou&7» &f'
          terminal: '&7<&8[&b&lPM&8] &f{sender} &e-> &fYou&7> &f'
        socialspy:
          chat: '&7«&8[&4&lSS&8] &f{sender} &e-> &f{recipient}&7» &f'
          terminal: '&7<&8[&4&lSS&8] &f{sender} &e-> &f{recipient}&7> &f'
      sound:
        enabled: true
        id: ENTITY_EXPERIENCE_ORB_PICKUP
        volume: 1.0
        pitch: 1.0
      bypass-antispam-checks:
      - CAPS
      - FLOOD
      - SPAM
      - SWEAR
      socialspy-on-join-enabled: true
    player-ignore:
      enabled: true
    hover-info:
      enabled: true
      rank:
        enabled: true
      player:
        enabled: true
        click:
          action: SUGGEST_TEXT
          value: '/msg {player} '
        placeholder-types:
        - PLAYER
        - SERVER
        hovers:
          english: |-
            &ePlayer: &f{player}
            &eTime: &f{date_hour}
            &ePing: {ping_format} ms
            &d&oClick = send /msg
          italian: |-
            &eGiocatore: &f{player}
            &eOrario: &f{date_hour}
            &ePing: {ping_format} ms
            &d&oClick = invia /msg
      url:
        enabled: true
        default-https: true
        color: '&b&n'
        hovers:
          english: '&9[Click here to open the URL]'
          italian: '&9[Clicca qui per aprire l''URL]'
    instant-emojis:
      enabled: true
      values:
        copyright: ©
        registered: ®
        trademark: ™
        alpha: α
        beta: β
        gamma: γ
        euro: €
        pound: £
        yen: ¥
        infinity: ∞
        pi: π
        degree: °
        plus-minus: ±
        division: ÷
        caret: ^
    staff-chat:
      enabled: true
      format:
        player:
          chat: '&7«&8[&6&lSC&8] &f{tag_prefix}{tag_name_color}{player}{tag_suffix}&7» &f'
          terminal: '&8{server_display_name} &7<&8[&6&lSC&8] &f{tag_prefix}{tag_name_color}{player}{tag_suffix}&7> &f'
        console:
          chat: '&7«&8[&6&lSC&8] &8[&5&lC&8] &fConsole &4[***]&7» &f'
          terminal: '&8{server_display_name} &7<&8[&6&lSC&8] &8[&5&lC&8] &fConsole &4[***]&7> &f'
      placeholder-types:
      - PLAYER
      - SERVER
    log:
      enabled: true
      print-to-log-file: false
      messages-auto-cleaner-period: 120d
  ```
</details>

## Setup
The following snippet of code represents and explains the chat's configuration.

```yaml
chat:
  enabled: true # whether to enable or disable this module
  format: '&7«&f{prefix}{tag_name_color}{player}{suffix}&7» &f{chat_color}' # players' messages' format in chat
  console-format: '&8{world} &7<{prefix}{tag_name_color}{player}{suffix}&7> &f{chat_color}' # players' messages' format in console
  recognized-tlds: # read below
  - com
  - net
  - org
  - io
  - me
  - edu
  - gov
  - int
  - info
  - pro
  - xyz
  - gg
  - us
  - eu
  - uk
  - de
  - fr
  - es
  - it
  - co.uk
  - jp
  - ru
  placeholder-types: # read below
  - PLAYER
```

The `recognized-tlds` setting is used by the antispam and other modules to identify URLs sent by players. You can find a complete list [here](https://en.wikipedia.org/wiki/List_of_Internet_top-level_domains).

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

# Formatted chat
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>chat.formatted-chat</code> in <code>chat.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">1.8+</td>
  </tr>
  <tr>
    <td>Free version</td>
    <td align="center">✔</td>
  </tr>
  <tr>
    <td>Proxy-configurable</td>
    <td align="center">❌</td>
  </tr>
</table>

This module allows players who have the `chatplugin.formatted-chat` permission to write formatted and colored messages in the chat.

## Setup
The following snippet of code represents and explains the formatted chat's configuration.

```yaml
chat:
  # ...chat's settings...
  formatted-chat:
    enabled: true # whether to enable or disable this module
    send-anyway: true # read below
  # ...antispam's settings...
```

The `send-anyway` option controls if formatted messages should be always sent, even if players do not have the required permission. In that case, the message will be sent not formatted and they will receive a warning message found at `chat.no-format` in the player's language's messages' file.

# Antispam
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>chat.antispam</code> in <code>chat.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">1.8+</td>
  </tr>
  <tr>
    <td>Free version</td>
    <td align="center">✔</td>
  </tr>
  <tr>
    <td>Proxy-configurable</td>
    <td align="center">❌</td>
  </tr>
</table>

ChatPlugin provides a powerful antispam solution for the server's chat. It is able to block URLs, IP addresses, caps, flood, spam and swearing:

![Antispam example](https://i.imgur.com/AQcwjGP.png)

## Setup
The following snippet of code represents and explains the antispam's configuration.

```yaml
chat:
  # ...formatted chat's settings...
  antispam:
    enabled: true # whether to enable or disable this module
    prevention:
      urls:
        enabled: true # whether to block URLs
        allowed-domains: # list of allowed domains
        - megaproserver.com
        whitelist: # list of allowed pages
        - spigotmc.org/forums
      ips:
        enabled: true # whether to block IP addresses
        whitelist: # list of allowed IP addresses
        - 127.0.0.1
    max-caps-length: 4 # max caps length allowed before checking the next option
    max-caps-percent: 50 # max caps percent allowed
    seconds-between-msg: 2 # seconds to wait between two messages
    seconds-between-same-msg: 10 # seconds to wait between two identical messages
    words-blacklist: # list of disallowed words
    - fuck
    - dick
    - shit
    messages-whitelist: # list of messages that will bypass the anti flood
    - hello
    - hey
    - ok
  # ...player ping's settings...
```

## Checks
The antispam performs several checks to decide whether the player can send the message or not:

Index|Check|Description|Bypass permission|Message's path
:-:|:-:|-|:-:|:-:
1|Permission|Does the player *not* have the parent bypass permission?|`chatplugin.antispam.bypass`|❌
2|URL|Does the message contain any disallowed URLs?|❌|`chat.antispam.no-url`
3|IP address|Does the message contain any disallowed IP addresses?|❌|`chat.antispam.no-ip`
4|Blacklisted word|Does the message contain any blacklisted words?|`chatplugin.antispam.swear`|`chat.antispam.no-swear`
5|Caps|Does the message exceed the max caps length and percentage?|`chatplugin.antispam.caps`|`chat.antispam.no-caps`
6|Flood|Has an identical message been sent recently?|`chatplugin.antispam.flood`|`chat.antispam.no-flood`
7|Spam|Is the message *not* contained in the whitelist?|`chatplugin.antispam.spam`|`chat.antispam.no-spam`

If one of these checks is triggered, the player will not be able to send the message and they will receive the appropriate message (except in the first case).

# Player ping
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>chat.player-ping</code> in <code>chat.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">1.8+</td>
  </tr>
  <tr>
    <td>Free version</td>
    <td align="center">✔</td>
  </tr>
  <tr>
    <td>Proxy-configurable</td>
    <td align="center">❌</td>
  </tr>
</table>

This module allows players who have the `chatplugin.player-ping` permission to mention and ping other players in the chat by writing their username:

![Player ping example](https://i.imgur.com/T3Ha7Dx.png)

## Setup
The following snippet of code represents and explains the player ping's configuration.

```yaml
chat:
  # ...antispam's settings...
  player-ping:
    enabled: true # whether to enable or disable this module
    color: '&b' # the color pings in chat will have
    sound:
      enabled: true # whether players should hear a sound when pinged
      id: ENTITY_EXPERIENCE_ORB_PICKUP # the sound that pings will produce
      volume: 1.0 # the sound's volume [0 - 1]
      pitch: 1.0 # the sound's pitch [0 - 2]
  # ...private messages' settings...
```

Refer to the [Syntax/Recognized IDs](/ChatPlugin/ChatPlugin/wiki/Syntax#recognized-ids) page to find out the sound IDs specifiable at `sound.id`.

When pinged, players will receive the message specified at `chat.pinged` in their language's messages' file.

# Private messages
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>chat.private-messages</code> in <code>chat.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">1.8+</td>
  </tr>
  <tr>
    <td>Free version</td>
    <td align="center">✔</td>
  </tr>
  <tr>
    <td>Proxy-configurable</td>
    <td align="center">❌</td>
  </tr>
</table>

This module allows players and the console to send private messages to other players. Every message is logged and it is possible to read them using the socialspy mode.

## Setup
The following snippet of code represents and explains the private messages' configuration.

```yaml
chat:
  # ...player ping's settings...
  private-messages:
    enabled: true # whether to enable or disable this module
    format:
      sent:
        chat: '&7«&8[&b✎&8] &fYou &e-> &f{recipient}&7» &f' # format displayed in chat for sent messages
        terminal: '&7<&8[&b&lPM&8] &fYou &e-> &f{recipient}&7> &f' # format displayed in the console's terminal for sent messages
      received:
        chat: '&7«&8[&b✎&8] &f{sender} &e-> &fYou&7» &f' # format displayed in chat for received messages
        terminal: '&7<&8[&b&lPM&8] &f{sender} &e-> &fYou&7> &f' # format displayed in the console's terminal for received messages
      socialspy:
        chat: '&7«&8[&4&lSS&8] &f{sender} &e-> &f{recipient}&7» &f' # format displayed in chat for the socialspy mode
        terminal: '&7<&8[&4&lSS&8] &f{sender} &e-> &f{recipient}&7> &f' # format displayed in the console's terminal for the socialspy mode
    sound:
      enabled: true # whether players should hear a sound when receiving a private message
      id: ENTITY_EXPERIENCE_ORB_PICKUP # the sound that private messages will produce
      volume: 1.0 # the sound's volume [0 - 1]
      pitch: 1.0 # the sound's pitch [0 - 2]
    bypass-antispam-checks: # antispam's checks to bypass when checking the messages
    - CAPS
    - FLOOD
    - SPAM
    - SWEAR
    socialspy-on-join-enabled: true # whether to enable the socialspy mode on join for Staff members
  # ...player ignore's settings...
```

At `format` the following placeholders may be specified:
- `{sender}`: private message's sender
- `{recipient}`: private message's recipient

Refer to the [Syntax/Recognized IDs](/ChatPlugin/ChatPlugin/wiki/Syntax#recognized-ids) page to find out the sound IDs specifiable at `sound.id`.

It is possible to configure which antispam checks should be ignored when checking private messages at `bypass-antispam-checks`. The following values may be specified:
- [`CAPS`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/chat/antispam/DenyChatReason.html#CAPS)
- [`FLOOD`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/chat/antispam/DenyChatReason.html#FLOOD)
- [`IP_ADDRESS`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/chat/antispam/DenyChatReason.html#IP_ADDRESS)
- [`SPAM`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/chat/antispam/DenyChatReason.html#SPAM)
- [`SWEAR`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/chat/antispam/DenyChatReason.html#SWEAR)
- [`URL`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/chat/antispam/DenyChatReason.html#URL)

Refer to the table [here](#checks) to find out how these checks work.

## Commands

### `/whisper` command
The `/whisper <player> <message>` command allows players to send private messages to other players and the console.

Its messages are configurable at `commands.whisper` in the messages' files.

Refer to the [Commands/User](/ChatPlugin/ChatPlugin/wiki/Commands#user) page for more info.

### `/reply` command
The `/reply <message>` command allows players to reply to private messages.

Its only message is configurable at `commands.reply.not-found` in the messages' files.

Refer to the [Commands/User](/ChatPlugin/ChatPlugin/wiki/Commands#user) page for more info.

### `/socialspy` command
The `/socialspy` command allows Staff members to spy online players' private messages.

Its messages are configurable at `commands.socialspy` in the messages' files.

Refer to the [Commands/Admin](/ChatPlugin/ChatPlugin/wiki/Commands#admin) page for more info.

# Player ignore
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>chat.player-ignore</code> in <code>chat.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">1.8+</td>
  </tr>
  <tr>
    <td>Free version</td>
    <td align="center">✔</td>
  </tr>
  <tr>
    <td>Proxy-configurable</td>
    <td align="center">❌</td>
  </tr>
</table>

This module allows players to ignore other players. This means that they will not receive their (private) messages and that they will not be [@pinged](#player-ping) in the chat.

## Setup
The following snippet of code represents and explains the player ignore's configuration.

```yaml
chat:
  # ...private messages' settings...
  player-ignore:
    enabled: true # whether to enable or disable this module
  # ...hover info's settings...
```

### `/ignore` command
The `/ignore <add|remove|clear|list> [player]` command allows players to manage their ignored players.

Its messages are configurable at `commands.ignore` in the messages' files.

Refer to the [Commands/User](/ChatPlugin/ChatPlugin/wiki/Commands#user) page for more info.

# Hover info
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>chat.hover-info</code> in <code>chat.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">1.8</td>
  </tr>
  <tr>
    <td>Free version</td>
    <td align="center">❌</td>
  </tr>
  <tr>
    <td>Proxy-configurable</td>
    <td align="center">❌</td>
  </tr>
</table>

This module displays custom text when players hover messages sent in the chat. It can also make them execute a specific action if they click them:

![Hover info example](https://i.imgur.com/fGFoxk4.png)

## Setup
The following snippet of code represents and explains the hover info's configuration.

```yaml
chat:
  # ...player ignore's settings...
  hover-info:
    enabled: true # whether to enable or disable this module
    rank:
      enabled: true # if ranks' descriptions should be displayed when hovering a player's rank
    player:
      enabled: true # if info should be displayed when hovering a player's name
      click: # action performed when a player clicks a player's name
        action: SUGGEST_TEXT # read below
        value: '/msg {player} '
      placeholder-types: # read below
      - PLAYER
      - SERVER
      hovers: # text to display when hovering
        english: |- # main language's translation - required
          &ePlayer: &f{player}
          &eTime: &f{date_hour}
          &ePing: {ping_format} ms
          &d&oClick = send /msg
        italian: |- # other language's translation - optional
          &eGiocatore: &f{player}
          &eOrario: &f{date_hour}
          &ePing: {ping_format} ms
          &d&oClick = invia /msg
    url:
      enabled: true # if text should be displayed when hovering a URL in the chat
      default-https: true # whether to append https:// if it has not been specified
      color: '&b&n' # the URL's color and/or format codes
      hovers:
        english: '&9[Click here to open the URL]' # main language's translation - required
        italian: '&9[Clicca qui per aprire l''URL]' # other language's translation - optional
  # ...instant emojis' settings...
```

The plugin currently supports 4 click actions specifiable at `click.action`:
* `COPY_TEXT` - copies text to the player's clipboard; only available on 1.15.2+ servers
* `OPEN_URL` - opens the URL in the player's browser
* `SUGGEST_TEXT` - suggests text in the player's chat
* `SEND_MESSAGE` - makes the player send a message

Note that `player.hovers` supports [multi line strings](https://yaml-multiline.info/).

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

# Instant emojis
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>chat.instant-emojis</code> in <code>chat.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">1.8+</td>
  </tr>
  <tr>
    <td>Free version</td>
    <td align="center">✔</td>
  </tr>
  <tr>
    <td>Proxy-configurable</td>
    <td align="center">❌</td>
  </tr>
</table>

This module allows players to write configurable emojis and special characters in the chat by typing their :ID:.

## Setup
The following snippet of code represents and explains the instant emojis' configuration.

```yaml
chat:
  # ...hover info's settings...
  instant-emojis:
    enabled: true # whether to enable or disable this module
    values:
      copyright: ©
      registered: ®
      trademark: ™
      alpha: α
      beta: β
      gamma: γ
      euro: €
      pound: £
      yen: ¥
      infinity: ∞
      pi: π
      degree: °
      plus-minus: ±
      division: ÷
      caret: ^
  # ...Staff chat's settings...
```

### Adding emoji
To add a new emoji, you just need to specify its ID and its character. Note that Vanilla Minecraft does not support certain characters.

```yaml
chat:
  # ...other settings...
  instant-emojis:
    enabled: true
    values:
      # ...other emojis...
      new-emoji: ☺
  # ...Staff chat's settings...
```

...which, after a `/chatplugin reload`, will result in:

![Instant emoji example](https://i.imgur.com/Uydum0l.png)

# Staff chat
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>chat.staff-chat</code> in <code>chat.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">1.8+</td>
  </tr>
  <tr>
    <td>Free version</td>
    <td align="center">✔</td>
  </tr>
  <tr>
    <td>Proxy-configurable</td>
    <td align="center">❌</td>
  </tr>
</table>

This module allows Staff members to interact through a private chat that also supports cross-server communication:

![Staff chat example](https://i.imgur.com/X9DRA6B.png)

## Setup
The following snippet of code represents and explains the Staff chat's configuration:

```yaml
chat:
  # ...instant emojis' settings...
  staff-chat:
    enabled: true # whether to enable or disable this module
    format:
      player:
        chat: '&7«&8[&6&lSC&8] &f{tag_prefix}{tag_name_color}{player}{tag_suffix}&7» &f' # format displayed in chat for players' messages
        terminal: '&8{server_display_name} &7<&8[&6&lSC&8] &f{tag_prefix}{tag_name_color}{player}{tag_suffix}&7> &f' # format displayed in the console's terminal for players' messages
      console:
        chat: '&7«&8[&6&lSC&8] &8[&5&lC&8] &fConsole &4[***]&7» &f' # format displayed in chat for the console's messages
        terminal: '&8{server_display_name} &7<&8[&6&lSC&8] &8[&5&lC&8] &fConsole &4[***]&7> &f' # format displayed in the console's terminal for the console's messages
    placeholder-types: # read below
    - PLAYER
    - SERVER
  # ...chat log's settings...
```

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

## `/staffchat` command
The `/staffchat [message]` command allows Staff members to communicate with each other across the server:

![/staffchat example](https://i.imgur.com/HbZms1J.png)

Its messages are configurable at `commands.staffchat` in the messages' files.

Refer to the [Commands/Admin](/ChatPlugin/ChatPlugin/wiki/Commands#admin) page for more info.

# Chat log
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>chat.log</code> in <code>chat.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">1.8+</td>
  </tr>
  <tr>
    <td>Free version</td>
    <td align="center">❌</td>
  </tr>
  <tr>
    <td>Proxy-configurable</td>
    <td align="center">❌</td>
  </tr>
</table>

This module saves players' messages to the `MESSAGES` data container and enables Staff members to search for previously sent messages using a query.

## Setup
The following snippet of code represents and explains the chat log's configuration:

```yaml
chat:
  # ...Staff chat's settings...
  log:
    enabled: true # whether to enable or disable this module
    print-to-log-file: false # whether to also print messages to chatplugin.log
    messages-auto-cleaner-period: 120d # period of time after which old messages will be cleaned
```

Refer to the [Syntax/Timestamps](/ChatPlugin/ChatPlugin/wiki/Syntax#timestamps) page to find out the timestamp specifiable at `messages-auto-cleaner-period`.

## `/chatlog` command
The `/chatlog <player> <time> [page] [text] [-privatemessages]` command allows Staff members to look up messages that contain certain text sent by a specific player:

![/chatlog example](https://i.imgur.com/2VIqSCA.png)

Its messages are configurable at `chat.log` in the messages' files.

Refer to the [Commands/Admin](/ChatPlugin/ChatPlugin/wiki/Commands#admin) page for more info.

### Placeholders
The following placeholders may be used at `chat.log` in the messages' files:
- `{sender}`: sender's name
- `{sender_uuid}`: sender's UUID
- `{rank_id}`: player's rank's ID
- `{server}`: message's origin server's ID
- `{world}`: message's origin world's name
- `{content}`: the message sent
- `{date}`: message's date; formattable at `chat.log.message-format.date-format`
- `{denied}`: if the message has been blocked; formattable at `chat.log.message-format.denied-format`
- `{deny_chat_reason}`: reason why the message has been blocked or "NULL" if it has not

Additionally, private messages offer two extra placeholders:
- `{recipient_name}`: recipient's name or "Console" for the console
- `{recipient_uuid}`: recipient's UUID or [nil UUID](https://wikipedia.org/wiki/Universally_unique_identifier#Special_UUIDs) for the console