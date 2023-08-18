<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>languages</code> in <code>config.yml</code></td>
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

One of the plugin's most interesting features is the multi languages support. You can create as many languages as you want; players will be able to change theirs with just a command. This module translates every line of text sent to the player if the translation is present, otherwise it will default to the main language's one, which is always present.

If you are running a multiple server setup (proxy) you have to configure the feature on every instance under your network; languages are not handled by the proxy.

## Setup
The following snippet of code represents and explains the languages' configuration.

```yaml
languages:
  main-language-id: english # default language's ID
  detector:
    enabled: false # whether to enable the language detector
    method: CLIENT_LOCALE # read below
    delay-ms: 5000 # delay to wait before detecting the language, in milliseconds
  command:
    cooldown: 5m # cooldown to wait between language changes
    commands: [] # read below
  english: # main language's ID
    display-name: '&fEnglish' # main language's display name, shown to players
  italian: # other language's ID
    display-name: '&fitaliano'
    country-codes: # read below
    - IT
```

### Language detection
It is possible to detect a player's language the first time they join the server and ask them if they would like to set it as their language:

![Language detection example](https://i.imgur.com/1xv2BTR.png)

The plugin currently supports 2 methods specifiable at `detector.method`:
- `CLIENT_LOCALE`: performs detection by checking the client's language settings
- `GEOLOCALIZATION`: performs detection by checking IP lookups' countries; requires [IP lookup](/ChatPlugin/ChatPlugin/wiki/IP-lookup)

When using the `CLIENT_LOCALE` option, make sure to wait a `delay-ms` of at least 4-5 seconds, otherwise the language may not be detected.

### Custom commands
When a player's language is changed, the commands found at `command.commands` are executed in order by the console. If you need the command to be executed by the player instead, just put a `p: ` before the command. Example: `p: say Hello!` will make the player say "Hello!" when they change their language.

This is useful if you have other plugins that support multiple languages but require a command to change them.

#### Placeholders
The following placeholders may be used at `command.commands`:
- `{id}`: the new language's ID (ex. "english")
- `{player}`: the player's name
- `{uuid}`: the player's UUID

### Adding languages
To add a new language, you just need to specify its ID and its display name. The ID has to respect the following pattern: [`^[a-zA-Z0-9-_]{2,36}$`](https://regex101.com/r/9iSnkI/1).

```yaml
languages:
  # ...languages' settings...
  # ...default languages...
  spanish: # ID - required
    display-name: '&fespañol' # display name - required
    country-codes: # country codes - optional
    - ES # Spain
    - MX # Mexico
    - CO # Colombia
    - AR # Argentina
    - PE # Peru
    - VE # Venezuela
    - CL # Chile
    - GT # Guatemala
    - EC # Ecuador
    - BO # Bolivia
    - CU # Cuba
    - DO # Dominican Republic
    - HN # Honduras
    - PY # Paraguay
    - SV # El Salvador
    - NI # Nicaragua
    - CR # Costa Rica
    - PA # Panama
    - UY # Uruguay
    - GQ # Equatorial Guinea
```

At `country-codes` you should specify the list of [ISO 3166 country codes](https://wikipedia.org/wiki/ISO_3166-1_alpha-2) that represent countries where the language you are setting up is spoken.

Once done, follow these steps:
1. open the `ChatPlugin/custom-messages` folder and create a new file called `messages-spanish.yml` (use the actual ID)
2. copy and paste the content of the original `messages.yml` file into the file you have just created
3. translate every message in the new language
4. open every file containing messages (see the list below) and add translations for the language
5. save the modified files
6. perform a `/chatplugin reload` and check if no errors are given in the console

Remember that if you are using a proxy you have to setup the language on every server under the network.

## Files containing translations
The following files, sorted alphabetically, contain translations:
- `actionbars.yml`: different texts for every language
- `ads.yml`: different ads for every language
- `bossbars.yml`: different titles for every language
- `chat.yml`: at `chat.hover-info.player.hovers` and `chat.hover-info.url.hovers`
- `f3-server-names.yml`: different F3 server names for every language
- `join-quit-modules.yml`: different messages for every language
- `motd.yml`: different MoTDs for every language
- `ranks.yml`: different descriptions for every language
- `tablists.yml`: different headers and footers for every language
- `guis/*.yml`: different titles, open actions and icons for every language
- `scoreboards/*.yml`: different titles and lines for every language

## `/language` command
Depending on the version of ChatPlugin you are running, `/language <language>` (free) or `/language>` (premium) command is available.

Refer to the [Commands/User](https://github.com/ChatPlugin/ChatPlugin/wiki/Commands#user) page for more info.