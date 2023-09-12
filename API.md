> **Warning:** this page is outdated; it will be updated as soon as possible.

ChatPlugin comes with a rich and complete API available since version 1.8.0. The possibilities are endless: from sending a simple message translated in a player's language to creating custom interactive scoreboards that update automatically. Keep reading to discover how to do that.

## Index
[Introduction](/ChatPlugin/ChatPlugin/wiki/Developer-API#introduction)\
&nbsp; &nbsp; &nbsp; [Package organization](/ChatPlugin/ChatPlugin/wiki/Developer-API#package-organization)\
&nbsp; &nbsp; &nbsp; [Features availability](/ChatPlugin/ChatPlugin/wiki/Developer-API#features-availability)

[Managers](/ChatPlugin/ChatPlugin/wiki/Developer-API#managers)\
&nbsp; &nbsp; &nbsp; [Getting a manager's instance](/ChatPlugin/ChatPlugin/wiki/Developer-API#getting-a-managers-instance)\
&nbsp; &nbsp; &nbsp; [Interacting with a manager](/ChatPlugin/ChatPlugin/wiki/Developer-API#interacting-with-a-manager)\
&nbsp; &nbsp; &nbsp; [Managers list](/ChatPlugin/ChatPlugin/wiki/Developer-API#managers-list)\
&nbsp; &nbsp; &nbsp; [Adding a custom manager](/ChatPlugin/ChatPlugin/wiki/Developer-API#adding-a-custom-manager)

[Events](/ChatPlugin/ChatPlugin/wiki/Developer-API#events)\
&nbsp; &nbsp; &nbsp; [Listening to events](/ChatPlugin/ChatPlugin/wiki/Developer-API#listening-to-events)\
&nbsp; &nbsp; &nbsp; [ChatPluginReloadEvent](/ChatPlugin/ChatPlugin/wiki/Developer-API#chatpluginreloadevent)


[Custom configurations](/ChatPlugin/ChatPlugin/wiki/Developer-API#custom-configurations)\
&nbsp; &nbsp; &nbsp; [Loading and saving a configuration](/ChatPlugin/ChatPlugin/wiki/Developer-API#loading-and-saving-a-configuration)

[Custom GUIs](/ChatPlugin/ChatPlugin/wiki/Developer-API#custom-guis)\
&nbsp; &nbsp; &nbsp; [GUI types](/ChatPlugin/ChatPlugin/wiki/Developer-API#gui-types)\
&nbsp; &nbsp; &nbsp; [Loading a GUI](/ChatPlugin/ChatPlugin/wiki/Developer-API#loading-a-gui)

[Plugin messages]()\
&nbsp; &nbsp; &nbsp; [Sending/receiving a plugin message]()\
&nbsp; &nbsp; &nbsp; [Plugin messages list]()

[Discord integration]()\
&nbsp; &nbsp; &nbsp; [JDA's libraries]()\
&nbsp; &nbsp; &nbsp; [Interacting with the bot]()

[Telegram integration (WIP)]()\
&nbsp; &nbsp; &nbsp; [Telegram Bots' libraries]()\
&nbsp; &nbsp; &nbsp; [Interacting with the bot]()

---

## Introduction
As you may have read [here](/ChatPlugin/ChatPlugin/tree/main/ChatPluginLoader#readme), ChatPlugin's JAR is composed of the loader which contains the API (and is common to both free and paid version) and the implementation's JAR which contains the real stuff. Because of this structure, you cannot interact with the implementation's classes as they are loaded through a class loader that is child of the one used to load other plugins. You can use reflection methods to do that, but it is not recommended (and it is useless: the API should cover every need).

As always, feel free to suggest new features and additions through our [Discord server](https://discord.gg/CPtysXTfQg) or here on GitHub.

### Package organization
There are three main packages in `me.remigio07_.chatplugin.api`:
- `common`: contains code that run on both the server and the proxy implementations
- `server`: features and modules only available on Bukkit/Sponge environments
- `proxy`: features and modules only available on BungeeCord/Velocity environments

You **must not** interact with the other plugin's implementation's package. For example, calling a method from `server.util.TPSManager` on a Velocity proxy may throw `ClassNotFoundException`s as its classes may not even be loaded by the class loader. Instead, classes inside of `common` are available and safe to use on both implementations.

### Features availability
As stated above, some features are not available/do not work the same way on both implementations. They are treated separately, so you should refer to the interested module's wiki page.

Note that even on the server implementation (Bukkit and Sponge environments) not all features are always available. Every module's wiki page presents a table which signals noteworthy information about its availability.

---

## Managers
Every feature or module in the plugin has its own manager class. For example, IP lookup is handled by the `IPLookupManager` class; to interact with anything you first need to obtain its manager's instance. Every manager implements the interface `ChatPluginManager`, that contains some methods:
- `load()`: initializes the manager; do not call if the manager is already loaded
- `unload()`: unloads the manager and disables its modules
- `reload()`: unloads the manager, then loads it again
- `isEnabled()`: checks if the manager and its modules are enabled
- `isReloadable()`: checks if the manager will be reloaded on a plugin reload
- `checkAvailability(boolean)`: checks if the manager may run on the current environment

### Getting a manager's instance
Additionally to the methods mentioned above, every (built-in) manager has a static method `getInstance()` that allows you to obtain the current manager's implementation's instance that you may interact with. Short example:

```java
import me.remigio07.chatplugin.api.server.chat.ChatManager;

// ...

ChatManager.getInstance();
```

...will return you the active chat manager's implementation's instance.

### Interacting with a manager
Getting managers' instances is all you need to interact with them. Here is an example on how to globally mute or unmute the chat using `ChatManager`:

```java
import me.remigio07.chatplugin.api.server.chat.ChatManager;

// ...

public void setChatMuted(boolean chatMuted) {
    ChatManager.getInstance().setChatMuted(chatMuted);
}
```

Super easy, isn't it?

### Managers list
These lists represent the managers available on the proxy and the server implementations on the plugin. They follow this order when enabled (click one of the spoilers):

<details>
  <summary><strong>Server (Bukkit/Sponge) environments</strong></summary>
  
  <ol>
    <li>LogManager</li>
    <li>ConfigurationManager</li>
    <li>TaskManager</li>
    <li>DatabaseManager</li>
    <li>IPLookupManager</li>
    <li>LanguageManager</li>
    <li>ProxyManager</li>
    <li>RankManager</li>
    <li>EventManager</li>
    <li>IntegrationManager</li>
    <li>AntiCheatManager</li>
    <li>VanishManager</li>
    <li>JoinMessageManager</li>
    <li>QuitMessageManager</li>
    <li>SwitchMessageManager</li>
    <li>JoinTitleManager</li>
    <li>MoTDManager</li>
    <li>SuggestedVersionManager</li>
    <li>PlayerManager</li>
    <li>BanManager</li>
    <li>BanwaveManager</li>
    <li>WarningManager</li>
    <li>KickManager</li>
    <li>MuteManager</li>
    <li>PlaceholderManager</li>
    <li>TPSManager</li>
    <li>PingManager</li>
    <li>ChatManager</li>
    <li>StaffChatManager</li>
    <li>HoverInfoManager</li>
    <li>AntiSpamManager</li>
    <li>FormattedChatManager</li>
    <li>InstantEmojisManager</li>
    <li>PlayerPingManager</li>
    <li>ScoreboardManager</li>
    <li>TablistManager</li>
    <li>BossbarManager</li>
    <li>ActionbarManager</li>
    <li>AdManager</li>
    <li>F3ServerNameManager</li>
    <li>GUIManager</li>
    <li>DiscordIntegrationManager</li>
    <li>TelegramIntegrationManager</li>
  </ol>
</details>

<details>
  <summary><strong>Proxy (BungeeCord/Velocity) environments</strong></summary>
  
  1. [`LogManager`](XD)
  2. [`ConfigurationManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/storage/configuration/ConfigurationManager.html)
  3. [`TaskManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/TaskManager.html)
  4. [`StorageManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/storage/StorageManager.html)
  5. [`IPLookupManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/ip_lookup/IPLookupManager.html)
  6. [`ProxyMessageManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/proxy/util/manager/ProxyMessageManager.html)
  7. [`PlayerManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/player/PlayerManager.html)
  8. [`BanManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/punishment/ban/BanManager.html)
  9. [`BanwaveManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/punishment/ban/banwave/BanwaveManager.html)
  10. [`WarningManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/punishment/kick/KickManager.html)
  11. [`KickManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/punishment/kick/KickManager.html)
  12. [`MuteManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/punishment/mute/MuteManager.html)
  13. [`EventManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/event/EventManager.html)
  14. [`IntegrationManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/integration/IntegrationManager.html)
  15. [`MoTDManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/motd/MoTDManager.html)
  16. [`DiscordIntegrationManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/discord/DiscordIntegrationManager.html)
  17. [`TelegramIntegrationManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/telegram/TelegramIntegrationManager.html)
</details>
------------------------------------------------------------------- HERE
### Adding a custom manager
It is possible to add custom managers to the plugin to add new features through other plugins. To do it, create your manager's class and simply obtain the current instance of `ChatPluginManagers` to add it to the loaded managers map. Note that it must implement the interface `ChatPluginManager`. Here's an example:

```java
package me.remigio07_.chatplugin.example;

import me.remigio07_.chatplugin.api.common.util.manager.ChatPluginManager;
import me.remigio07_.chatplugin.api.common.util.manager.ChatPluginManagerException;

public class CustomChatPluginManager implements ChatPluginManager {

    private boolean enabled;
    
    @Override
    public void load() throws ChatPluginManagerException {
        enabled = true;
        // load the manager
    }
    
    @Override
    public void unload() throws ChatPluginManagerException {
        enabled = false;
        // unload the manager
    }
    
    @Override
    public void isEnabled() {
        return enabled;
    }

}
```

Then, add it to the loaded managers and load it:

```java
import me.remigio07_.chatplugin.api.common.util.manager.ChatPluginManagers;

// ...

public void initialize() {
    ChatPluginManagers.getInstance().addManager(CustomChatPluginManager.class, new CustomChatPluginManager());
}
```

Now the manager will reload automatically along with the plugin, unless you override `isReloadable()` (which defaults to `true`) and make it return `false`. In this case the manager will not be unloaded until the server is closed (or you do it manually through `unload()`).

---

## Events
ChatPlugin offers a lot of custom events through the ones you can interact with it and customize their outcome.