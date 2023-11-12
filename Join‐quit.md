<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>join-quit-modules.yml</code></td>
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

This module controls what happens when a player joins and quits the server. It does not present any settings itself and it is composed of several sub-modules which instead do require to be set up.

<table>
  <tr>
    <td>
      <strong>Sub-modules</strong>
      <br>&emsp;<a href="#join-messages">Join messages</a>
      <br>&emsp;<a href="#quit-messages">Quit messages</a>
      <br>&emsp;<a href="#switch-messages">Switch messages</a>
      <br>&emsp;<a href="#join-titles">Join titles</a>
      <br>&emsp;<a href="#welcome-messages">Welcome messages</a>
      <br>&emsp;<a href="#suggested-version">Suggested version</a>
      <br>&emsp;<a href="#account-check">Account check</a>
    </td>
  </tr>
</table>

<details>
  <summary>Default configuration (<code>join-quit-modules.yml</code> in 1.8+)</summary>
  
  ```yaml
  join-quit-modules:
    join-messages:
      settings:
        enabled: true
        placeholder-types:
        - PLAYER
      user:
        english:
        - '&8[&a&l+&8] &r{prefix}{tag_name_color}{player}{suffix}'
        italian:
        - '&8[&a&l+&8] &r{prefix}{tag_name_color}{player}{suffix}'
    quit-messages:
      settings:
        enabled: true
        placeholder-types:
        - PLAYER
      user:
        english:
        - '&8[&c&l-&8] &r{prefix}{tag_name_color}{player}{suffix}'
        italian:
        - '&8[&c&l-&8] &r{prefix}{tag_name_color}{player}{suffix}'
    switch-messages:
      settings:
        enabled: false
        placeholder-types:
        - PLAYER
      user:
        english:
        - '&8[&e&l»&8] &r{prefix}{tag_name_color}{player}{suffix} &e-> &r{server}'
        italian:
        - '&8[&e&l»&8] &r{prefix}{tag_name_color}{player}{suffix} &e-> &r{server}'
    join-titles:
      settings:
        enabled: true
        fade-in-ms: 500
        stay-ms: 3500
        fade-out-ms: 1000
        delay-ms: 1000
        placeholder-types:
        - JUST_NAME
      titles:
        english: '&d&lWelcome, &f{player}&d&l!'
        italian: '&d&lBenvenuti, &f{player}&d&l!'
      subtitles:
        english: '&eBe respectful and have fun!'
        italian: '&eSiate rispettosi e divertitevi!'
    welcome-messages:
      settings:
        enabled: true
        delay-ms: 1000
        placeholder-types:
        - PLAYER
      values:
        english: '{pfx} &eHey, &f{tag_prefix}{tag_name_color}{player}{tag_suffix}&e! This is the default welcome message.'
        italian: '{pfx} &eHey, &f{tag_prefix}{tag_name_color}{player}{tag_suffix}&e! Questo è il messaggio di benvenuto predefinito.'
    suggested-version:
      enabled: false
      version: '{server_version}'
      delay-ms: 10000
    account-check:
      enabled: false
      perform-on-first-join: false
      timeout-between-checks-ms: 10
      max-time-played: 12h
      punish-commands:
        '2':
          english:
          - 'staffchat &f{player} &cowns multiple (&f{amount}&c) accounts: &f{accounts}&c.'
          italian:
          - 'staffchat &f{player} &cpossiede accounts multipli (&f{amount}&c): &f{accounts}&c.'
        '3':
          english:
          - 'tempban {player} 30d Multiple ({amount}) accounts detected: {accounts}. This is an automatic ban. -s'
          italian:
          - 'tempban {player} 30d Accounts multipli ({amount}) rilevati: {accounts}. Questo è un ban automatico. -s'
      ip-lookup:
        enabled: false
        max-accuracy-radius-km: 10
      anti-ban-evading-system:
        enabled: false
        commands:
          english:
          - tempban {player} 30d Ban evading of account {account}. This is an automatic ban. -s
          italian:
          - tempban {player} 30d Elusione del ban dell'account {account}. Questo è un ban automatico. -s
  ```
</details>

# Join messages
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>join-quit-modules.join-messages</code> in <code>join-quit-modules.yml</code></td>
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

This module allows you to customize join messages based on the player's rank and language:

![Example join message](https://i.imgur.com/hYwS7H5.png)

Each rank has its own list of join messages. When a member of a particular rank joins, a message will be randomly selected from their respective list and printed. If no join messages have been specified for that rank, they will be selected from the default rank's ones.

## Setup
The following snippet of code represents and explains the join messages' configuration.

```yaml
join-quit-modules:
  join-messages:
    settings:
      enabled: true # whether to enable or disable this module
      placeholder-types: # read below
      - PLAYER
```

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

### Adding join messages
To add new join messages, you just need to specify their rank's ID and their messages.

```yaml
join-quit-modules:
  join-messages:
    settings:
      # ...join messages' settings...
  # ...default join messages...
  vip: # rank's ID - required
    english: # main language's translations - required
    - '{prefix}{tag_name_color}{player}{suffix} &ehas joined the server.'
    - '{prefix}{tag_name_color}{player}{suffix} &ahas joined the server.'
    italian: # other language's translations - optional
    - '{prefix}{tag_name_color}{player}{suffix} &esono entrati nel server.'
    - '{prefix}{tag_name_color}{player}{suffix} &asono entrati nel server.'
```

# Quit messages
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>join-quit-modules.quit-messages</code> in <code>join-quit-modules.yml</code></td>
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

This module allows you to customize quit messages based on the player's rank and language:

![Example quit message](https://i.imgur.com/CXKPGmw.png)

Each rank has its own list of quit messages. When a member of a particular rank quits, a message will be randomly selected from their respective list and printed. If no quit messages have been specified for that rank, they will be selected from the default rank's ones.

## Setup
The following snippet of code represents and explains the quit messages' configuration.

```yaml
join-quit-modules:
  # ...join messages' settings...
  quit-messages:
    settings:
      enabled: true # whether to enable or disable this module
      placeholder-types: # read below
      - PLAYER
```

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

### Adding quit messages
To add new quit messages, you just need to specify their rank's ID and their messages.

```yaml
join-quit-modules:
  # ...join messages' settings...
  quit-messages:
    settings:
      # ...quit messages' settings...
  # ...default quit messages...
  vip: # rank's ID - required
    english: # main language's translations - required
    - '{prefix}{tag_name_color}{player}{suffix} &ehas quit the server.'
    - '{prefix}{tag_name_color}{player}{suffix} &ahas quit the server.'
    italian: # other language's translations - optional
    - '{prefix}{tag_name_color}{player}{suffix} &esono usciti dal server.'
    - '{prefix}{tag_name_color}{player}{suffix} &asono usciti dal server.'
```

## Placeholders
Because of the quit event's nature, only a fraction of `PLAYER` placeholders may be used in quit messages:
- `{player}`: player's name
- `{uuid}`: player's UUID
- `{player_id}`: player's ID in database, integer
- `{rank}`: player's rank's display name
- `{prefix}` player's rank's prefix
- `{suffix}` player's rank's suffix
- `{tag_prefix}`: player's rank's tag's prefix
- `{tag_suffix}`: player's rank's tag's prefix
- `{tag_name_color}`: player's rank's tag's name color
- `{chat_color}`: player's rank's tag's chat color
- `{rank_description}`: player's rank's description (multiline)

# Switch messages
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>join-quit-modules.switch-messages</code> in <code>join-quit-modules.yml</code></td>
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
    <td align="center">✔</td>
  </tr>
</table>

This module allows you to customize switch messages based on the player's rank and language:

![Example switch message](https://i.imgur.com/g4hn3Ax.png)

This module only works if the multi instance mode is enabled. Each rank has its own list of switch messages. When a member of a particular rank switches servers, a message will be randomly selected from their respective list and printed. If no switch messages have been specified for that rank, they will be selected from the default rank's ones.

## Setup
The following snippet of code represents and explains the switch messages' configuration.

```yaml
join-quit-modules:
  # ...quit messages' settings...
  switch-messages:
    settings:
      enabled: true # whether to enable or disable this module
      placeholder-types: # read below
      - PLAYER
```

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

### Proxy setup
It is not mandatory, but servers' display names may be specified in the proxy's `config.yml`:

```yaml
# ...other settings...
switch-messages:
  displayed-server-names:
    lobby: '&dLobby'
    survival: '&4Survival'
```

Every entry is composed of the server's ID set at `multi-instance-mode.server-id` in the server's `config.yml` and the corresponding display name.
If no display name is specified for a server, the `{server}` placeholder will be replaced by that server's ID instead of its display name.

### Adding switch messages
To add new switch messages, you just need to specify their rank's ID and their messages.

```yaml
join-quit-modules:
  # ...quit messages' settings...
  switch-messages:
    settings:
      # ...switch messages' settings...
  # ...default switch messages...
  vip: # rank's ID - required
    english: # main language's translations - required
    - '{prefix}{tag_name_color}{player}{suffix} &ehas switched to {server}.'
    - '{prefix}{tag_name_color}{player}{suffix} &ahas switched to {server}.'
    italian: # other language's translations - optional
    - '{prefix}{tag_name_color}{player}{suffix} &esono passati a {server}.'
    - '{prefix}{tag_name_color}{player}{suffix} &asono passati a {server}.'
```

## Placeholders
Just like for quit messages, switch messages' placeholders are limited. Read [here](/ChatPlugin/ChatPlugin/wiki/Join%u2010quit#placeholders) to find them out. Additionally, the `{server}` placeholder may be used to indicate the server the player has switched to.

# Join titles
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>join-quit-modules.join-titles</code> in <code>join-quit-modules.yml</code></td>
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

This module sends customizable titles and subtitles when a player joins the server:

![Join title example](https://i.imgur.com/oOpSxNS.png)

## Setup
The following snippet of code represents and explains the join titles' configuration.

```yaml
join-quit-modules:
  # ...switch messages' settings...
  join-titles:
    settings:
      enabled: true # whether to enable or disable this module
      fade-in-ms: 500 # time for the title to fade in, in milliseconds
      stay-ms: 3500 # time for the title to stay on screen, in milliseconds
      fade-out-ms: 1000 # time for the title to fade out, in milliseconds
      delay-ms: 1000 # delay to wait before sending the title, in milliseconds
      placeholder-types: # read below
      - JUST_NAME
```

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

## Customizing titles
To customize a title or subtitle, you just need to edit the `titles` or `subtitles` section:

```yaml
join-quit-modules:
  # ...switch messages' settings...
  join-titles:
    settings:
      # ...join titles' settings...
    titles:
      english: '&d&lWelcome, &f{player}&d&l!' # main language's translation - required
      italian: '&d&lBenvenuti, &f{player}&d&l!' # other language's translation - optional
    subtitles:
      english: '&eBe respectful and have fun!'
      italian: '&eSiate rispettosi e divertitevi!'
```

# Welcome messages
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>join-quit-modules.welcome-messages</code> in <code>join-quit-modules.yml</code></td>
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

This module sends customizable messages when a player joins the server:

![Welcome message example](https://i.imgur.com/qgNZYwd.png)

## Setup
The following snippet of code represents and explains the welcome messages' configuration.

```yaml
join-quit-modules:
  # ...join titles' settings...
  welcome-messages:
    settings:
      enabled: true # whether to enable or disable this module
      delay-ms: 1000 # delay to wait before sending the message, in milliseconds
      placeholder-types: # read below
      - PLAYER
```

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

## Customizing messages
To customize a message, you just need to edit the `values` section:

```yaml
join-quit-modules:
  # ...join titles' settings...
  welcome-messages:
    settings:
      # ...welcome messages' settings...
    values:
      english: '{pfx} &eHey, &f{tag_prefix}{tag_name_color}{player}{tag_suffix}&e! This is the default welcome message.' # main language's translation - required
      italian: '{pfx} &eHey, &f{tag_prefix}{tag_name_color}{player}{tag_suffix}&e! Questo è il messaggio di benvenuto predefinito.' # other language's translation - optional
```

# Suggested version
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>join-quit-modules.suggested-version</code> in <code>join-quit-modules.yml</code></td>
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

This module sends a message when players join the server with an outdated version:

![Suggested version example](https://i.imgur.com/0jilcB1.png)

## Setup
The following snippet of code represents and explains the suggested version's configuration.

```yaml
join-quit-modules:
  # ...welcome messages' settings...
  suggested-version:
    enabled: false # whether to enable or disable this module
    version: '{server_version}' # minimum suggested version
    delay-ms: 10000 # delay to wait before sending the message, in milliseconds
```

> **Note:** this module is disabled by default.

The string specified at `version` may contain any `SERVER` placeholder or be a version's name like `1.19`.
Specify `false` at `settings.truncate-version-string` in `config.yml` if you want the placeholders string to indicate the full version (example: "1.19.4") instead of its truncated value (example: "1.19").

The message sent can be found at `misc.suggest-version` in the player's language's messages' file.

## Placeholders
The following placeholders may be used in the message:
- `{suggested_version}`: the suggested version formatted
- `{suggested_version_protocol}`: the suggested version's protocol

# Account check
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>join-quit-modules.account-check</code> in <code>join-quit-modules.yml</code></td>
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

This module performs different checks to find out if a player owns multiple accounts. It compares IP addresses stored in the database using by checking for direct matches and optionally IP lookup techniques. It also takes into account players' time played to provide a reliable result.

## Setup
The following snippet of code represents and explains the account check's configuration.

```yaml
join-quit-modules:
  # ...suggested version's settings...
  account-check:
    enabled: false # whether to enable or disable this module
    perform-on-first-join: false # whether a check is performed on first joins
    timeout-between-checks-ms: 10 # timeout between checks, in milliseconds
    max-time-played: 12h # read below
    punish-commands:
      '2': # commands executed when 2 accounts are detected
        english:
        - 'staffchat &f{player} &cowns multiple (&f{amount}&c) accounts: &f{accounts}&c.'
        italian:
        - 'staffchat &f{player} &cpossiede accounts multipli (&f{amount}&c): &f{accounts}&c.'
      '3': # commands executed when 3 or more accounts are detected
        english:
        - 'tempban {player} 30d Multiple ({amount}) accounts detected: {accounts}. This is an automatic ban. -s'
        italian:
        - 'tempban {player} 30d Accounts multipli ({amount}) rilevati: {accounts}. Questo è un ban automatico. -s'
    ip-lookup: # this feature is experimental - random players may get flagged on big servers
      enabled: false # whether to compare IP lookups when checking accounts
      max-accuracy-radius-km: 10 # IP lookups' max accuracy radius, in kilometers
    anti-ban-evading-system:
      enabled: false # whether to automatically ban accounts used to evade bans
      commands: # commands performed when an account used to evade a ban is detected
        english:
        - tempban {player} 30d Ban evading of account {account}. This is an automatic ban. -s
        italian:
        - tempban {player} 30d Elusione del ban dell'account {account}. Questo è un ban automatico. -s
```

> **Note:** this module is disabled by default.

If you want the module to check new players' accounts, specify `true` at `perform-on-first-join`. It is recommended to enable this option only in the lobby server if running a multi instance setup.

The `max-time-played` option sets a player's max time played allowed to be considered reliable for a comparison with another account. Refer to the [Syntax/Timestamps](/ChatPlugin/ChatPlugin/wiki/Syntax#timestamps) page to find out the timestamp specifiable. If a player owns two accounts but the time played of one of them exceeds the configured value, it will not be considered an alt account, unless the anti ban evading mode is enabled and the other account is banned.

The IP lookup mode is disabled by default and it is still experimental. It compares every stored IP address with the target player's one:
1. ISPs have to match
2. geographic coordinates (latitude and longitude) have to match perfectly
3. the accuracy radius has to be less than or equal to `max-accuracy-radius-km`
4. postal codes have to match
5. subdivisions have to match

If all 5 conditions are met, it will be considered a multiple account. However, this feature has not been tested on production yet, so it might produce false positives. Be careful when using it, especially if you have configured automatic bans. Please report any problem related to this feature if you are using it on a production server.

Make sure to specify commands for every loaded language.

### Anti ban evading system
This module also offers an anti ban evading system that toggles when a new player joins but multiple accounts are detected and at least one of them is banned. In this case the commands specified at `anti-ban-evading-system.commands` will be executed instead of the `account-check.punish-commands` ones.

### Placeholders
The following placeholders may be used at `punish-commands` and `anti-ban-evading-system.commands`:
- `{player}`: target player's name
- `{accounts}`: representation of the multiple accounts (example: "[Tirbe, BruhPuntoExe]")
- `{amount}`: multiple accounts' amount, integer

Additionally, the `{account}` placeholder may be used at `anti-ban-evading-system.commands`: it indicates the name of the account whose ban the player is trying to evade.

## `/accountcheck` command
The `/accountcheck <player> [max time played] [-iplookup]` command allows Staff members to search for a player's multiple accounts:

![/accountcheck example](https://i.imgur.com/Mxd7yLL.png)

Its messages are configurable at `commands.account-check` in the messages' files.

Refer to the [Commands/Admin](/ChatPlugin/ChatPlugin/wiki/Commands#admin) page for more info.

### Placeholders
The following placeholders may be used at `commands.account-check.message-format` in the messages' files:
- `{player}`: player's name
- `{player_id}`: player's ID in the storage
- `{ip_address}`: player's last IP address
- `{last_logout}`: player's last logout
- `{time_played}`: player's time played
- `{bans_ids}`: player's bans' IDs (example: "[7, 34]")
- `{banned}`: if the player has been banned; formattable at `commands.account-check.message-format.banned-format`