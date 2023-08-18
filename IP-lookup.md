<table>
  <tr>
    <th colspan="2"><strong>Module info</strong></th>
  </tr>
  <tr>
    <td>Configuration</td>
    <td align="center"><code>ip-lookup</code> in <code>config.yml</code></td>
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
    <td align="center">✔</td>
  </tr>
</table>

ChatPlugin includes an IP lookup module which is based on [MaxMind's GeoLite2 services](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data).

If you are using a multiple server setup (proxy) you have to configure the feature only on the proxy, however you have to - just - enable it on every server; requests from instances under the network will be handled by the proxy.

## Setup
Before you start, you need to follow these steps:
1. sign up for a free account from [MaxMind's website](https://www.maxmind.com/en/geolite2/signup) and fill the form with your info and data, then agree to their EULA
2. confirm your account by clicking the link they sent to your email address, set up a password and login
3. find "Manage license keys" in the sidebar and click on "Generate new license key"
4. click "No" in the dialogue which asks about GeoIP Update compatibility and click "Confirm"
5. copy the new key in a safe place as you will not be able to view it in full again

You will need to insert both the user ID and the key in the configuration shown below.

The following snippet of code represents and explains the IP lookup's configuration.

```yaml
ip-lookup:
  enabled: false # whether to enable or disable this module
  load-on-join: false # whether to lookup IPs of joined players
  method: REMOTE # read below
  database-folder: '{0}/files' # where to store the database; used by LOCAL method
  cache-time: 5m # read below
  maxmind-account:
    user-id: '' # MaxMind account's user ID
    key: '' # MaxMind account's key
  max-ips-stored: 10 # IPs stored per player; max = 15
```

> **Note:** this module is disabled by default.

The plugin currently supports 2 methods specifiable at `method`:
- `REMOTE`: makes remote requests to the MaxMind's website
- `LOCAL`: makes local requests handled by the local database; available on premium version only

Feature|`REMOTE`|`LOCAL`
-|:-:|:-:
Average response time|300-400 ms|0 ms
Max requests per day|1000|unlimited
Max requests per second|2/3|~500
[Anti ban evading system](/ChatPlugin/ChatPlugin/wiki/Join%E2%80%90quit#anti-ban-evading-system)|not supported|supported
Memory usage|N/A|very low
Disk usage|0 MB|~70 MB
Data age<sup>[1]</sup>|real time|depends

<sup>[1]</sup>: Data is gathered in real time when using the remote method, while local databases need to be updated to ensure data is always up to date: they are updated automatically once a month as soon as the server is restarted.

As you can see a local setup works better in most cases, but if you don't need extremely fast response times it's okay to use the remote one. Just make sure your server doesn't exceed 1000 requests per day. If you want more than 1K requests per day with the remote mode you can also consider upgrading your MaxMind account to a paid plan.

### Load on join option
This module can be configured at `load-on-join` to lookup a player's IP when they join the server. Enabling this will grant zero latency when you open the Playerinfo GUI and when you use the `/iplookup` command. Note that this option is different for each server and not present on the proxy.

**Warning:** this option will make a request every time a player joins your server. Thus, you have to make sure you will not exceed the 1000 requests per day if you are using the remote lookup method.

### Caching
Every IP lookup is cached for a short time to improve performance. You can change the duration at `cache-time`. Refer to the [Syntax/Timestamps](/ChatPlugin/ChatPlugin/wiki/Syntax#timestamps) page to find out the timestamp specifiable. Cache cannot be disabled entirely on a multi instance setup, but you can set it to very low values (like 5 seconds), although it is not recommended; values from 5 to 15 minutes should be perfect. Note that this option is different for each server. Usually values on server instances should be higher than the one set in the proxy. Online players' IP lookups are kept loaded until they leave the server.

## Placeholders
Every player's IP lookup request has a set of placeholders available which are described [here](https://github.com/ChatPlugin/ChatPlugin/wiki/Placeholders#ip-lookup).