# Player Actions
### Kill Player
This action kills the player and prints out the default death text. Pressing any button after the text stops printing restarts the game. The default death text can be changed in the default values. 

### Win Game
This action gives an ending text to the player, making them "win" the game and printing the default win text. Pressing any button after the text stops printing restarts the game. The default win text can be changed in the default values.

### Add to Inventory
Adds a RoomObject to the player's inventory. Does NOT remove where the object was from initially, it merely creates a copy and adds it to the inventory. This action can be delayed.

### Remove From Inventory
Removes a Roomobject from the player's inventory. If the RoomObject doesn't exist in the player's inventory, this action does nothing. This action can be delayed.

### Equip Item
Adds a RoomObject to the player's equipment. Does NOT remove where the object was from initially, it merely creates a copy and adds it to the player's equipment. This action can be delayed.

### Remove Equipped Item
Removes a Roomobject from the player's equipped items. If the RoomObject doesn't exist in the player's equipment, this action does nothing. This action can be delayed.

# Object Actions

### Destroy Object
Removes the object from the current room, inventory, and equipment. This is an easy way to get rid of an object quickly without having to check where it is currently. This action can be delayed.

### Set Is (Command)
Sets whether the actions under a command is active or not. Setting this to false doesn't remove the actions under it, it only temporarily disables them.  This can allow you to temporarily disable and re-enable commands at will.

### Change (Command) Flavor Text
Changes the flavor text of a specific command. (Flavor texts are what get printed when the player attempts to do these commands, and are printed regardless if they're active or not)

# Room Actions

### Add Object to Room
Adds a RoomObject to a specified room. Does NOT remove where the object was from initially, it merely creates a copy and adds it to the room. This action can be delayed.

### Remove Object From Room
Removes a RoomObject from a specified room. If the RoomObject doesn't exist in the room, this action does nothing. This action can be delayed.

### Activate Room Connection
Activates a connection between the current room and another specified room. This connection has to exist first, which means you have to add all room connections before starting the game. Then, you can activate/deactivate them at will.

### Disable Room Connection
Disables a connection between the current room and another specified room. The explanation in Activate Room Connection still applies here.

### Switch Rooms
Forces the player to move to another room, regardless if they're connected or not.

### Change Room Look Text
Changes the Room Look Text, which is printed whenever the player uses the "look" command.

### Change Room Entry Text
Changes the Room Entry Text, which is printed whenever the player enters or moves to the room. 