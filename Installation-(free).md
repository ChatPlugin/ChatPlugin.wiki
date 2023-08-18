Follow this guide to properly install ChatPlugin (free version) in your server(s).

First of all, download the plugin's last JAR from SpigotMC, Bukkit or my website if you haven't already.

## Multi instance setup
The free version of ChatPlugin cannot be installed on a proxy (BungeeCord/Velocity): to do it you need the premium version. To run ChatPlugin (free version) on every server under the network with data being synchronized, you have two options:
- buy ChatPlugin (premium); recommended, it includes lots of other features like the punishment system
- use the same database for every server (read the section below)

Note that this kind of setup is not a replacement of the proxy plugin: some features will not work (as the F3 server name module, the global staff chat, some placeholders...) and some are not optimized (as the IP lookup).
\
\
If you wish to use this mode anyway, put the plugin in every Spigot server's plugins folder and (re)start all the servers. Please note that reloads are supported, but you cannot overwrite a JAR (if there was one already) while the server is running: doing so will cause lots of errors and no support will be given.
\
\
Once the server has started correctly all configurations files should have been created and loaded. Again, make sure to edit the database's folder if you use this mode.

## Single instance setup
The free version of ChatPlugin can be only installed on a Spigot server, so if you don't use a proxy you should follow this guide. To begin, simply put the downloaded JAR in your server's plugins folder and (re)start the server. Please note that reloads are supported, but you **cannot** overwrite a JAR (if there was one already) while the server is running: doing so will cause lots of errors and no support will be given.
\
\
Once the server has started correctly all configurations files should have been created and loaded.

## Database connection
Data storage is handled by a database created by the plugin. There are currently two supported database engines: H2 (recommended) and SQLite. The premium version offers MySQL support, too. You can choose which one to use by editing `storage.method` in config.yml. You can also choose what folder to save the files in (set the same folder for every server if you are using a multi instance setup) and the database name. Encryption is not supported yet but it will be added soon.
\
\
A plugin reload is necessary to make effective any change made to the database settings.

---

## Plugin update
To update the plugin to a newer version, follow these steps:
- stop the server (do **not** reload if you have to update!)
- upload/overwrite the old plugin JAR in the plugins folder
- start the server again

The plugin should print some info saying that the configurations' defaults values have been set; you **won't** lose any setting: the new default values required for the newer version to be run have been simply *added* to the file.