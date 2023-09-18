> **Warning:** this page is outdated; it will be updated as soon as possible.

ChatPlugin comes with a rich and complete API available since version 1.8.0. The possibilities are endless: from sending a simple message translated in a player's language to creating custom interactive scoreboards that update automatically. Keep reading to discover how to do that.


<table>
  <tr>
    <td>
      <a href="/ChatPlugin/ChatPlugin/wiki/API#introduction"><strong>Introduction</strong></a>
        <br>&emsp;<a href="/ChatPlugin/ChatPlugin/wiki/API#package-organization">Package organization</a>
        <br>&emsp;<a href="/ChatPlugin/ChatPlugin/wiki/API#features-availability">Features availability</a>
      <br><a href="/ChatPlugin/ChatPlugin/wiki/API#managers"><strong>Managers</strong></a>
        <br>&emsp;<a href="/ChatPlugin/ChatPlugin/wiki/Actionbars">Getting a manager's instance</a>
        <br>&emsp;<a href="/ChatPlugin/ChatPlugin/wiki/Ads">Interacting with a manager</a>
        <br>&emsp;<a href="/ChatPlugin/ChatPlugin/wiki/Bossbars">Managers list</a>
        <br>&emsp;<a href="/ChatPlugin/ChatPlugin/wiki/Discord-integration">Adding a custom manager</a>
      <br><a href="/ChatPlugin/ChatPlugin/wiki/API#events"><strong>Events</strong></a>
        <br>&emsp;<a href="/ChatPlugin/ChatPlugin/wiki/API">Listening to events</a>
        <br>&emsp;<a href="/ChatPlugin/ChatPlugin/wiki/Building">Plugin reload event</a>
    </td>
  </tr>
</table>



## Index
[Introduction](/ChatPlugin/ChatPlugin/wiki/API#introduction)\
&nbsp; &nbsp; &nbsp; [Package organization](/ChatPlugin/ChatPlugin/wiki/API#package-organization)\
&nbsp; &nbsp; &nbsp; [Features availability](/ChatPlugin/ChatPlugin/wiki/API#features-availability)

[Managers](/ChatPlugin/ChatPlugin/wiki/API#managers)\
&nbsp; &nbsp; &nbsp; [Getting a manager's instance](/ChatPlugin/ChatPlugin/wiki/API#getting-a-managers-instance)\
&nbsp; &nbsp; &nbsp; [Interacting with a manager](/ChatPlugin/ChatPlugin/wiki/API#interacting-with-a-manager)\
&nbsp; &nbsp; &nbsp; [Managers list](/ChatPlugin/ChatPlugin/wiki/API#managers-list)\
&nbsp; &nbsp; &nbsp; [Adding a custom manager](/ChatPlugin/ChatPlugin/wiki/API#adding-a-custom-manager)

[Events](/ChatPlugin/ChatPlugin/wiki/API#events)\
&nbsp; &nbsp; &nbsp; [Listening to events](/ChatPlugin/ChatPlugin/wiki/API#listening-to-events)\
&nbsp; &nbsp; &nbsp; [ChatPluginReloadEvent](/ChatPlugin/ChatPlugin/wiki/API#chatpluginreloadevent)


[Custom configurations](/ChatPlugin/ChatPlugin/wiki/API#custom-configurations)\
&nbsp; &nbsp; &nbsp; [Loading and saving a configuration](/ChatPlugin/ChatPlugin/wiki/API#loading-and-saving-a-configuration)

[Custom GUIs](/ChatPlugin/ChatPlugin/wiki/API#custom-guis)\
&nbsp; &nbsp; &nbsp; [GUI types](/ChatPlugin/ChatPlugin/wiki/API#gui-types)\
&nbsp; &nbsp; &nbsp; [Loading a GUI](/ChatPlugin/ChatPlugin/wiki/API#loading-a-gui)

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
There are three main packages in [`me.remigio07.chatplugin.api`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/package-frame.html):
- `common`: contains code that run on both the server and the proxy implementations
- `server`: features and modules only available on Bukkit/Sponge environments
- `proxy`: features and modules only available on BungeeCord/Velocity environments

You **must not** interact with the other plugin's implementation's package. For example, calling a method from [`server.util.TPSManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/util/manager/TPSManager.html) on a Velocity proxy may throw [`ClassNotFoundException`](https://docs.oracle.com/javase/8/docs/api/java/lang/ClassCastException.html)s as its classes may not even be loaded by the class loader. Instead, classes inside of the `common` package are available and safe to use on both implementations.

### Features availability
As stated above, some features are not available/do not work the same way on both implementations. They are treated separately, so you should refer to the interested module's wiki page.

Note that even on the server implementation (Bukkit and Sponge environments) not all features are always available. Every module's wiki page presents a table which signals noteworthy information about its availability.

---

## Managers
Every feature or module in the plugin has its own manager class. For example, IP lookup is handled by the [`IPLookupManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/ip_lookup/IPLookupManager.html) class; to interact with anything you first need to obtain its manager's instance. Every manager implements the interface [`ChatPluginManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html), that contains some methods:
- [`load()`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html#load--): initializes the manager; do not call if the manager is already loaded
- [`unload()`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html#unload--): unloads the manager and disables its modules
- [`reload()`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html#reload--): unloads the manager, then loads it again
- [`isEnabled()`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html#isEnabled--): checks if the manager and its modules are enabled
- [`isReloadable()`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html#isReloadable--): checks if the manager will be reloaded on a plugin reload
- [`checkAvailability(boolean)`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html#checkAvailability-boolean-): checks if the manager may run on the current environment

### Getting a manager's instance
Additionally to the methods mentioned above, every (built-in) manager has a static method `getInstance()` that allows you to obtain the current manager's implementation's instance that you may interact with. Short example:

```java
import me.remigio07.chatplugin.api.server.chat.ChatManager;

// ...

ChatManager.getInstance();
```

...will return you the active chat manager's implementation's instance.

### Interacting with a manager
Getting managers' instances is all you need to interact with them. Here is an example on how to globally mute or unmute the chat using [`ChatManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/chat/ChatManager.html):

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
  
  1. [`LogManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/LogManager.html)
  2. [`ConfigurationManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/storage/configuration/ConfigurationManager.html)
  3. [`TaskManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/TaskManager.html)
  4. [`StorageManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/storage/StorageManager.html)
  5. [`ProxyManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/util/manager/ProxyManager.html)
  6. [`IPLookupManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/ip_lookup/IPLookupManager.html)
  7. [`LanguageManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/language/LanguageManager.html)
  8. [`RankManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/rank/RankManager.html)
  9. [`EventManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/event/EventManager.html)
  10. [`IntegrationManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/integration/IntegrationManager.html)
  11. [`AnticheatManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/integration/anticheat/AnticheatManager.html)
  12. [`VanishManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/util/manager/VanishManager.html)
  13. [`JoinMessageManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/join_quit/JoinMessageManager.html)
  14. [`QuitMessageManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/join_quit/QuitMessageManager.html)
  15. [`SwitchMessageManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/join_quit/SwitchMessageManager.html)
  16. [`JoinTitleManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/join_quit/JoinTitleManager.html)
  17. [`WelcomeMessageManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/join_quit/WelcomeMessageManager.html)
  18. [`AccountCheckManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/join_quit/AccountCheckManager.html)
  19. [`PlayerManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/player/PlayerManager.html)
  20. [`BanManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/punishment/ban/BanManager.html)
  21. [`BanwaveManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/punishment/ban/banwave/BanwaveManager.html)
  22. [`WarningManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/punishment/kick/KickManager.html)
  23. [`KickManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/punishment/kick/KickManager.html)
  24. [`MuteManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/punishment/mute/MuteManager.html)
  25. [`PlaceholderManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/util/manager/PlaceholderManager.html)
  26. [`SuggestedVersionManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/join_quit/SuggestedVersionManager.html)
  27. [`TPSManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/util/manager/TPSManager.html)
  28. [`PingManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/util/manager/PingManager.html)
  29. [`ChatManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/chat/ChatManager.html)
  30. [`FormattedChatManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/chat/FormattedChatManager.html)
  31. [`AntispamManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/chat/antispam/AntispamManager.html)
  32. [`PlayerPingManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/chat/PlayerPingManager.html)
  33. [`HoverInfoManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/chat/HoverInfoManager.html)
  34. [`InstantEmojisManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/chat/InstantEmojisManager.html)
  35. [`StaffChatManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/chat/StaffChatManager.html)
  36. [`ChatLogManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/chat/log/ChatLogManager.html)
  37. [`ScoreboardManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/scoreboard/ScoreboardManager.html)
  38. [`TablistManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/tablist/TablistManager.html)
  39. [`CustomSuffixManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/tablist/custom_suffix/CustomSuffixManager.html)
  40. [`BossbarManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/bossbar/BossbarManager.html)
  41. [`ActionbarManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/actionbar/ActionbarManager.html)
  42. [`AdManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/ad/AdManager.html)
  43. [`F3ServerNameManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/f3servername/F3ServerNameManager.html)
  44. [`GUIManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/server/gui/GUIManager.html)
  45. [`MoTDManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/motd/MoTDManager.html)
  46. [`DiscordIntegrationManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/discord/DiscordIntegrationManager.html)
  47. [`TelegramIntegrationManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/telegram/TelegramIntegrationManager.html)
</details>

<details>
  <summary><strong>Proxy (BungeeCord/Velocity) environments</strong></summary>
  
  1. [`LogManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/LogManager.html)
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

### Adding a custom manager
It is possible to add custom managers to the plugin to add new features through other plugins. To do it, create your manager's class and simply obtain the current instance of [`ChatPluginManagers`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManagers.html) to add it to the loaded managers' map. Note that it must implement the interface [`ChatPluginManager`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html) and override [`load()`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html#load--) and [`isEnabled()`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html#isEnabled--). Here's an example:

```java
package me.remigio07.chatplugin.example;

import me.remigio07.chatplugin.api.common.util.manager.ChatPluginManager;
import me.remigio07.chatplugin.api.common.util.manager.ChatPluginManagerException;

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
import me.remigio07.chatplugin.api.common.util.manager.ChatPluginManagers;

// ...

public void initialize() {
	ChatPluginManagers.getInstance().addManager(CustomChatPluginManager.class, new CustomChatPluginManager());
}
```

Now the manager will reload automatically along with the plugin, unless you override [`isReloadable()`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html#isReloadable--) (which defaults to `true`) and make it return `false`. In this case the manager will not be unloaded until the server is closed (or you do it manually through [`unload()`](https://remigio07.me/chatplugin/javadocs/me/remigio07/chatplugin/api/common/util/manager/ChatPluginManager.html#unload--)).

---

## Events
ChatPlugin offers a lot of custom events through the ones you can interact with it and customize their outcome.