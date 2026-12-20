# Requirements

## Business
* [ ] Dungeon design based on bosses
  * We have normal enemies and bosses.
  * Add type enum to EnemyResource with types: NORMAL and BOSS
  * Bosses appear only in boss rooms.
  * Order the normal enemies
  * Add a boss room every 3 levels. The boss is selected out of a list of bosses, like the enemies
  * Order the boss enemies. We have three levels of bosses: boss (lvl:3), big_boss (lvl: 5), war_boss (lvl: 7)
  * Place highest BOSS in last room of deepest level instead of stairs, so the dungeon ends with this boss fight. Deepest level is equal to the level of the boss
  * Dungeon has as many levels as its hightest boss. So you meet the boss on the last level of the dungeon
  * The boss must be placed in EnemyGenerator not in DungeonGenerator



## Technical




## To-Do
