## Overview
### Arguments key:
* `<required>` : you must specify this argument when running the command
* `[optional]` : you do not need to specify this argument. a default will be used if not given.

### General
* [/ibr](https://github.com/pixar02/InfoboardReloaded/wiki/Command-Usage#ibr)
* [/ibr `set `<page>](https://github.com/pixar02/InfoboardReloaded/wiki/Command-Usage#ibr-set-page)
* [/ibr `show`](https://github.com/pixar02/InfoboardReloaded/wiki/Command-Usage#ibr-show)
* [/ibr `hide`](https://github.com/pixar02/InfoboardReloaded/wiki/Command-Usage#ibr-hide)
* [/ibr `reload `[file]](https://github.com/pixar02/InfoboardReloaded/wiki/Command-Usage#ibr-reload-file)
* [/ibr `create `<page> <showtime>](https://github.com/pixar02/InfoboardReloaded/wiki/Command-Usage#ibr-create-page-showtime)
* [/ibr `add `<line/title> <page> <world> <rank> <line>](https://github.com/pixar02/InfoboardReloaded/wiki/Command-Usage#ibr-add-linetitle-page-world-rank-line)

## Command Details
### `/ibr`
**Permission**: n/a

Base command of InfoBoardReloaded. It shows all the possible commands in game with some information about them.
***

### `/ibr set <page>`
**Permission** : ibr.set

**Arguments**:
* `<page>` : Page you want it to be set to.

Sets the players scoreboard to the given page
***

### `/ibr show`
**Permission** : ibr.toggle

Shows the players scoreboard if it is hidden.
***

### `/ibr hide`
**Permission** : ibr.toggle

Hides the scoreboard if it isn't already hidden.
***

### `/ibr reload [file]`
**Permission** : ibr.reload

**Arguments** :
* `[file]` : file can be: board, config, messages or all. When left empty it will reload all the files.

Reloads the given file. 
***

### `/ibr create <page> <showtime>`
**Permission** : ibr.create

**Arguments** :
* `<page>` : The page number you want created.
* `<showtime>` : The time the given page is allowed to been seen.

Creates a page with the time it is allowed to be shown.
***

### `/ibr add <line/title> <page> [world] [rank] <line>`
**Permission** : ibr.create

**Arguments** :
* `<line/title>` : If line you will set a text line, else it will be the scoreboard title
* `<page>` : The page you want a line or title to be added
* `[world]` : Specifies the world the scoreboard is allowed to be shown. If left empty it will become global.
* `[rank]` : Specifies witch players with th given rank are allowed to see the scoreboard. If left empty it will be default.
* `<line>` : The text you want your scoreboard line to be you can only have 15 lines per scoreboard

Adds a line or title to the given page for a certain world and or rank.
***
