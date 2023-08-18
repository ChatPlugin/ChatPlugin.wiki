<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>tps</code> in <code>config.yml</code></td>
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

This module allows players to check the server's current TPS and offers custom placeholders. It is possible to configure ranges to colorize the TPS based on its value.

## Setup
The following snippet of code represents and explains the TPS's configuration.

```yaml
tps:
  update-timeout-ms: 5000 # timeout between updates, in milliseconds
  20-tps-cap:
    enabled: false # whether to cap TPS to 20.0
    add-wildcard: false # whether to add * before the number if it exceeds 20.0
  enable-command: true # whether to override Spigot's /tps (not applicable on Sponge)
  qualities:
    excellent: 19.5 # first quality's minimum TPS (19.5+)
    great: 19 # second quality's minimum TPS (19.0-19.4̅9)
    good: 18
    poor: 17
    bad: 16 # ... (16.0-16.̅9)
    unplayable: 15 # ... (0-15.̅9)
```

The first and last qualities determine the first and last TPS ranges (19.5+, 0-15.̅9).

### Adding qualities
To add a new quality or range, you just need to specify its ID and its minimum TPS.

```yaml
tps:
  # ...TPS's settings...
  qualities:
    new-quality: 19.7
    # ...default qualities...
```

> **Note:** Order does matter in the configuration above: make sure to insert new qualities in the correct place; example: 19.7 > 19.5, so put it first.

Once done, open `messages.yml` and any custom messages files present and insert the new quality's ID, color and text at `tps-qualities`:

```yaml
tps-qualities:
  # ...default qualities...
  new-quality: # new quality's ID
    color: '&9'
    text: '&90% lag'
```

## `/tps` command
It is possible to check the server's current TPS using the `/tps` command:

![/tps example](https://i.imgur.com/tSh9w9N.png)

Refer to the [Commands/Misc](/ChatPlugin/ChatPlugin/wiki/Commands#misc) page for more info.