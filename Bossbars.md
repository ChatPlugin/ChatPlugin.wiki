<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>bossbars.yml</code></td>
  </tr>
  <tr>
    <td>Support</td>
    <td align="center">Bukkit: 1.8+<sup>[1]</sup><br>Sponge: v5.0+ (MC 1.9+)</td>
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

<sup>[1]</sup>: Colors and styles: 1.9+ servers only

Bossbars are progress bars displayed in the upper part of the player's screen. This module prints them in configurable time intervals. They can be used to show useful information and reminders or, more generally, advertisements. The following is an example of a 75% full bossbar with a custom style:

![Example bossbar](https://i.imgur.com/7sNxibh.png)

<details>
  <summary>Default configuration (<code>bossbars.yml</code> in 1.9+)</summary>
  
  ```yaml
  bossbars:
    settings:
      enabled: true
      random-order: false
      abbreviate-too-long-titles: true
      reflection-wither-teleportation:
        distance: 42.0
        timeout-ms: 250
      sending-timeout-ms: 10000
      placeholder-types:
      - JUST_NAME
      loading-bossbar:
        enabled: true
        sending-timeout-ms: 200
        titles:
          english: '&aLoading next bossbar... &f{loading_bossbar_remaining_seconds} &aremaining.'
          italian: '&aCaricamento prossima bossbar... &f{loading_bossbar_remaining_seconds} &arimanenti.'
        color: RANDOM
        style: SOLID
    discord:
      titles:
        english: '&9Remember to join Discord to chat with your friends!'
        italian: '&9Ricorda di entrare su Discord per chattare con i tuoi amici!'
      color: BLUE
    ping-command:
      titles:
        english: '&eYou can check your ping using &f/ping&e.'
        italian: '&ePuoi controllare il tuo ping con &f/ping&e.'
      value: 75
      color: WHITE
    placeholders:
      titles:
        english: '&cPlaceholders are supported, &f{player}&c!'
        italian: '&cI placeholders sono supportati, &f{player}&c!'
      value: 50
      color: RED
    bossbar-command:
      titles:
        english: '&5Bossbar can be toggled off using &f/bossbar&5.'
        italian: '&5La bossbar può essere disattivata con &f/bossbar&5.'
      value: 25
      color: PURPLE
    5-star-review:
      titles:
        english: '&aLeave a &f5-star &areview on the plugin''s page!'
        italian: '&aLascia una review &f5-stelle &asulla pagina del plugin!'
      value: 0
      color: YELLOW
    language-command:
      titles:
        english: '&dChange the plugin''s language with &f/chatplugin lang&d!'
        italian: '&dCambia la lingua del plugin con &f/chatplugin lang&d!'
      value: 25
      color: GREEN
    instagram:
      titles:
        english: '&eVisit our Instagram page for memes about the Staff members!'
        italian: '&eVisita la pagina Instagram per vedere memes sui membri dello Staff!'
      value: 50
      color: PINK
    random:
      titles:
        english: '&cThis bar will have a random color and style.'
        italian: '&cQuesta barra avrà colore e stile casuali.'
      value: 75
      color: RANDOM
      style: RANDOM
    last:
      titles:
        english: '&aLast bossbar. The next one will not be shown.'
        italian: '&aUltima bossbar. La prossima non verrà mostrata.'
      color: GREEN
    hidden:
      titles:
        english: '&7This bossbar will not be shown.'
        italian: '&7Questa bossbar non verrà mostrata.'
      hidden: true
  ```
</details>

## Setup
The following snippet of code represents and explains the bossbars' configuration.

```yaml
bossbars:
  settings:
    enabled: true # whether to enable or disable this module
    random-order: false # whether to use a random order when sending the bossbars
    abbreviate-too-long-titles: true # whether to abbreviate too long titl...
    reflection-wither-teleportation: # read below
      distance: 42.0
      timeout-ms: 250
    sending-timeout-ms: 10000 # timeout between sendings, in milliseconds
    placeholder-types: # read below
    - JUST_NAME
```

> **Note:** this module is disabled by default in 1.8.

The `reflection-wither-teleportation` section is used to display bossbars on 1.8 servers. It uses an alternative way to render it which has some limitations due to its nature. It is recommended not to touch its configuration and keep the bossbars' values over 50% if running 1.8, otherwise players may notice invisible withers in the distance. We are currently working to improve this feature.

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](https://github.com/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

### Loading bossbar
Due to how the module works, bossbars are sent once for each configured time interval. To avoid leaving the bossbar blank, the loading bossbar has been introduced. Plus, its animation is really nice.

```yaml
bossbars:
  settings:
    # ...bossbars' settings...
    loading-bossbar:
      enabled: true # whether to enable or disable the loading bossbar
      sending-timeout-ms: 200 # timeout between sendings, in milliseconds
      titles:
        english: '&aLoading next bossbar... &f{loading_bossbar_remaining_seconds} &aremaining.' # main language's translation - required
        italian: '&aCaricamento prossima bossbar... &f{loading_bossbar_remaining_seconds} &arimanenti.' # other language's translation - optional
      color: RANDOM # loading bossbar's color - optional, PINK if not specified
      style: SOLID # loading bossbar's style - optional, SOLID if not specified
```

Read below to discover the available colors and styles.

### Adding bossbars
To add a new bossbar, you just need to specify its ID and its titles.
The ID has to respect the following pattern: [`^[a-zA-Z0-9-_]{2,36}$`](https://regex101.com/r/9iSnkI/1).

```yaml
bossbars:
  settings:
    # ...bossbars' settings...
    placeholders:
    - PLAYER # this is required to use the {health} and {max_health} placeholders
  # ...default bossbars...
  new-bossbar: # ID - required
    titles:
      english: '&c&lHealth' # main language's translation - required
      italian: '&c&lVita' # other language's translation - optional
    value: '{health}' # bossbar's value - optional, 100 if not specified
    max-value: '{max_health}' # bossbar's max value - optional, 100 if not specified
    color: RED # bossbar's color - optional, PINK if not specified
    style: RANDOM # bossbar's style - optional, SOLID if not specified
    hidden: false # bossbar's visibility - optional; false if not specified
```

Note that `value` and `max-value` accept either fixed values or placeholders that represent a numeric value.

The plugin currently supports 8 colors specifiable at `color`:
* [`BLUE`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarColorAdapter.html#BLUE) - displays a blue color; minimum version: 1.9
* [`GREEN`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarColorAdapter.html#GREEN) - displays a green color; minimum version: 1.9
* [`PINK`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarColorAdapter.html#PINK) - displays a pink color
* [`PURPLE`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarColorAdapter.html#PURPLE) - displays a purple color; minimum version: 1.9
* [`RED`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarColorAdapter.html#RED) - displays a red color; minimum version: 1.9
* [`WHITE`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarColorAdapter.html#WHITE) - displays a white color; minimum version: 1.9
* [`YELLOW`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarColorAdapter.html#YELLOW) - displays a yellow color; minimum version: 1.9
* [`RANDOM`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarColorAdapter.html#RANDOM) - displays a random color

And it supports 6 styles specifiable at `style`:
* [`SEGMENTED_6`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarStyleAdapter.html#SEGMENTED_6) - displays the bossbar split into 6 segments; minimum version: 1.9
* [`SEGMENTED_10`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarStyleAdapter.html#SEGMENTED_10) - displays the bossbar split into 10 segments; minimum version: 1.9
* [`SEGMENTED_12`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarStyleAdapter.html#SEGMENTED_12) - displays the bossbar split into 12 segments; minimum version: 1.9
* [`SEGMENTED_20`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarStyleAdapter.html#SEGMENTED_20) - displays the bossbar split into 20 segments; minimum version: 1.9
* [`SOLID`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarStyleAdapter.html#SOLID) - displays the bossbar as a solid segment
* [`RANDOM`](https://remigio07.me/chatplugin/javadocs/1.9.0/me/remigio07/chatplugin/api/server/util/adapter/bossbar/BossbarStyleAdapter.html#RANDOM) - displays a random style

Remember to perform `/chatplugin reload` after applying changes to configuration files.

## `/bossbar` command
You can toggle your bossbar's visibility by typing `/bossbar`.

Refer to the [Commands/User](https://github.com/ChatPlugin/ChatPlugin/wiki/Commands#user) page for more info.