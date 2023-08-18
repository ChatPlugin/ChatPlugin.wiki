<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>tablists.yml</code></td>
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

Tablists in Minecraft Vanilla are boring player lists that allow little customization, but ChatPlugin makes the most of their potential and lets you use custom tags and create animated headers and footers. This module prints them in configurable time intervals. They can be used to show useful information and reminders or, more generally, advertisements:

![Example tablist](https://i.imgur.com/LyExBaW.png)

<table>
  <tr>
    <td>
      <strong>Sub-modules</strong>
      <br>&emsp;<a href="#custom-suffix">Custom suffix</a>
    </td>
  </tr>
</table>

<details>
  <summary>Default configuration (<code>tablists.yml</code> in 1.8+)</summary>
  
  ```yaml
  tablists:
    settings:
      enabled: true
      random-order: false
      sending-timeout-ms: 500
      placeholder-types:
      - SERVER
      - PLAYER
      - INTEGRATIONS
      custom-suffix:
        enabled: true
        displayed-value: '{ping}'
        render-type: INTEGER
        placeholder-types:
        - PLAYER
    tl-0:
      headers:
        english: |-
          &eWelcome to the server, &f{player}&e!
          &aBe respectful and have fun!
        italian: |-
          &eBenvenuti nel server, &f{player}&e!
          &aSiate rispettosi e divertitevi!
      footers:
        english: '&bRemember to vote us &feveryday&b!'
        italian: '&bRicorda di votarci &fogni giorno&b!'
    tl-1:
      headers:
        english: |-
          &eWelcome to the server, &f{player}&e!
          &cBe respectful and have fun!
        italian: |-
          &eBenvenuti nel server, &f{player}&e!
          &cSiate rispettosi e divertitevi!
      footers:
        english: '&9Remember to vote us &feveryday&9!'
        italian: '&9Ricorda di votarci &fogni giorno&9!'
  ```
</details>

## Setup
The following snippet of code represents and explains the tablists' configuration.

```yaml
tablists:
  settings:
    enabled: true # whether to enable or disable this module
    random-order: false # whether to use a random order when sending the tablists
    sending-timeout-ms: 500 # timeout between sendings, in milliseconds
    placeholder-types: # read below
    - SERVER
    - PLAYER
    - INTEGRATIONS
```

Just like for the other modules, you have to specify which placeholder types you wish to use. Refer to the [Placeholders](https://github.com/ChatPlugin/ChatPlugin/wiki/Placeholders) page for more info.

### Adding tablists
To add a new tablist, you just need to specify its ID, its headers and its footers. Note that they support [multi line strings](https://yaml-multiline.info/).
The ID has to respect the following pattern: [`^[a-zA-Z0-9-_]{2,36}$`](https://regex101.com/r/9iSnkI/1).

```yaml
tablists:
  settings:
    # ...tablists' settings...
  # ...default tablists...
  new-tablist: # ID - required
    headers: # required
      english: |- # main language's translation - required
        &eWelcome to the server, &f{player}&e!
        &aBe respectful and have fun!
      italian: |- # other language's translation - optional
        &eBenvenuti nel server, &f{player}&e!
        &aSiate rispettosi e divertitevi!
    footers: # required
      english: '&aCheck out our &9Discord servery&a!' # main language's translation - required
      italian: '&bDai un''occhiata al nostro &9server Discord&a!' # other language's translation - optional
```

You can always specify values of `''` (an empty string) to reset the header/footer.

Remember to perform `/chatplugin reload` after applying changes to configuration files.

# Custom suffix
<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>tablists.settings.custom-suffix</code> in <code>tablists.yml</code></td>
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

This module displays either a yellow number or red hearts after the players' names in the tablist.

## Setup

```yaml
tablists:
  settings:
    # ...tablists' settings...
    custom-suffix:
      enabled: true # whether to enable or disable this module
      displayed-value: '{ping}' # what to display as custom suffix
      render-type: INTEGER # how to display the custom suffix
      placeholder-types: # read above
      - PLAYER
```

Note that `displayed-value` accepts either a fixed value or a placeholder that represents a numeric value.

The plugin currently supports 2 render types specifiable at `render-type`:
* `INTEGER` - displays a yellow integer after the player's name
* `HEARTS` - displays red hearts after the player's name; supports the `{health}` placeholder only

![HEARTS render type](https://i.imgur.com/rKV2oVM.png)