# Recognized IDs
In this section you can find both the material and sound IDs recognized by ChatPlugin depending on the current environment and version.

Version|Bukkit material IDs|Bukkit sound IDs|Sponge material IDs|Sponge sound IDs
:-:|:-:|:-:|:-:|:-:
1.8|[HelpChat](https://helpch.at/docs/1.8.8/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.8.8/org/bukkit/Sound.html)|[GitHub](https://github.com/SpongePowered/SpongeAPI/blob/v4.1.0/src/main/java/org/spongepowered/api/item/ItemTypes.java#L36-L710)|[GitHub](https://github.com/SpongePowered/SpongeAPI/blob/v4.1.0/src/main/java/org/spongepowered/api/effect/sound/SoundTypes.java#L36-L526)
1.9|[HelpChat](https://helpch.at/docs/1.9.4/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.9.4/org/bukkit/Sound.html)|❌ - see 1.10<sup>[1]</sup>|❌ - see 1.10
1.10|[HelpChat](https://helpch.at/docs/1.10.2/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.10.2/org/bukkit/Sound.html)|[GitHub](https://github.com/SpongePowered/SpongeAPI/blob/v5.1.0/src/main/java/org/spongepowered/api/item/ItemTypes.java#L36-L778)|[GitHub](https://github.com/SpongePowered/SpongeAPI/blob/v5.1.0/src/main/java/org/spongepowered/api/effect/sound/SoundTypes.java#L36-L970)
1.11|[HelpChat](https://helpch.at/docs/1.11.2/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.11.2/org/bukkit/Sound.html)|[GitHub](https://github.com/SpongePowered/SpongeAPI/blob/v6.0.0/src/main/java/org/spongepowered/api/item/ItemTypes.java#L36-L820)|[GitHub](https://github.com/SpongePowered/SpongeAPI/blob/v6.0.0/src/main/java/org/spongepowered/api/effect/sound/SoundTypes.java#L36-L1037)
1.12|[HelpChat](https://helpch.at/docs/1.12.2/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.12.2/org/bukkit/Sound.html)|[GitHub](https://github.com/SpongePowered/SpongeAPI/blob/v7.4.0/src/main/java/org/spongepowered/api/item/ItemTypes.java#L36-L870)|[GitHub](https://github.com/SpongePowered/SpongeAPI/blob/v7.4.0/src/main/java/org/spongepowered/api/effect/sound/SoundTypes.java#L36-L1149)
1.13|[HelpChat](https://helpch.at/docs/1.13.2/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.13.2/org/bukkit/Sound.html)|❌<sup>[2]</sup>|❌
1.14|[HelpChat](https://helpch.at/docs/1.14.4/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.14.4/org/bukkit/Sound.html)|❌|❌
1.15|[HelpChat](https://helpch.at/docs/1.15.2/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.15.2/org/bukkit/Sound.html)|❌|❌
1.16|[HelpChat](https://helpch.at/docs/1.16.5/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.16.5/org/bukkit/Sound.html)|❌|❌
1.17|[HelpChat](https://helpch.at/docs/1.17.1/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.17.1/org/bukkit/Sound.html)|❌|❌
1.18|[HelpChat](https://helpch.at/docs/1.18.2/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.18.2/org/bukkit/Sound.html)|❌|❌
1.19|[HelpChat](https://helpch.at/docs/1.19.4/org/bukkit/Material.html)|[HelpChat](https://helpch.at/docs/1.19.4/org/bukkit/Sound.html)|❌|❌
1.20|[SpigotMC](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)|[SpigotMC](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)|❌|❌

<sup>[1]</sup>: Sponge has not published API code (or it is no longer available) for 1.9 versions.
<br><sup>[2]</sup>: Last stable Sponge version available runs 1.12.2.

# Timestamps
Time periods and durations in ChatPlugin are expressed in a way that supports the following timestamps:

Timestamp|Identifier(s)|Value (ms)
:-:|:-:|:-:
Second|s, S|1000<br>= 1 * 10<sup>3</sup>
Minute|m|60000<br>= 6 * 10<sup>4</sup>
Hour|h, H|3600000<br>= 3.6 * 10<sup>6</sup>
Day|d, D|86400000<br>= 8.64 * 10<sup>7</sup>
Week|w, W|604800000<br>= 6.048 * 10<sup>8</sup>
Month|M|2592000000<br>= 2.592 * 10<sup>9</sup>
Year|y, Y|31536000000<br>= 3.1536 * 10<sup>10</sup>

They are used by the punishments' system, in configuration files and by some other modules.
Here is an example of the accepted format: `23d,7h,39s`.
Input string must not contain spaces and timestamps must be divided by a comma.