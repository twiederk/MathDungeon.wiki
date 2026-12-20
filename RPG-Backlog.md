# New


# Now
* Dungeon design
  * We have normal enemies and bosses.
  * Add type enum to EnemyResource with types: NORMAL and BOSS
  * Bosses appear only in boss rooms.
  * Order the normal enemies
  * Add a boss room every 3 levels. The boss is selected out of a list of bosses, like the enemies
  * Order the boss enemies. We have three levels of bosses: boss (lvl:3), big_boss (lvl: 5), war_boss (lvl: 7)
  * Place highest BOSS in last room of deepest level instead of stairs, so the dungeon ends with this boss fight. Deepest level is equal to the level of the boss
  * Dungeon has as many levels as its hightest boss. So you meet the boss on the last level of the dungeon
  * The boss must be placed in EnemyGenerator not in DungeonGenerator
* Publish on Steam only RPG setting
  * Publish game only in German
* Create quest for each boss in the dungeon
* Add weapon spear. Add spear to goblin with spear.
* Restructure classic to minecraft (mc) and procedural to rpg. Move items and enemies from root folder to minecraft folder
* Add boss fight with treasure to last room.
* Improve collision shapes of new goblin enemies
* Improve image of stairs up by moving the stairs more in the center of the gap leading to above
* Generate ideas to make rooms more interesting
* Document workflow in Aesprite with PixelLab to create spritesheets. Ask AI for help.
  * which result
  * which model
  * read docu, check videos




# Next
* Give game to Vincent
* Review specs created by OpenSpec
* Add treasure to the boss room
* Add more enemies to the boss room
* Generate dungeons of different style (enemies, tilesets)
* Slime is to large
* Create own player sprite
* Create own dungeon tilesets
* Create own sprites for skeletons
* Learn PixelLab
  * Watch videos
  * Learn Aseprite plugin
* Create plan of required graphics
* Learn Paperdoll for different equipment
* Play death animation when enemy is defeated
* Play attack animation when player or enemies strikes (hurts the other)
* Add more dungeon floor tilesets
* Limit the number of levels to 5–10 (1d6+4).
* Add shield to skeleton 
* Separate minecraft and rpg quests
* Add find treature quest
* Player sprite should show armour and weapon
* Loot system can be based on dungeon level
* Modify properbility of monster per dungeon (few monsters to many monsters)
* Leveltiefe, Levelgröße, Anzahl Räume und Seed anzeigen
* Add own sounds



# Later
* RPG enemies can move inside the room
* Add preconfigured rooms
* Add traps
* Create a world based on noise with water, land and mountains
* Spawn enemies outside of dungeon
* Create Branch.is_in_room() method to validate if position is a valid coordinte in room.