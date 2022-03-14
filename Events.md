# Events
These are used to create objects above the overworld's tiles, they have various unique functions and variables.


You cannot change required variables during the loading process.


## The Self Object
Each event is handled using Lua's Object Oriented Programming 'Self' structure, and each event will perform on its own, with each event on the map being its own object, and will call functions accordingly.

## The Data Object

### 

## Unique Variables

### self.sprites_folder

**Description -**


A string that contains the dynamic location of the `Sprites/` folder for the specific event it's called in, useful for Sprite.Set(), as that will call from the mods main `Sprites/` folder.


## Unique Functions

### OnInteract Function

**Description -**


- OnInteract is called upon the player being within the `interaction_distance` and pressing `Interact`.


**Parameters -**


- None


**Returns -**


- Nothing?


***
### AfterLoad Function


`self.AfterLoad()`

**Description -**


- AfterLoad is called after the loading process has begun.


**Parameters -**


- None


**Returns -**


- Nothing?


***
### BeforeLoad Function


`self.BeforeLoad()`

**Description -**


- BeforeLoad is called before the loading process has begun, this is the same as within the Main function.


**Parameters -**


- None


**Returns -**


- Nothing?


***
### OnCollide Function


`self.OnCollide()`

**Description -**


- OnCollide can be used to detect when a player enters the hitbox of an Event, however it does not continually run during collision.


**Parameters -**


- None


**Returns -**


- True if OnCollide has been called, the frame after will always be false.


***
## The Hitbox

### Hitbox_Offset [Required]

## The Sprite


***
### Sprite.Set Function

`self.sprite.Set(str x)`


**Description -**


- Used to change the sprite after loading, the opposite of Sprite_Path.


**Parameters -**


- `x` The Sprite to set, can use normal string formatting, will search from the mods `Root/Sprites/` folder instead of the specific event, use self.sprites_folder if you want to use the events local sprites.


**Returns -**


- Nothing


***
### Sprite_Path Variable [Required]

`self.sprite_path = "0"`

**Description -**


- Used to change the sprite before loading, the opposite of Sprite.Set.


**Parameters -**


- `x` The Sprite to set, can use normal string formatting.


**Returns -**


- Nothing

***
### Sprite_Offset Variable [Required]


`self.sprite_offset = {x = a, y = b}`

**Description -**


- Used to change the sprite before loading, the opposite of Sprite.Set.


**Parameters -**


- `a` `b` The x/y coordinate offset of the sprite, from the center of the sprite.


**Returns -**


- Nothing


***
### Sprite_Layer Variable

***
## The Depth System

### Uses_Depth