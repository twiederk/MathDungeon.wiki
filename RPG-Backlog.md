# New
* Sword scene has wrong icon
* Holzhelm => Lederkappe
* Leveltiefe, Levelgröße, Anzahl Räume und Seed anzeigen
* Enemies can move inside the room
* Add more armor
* Add more enemies
* Add own sounds
* Player should spawn next to dungeon to reduce complexity of guarding stairs"
* Add additional autotile for dungeon
* Tweak sizing of level (slower growing dungeons)
* Modify proerbility of monster per dungeon (few monsters to many monsters)
* Review latest code changes
* Clean up tileset from unused tiles, rename to dungeon_tiles
* Create separate AtlasTexture resources for item_stats and item scenes
* Separate minecraft and rpg quests
* Add clear dungeon quest to DungeonGenerator
* Add find treature quest
* Create LevelConfig class



# Now




# Next
* Save game as in pirate game 
* Add boss fight with treasure to last room.



# Later
* Add preconfigured rooms
* Add traps
* Add AtlasTextures resource files to use in item scene and stats file
* Create a world based on noise with water, land and mountains
* Allow to leave dungeon via entrance
* Spawn enemies outside of dungeon
* Place enemies near doors of room that the player can't neak by. Create Branch.get_doors() method.
* Create Branch.is_in_room() method to validate if position is a valid coordinte in room.