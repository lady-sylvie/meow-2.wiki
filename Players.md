# Players
A slightly strange system in MEOW-2, used to store information about a `player`.
Players have sprites, functions and variables.

## The Self Object
Like Events, players also use the self object.

## Player Variables

### Name
**Usage -**
`self.name = "x"`


- `x` A string, used to set the players name, this can be changed dynamically and is displayed on the save menu.
***
### XP
**Usage -**
`self.xp = x`


- `x` An integer, used to set the players XP count, this can be changed dynamically and is displayed in the players stats.
***
### Gold
**Usage -**
`self.gold = x`


- `x` An integer, used to set the players Gold, this can be changed dynamically and is displayed in the players stats.
***
### LV
**Usage -**
`self.lv = x`


- `x` An integer, used to set the players LV, this can be changed dynamically and is displayed in the players stats, it does not affect battles, to achieve this, you should
1. In a fan-game scenario, calculate the players LV from their XP whenever they earn XP post-battle, and update the players Max HP (LV*4+16).
2. In a single fight scenario, you can simply set the players LV in the file.
***

### Size
**Usage -**
`self.size = {x, y}`


- `x`, `y` The coordinates that the player sprite is scaled by.
***
### Speed
**Usage -**
`self.speed = x`


- `x` The speed at which the player moves, setting this too high may cause issues.
***
### Soul_Position
**Usage -**
`self.soul_position = {x, y}`


- `x`, `y` Distance from the bottom left of the players hitbox that the soul displays?
***
### Interaction_Distance
**Usage -**
`self.interaction_distance = x`


- `x` Distance from the players hitbox that they can interact with `OnInteract`-based Events.
***
### Animations
**Example -**
```lua
self.animations = {
    --  Animation name    Filenames            Delay  Offset  Folder
        IdleLeft    = {  { "0"                }, 0  ,{12,29}, "IdleLeft"  },
        IdleRight   = {  { "0"                }, 0  ,{12,29}, "IdleRight" },
        IdleUp      = {  { "0"                }, 0  ,{12,29}, "IdleUp"    },
        IdleDown    = {  { "0"                }, 0  ,{12,29}, "IdleDown"  },
        WalkLeft    = {  { "0", "1", "2", "3" }, 5 ,{12,29}, "WalkLeft"  },
        WalkRight   = {  { "0", "1", "2", "3" }, 5 ,{12,29}, "WalkRight" },
        WalkUp      = {  { "0", "1", "2", "3" }, 5 ,{12,29}, "WalkUp"    },
        WalkDown    = {  { "0", "1", "2", "3" }, 5 ,{12,29}, "WalkDown"  },
}
```
***
## Player Functions
### Update
**Usage -**
`function Update()`
Called every frame, use as normal.


- `x`, `y` Distance from the bottom left of the players hitbox that the soul displays?
***