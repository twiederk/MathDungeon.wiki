# Requirements

## Business
* [ ] Separate RPG from Minecraft game, call them Math Dungeon (procedural) and Math Minecraft (classic)
* [ ] Add a hardcoded overworld with two dungeons: goblins and slimes
* [ ] Remove knife from ItemGenerator



## Technical
* [ ] Analyse how to release a game on Steam




## To-Do
After the remove-classic-start-menu-controls change we continue with deleting the classic part of the game. The folders: animals, characters, companions, enemies, items and locations can be deleted. The scenes: overworld, nether, anciesnt_city and end can also be deleted from the classic folder. In the items and enemies can be scripts which are referenced from res://procedural/items or res://procedural/enemies move them to the proper folder.
The functionality to save a character is not needed anymore. The SaveManager can get rid of this funtionality. Also the player doesn't need theses signals anymore. Also the classic quests and achievments can be deleted. Delete all the according tests.
