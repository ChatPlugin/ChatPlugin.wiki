<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>ping</code> in <code>config.yml</code></td>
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

This module allows players to check theirs or another player's ping in milliseconds and offers custom placeholders. It is possible to configure ranges to colorize the ping based on its value.

## Setup
The following snippet of code represents and explains the ping's configuration.

```yaml
ping:
  update-timeout-ms: 5000 # timeout between updates, in milliseconds
  qualities:
    excellent: 20 # first quality's max latency, in milliseconds (0-20)
    great: 50 # second quality's max latency, in milliseconds (21-50)
    good: 68 # ... (51-68)
    funny: 69 # ... (69-69)
    good-2: 100
    poor: 150
    bad: 200 # ... (151-200)
    unplayable: 201 # ... (201+)
```

The first and last qualities determine the first and last ping ranges (0-20, 201+).

### Adding qualities
To add a new quality or range, you just need to specify its ID and its max latency.

```yaml
ping:
  # ...ping's settings...
  qualities:
    # ...default qualities...
    new-quality: 250
```

> **Note:** Order does matter in the configuration above: make sure to insert new qualities in the correct place; example: 250 > 201, so put it last.

Once done, open `messages.yml` and any custom messages files present and insert the new quality's ID, color and text at `ping`:

```yaml
ping:
  # ...default qualities...
  new-quality: # new quality's ID
    color: '&0'
    text: '&0about to crash'
```

## `/ping` command
It is possible to check yours or another player's ping using the `/ping` command:

![/ping example](https://i.imgur.com/5JYjOMv.png)

Refer to the [Commands/User](/ChatPlugin/ChatPlugin/wiki/Commands#user) page for more info.