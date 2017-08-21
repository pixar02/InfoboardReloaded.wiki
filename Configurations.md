All the files can be found in `plugins/InfoBoardReloaded/`. 
Heres a list of files:
* [`plugins/InfoBoardReloaded/config.yml`](https://github.com/pixar02/InfoboardReloaded/blob/master/InfoboardReload/config.yml)
* [`plugins/InfoBoardReloaded/messages.yml`](https://github.com/pixar02/InfoboardReloaded/blob/master/InfoboardReload/messages.yml)
* [`plugins/InfoBoardReloaded/board.yml`](https://github.com/pixar02/InfoboardReloaded/blob/master/InfoboardReload/board.yml)
* [`plugins/InfoBoardReloaded/variables.yml`](https://github.com/pixar02/InfoboardReloaded/blob/master/InfoboardReload/variables.yml)

## Config.yml
### Index
***

* [`Updater`](https://github.com/pixar02/InfoboardReloaded/wiki/Configurations#updater)
* [`Debug`](https://github.com/pixar02/InfoboardReloaded/wiki/Configurations#debug)
* [`Custom Variables`](https://github.com/pixar02/InfoboardReloaded/wiki/Configurations#custom-variables)
* [`Disabled Worlds`](https://github.com/pixar02/InfoboardReloaded/wiki/Configurations#disabled-worlds)
* [`WorldGuard`](https://github.com/pixar02/InfoboardReloaded/wiki/Configurations#worldguard)
* [`Scrolling Text`](https://github.com/pixar02/InfoboardReloaded/wiki/Configurations#scrolling-text)
* [`Changeable Text`](https://github.com/pixar02/InfoboardReloaded/wiki/Configurations#changeable-text)
* [`Update Time`](https://github.com/pixar02/InfoboardReloaded/wiki/Configurations#update-time)

### WorldGuard:
* `Prevent Showing In`

### Scrolling Text:
* `Enabled`
* `Shift Time`

### Changeable Text:
* `Enabled`
* `Changeables`

## Messages.yml
### Index:
***
* [`no-permission`]()
* [`not-player`]()
* [`update`]()
* [`wrong-usage`]()
* [`already-hidden`]()
* [`hiding`]()
* [`already-showing`]()
* [`showing`]()
* [`invalid-page`]()
* [`set-page`]()
* [`board-reload`]()
* [`config-reload`]()
* [`messages-reload`]()
* [`all-reload`]()
* [`page-exists`]()
* [`create-success`]()
* [`page-doesnot-exist`]()
* [`add-success`]()
* [`title-exists`]()
* [`max-lines`]()

## Config.yml Detail
### Updater
Enables or disables the updater checker. If true the plugin will check for updates on spigotMC.org .

**Accepts**: `true` or `false`

**Default**:
```   
Updater: true
```
***

### Debug
Enables or disables the debugger. What do I do? .

**Accepts**: `true` or `false`

**Default**:
```
Debug: false
```
***

### Custom Variables
If you want a custom variable fine here it is. Set you variable with <variable> and after it what it should become.

**Default**:
```
Custom Variables:
  <website>: yoursitehere.net
  <plugindev>: pixar02
   ```
***

### Disabled Worlds
This prevents the scoreboard to be shown in the given worlds.


**Accepts**: A list of Worlds to disable the scoreboard in.

**Default**:
```
Disabled worlds:
- DisabledWorld1
- DisabledWorld2
```
***

### WorldGuard
This prevents the scoreboard to be shown in the given regions.

**Accepts**: A list of regions from WorldGuard to disable the scoreboard in those regions.

**Default**:
```
WorldGuard:
  Prevent Showing In:
  - regionNamesAreCapSensitive
  - regionName2
```
***

### Scrolling Text
This is able to enable or disable the scrolling text feature. It's also able to specify how fast it should scroll.

**Accepts**: `true` or `false`

**Default**:
```
Scrolling Text:
  Enable: false
  Shift Time: 0.25
```
***

### Changeable Text
Nothing Yet. This is an up comming feature

* Enabled: **Accepts**: `true` or `false`
* Changeables: **Accepts**: a list of changeables like the example

**Example**:
```
Changeable Text:
  Enabled : false   
  Changeables:
    example:
      text:
      - '&a&lHealth: ; &e%player_health%&a/&c%player_max_health%'
      - '&5&lLocation: ; &a%player_x%&7, &a%player_y%&7, &a%player_z%'
      - '&e&lDate Joined: ; &l%player_first_join_date%'
      interval: 5 
```
***
### Update time
This section specifies how fast your scoreboard should update.

**Default**:
```
Update Time:
  Lines: 2
```
***

## messages.yml Detail
### 