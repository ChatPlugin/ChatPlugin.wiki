<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>ads.yml</code></td>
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

Ads are clickable text messages displayed in the player's chat. This module prints them in configurable time intervals. They can be used to show useful information and reminders or, more generally, advertisements:

![Example ad](https://i.imgur.com/ZQZyPAO.png)

<details>
  <summary>Default configuration (<code>ads.yml</code> in 1.8+)</summary>
  
  ```yaml
  ads:
    settings:
      enabled: true
      random-order: true
      prefix:
        enabled: false
        format: '&8[&5&lAds&8] &r'
      sending-timeout: 5m
      placeholder-types: []
    discord:
      texts:
        english: |-
          &e&lJoin our Discord server:
          &b&nstay updated about the new features!

          &7&oClick this message to receive the invitation.
        italian: |-
          &e&lEntra nel nostro Discord:
          &b&nrimanete aggiornati sulle novità!

          &7&oClicca questo messaggio per ricevere l'invito.
      hovers:
        english: '&9[Click here to open the link]'
        italian: '&9[Clicca qui per aprire il link]'
      click:
        action: OPEN_URL
        values:
          english: https://discord.gg/psEw7gW
          italian: https://discord.gg/psEw7gW
    telegram:
      texts:
        english: |-
          &e&lJoin our Telegram group:
          &b&nask something, we'll respond instantly!

          &7&oClick this message to receive the invitation.
        italian: |-
          &e&lEntra nel nostro Telegram:
          &b&nchiedi qualcosa, risponderemo subito!

          &7&oClicca questo messaggio per ricevere l'invito.
      hovers:
        english: '&9[Click here to open the link]'
        italian: '&9[Clicca qui per aprire il link]'
      click:
        action: OPEN_URL
        values:
          english: https://t.me/megaproserver
          italian: https://t.me/megaproserver
      disabled-ranks:
      - staff
    store:
      texts:
        english: |-
          &e&lVisit our Store:
          &b&nbuy perks and cosmetics and support the server!

          &7&oClick this message to get the link.
        italian: |-
          &e&lVisita il nostro Store:
          &b&ncompra benefici e cosmetici e supporta il server!

          &7&oClicca questo messaggio per ricevere il link.
      hovers:
        english: '&9[Click here to open the link]'
        italian: '&9[Clicca qui per aprire il link]'
      click:
        action: OPEN_URL
        values:
          english: https://megaproserver.com/store
          italian: https://megaproserver.com/store
      disabled-ranks:
      - staff
      - vip
  ```
</details>

## Setup
The following snippet of code represents and explains the ads' configuration.

```yaml
ads:
  settings:
    enabled: true # whether to enable or disable this module
    random-order: true # whether to use a random order when sending the ads
    prefix:
      enabled: false # whether to add a prefix at the beginning of every ad's line
      format: '&8[&5&lAds&8] &r' # the prefix to add, if enabled
    sending-timeout: 5m # timeout between sendings
    placeholder-types: [] # read below
```

Refer to the [Syntax/Timestamps](/ChatPlugin/ChatPlugin/wiki/Syntax#timestamps) page to find out the timestamp specifiable at `sending-timeout`.

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](https://github.com/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

### Adding ads
To add a new ad, you just need to specify its ID and its texts. Note that they support [multi line strings](https://yaml-multiline.info/).
The ID has to respect the following pattern: [`^[a-zA-Z0-9-_]{2,36}$`](https://regex101.com/r/9iSnkI/1).

```yaml
ads:
  settings:
    # ...ads' settings...
  # ...default ads...
  new-ad: # ID - required
    texts: # required
      english: |- # main language's translation - required
        &e&lVisit our website:
        &b&nstay updated about the new features!

        &7&oClick this message to get the link.
      italian: |- # other language's translation - optional
        &e&lVisita il nostro sito web:
        &b&nrimanete aggiornati sulle novità!

        &7&oClicca questo messaggio per ricevere il link.
    hovers: # optional
      english: '&9[Click here to open the link]'
      italian: '&9[Clicca qui per aprire il link]'
    click: # optional
      action: OPEN_URL # read below
      values:
        english: https://megaproserver.com
        italian: https://megaproserver.com
    disabled-ranks: # ranks that will not receive this ad - optional
    - staff
```

So, in summary, there are 4 configurable sections:

#### `texts`
This section represents the displayed text in chat; it is required and has to contain at least the translation for the main language.

#### `hovers`
This section represents the text displayed when hovering the ad; it is optional and nothing will be displayed if it is not specified.

#### `click`
This section controls what happens when a player click the ad; it is optional and nothing will happen if it is not specified.

The plugin currently supports 4 click actions specifiable at `click.action`:
* `COPY_TEXT` - copies text to the player's clipboard; only available on 1.15.2+ servers
* `OPEN_URL` - opens the URL in the player's browser
* `SUGGEST_TEXT` - suggests text in the player's chat
* `SEND_MESSAGE` - makes the player send a message

You can then specify a different value of the click action for every language at `click.values`

#### `disabled-ranks`
This is just a list that contains IDs of ranks that should not receive the ad when automatically sent by this module. Useful, for example, to not show ads to VIPs.

Remember to perform `/chatplugin reload` after applying changes to configuration files.

## `/ad` command
You can easily test the ad you have just configured by typing `/ad send <your username> new-ad`.

Refer to the [Commands/Misc](https://github.com/ChatPlugin/ChatPlugin/wiki/Commands#misc) page for more info.