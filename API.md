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

You **must not** interact with the other plugin's implementation's package. For example, calling a method from `server.util.TPSManager` on a Velocity proxy will throw a `ClassNotFoundException` as that class is not even loaded by the class loader. Instead, classes inside of `common` are available and safe to use on both implementations.

### Features availability
As stated above, some features are not available/do not work the same way on both implementations. They are treated separately (in other wiki's pages), so you should refer to the interested module's page.

Note that even on the server implementation (Bukkit and Sponge environments) not all features are always available: check [this](/ChatPlugin/ChatPlugin/wiki/Features-availability) page to compare the two versions.

---

## Managers
Every feature or module in the plugin has its own manager class. For example, IP lookup is handled by the `IPLookupManager` class; to interact with anything you first need to obtain its manager's instance. Every manager implements the interface `ChatPluginManager`, that contains some methods:
- `load()`: initialize (or reload) the manager; do not call if the manager is loaded already
- `unload()`: unload the manager and disable its modules
- `isEnabled()`: check if the manager and its modules are enabled
- `isReloadable()`: check if the manager will be reloaded on a plugin reload

### Getting a manager's instance
Additionally to the methods mentioned above, every manager has a static method `getInstance()` that allows you to obtain the current manager's implementation's instance that you may interact with. Short example:

```java
import me.remigio07_.chatplugin.api.server.chat.ChatManager;

// ...

ChatManager.getInstance();
```

...is returning you the active chat manager's implementation's instance.

### Interacting with a manager
Getting managers' instances is all you need to interact with them. Here is an example on how to globally mute or unmute the chat using `ChatManager`:

```java
import me.remigio07_.chatplugin.api.server.chat.ChatManager;

// ...

public void setChatMuted(boolean chatMuted) {
    ChatManager.getInstance().setChatMuted(chatMuted);
}
```

Super easy, isn't it?

### Managers list
These lists represents the managers available on the proxy and the server implementations on the plugin. They follow this order when enabled (click one of the spoilers):

<details>
  <summary><strong>Server</strong></summary>
  <li>LogManager
  <li>ConfigurationManager
  <li>TaskManager
  <li>DatabaseManager
  <li>IPLookupManager
  <li>LanguageManager
  <li>ProxyManager
  <li>RankManager
  <li>EventManager
  <li>IntegrationManager
  <li>AntiCheatManager
  <li>VanishManager
  <li>JoinMessageManager
  <li>QuitMessageManager
  <li>SwitchMessageManager
  <li>JoinTitleManager
  <li>MoTDManager
  <li>SuggestedVersionManager
  <li>PlayerManager
  <li>BanManager
  <li>BanwaveManager
  <li>WarningManager
  <li>KickManager
  <li>MuteManager
  <li>PlaceholderManager
  <li>TPSManager
  <li>PingManager
  <li>ChatManager
  <li>StaffChatManager
  <li>HoverInfoManager
  <li>AntiSpamManager
  <li>FormattedChatManager
  <li>InstantEmojisManager
  <li>PlayerPingManager
  <li>ScoreboardManager
  <li>TablistManager
  <li>BossbarManager
  <li>ActionbarManager
  <li>AdManager
  <li>F3ServerNameManager
  <li>GUIManager
  <li>DiscordIntegrationManager
  <li>TelegramIntegrationManager
</details>

<details>
  <summary><strong>Proxy (TODO: fix)</strong></summary>
  <li>LogManager
  <li>ConfigurationManager
  <li>TaskManager
  <li>DatabaseManager
  <li>ProxymessageManager
  <li>IPLookupManager
  <li>PlayerManager
  <li>BanManager
  <li>BanwaveManager
  <li>WarningManager
  <li>KickManager
  <li>MuteManager
  <li>EventManager
  <li>ServerRefreshManager
  <li>DiscordIntegrationManager
  <li>TelegramIntegrationManager
</details>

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