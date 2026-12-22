# Requirements

## Business
* [x] Animation of enemies must start in different frames
* [x] Add weapon spear. Add spear to goblin with spear.
* [x] Add loot to new bosses
* [ ] Add animation to new bosses
* [ ] Create quest for each boss in the dungeon



## Technical




## To-Do
- Bug: Missing achivement message when quest is completed
```
The boss objective is completed as a procedural quest, not as an achievement. It is created without an achievement_id in QuestLog._initialize_procedural_quests, and its status is calculated from whether the boss’s generated enemy index was marked cleared in QuestLog.get_status.

When the boss is defeated, ProcGenWorld._on_generated_enemy_defeated records that cleared index. It does not unlock an achievement. The message and badge are triggered only by AchievementManager.achievement_unlocked, which the achievement popup and badge UI listen for.

So the quest checkmark appears, but no achievement message or badge: procedural boss completion currently has no corresponding achievement unlock.
```
- Change sprite sheet and name of boss_3


