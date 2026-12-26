# Requirements

## Business
* [ ] Separate RPG from Minecraft game, call them Math Dungeon (procedural) and Math Minecraft (classic)
* [ ] Add a hardcoded overworld with two dungeons: goblins and slimes
* [ ] Remove knife from ItemGenerator



## Technical
* [ ] Analyse how to release a game on Steam




## To-Do
* Delete code classic code
  * folders classic, enemies, items
  * saving of character => SaveManager
  * classic quests and achievements


The classic part of the game needs to be deletet only the procedural part with the dungeon generation remains. In the start menu the buttons Klassisches Spiel starten, Schwierkeitsgra: normal, Spielmodus: normal, Neuen Character erstellen Character wechseln are deleted. Also the display of the charater to the right (CharacterWidget). Also the folders:
animals, characters, companions, enemies, items and locations can be deleted. The scenes: overworld, nether, anciesnt_city and end can also be deleted from the classic folder. In the items and enemies can be scripts which are referenced from res://procedural/items or res://procedural/enemies move them to the proper folder.
