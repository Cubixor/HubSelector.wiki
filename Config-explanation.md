**Below are all plugin configuration files, with comments describing all options.**

<details>
  <summary>config.yml</summary>
  
```
# HubSelector - config.yml v1.0

# Socket server is used to communicate between spigot and bungee servers.
# Socket server port is a port that socket server will be started on.
# It can be any free port.
socket-server-port: 3000

# The way that players are placed on hub when they join.
#
# Use RANDOM to put players on random server.
# Use LEAST-PLAYERS to put players on server with the least number of players.
# Use MAX-PLAYERS to put players on server with the highest number of players.
# Use FIRST-AVAILABLE to put players on first available server from the list.
hub-choose-method: LEAST-PLAYERS


# Putting vip players on vip servers priority, using method chosen above, in section "hub-choose-method"
#
# If set to HIGH, plugin will try to put vip players on vip hubs.
# For example if "hub-choose-method" is set to RANDOM plugin will put vip player on random vip server.
# If there are no available vip servers plugin will put player on regular server.
#
# If set to MEDIUM, plugin will include all servers when choosing server for vip player.
# For example if "hub-choose-method" is set to RANDOM, plugin will put vip player on random vip or regular hub server.
#
# If set to LOW, plugin will only put vip players on vip servers when there aren't any regular servers available.
#
vip-priority: HIGH

# Queue related settings
queue:

  # Should plugin use queue feature? [true/false]
  use-queue: true

  # Commands that are allowed to be used while in queue.
  allowed-commands:
    - help
    - spawn

  # Enable or disable queue boss bar [true/false]
  # Remember that boss bar won't work if your server is using 1.8 version, AND YOU HAVE TO DISABLE IT HERE!
  bossbar-enabled: false

  # Set how often boss bar message will change. [seconds]
  bossbar-change-rate: 5

  # Queue priority ranks
  # Add as many as you want
  # Players that have permission with lower priority value will be put in the queue before players with higher priority value.
  #
  # test - rank name, it can be anything except 'default'
  # permission - permission which determines player queue rank
  # priority - queue priority value, can be any integer
  #
  # Template to copy:
  # test:
  #   permission: hub.queue.test
  #   priority: 2
  ranks:
    admin:
      permission: hub.queue.admin
      priority: 0
      name: "&c&lADMIN"
    vip:
      permission: hub.queue.vip
      priority: 1
      name: "&6&lVIP"


# All settings connected with hub selector item.
item:

  # Should players have the hub item in inventory while in hub? [true/false]
  show: true

  # Slot in which hub selector item will appear.
  # The slot counting starts from zero, so the first slot number is 0, next is 1 and so on.
  slot-number: 8

  # Hub selector item type.
  # ALl available item types are here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
  type: CLOCK

# Settings connected with hub menu updating.
menu-update:

  # If true, hubs menu will be updated only when opened.
  # If false hubs' data displayed in hub menu (players, slots, hub state) will be updated every number of seconds set in "rate" section.
  update-on-open-only: false

  # Set how often (in seconds) menu will update (player count, slots, hub state). [seconds]
  # It matters only when "update-on-open-only" is set to "false".
  rate: 2

# Should "close" item be shown at the bottom of menu? [true/false]
show-menu-close-item: true

# Maximum number of hub inventory rows per page.
# Use a number between 1 and 5
max-menu-rows: 5

# If true player will be kicked from server after using /hub command while there is no available hubs and queue is disabled/unavailable. [true/false]
kick-if-full: true

# Hub change cooldown. Use it to prevent players from spamming. [seconds]
change-cooldown: 10

# All sounds used by plugin.
#
# Fields explanation:
# enabled - should sound be enabled. Use true/false
# sound - sound from the list: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html
#      Remember that it's a list for the latest spigot version, older versions may not contain some of these sounds.
# volume - sound volume. It also changes the distance from which player can hear the sound.
# pitch - sound pitch. Use any number from 0.0 to 2.0.
sounds:
  hub-not-available:
    enabled: true
    sound: ENTITY_GENERIC_BURN
    volume: 0.3
    pitch: 1
  hub-connect:
    enabled: true
    sound: BLOCK_ANVIL_LAND
    volume: 0.3
    pitch: 2
  menu-open:
    enabled: true
    sound: UI_BUTTON_CLICK
    volume: 0.1
    pitch: 1
  menu-change-page:
    enabled: true
    sound: UI_BUTTON_CLICK
    volume: 0.1
    pitch: 1

# All settings connected with hubs menu items.
# ALl available item types are here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
menu-items:

  # Item used to display a regular hub.
  regular: SLIME_BALL

  # Item used to display hub where the player is.
  current: ENDER_EYE

  # Item used to display a full hub.
  full: FIRE_CHARGE

  # Item used to display a vip hub.
  vip: MAGMA_CREAM

  # Item used to display an offline hub.
  offline: RED_DYE

  # Item used to display an inactive hub.
  inactive: CLAY_BALL

  # Item used to close menu.
  menu-close: BARRIER

  # Item used to go to the next menu page
  next-page: SPECTRAL_ARROW

  # Item used to go to the previous menu page
  previous-page: SPECTRAL_ARROW


# Config version - DO NOT CHANGE IT!
config-version: 1.0
```
  
</details>

<details>
  <summary>messages.yml</summary>

```
# HubSelector - messages.yml v1.0

prefix: "&d&lHub &7&l»&r"

item:
  hub-item-name: "&9&lSelect hub"
  hub-item-lore:
    - "&7Click to open hub menu"
    - "&7and choose the hub you"
    - "&7want to teleport to!"
menu:
  hub-menu-name: "&9&lSelect hub"
  vip-hub-lore:
    - "&cAvailable only for VIP's!"
    - ""
    - "&ePlayers: %players%/%max%"
    - ""
    - "&aClick to join!"
  vip-offline-hub-lore:
    - "&cAvailable only for VIP's!"
    - ""
    - "&cThis hub is offline!"
  vip-full-hub-lore:
    - "&cAvailable only for VIP's!"
    - ""
    - "&ePlayers: %players%/%max%"
    - ""
    - "&cThis hub is full!"
  vip-current-hub-lore:
    - "&cAvailable only for VIP's!"
    - ""
    - "&ePlayers: %players%/%max%"
    - ""
    - "&cYou are in this hub!"
  vip-inactive-hub-lore:
    - "&cAvailable only for VIP's!"
    - ""
    - "&cThis hub is inactive!"
  vip-no-permission-hub-lore:
    - "&cAvailable only for VIP's!"
    - ""
    - "&ePlayers: %players%/%max%"
    - ""
    - "&cYou have to be VIP to join this hub!"
  regular-hub-lore:
    - "&ePlayers: %players%/%max%"
    - ""
    - "&aClick to join!"
  offline-hub-lore:
    - "&cThis hub is offline!"
  inactive-hub-lore:
    - "&cThis hub is inactive!"
  full-hub-lore:
    - "&ePlayers: %players%/%max%"
    - ""
    - "&cThis hub is full!"
  current-hub-lore:
    - "&ePlayers: %players%/%max%"
    - ""
    - "&cYou are in this hub!"
  close-item-name: "&cClose"
  close-item-lore:
    - "&7Close this menu"
  next-page-item-name: "&eNext page"
  next-page-item-lore:
    - "&7Go to the next page"
  previous-page-item-name: "&ePrevious page"
  previous-page-item-lore:
    - "&7Go to the previous page"
connect:
  hub-offline: "%prefix% &cThis hub is offline!"
  hub-full: "%prefix% &cThis hub is full!"
  hub-current: "%prefix% &cYou are already connected to this hub!"
  hub-vip: "%prefix% &cYou need to be a VIP to join this hub!"
  hub-inactive: "%prefix% &cThis hub is inactive!"
  full: "%prefix% &cAll hub servers are full! Please try again later."
  cooldown: "%prefix% &cToo fast!"
  success: "%prefix% &7Connecting to hub &e&l%hub%"
  success-player: "%prefix% &7Connecting player &e%player% &7to hub &e&l%hub%"
  failure-player: "%prefix% &7Couldn't find a hub for player &e%player%&7. Maybe he is already in hub?"
  kick-full: "&d&lYourServer &7» &7Lost connection \n \n \n &cNo lobby servers available! \n &cPlease try again later! \n \n \n &7Website: &eyourserver.com \n &7Discord: &ediscord.gg/yourserver"
  kick-stopped: "&d&lYourServer &7» &7Lost connection \n \n \n &cServer was stopped! \n &cWe will be back online soon! \n \n \n &7Website: &eyourserver.com \n &7Discord: &ediscord.gg/yourserver"
  join: "&7[&a&l+&7] %player%"
  leave: "&7[&c&l-&7] %player%"
  join-vip: "&e&l%player% &7joined the lobby."
  leave-vip: "&e&l%player% &7left the lobby."
  queue: "%prefix% &7You were queued as no hubs were found for you."
command:
  help:
    - "&m-----&r&d&lHubSelector&f&m-----"
    - ""
    - " &7- &e/hub [hub_name] [player] &7- Teleport specified player to specified hub"
    - " &7- &e/hs (/hs help) &7- Display this help page"
    - " &7- &e/hs reload &7- Reload the plugin"
    - " &7- &e/hs setname <hub> <name> &7- Change hub's name"
    - " &7- &e/hs setslots <hub> <slots> &7- Change hub's slots"
    - " &7- &e/hs setactive <hub> <true/false> &7- Change hub's state"
    - " &7- &e/hs setvip <hub> <true/false> &7- Change hub's vip state"
    - " &7- &e/hs kick <hub> &7- Kick all players from the hub"
    - " &7- &e/hs pausequeue <true/false> &7- Pause or resume queue"
    - " &7- &e/hs skipqueue <player> &7- Make the player skip the queue"
    - " &7- &e/hs menu [player] &7- Open hubs menu"
    - ""
    - "&7You can use &e* &7instead of hub name to teleport to random hub."
    - "&7You can use &e/hs &7instead of &e/hubselector &7and &e/lobby &7instead of &e/hub"
    - "&m---------------------"
  not-player: "%prefix% &cYou have to be player to execute this command!"
  invalid-player: "%prefix% &cThere is no player with that nickname!"
  invalid-hub: "%prefix% &cThere is no hub with that name!"
  not-in-hub: "%prefix% &cThis player is not in hub!"
  already-in-hub: "%prefix% &cYou are already in server hub!"
  hub-usage: "%prefix% &cThis command does not require any arguments! &7Use just /hub or /lobby!"
  hub-choose-usage: "%prefix% &cWrong use! &7Type /hub &e[hub_name]&7!"
  hub-choose-others-usage: "%prefix% &cWrong use! &7Type /hub &e[hub_name] [player]&7!"
  reload-complete: "%prefix% &aReload complete!"
  no-permission: "%prefix% &cYou don't have permission to execute this command!"
  unknown-command: "%prefix% &cUnknown command! &7Type /hs help for help."
  no-players: "%prefix% &cAt least one person must be connected to the server to perform the reload!"
  setactive-usage: "%prefix% &cWrong use! &7Type: /hs setactive <hub> &e<true/false>"
  setactive-already-active: "%prefix% &cThis hub is already active!"
  setactive-already-inactive: "%prefix% &cThis hub is already inactive!"
  setactive-success-active: "%prefix% &7Hub was successfully activated!"
  setactive-success-inactive: "%prefix% &7Hub was successfully deactivated!"
  setname-usage: '%prefix% &cWrong use! &7Type: /hs setname &e<hub> &e<name>'
  setname-success: "%prefix% &7Hub name was successfully changed!"
  setslots-usage: "%prefix% &cWrong use! &7Type: /hs setslots &e<hub> &e<slots>"
  setslots-success: "%prefix% &7Hub slots count was successfully changed!"
  setvip-usage: "%prefix% &cWrong use! &7Type: /hs setvip &e<hub> &e<true/false>"
  setvip-already-vip: "%prefix% &cThis hub is already only for VIPs!"
  setvip-already-notvip: "%prefix% &cThis hub is already for everyone!"
  setvip-success-vip: "%prefix% &7Hub was successfully set to VIP!"
  setvip-success-notvip: "%prefix% &7Hub was successfully set to normal!"
  kick-usage: "%prefix% &cWrong use! &7Type: /hs kick &e<hub>"
  kick-offline: "%prefix% &cThe hub is offline!"
  kick-active: "%prefix% &cThe hub has to be inactive to kick players from it!"
  kick-empty: "%prefix% &cThe hub is empty!"
  kick-success: "%prefix% &7All players were kicked from the hub!"
  skipqueue-usage: "%prefix% &cWrong use! &7Type: /hs skipqueue &e<player>"
  queue-not-available: "%prefix% &cThe queue is disabled!"
  skipqueue-not-available: "%prefix% &cThe queue is disabled or the queue server is offline!"
  skipqueue-not-in-queue: "%prefix% &cThis player is not in queue!"
  skipqueue-no-servers: "%prefix% &cThere aren't any available hubs!"
  pausequeue-usage: "%prefix% &cWrong use! &7Type: /hs pausequeue &e<true/false>"
  pausequeue-already-paused: "%prefix% &cThe queue is already paused!"
  pausequeue-already-unpaused: "%prefix% &cThe queue isn't paused!"
  pausequeue-success-paused: "%prefix% &7Queue was successfully paused!"
  pausequeue-success-unpaused: "%prefix% &7Queue is no longer paused!"
  menu-usage: "%prefix% &cWrong use! &7Type: /hs menu"
  menu-others-usage: "%prefix% &cWrong use! &7Type: /hs menu &e[player]"
  menu-success: "%prefix% &7Opened hub selector menu"
  menu-others-success: "%prefix% &7Opened hub selector menu for player &e%player%"
queue:
  title: "&e&lPosition: &b&l%pos%&7/&b&l%max%"
  subtitle: "&7Priority: %priority%"
  bossbar:
    - "&6&lBUY A RANK TO GAIN HIGHER PRIORITY IN QUEUE"
    - "&7&lWaiting for available server..."
  tablist-header: "\n &b&kx &d&lYourServer &b&kx \n"
  tablist-footer: "\n &7Website: &eyourserver.com \n &7Discord: &ediscord.gg/yourserver \n"
  default-rank: "&7Default"
  hours: "&e%hours%h"
  minutes: "&e%minutes%m"
  seconds: "&e%seconds%s"
  waiting-time: "&7Estimated waiting time: &e%time%"
  waiting-unpredictable: "&7Unable to estimate waiting time"
  waiting-paused: "&cQueue is paused"
```
</details>

<details>
<summary>hub-server.yml</summary>

```
# HubSelector - hub-servers.yml v1.0
#
#  WARNING! You can change all values in this config (hub names, slots, vip and active states) using commands in-game.
#  You DON'T HAVE TO edit this file and restart the server everytime you want to change them.
#  The only thing which is NOT possible to do with commands is adding and removing hubs.


#  hub: - Server name set in bungeecord config.yml. WARNING! This name and name in "servers" category in bungeecord config MUST MATCH!
#    name: "&3&lHub x" - Hub name displayed in hub menu.
#    slots: 50 - Hub slots. WARNING! Server slots amount set in server.properties file must be higher than value set here!
#    vip: false - If true hub will be available only for players with hub.vip permission.
#    active: true - If true hub will be active and available for players.
#
# Example:
#  nameFromBungeeConfig:
#    name: "&3&lName displayed in menu"
#    slots: 100
#    vip: false
#    active: true

hub-servers:
  hub1:
    name: "&3&lHub 1"
    slots: 50
    vip: false
    active: true
  hub2:
    name: "&3&lHub 2"
    slots: 50
    vip: false
    active: true
  hub3:
    name: "&6&lVIP Hub 3"
    slots: 50
    vip: true
    active: true


# Queue server name. WARNING! This name and name in "servers" category in bungeecord config MUST BE THE SAME!
# You don't have to change it if you aren't using queue feature.
queue-server: queue


# Queue state (paused or not).
# It's used to store queue server state, you can change it using /hs pausequeue <true/false> command.
queue-paused: false
```
</details>
