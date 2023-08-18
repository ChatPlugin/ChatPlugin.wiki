ChatPlugin offers a lot of integrated placeholders which can be used in the plugin's and in other plugins' messages using PlaceholderAPI or MVdWPlaceholderAPI; see the Integrations section to know how to use these two plugins.
There are four types of placeholders which can be specified for basically every message (example: check `tablists.settings.placeholder-types` in tablists.yml). You can select just the types you need to replace just certain placeholders and then save resources.
Here are the four types:
- `JUST_NAME`: it contains only the {player} placeholder which indicates a player's name.
- `PLAYER`: players-related placeholders (example: {prefix}, {ip_address}, {ping}...)
- `SERVER`: represents server-related placeholders (example: {online}, {date}, {uptime}...)
- `INTEGRATIONS`: other plugins' placeholders hooked *natively*; see Integrations section

Note: every placeholder specified in the plugin's messages must be closed in `{}`; the ones specified through PlaceholderAPI use `%%` instead (example: %ping%).
## Player placeholders
### Misc
- `player`: player's name
- `uuid`: player's UUID
- `ip_address`: player's IP address
- `health`: player's health, integer
- `max_health`: player's max health, integer (ex. 20)
- `food`: player's food level, integer (max: 20)
- `xp`: player's experience level, integer
- `x`: player's X coordinate, integer
- `y`: player's Y coordinate, integer
- `z`: player's Z coordinate, integer
- `yaw`: player's head's yaw, float (ex. 90.0)
- `pitch`: player's head's pitch, float
- `world`: player's world's name
- `online_world`: online players in current world
- `vanished_world`: vanished players in current world
- `gamemode`: player's gamemode (ex. adventure)
- `ping`: player's ping in ms, integer
- `ping_format`: formatted ping with color
- `language`: player's language's name
- `last_login`: last login time (ex. 1 hour, 36 minutes)
- `time_played`: time played on current server

### Rank
- `rank`: player's rank's ID
- `prefix`: player's rank's prefix
- `suffix`: player's rank's suffix
- `tag_prefix`: player's rank's tag's prefix
- `tag_suffix`: player's rank's tag's suffix
- `tag_color`: player's rank's tag's color (ex. &e&l)
- `chat_color`: player's rank's chat color
- `rank_description`: player's rank's description

### IP lookup
- `isp`: player's Internet Service Provider
- `continent`: player's continent
- `country`: player's country
- `subdivisions`: geo-subdivisions (ex. France's depts.)
- `city`: city; may be null: "unknown location"
- `country_code`: country code; may be null: "unknown country code"
- `postal_code`: postal code; may be null: "unknown postal code"
- `latitude`: player's latitude coordinate (ex. 23.834)
- `longitude`: player's longitude coordinate
- `accuracy_radius_km`: accuracy radius in kilometers
- `accuracy_radius_mi`: accuracy radius in miles
- `accuracy_radius_nm`: accuracy radius in nautical miles

### Database stats
- `player_id`: player's ID in database, integer
- `player_bans`: player's total bans in database
- `player_warnings`: player's total warnings in database
- `player_kicks`: player's total kicks in database
- `player_mutes`: player's total mutes in database
- `messages_sent`: player's total messages sent

## Server placeholders
### Misc
- `online`: local online players excluding vanished ones
- `online_total`: global online players (proxy's total)
- `max_players`: max players amount (Spigot only)
- `vanished`: vanished players amount
- `server_date`: server date (format via messages.yml)
- `enabled_worlds`: enabled worlds amount (config.yml)
- `enabled_players`: enabled/loaded players amount
- `startup_time`: plugin's startup time in ms
- `last_reload_time`: plugin's last reload's time in ms
- `uptime`: server's uptime (ex. 5 hour, 29 minutes)

### Version
- `plugin_version`: ChatPlugin version (ex. 1.3.0)
- `server_version`: current Spigot version (ex. 1.14.4)
- `server_nms_version`: current NMS version (ex. v1_14_R3)
- `server_java_version`: Java version (ex. 11.1.0)
- `server_protocol`: Spigot version's protocol (ex. 498)

### Proxy
- `server_id`: server's ID set in config.yml
- `server_display_name`: server's display name

### Database stats
- `total_players`: total players in database, integer
- `total_bans`: total registered bans in database
- `total_warnings`: total registered warnings in database
- `total_kicks`: total registered kicks in database
- `total_mutes`: total registered mutes in database

### Memory & storage
- `max_memory`: max RAM the JVM will attempt to use
- `total_memory`: allocated RAM for the server
- `used_memory`: currently used RAM (total - free)
- `free_memory`: available RAM amount
- `total_storage`: SSD/HDD max capacity in GB (ex. 240.0)
- `used_storage`: used storage amount in GB
- `free_storage`: free storage amount in GB

### TPS
- `tps_1_min`: last 1 minute's average TPS (ex. 19.95)
- `tps_5_min`: last 5 minutes' average TPS
- `tps_15_min`: last 15 minutes' average TPS
- `tps_1_min_format`: formatted last 1m TPS with color
- `tps_5_min_format`: formatted last 5m TPS with color
- `tps_15_min_format`: formatted last 15m TPS with color

### System
- `server_os_name`: current OS' name (ex. Linux)
- `server_os_arch`: current OS' architecture (ex. amd64)
- `server_os_version`: current OS' version (ex. 10.0)
- `active_threads`: active threads amount, integer

## Integrations placeholders
### ViaVersion/ProtocolSupport
- `version`: player's current version
- `version_protocol`: player's current version's protocol (ex. 498)

### Essentials(X)/Vault
- `balance`: player's balance (ex. 35.97)