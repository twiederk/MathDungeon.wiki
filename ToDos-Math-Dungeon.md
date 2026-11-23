# Requirements

## Business
* [x] Display title of nether in red
* [x] Add green and red slime
* [ ] Spawning of monsters and items should also depend on dungeon level
* [ ] Increase spawning of healing potions


## Technical




## To-Do
* Set version to 8.0.0
* Each enemie gets an level
  * Slime from 1 to 6
  * Skeleton without sword 3
  * Skeleton 5
* For weapons the damage value is the level
* For armor the armor value is the level
* Each level is divided in three sections: easy, medium, hard
* easy section: contains enemies and items with level - 1 or level
* medium section: contains enemies and items with level
* hard section: contains enemies with items with level or level + 1
* Also goods can have levels
* EnemyGenerator: Knows all enemies and sorts them in buckets by their level
* ItemGenerator: Knows all items and sorts them in buckets by their level
